# 自動テスト手法・ツール比較一覧

<!-- markdownlint-configure-file { "MD013": { "tables": false } } -->

対象言語：Go / TypeScript / Python / Ruby / Rust

専用ツールだけでなく、汎用フレームワークによる実装や言語非依存の外部ツールも掲載する。
追加ツールの確認日と公式資料は「追加ツールの比較」に記載する。
全掲載ツールの最新の保守状況・互換性を検証した一覧ではない。

## 1. 入力値・ロジックの検証

| 手法                       | 検証内容                   | Go                   | TypeScript                | Python                              | Ruby                   | Rust                   |
|----------------------------|----------------------------|----------------------|---------------------------|-------------------------------------|------------------------|------------------------|
| Unit Testing               | 関数単位の検証             | testing, Testify     | Vitest, Jest              | pytest, unittest                    | RSpec, Minitest        | 標準 \#\[test\]        |
| Table-driven Testing       | 入出力の表形式検証         | testing              | Vitest test.each          | pytest.parametrize                  | RSpec, Minitest        | rstest                 |
| Boundary Value Testing     | 境界値とその前後           | testing              | Vitest, fast-check        | pytest, Hypothesis                  | RSpec                  | rstest, proptest       |
| Equivalence Partitioning   | 同値クラスの代表値         | testing              | Vitest                    | pytest                              | RSpec                  | rstest                 |
| Fuzz Testing               | 未知の入力による欠陥検出   | go test -fuzz        | Jazzer.js, Vitiate        | Atheris                             | Ruzzy                  | cargo-fuzz, AFL.rs     |
| Property-based Testing     | 不変条件の検証             | rapid, gopter        | fast-check                | Hypothesis                          | PropCheck, Rantly      | proptest, quickcheck   |
| Mutation Testing           | テストの欠陥検出能力       | go-mutesting, ooze   | StrykerJS, mizchi/mutator | mutmut, Cosmic Ray, pytest-gremlins | Mutant                 | cargo-mutants          |
| Differential Testing       | 独立した実装間の比較       | rapid                | fast-check                | Hypothesis                          | PropCheck              | proptest               |
| Metamorphic Testing        | 入力変換と出力の関係       | rapid                | fast-check                | Hypothesis                          | PropCheck              | proptest               |
| Combinatorial Testing      | 条件の組み合わせ           | PICT                 | PICT                      | allpairspy, PICT                    | PICT                   | PICT                   |
| Exhaustive Testing         | 有限入力の全数検証         | testing              | Vitest                    | itertools, pytest                   | Array#product, RSpec   | itertools, rstest      |

## 2. 状態・並行処理の検証

| 手法                             | 検証内容               | Go                    | TypeScript                | Python              | Ruby                   | Rust                                 |
|----------------------------------|------------------------|-----------------------|---------------------------|---------------------|------------------------|--------------------------------------|
| Model-based Testing              | 参照モデルと実装の比較 | rapid                 | fast-check                | Hypothesis stateful | PropCheck + 独自モデル | proptest-state-machine               |
| Stateful Testing                 | 連続操作の検証         | rapid                 | fast-check                | Hypothesis stateful | PropCheck + 独自実装   | proptest-state-machine               |
| State Transition Testing         | 状態遷移の正当性       | rapid                 | fast-check, XState        | Hypothesis          | RSpec, PropCheck       | proptest                             |
| Concurrency Testing              | 並行処理の欠陥         | testing/synctest      | fast-check scheduler      | pytest, asyncio     | RSpec, Thread          | loom, shuttle                        |
| Race Condition Testing           | 競合状態               | go test -race         | fast-check scheduler      | pytest + 同期制御   | RSpec + 同期制御       | loom, ThreadSanitizer                |
| Deadlock Testing                 | デッドロック           | synctest, go-deadlock | Vitest + timeout          | pytest-timeout      | RSpec + timeout        | loom, parking_lot deadlock_detection |
| Resource Leak Testing            | リソース解放漏れ       | goleak, pprof         | Jest, Node.js diagnostics | pytest, tracemalloc | RSpec, ObjectSpace     | Valgrind, Miri                       |
| Deterministic Simulation Testing | 実行順序・時刻の制御   | synctest + 独自実装   | fast-check, Fake Timers   | SimPy + 独自モデル  | Timecop + 独自実装     | turmoil, shuttle, MadSim             |

## 3. システム・インターフェースの検証

