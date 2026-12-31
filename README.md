# PowerPoint Skills

Microsoft 365 Copilot の PowerPoint 用カスタムスキルをまとめたリポジトリです。資料の作成、編集、レビューを支援する指示と参照ファイルを公開しています。

内容の根拠や条件を保ち、特定のデザインや文体を機械的に押し付けず、資料の目的や読者に合わせて PowerPoint を扱えるようにすることを目指しています。

## 公開しているスキル

| スキル | 主な用途 |
| --- | --- |
| [brand-kit-deck](./brand-kit-deck/) | 選択中の Brand Kit のデザインやサンプルを活用して資料を作成・編集する |
| [powerpoint-natural-language-review](./powerpoint-natural-language-review/) | 日本語の自然さ、誤読しやすい表現、意味を保った修正案を確認する |
| [source-to-deck-review](./source-to-deck-review/) | 元資料と PowerPoint を照合し、欠落・意味の変化・追加内容を評価する |
| [slide-argument-review](./slide-argument-review/) | 主張・根拠・構成・図解の意味や、判断事項の明確さを確認する |
| [slide-evidence-review](./slide-evidence-review/) | 数値、製品仕様、引用、方針などの根拠や出典を確認する |

### レビューの使い分け

- 文言が自然で意味が明確か → `powerpoint-natural-language-review`
- 元資料で伝えたかった内容が残っているか → `source-to-deck-review`
- スライドの論理や伝え方に問題がないか → `slide-argument-review`
- 主張・数値・出典が正しいか → `slide-evidence-review`

各レビューは単独で利用できます。目的に応じて組み合わせることもできます。原則として修正案を示すもので、自動で原本を変更するものではありません。

## 利用方法

1. このリポジトリを取得し、使いたいスキルのフォルダを選びます。
2. `SKILL.md` と参照ファイル（`references/`、`assets/` など、該当する場合）をまとめて ZIP にします。ZIP のルートに `SKILL.md` を配置してください。説明用の `README.md` は必須ではありません。
3. PowerPoint の Copilot でカスタムスキルをアップロードし、プロンプト入力欄の「＋」から対象のスキルを選択します。
4. 各スキルの README に示した依頼例などを参考に、対象資料や範囲、目的を伝えます。

- [Microsoft Support: Use custom skills with Copilot in PowerPoint](https://support.microsoft.com/en-us/powerpoint/copilot/copilot-in-powerpoint-skills)
- [Microsoft Support: Brand Skill support for Copilot in PowerPoint](https://support.microsoft.com/en-us/powerpoint/copilot/brand-skill-support-copilot-powerpoint)

利用には対応する Microsoft 365 ライセンス、機能の提供状況、組織の設定が関係します。利用可能な機能や編集・検索・描画の権限によって、スキルの実行結果は異なります。スキルが確認できなかった内容は、実際に確認済みの内容と区別してください。

## 注意事項

- Microsoft の公式スキルや公式サポートではありません。AI の出力は利用者が確認してください。
- Brand Kit のテンプレート、企業のロゴ、フォント、アイコン素材は含みません。使用するテンプレート・資料には、それぞれの権利と利用条件が適用されます。
- 業務資料や個人情報、認証情報、内部 URL、実在の利用者が作成した資料やレビュー結果などは、この公開リポジトリの Issue や Pull Request に添付しないでください。再現例は架空データに置き換えてください。

## ライセンス

このリポジトリのスキルとドキュメントは [MIT License](./LICENSE) で公開しています。
