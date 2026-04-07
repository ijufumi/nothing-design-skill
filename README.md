# Nothing Design Skill

[Claude Code](https://claude.ai/code) 向けのデザインシステムスキルです。Nothingのビジュアル言語にインスパイアされた、モノクローム・タイポグラフィ重視・インダストリアルなデザインシステムです。

同じデザインルールを何度もClaudeに説明し続けていました — スイス式タイポグラフィ、OLEDブラック、セグメント式プログレスバー、ドットマトリックスのモチーフ。そこで、再利用可能なスキルとしてパッケージ化しました。

![Preview](preview.gif)

## できること

`/nothing-design` と入力するか「Nothing style」と伝えると、以下の原則に従ったUIを生成します：

- 3層のビジュアル階層（ディスプレイ・本文・メタデータ — この3つのみ）
- Space Grotesk + Space Mono + Doto フォントスタック
- ダーク・ライト両モードの完全なトークンシステム
- セグメント式プログレスバー、メカニカルトグル、計器スタイルウィジェット
- HTML/CSS、SwiftUI、React/Tailwind での出力に対応

## インストール

`nothing-design` フォルダを Claude Code のスキルディレクトリにコピーします：

```sh
git clone https://github.com/dominikmartn/nothing-design-skill.git
cp -r nothing-design-skill/nothing-design ~/.claude/skills/
```

以上です。次回 Claude Code を起動すると、スキルが利用可能になります。

## 内容

| ファイル | 内容 |
|---------|------|
| `SKILL.md` | デザイン哲学、クラフトルール、ワークフロー |
| `references/tokens.md` | カラー、フォント、スペーシング、モーショントークン |
| `references/components.md` | ボタン、カード、リスト、テーブル、オーバーレイ |
| `references/platform-mapping.md` | CSS、SwiftUI、React の出力マッピング |

## ライセンス

MIT