| 手法                             | 検証内容               | Go                       | TypeScript           | Python                   | Ruby                     | Rust                     |
|----------------------------------|------------------------|--------------------------|----------------------|--------------------------|--------------------------|--------------------------|
| Integration Testing              | コンポーネント間連携   | Testcontainers           | Testcontainers       | testcontainers-python    | testcontainers-ruby      | testcontainers-rs        |
| Contract Testing                 | サービス間契約         | Pact Go                  | Pact JS              | Pact Python              | Pact Ruby                | pact_verifier            |
| End-to-End Testing               | システム全体           | chromedp, Rod            | Playwright, Cypress  | Playwright, Selenium     | Capybara, Selenium       | fantoccini, thirtyfour   |
| Snapshot Testing                 | 出力の変更検出         | cupaloy                  | Vitest, Jest         | syrupy                   | RSpec + 基準データ       | insta                    |
| Golden File Testing              | 基準ファイル比較       | goldie                   | Vitest               | pytest-regressions       | RSpec + ファイル比較     | insta                    |
| Regression Testing               | バグの再発防止         | testing                  | Vitest               | pytest                   | RSpec                    | cargo test               |
| Smoke Testing                    | 主要機能の最低限の確認 | testing, k6              | Playwright           | pytest                   | RSpec                    | cargo test               |
| API Schema Testing               | API仕様との整合性      | kin-openapi              | Ajv                  | Schemathesis, jsonschema | committee                | jsonschema               |
| Consumer-driven Contract Testing | 利用者側の期待の検証   | Pact Go                  | Pact JS              | Pact Python              | Pact Ruby                | Pact CLI                 |
| Visual Regression Testing        | UI外観の差分           | chromedp + 画像比較      | Playwright           | Playwright + 画像比較    | Capybara + 画像比較      | thirtyfour + 画像比較    |
| Accessibility Testing            | アクセシビリティ       | axe-core（ブラウザ経由） | axe-core, Playwright | axe-core（ブラウザ経由） | axe-core（ブラウザ経由） | axe-core（ブラウザ経由） |

## 4. 性能・耐障害性の検証

| 手法                    | 検証内容             | Go                        | TypeScript                | Python                    | Ruby                      | Rust                      |
|-------------------------|----------------------|---------------------------|---------------------------|---------------------------|---------------------------|---------------------------|
| Benchmark Testing       | 速度・メモリ割り当て | go test -bench            | Tinybench                 | pytest-benchmark, pyperf  | benchmark-ips             | Criterion, divan          |
| Load Testing            | 通常負荷             | k6, Vegeta                | k6, Artillery             | Locust, k6                | k6                        | Goose, k6                 |
| Stress Testing          | 限界を超える負荷     | k6                        | k6, Artillery             | Locust                    | k6                        | Goose                     |
| Spike Testing           | 急激な負荷増加       | k6                        | k6, Artillery             | Locust                    | k6                        | Goose                     |
| Soak Testing            | 長時間稼働           | k6                        | k6, Artillery             | Locust                    | k6                        | Goose                     |
| Fault Injection Testing | 通信障害などの注入   | Toxiproxy                 | Toxiproxy                 | Toxiproxy                 | Toxiproxy                 | Toxiproxy                 |
| Chaos Testing           | インフラ障害耐性     | Chaos Mesh                | Chaos Mesh                | Chaos Mesh                | Chaos Mesh                | Chaos Mesh                |
| Recovery Testing        | 障害後の復旧         | Testcontainers, Toxiproxy | Testcontainers, Toxiproxy | Testcontainers, Toxiproxy | Testcontainers, Toxiproxy | Testcontainers, Toxiproxy |
| Memory Leak Testing     | メモリ増加・解放漏れ | pprof                     | heap snapshots            | Memray, tracemalloc       | memory_profiler           | Valgrind, LeakSanitizer   |

## 5. セキュリティ・コード品質の検証

| 手法                    | 検証内容                    | Go                    | TypeScript                | Python                 | Ruby                        | Rust                                  |
|-------------------------|-----------------------------|-----------------------|---------------------------|------------------------|-----------------------------|---------------------------------------|
| SAST                    | ソースコードの脆弱性        | gosec, Semgrep        | Semgrep, CodeQL           | Bandit, Semgrep        | Brakeman, Semgrep           | Clippy, Semgrep                       |
| DAST                    | 稼働中のWebアプリの脆弱性   | OWASP ZAP             | OWASP ZAP                 | OWASP ZAP              | OWASP ZAP                   | OWASP ZAP                             |
| SCA                     | 依存ライブラリの脆弱性      | govulncheck           | npm audit, OSV-Scanner    | pip-audit              | bundler-audit               | cargo-audit, cargo-deny               |
| Secret Scanning         | 認証情報の漏洩              | Gitleaks              | Gitleaks                  | Gitleaks               | Gitleaks                    | Gitleaks                              |
| Static Analysis         | 潜在バグ・不適切な実装      | Staticcheck, go vet   | ESLint, tsc, Oxlint       | Ruff, Pyright          | RuboCop                     | Clippy                                |
| Type Testing            | 型の正当性                  | コンパイラ            | tsd, expect-type, TSTyche | mypy, Pyright          | RBS, Steep, Sorbet          | trybuild, static_assertions           |
| Code Coverage           | コード実行範囲              | go test -cover        | Istanbul, V8              | coverage.py            | SimpleCov                   | cargo-llvm-cov                        |
| Branch Coverage         | 条件分岐の網羅性            | 標準機能では限定的    | Istanbul                  | coverage.py --branch   | SimpleCov branch coverage   | LLVM coverage（ツールチェーン依存）   |
| Architectural Testing   | 依存関係ルール              | go-arch-lint          | dependency-cruiser        | Import Linter, Tach    | Packwerk                    | cargo metadata + 独自ルール           |
| Formal Verification     | 数学的な仕様・実装の検証    | TLA+（仕様モデル）    | TLA+（仕様モデル）        | CrossHair, TLA+        | TLA+（仕様モデル）          | Kani, Verus                           |

