# Skills

要件定義・設計・実装から、技術学習やSkillの作成・改善までを支援する、AIエージェント向けSkill集です。

各Skillは `.agents/skills/<Skill名>/` に配置しています。リンク先の `SKILL.md` に、利用条件や具体的な手順を記載しています。

## Skill一覧

### 要件定義・設計

| Skill | 説明・利用場面 | 主な成果物 |
| --- | --- | --- |
| [requirements-definition](.agents/skills/requirements-definition/SKILL.md) | Webアプリや社内ツールのアイデアから、目的、利用者、ユースケース、機能要件・非機能要件を整理します。開発前に「何を作るか」を明確にしたいときに使います。 | Markdown形式の要件定義書 |
| [overview-design](.agents/skills/overview-design/SKILL.md) | 要件定義をもとに、システム構成、画面、処理フロー、データモデルなどの概要・基本設計を日本語で作成します。要件を実装に向けた構造へ落とし込む工程に使います。 | `overview-design.md` |
| [overview-api-design](.agents/skills/overview-api-design/SKILL.md) | 概要設計からREST APIのエンドポイント、リクエスト・レスポンス、バリデーション、エラー形式を具体化します。概要設計と整合するAPI契約を定義したいときに使います。 | `api-design.md`、`openapi.yaml`（OpenAPI 3.1） |
| [overview-ui-design](.agents/skills/overview-ui-design/SKILL.md) | 概要設計と、利用可能であればAPI設計をもとに、画面構成、操作、状態遷移、フォーム、エラー表示、アクセシビリティを日本語で設計します。APIが未確定の場合は対応関係を暫定として扱います。 | `ui-design.md` |
| [system-design](.agents/skills/system-design/SKILL.md) | システム構成、サービスの責務、データモデル、API、キャッシュ、可用性・拡張性を検討します。構成案の比較や、コスト・複雑さ・保守性のトレードオフを整理したいときに使います。 | 構成図、前提条件、設計判断とトレードオフを含む設計ドキュメント |
| [openapi-spec-generation](.agents/skills/openapi-spec-generation/SKILL.md) | REST APIのOpenAPI 3.1仕様の作成・保守・検証や、SDK生成のワークフローを支援します。既存コードから仕様を生成する場合は、対象フレームワークと生成ツールの対応を確認します。 | OpenAPI仕様、検証・SDK生成の手順 |

### 設計書からの実装

| Skill | 説明・利用場面 | 主な成果物 |
| --- | --- | --- |
| [backend-implementation-from-design](.agents/skills/backend-implementation-from-design/SKILL.md) | 要件定義・概要設計・API設計・OpenAPI仕様を読み、バックエンドを実装します。Clean Architectureを基本に、責務分離、永続化、バリデーション、エラー処理、テストを扱います。 | バックエンドコード、必要なマイグレーション・テスト、検証結果 |
| [frontend-implementation-from-design](.agents/skills/frontend-implementation-from-design/SKILL.md) | UI設計・概要設計・API仕様をもとに、画面、コンポーネント、APIクライアント、フォームや各種UI状態を実装します。責務分離、型安全性、アクセシビリティ、API契約との整合性を重視します。 | フロントエンドコード、必要なテスト、検証結果 |

### 技術学習

| Skill | 説明・利用場面 | 主な成果物 |
| --- | --- | --- |
| [study-helper](.agents/skills/study-helper/SKILL.md) | プログラミングやソフトウェア開発の概念を、例え・具体例・比較表・図を使って理解しやすく説明します。学習用の要約、学習計画、説明練習を支援し、希望に応じてクイズや暗記カードも作成します。 | 技術解説、学習ノート、比較表、学習ロードマップ、練習問題 |

### Skillの探索・作成・改善

| Skill | 説明・利用場面 | 主な成果物 |
| --- | --- | --- |
| [find-skills](.agents/skills/find-skills/SKILL.md) | 実現したい作業に合う既存Skillを探し、導入を支援します。エージェントの機能を拡張したいときや、目的に合うSkillの有無を調べたいときに使います。 | Skill候補、導入方法 |
| [skill-creator](.agents/skills/skill-creator/SKILL.md) | Skillの新規作成・修正から、テストケースによる評価、改善、呼び出し条件となる説明文の最適化までを支援します。繰り返し行う作業をSkillとして整備したいときに使います。 | `SKILL.md`、必要な補助ファイル、評価ケース・結果 |
| [empirical-prompt-tuning](.agents/skills/empirical-prompt-tuning/SKILL.md) | Skillやエージェント向け指示を別の実行エージェントに試してもらい、実行側の報告と評価指標の両面から改善を繰り返します。作成・改訂した指示の曖昧さや失敗要因を、実行結果に基づいて減らしたいときに使います。 | 改善した指示、評価結果、失敗パターンの記録 |

`empirical-prompt-tuning` は **mizchiさんが作成したSkill**で、[mizchi/skills](https://github.com/mizchi/skills/tree/main/empirical-prompt-tuning) の公開版を使用しています。実行評価、または説明文と本文の整合性チェックを明示的に依頼した場合に使用します。

## 外部Skillの出典

| Skill | 作者・公開元 | 確認根拠・収録版について |
| --- | --- | --- |
| `empirical-prompt-tuning` | mizchiさん — [mizchi/skills](https://github.com/mizchi/skills/tree/main/empirical-prompt-tuning) | 取得した公開版と収録版の完全一致を確認。 |
| `find-skills` | Vercel Labs — [vercel-labs/skills](https://github.com/vercel-labs/skills/tree/main/skills/find-skills) | ローカルの導入記録に公開元とSkillのパスが記録されており、公開本文との対応も確認。 |
| `system-design` | Anthropic — [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/tree/main/engineering/skills/system-design) | ローカルの導入記録に公開元とSkillのパスが記録されており、公開本文との対応も確認。 |
| `skill-creator` | Anthropic — [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | 説明文・本文の特徴的な記述・評価ツールへの参照が公開版と一致。直接の取得経路は未確認。収録された [LICENSE.txt](.agents/skills/skill-creator/LICENSE.txt) を参照。 |
| `openapi-spec-generation` | wshobsonさん — [wshobson/agents](https://github.com/wshobson/agents/tree/main/plugins/documentation-generation/skills/openapi-spec-generation) | 本文とAPI仕様テンプレートが公開版と対応するため、同系統のSkillと判断。直接のクローン元は未確認。収録後に説明文や適用範囲を調整した履歴あり。 |
