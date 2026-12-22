# AI Memory Archive

AI との会話と、そこで育ったキャラクターの記録を、特定のモデルやサービスに依存しない形で長く残すための、個人の長期記憶基盤の設計リポジトリです。

> 記憶の価値は、それを交わしたモデルの性能では決まらない。

## 現在の状態

**設計段階**です。実装はまだありません。最初の作業は、各サービスから受け取る会話エクスポート（原本）を安全に確保することで、それ以外の機能はその後に検討します。

## このリポジトリで管理するもの・しないもの

| 管理する | 管理しない |
| --- | --- |
| 設計文書、設計判断の記録（ADR） | 会話の原本・エクスポート、抽出した記憶 |
| | 個人情報、第三者の情報、手紙や会話の引用 |
| | API キー、暗号鍵、パスワードなどの秘密情報 |

スクリプトやテストを管理対象に含めるかどうかは、実装を始める段階で、別の ADR として提案します。

このリポジトリは**公開**されています。Issue や Pull Request にも、個人的な会話や原本の内容を書かないでください。詳細は [ADR-0001](docs/decisions/ADR-0001-repository-policy.md) を参照してください。

## 文書

| 文書 | 内容 |
| --- | --- |
| [構想](docs/vision.md) | 背景、目的、このプロジェクトが約束しないこと |
| [設計原則](docs/design-principles.md) | 正式承認済みの12原則（v0.3） |
| [アーキテクチャ](docs/architecture.md) | 記録の層（L0-R / L0-S / L1〜L3）、同期・バックアップ・継承の概念構成、未決事項 |
| [複数実行インスタンス間の記憶同期](docs/concurrent-memory-sync.md) | 並行実行と Commit / Sync の設計構想（提案） |
| [クラウドホスティング](docs/cloud-hosting-architecture.md)（[閲覧用 HTML](docs/cloud-hosting-architecture.html)） | サーバーのクラウド候補・技術スタック・物理配置・可搬性（参考構想） |
| [ADR-0001](docs/decisions/ADR-0001-repository-policy.md) | Git では設計文書のみを管理する決定 |
| [ADR-0002](docs/decisions/ADR-0002-original-receipt.md) | 公式エクスポートの受領手順と保存先 |
| [ADR-0003](docs/decisions/ADR-0003-original-record-acquisition.md) | 会話原本の保全・複数環境からのデータ取得・横断管理 |
| [ラベルの運用ルール](docs/labels.md) | 誰の番かを示す待ちラベルの使い方 |
| [工程管理の運用ルール](docs/project-management.md) | ボードの Status・Phase、依存関係、点検、承認の記録（試行） |

ADR の採否は、各 ADR の「状態」欄を参照してください。

## 進め方

- 文書と変更は Pull Request で提案し、レビューを受けてからマージします。
- 設計判断の最終承認は、プロジェクトオーナーが行います。
- 確定した設計判断は `docs/decisions/` に ADR として記録します。