## 6. 優先導入ツール

| 用途               | Go                | TypeScript                                 | Python              | Ruby               | Rust             |
|--------------------|-------------------|--------------------------------------------|---------------------|--------------------|------------------|
| 基本テスト         | testing           | Vitest                                     | pytest              | RSpec              | cargo test       |
| プロパティ         | rapid             | fast-check                                 | Hypothesis          | PropCheck          | proptest         |
| ファズ             | go test -fuzz     | Jazzer.js                                  | Atheris             | Ruzzy              | cargo-fuzz       |
| ミューテーション   | go-mutesting      | StrykerJS / mizchi/mutator（Vitest利用時） | mutmut              | Mutant             | cargo-mutants    |
| 並行処理           | synctest, -race   | fast-check scheduler                       | pytest + 同期制御   | RSpec + 同期制御   | loom, shuttle    |
| 統合               | Testcontainers    | Testcontainers                             | Testcontainers      | Testcontainers     | Testcontainers   |

## 7. 適用上の注意

- ファズテストとプロパティベーステストは重複する部分があるが、探索戦略や検証する性質が異なる。
- ミューテーションテストは実装を変化させ、既存テストの欠陥検出能力を評価する。
- scheduler や同期制御による競合テストは、ネイティブのデータ競合検出器と同等ではない。
- 外部CLI、静的解析、形式検証も含む。すべてが狭義の動的テストではない。
- Mutant などのライセンス・利用条件、各ツールの保守状況、ランタイム互換性は導入前に確認すること。
- TLA+ は通常、仕様モデルを検証するものであり、各言語の実装を直接検証するものではない。
- 差分・メタモルフィック・モデルベーステストでは、独立した参照実装、関係性、仕様モデルを別途定義する必要がある。

## 8. 追加ツールの比較

確認日：2026-12-05。公式 README・ドキュメントで用途を確認した追加候補。
新規公開ツールだけでなく、既存の一覧に未掲載だったツールも含む。
各ツールの実行・性能比較は行っていない。

| 分野                             | 言語       | 追加ツール・公式資料                                         | 既存の比較対象     | 確認できた特徴・導入時の条件                                                                                              |
|----------------------------------|------------|--------------------------------------------------------------|--------------------|---------------------------------------------------------------------------------------------------------------------------|
| Mutation Testing                 | TypeScript | [mizchi/mutator](https://github.com/mizchi/mutator)          | StrykerJS          | Git差分を対象に実行し、テスト単位のカバレッジと保存済み結果を再利用する。現行READMEの導入要件はNode.js 24以上・Vitest 5。 |
| Fuzz Testing                     | TypeScript | [Vitiate](https://vitiate.js.org/)                           | Jazzer.js          | Vitestプラグインとして使うLibAFLベースのカバレッジ誘導ファザー。保存したクラッシュ入力を回帰テストで再実行できる。        |
| Mutation Testing                 | Python     | [pytest-gremlins](https://pypi.org/project/pytest-gremlins/) | mutmut, Cosmic Ray | pytestプラグイン。カバレッジによるテスト選択と結果キャッシュを備える。Python 3.11以上。PyPIの開発状況はAlpha。            |
| Deterministic Simulation Testing | Rust       | [MadSim](https://github.com/madsim-rs/madsim)                | turmoil, shuttle   | Tokioに似た非同期ランタイムで障害注入と決定的な再実行を行う。シミュレーション対象のI/Oをモックに置き換える必要がある。    |
| Type Testing                     | TypeScript | [TSTyche](https://tstyche.org/)                              | tsd, expect-type   | 型の一致・代入可能性などを検証し、対象のTypeScriptバージョンを指定して実行できる。                                        |
| Architectural Testing            | Python     | [Tach](https://github.com/tach-org/tach)                     | Import Linter      | モジュール間の許可された依存関係・公開インターフェース・循環依存を検査する。                                              |
| Static Analysis                  | TypeScript | [Oxlint](https://oxc.rs/docs/guide/usage/linter)             | ESLint             | JavaScript/TypeScript用リンター。移行時は利用中のESLintルール・プラグインの対応状況を確認する。                           |

mizchi/mutator は Vite+ にも対応する。
Jest・Bun・Playwright向けアダプターは実験的で、各ランナーの条件は
[公式README](https://github.com/mizchi/mutator#mutator)を参照する。
StrykerJSにも[増分実行と結果再利用](https://stryker-mutator.io/docs/stryker-js/incremental/)があるため、
増分実行の有無だけで両ツールを選ばない。
OxlintとESLintの併用・移行条件は[公式移行ガイド][oxlint-migration]を参照する。

[oxlint-migration]: https://oxc.rs/docs/guide/usage/linter/migrate-from-eslint
