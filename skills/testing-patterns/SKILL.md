---
name: testing-patterns
description: Vitest/Jest/pytestのテストパターン、mock/spyの落とし穴、カバレッジ計測、AAA原則、権限・認可ロジックのテスト手法。テストコードの追加・修正・デバッグ、モック設定のエラー対処、カバレッジ向上時に参照する。
---

# テストパターン実装ガイド

Vitest / Jest / pytest でのテスト実装、モックの落とし穴、カバレッジ向上、権限ロジックのテスト手法。

## 詳細リファレンス

| ファイル | 内容 | 読むタイミング |
|---|---|---|
| `reference-vitest-jest.md` | `vi.mock` 巻き上げ・`vi.hoisted`・`importOriginal`・spy リセット・非同期 await | TS / JS でモック実装時、`vi.mock` が効かない時 |
| `reference-pytest.md` | fixture スコープ、`monkeypatch` vs `mocker`、例外検証 | Python でテスト書く時、fixture 設計時 |

## 基本原則

### AAA パターン (Arrange-Act-Assert)

```ts
it('ユーザーがアーカイブされるとログインできない', async () => {
  // Arrange
  const user = await createUser({ archived: true })

  // Act
  const result = await login(user.email, 'password')

  // Assert
  expect(result.error).toBe('ACCOUNT_ARCHIVED')
})
```

- Arrange と Act の間に空行 (視認性)
- 1 テスト 1 アサーションが理想だが、関連状態の確認はまとめて OK
- テスト名は「〇〇すると△△になる」形式

### テストの独立性

- `beforeEach` / `afterEach` で状態リセット
- 実行順序に依存しない
- グローバル変数・モジュールキャッシュは `afterEach` でクリア

## カバレッジ改善

### 計測コマンド

```bash
npx vitest run --coverage
uv run pytest --cov=src --cov-report=term-missing --cov-report=html
```

### 優先順位

1. **権限・認可ロジック** — 抜けるとセキュリティ事故に直結
2. **金銭・決済関連** — 不具合のインパクトが大きい
3. **DB マイグレーション後の backfill** — 本番データで初めて動く
4. **エラーハンドリング分岐** — 正常系だけだと例外時に壊れる
5. UI / 表示ロジック — E2E でカバーしやすい

### カバレッジ 100% の罠

- カバー率が高くても「条件分岐の意味」を検証していなければ無意味
- `if (user.role === 'admin')` を通過しただけでは保証されない
- **境界値** (0, 空配列, null, 最大値) を意図的にテスト

## 権限・認可ロジックのテスト

### 典型パターン

```ts
describe('AuthorizationService', () => {
  describe('canEditDocument', () => {
    it.each([
      { role: 'admin',   ownerId: 'other', expected: true },
      { role: 'editor',  ownerId: 'self',  expected: true },
      { role: 'editor',  ownerId: 'other', expected: false },
      { role: 'viewer',  ownerId: 'self',  expected: false },
    ])('role=$role ownerId=$ownerId => $expected', ({ role, ownerId, expected }) => {
      const user = { id: 'self', role }
      const doc = { ownerId }
      expect(canEditDocument(user, doc)).toBe(expected)
    })
  })
})
```

- `it.each` / `pytest.mark.parametrize` で権限マトリクスを網羅
- ロール × リソース所有者 × 操作の組み合わせを表で書く
- **禁止操作のテストを忘れない** (false の assertion)

### マルチテナント境界テスト

`tenant_id = A` のユーザーが `tenant_id = B` のリソースを取得したら 404 / 403 を返すか必ずテストする。

## DB を使うテスト

| 種別 | 推奨 |
|---|---|
| 単体テスト | mock OK (Repository インタフェースをモック) |
| 統合テスト | 実 DB に接続 (Docker MySQL / SQLite in-memory) |
| マイグレーションテスト | 必ず実 DB (mock では SQL syntax error 検出不可) |

### トランザクションロールバック (pytest)

```python
@pytest.fixture
def db_session():
    connection = engine.connect()
    trans = connection.begin()
    session = Session(bind=connection)
    yield session
    session.close()
    trans.rollback()
    connection.close()
```

## CI で失敗、ローカルで成功

- タイムゾーン依存 (UTC vs JST)
- ファイルシステムの大小区別 (macOS vs Linux)
- 並行実行での race condition (`--runInBand` で確認)
- 環境変数の差異 (.env vs CI secrets)

## 関連 skill

- Next.js / Prisma を使うテスト: `nextjs-prisma-patterns`
- Python 実行環境: `uv-python-tooling`
