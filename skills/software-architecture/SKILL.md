---
name: software-architecture
description: Guide for quality focused software architecture. This skill should be used when users want to write code, design architecture, analyze code, in any case that relates to software development.
---

# Software Architecture Development Skill

This skill provides guidance for quality focused software development and architecture. It is based on Clean Architecture and Domain Driven Design principles.

## Code Style Rules

### General Principles

- **Early return pattern**: Always use early returns when possible, over nested conditions for better readability
- Avoid code duplication through creation of reusable functions and modules
- Decompose long (more than 80 lines of code) components and functions into multiple smaller components and functions. If they cannot be used anywhere else, keep it in the same file. But if file longer than 200 lines of code, it should be split into multiple files.
- Use arrow functions instead of function declarations when possible

### Best Practices

#### Library-First Approach

- **ALWAYS search for existing solutions before writing custom code**
  - Check npm for existing libraries that solve the problem
  - Evaluate existing services/SaaS solutions
  - Consider third-party APIs for common functionality
- Use libraries instead of writing your own utils or helpers. For example, use `cockatiel` instead of writing your own retry logic.
- **When custom code IS justified:**
  - Specific business logic unique to the domain
  - Performance-critical paths with special requirements
  - When external dependencies would be overkill
  - Security-sensitive code requiring full control
  - When existing solutions don't meet requirements after thorough evaluation

#### Architecture and Design

- **Clean Architecture & DDD Principles:**
  - Follow domain-driven design and ubiquitous language
  - Separate domain entities from infrastructure concerns
  - Keep business logic independent of frameworks
  - Define use cases clearly and keep them isolated
- **Naming Conventions:**
  - **AVOID** generic names: `utils`, `helpers`, `common`, `shared`
  - **USE** domain-specific names: `OrderCalculator`, `UserAuthenticator`, `InvoiceGenerator`
  - Follow bounded context naming patterns
  - Each module should have a single, clear purpose
- **Separation of Concerns:**
  - Do NOT mix business logic with UI components
  - Keep database queries out of controllers
  - Maintain clear boundaries between contexts
  - Ensure proper separation of responsibilities

#### Anti-Patterns to Avoid

- **NIH (Not Invented Here) Syndrome:**
  - Don't build custom auth when Auth0/Supabase exists
  - Don't write custom state management instead of using Redux/Zustand
  - Don't create custom form validation instead of using established libraries
- **Poor Architectural Choices:**
  - Mixing business logic with UI components
  - Database queries directly in controllers
  - Lack of clear separation of concerns
- **Generic Naming Anti-Patterns:**
  - `utils.js` with 50 unrelated functions
  - `helpers/misc.js` as a dumping ground
  - `common/shared.js` with unclear purpose
- Remember: Every line of custom code is a liability that needs maintenance, testing, and documentation

#### Code Quality

- Proper error handling with typed catch blocks
- Break down complex logic into smaller, reusable functions
- Avoid deep nesting (max 3 levels)
- Keep functions focused and under 50 lines when possible
- Keep files focused and under 200 lines of code when possible

## RBAC / Multi-Tenancy Patterns

複数のSaaSプロジェクトで共通する、マルチテナント RBAC の設計原則。

### 二層テナントモデル (corporation / provider)

典型的な B2B SaaS では、テナント階層を 2 層で設計するケースが多い:

- **corporation (法人テナント)**: 契約単位、最上位スコープ
- **provider (事業者・拠点テナント)**: corporation 配下の実際の業務単位
- **user**: provider に所属し、role を持つ

```
corporation (A社)
  ├── provider (東京拠点)
  │     ├── user (admin)
  │     └── user (operator)
  └── provider (大阪拠点)
        └── user (viewer)
```

クエリ・権限チェック時は **corporation_id と provider_id の両方で境界を引く**:

```sql
SELECT * FROM orders
WHERE corporation_id = :current_corporation_id  -- 法人境界
  AND provider_id = :current_provider_id         -- 拠点境界
```

### ロールベース (RBAC) vs 属性ベース (ABAC)

| 観点 | RBAC | ABAC |
|------|------|------|
| 定義方法 | role → 権限セット | 属性 + ルール |
| 柔軟性 | 低 (事前定義) | 高 (動的評価) |
| 可読性 | 高 | 低 (ルール複雑化) |
| 実装コスト | 低 | 高 |
| 推奨ケース | 役割が明確に分かれる SaaS | 所有者・時刻・地域など多軸判定 |

**推奨**: まず RBAC で始め、複雑な条件 (「自分が作成したもの」「過去30日以内」など) が出てきたら RBAC + リソース所有者チェックのハイブリッドにする。ABAC 全面採用は最終手段。

### 権限チェックの責務分離

権限チェックは層ごとに役割を分ける:

- **Middleware / Guard**: 認証済みかどうか、基本ロールの確認 (例: admin 必須のエンドポイント)
- **Service / UseCase**: ビジネスルールとしての権限 (例: 「このユーザーはこのドキュメントを編集できるか」)
- **Repository**: tenant_id の強制 (例: 全クエリに `where tenant_id = :current` を付ける)

```
Request
  ↓
Middleware      ← 認証 + 基本ロール
  ↓
Controller
  ↓
Service         ← ビジネスルール権限 (resource ownership, role x operation)
  ↓
Repository      ← tenant_id 境界の強制
  ↓
DB
```

**重要**: Repository 層で tenant_id を強制することで、Service 層の実装ミスがあっても他テナントのデータが漏れない **Defense in Depth** が実現できる。

### 権限関数の命名

- `can{Action}{Resource}(user, resource)` 形式で統一: `canEditDocument`, `canDeleteOrder`
- 戻り値は `boolean` か `Result<void, ForbidError>` (詳細な理由が必要な場合)
- 権限ロジックは **AuthorizationService** など専用クラスに集約し、サービスごとにバラけさせない

### よくあるアンチパターン

- ❌ **権限チェックを UI だけで行う**: API 直叩きで突破される
- ❌ **role 文字列を直接比較**: `user.role === 'admin'` を各所に書くと変更コストが爆発。`can{Action}` 関数に集約する
- ❌ **tenant_id を URL クエリから信頼**: 必ず認証済みセッションから取得する
- ❌ **Repository で tenant_id を忘れる**: テナント漏洩の最頻出原因
- ❌ **「管理者は全テナントを見られる」実装を一般ユーザーと同じ経路に混ぜる**: 権限昇格のリスク。別経路・別 Repository にする
```
