# Muse skills 学生配布パック

ゲーム開発で使えるAIエージェント用スキル（手順書）集です。
中身は「AIへの仕事の頼み方と進め方」を書いた文書で、AIエージェントが読んでその通りに作業します。

## ダウンロード

[Releases](https://github.com/ChinoMasato/muse-skills-for-students/releases) からダウンロードしてください。

- `muse-skills-for-students.zip`（本体）
- `lumina-sfx.zip`（効果音スタジオ lumina-sfx。容量が大きいため別ファイルに分けました。ほしい人はこちらもダウンロードして、同じ場所に入れてください）

## 内容の内訳

- 制作ツール系 16件（ドット絵アニメーション、ピクセルアート化、イラスト仕上げ、効果音、HTMLゲームのexe化など）
- レビュー・調査系 8件（レジェンド視点レビュー、文章のAIっぽさ除去、調査手順など）
- レジェンドの視点 78件（公開資料から作った「考え方の物差し」。本人の見解・発言ではありません）

詳しい一覧は [skills-list.md](skills-list.md) を見てください。

## Museへの組み込み方

zipをダウンロードしたら、自分のMuseのチャットに添付して、こう頼むだけです。

> このskillsを ~/workspace/custom-skills/ に入れて

Museが展開して置いてくれます。

Claude Codeの場合は、`~/.claude/skills/` の中に各フォルダを展開してください（プロジェクトだけなら `.claude/skills/`）。

その他のAIチャット（Gemini / ChatGPT等）では、使いたい `SKILL.md` の中身を貼り付けて「この手順でやって」と頼んでください。

全部入れる必要はありません。使うものだけ選んで入れてください。

## 呼び出し方

置いたあとは、普通に頼むだけで大丈夫です。例:

- 「ドット絵キャラの歩行アニメーションを作って」（nb3-pixel-character-animation）
- 「この画像を正確なピクセルアートに直して」（pixel-artify）
- 「桜井政博の視点でうちのゲームをダメ出しして」（sakurai-perspective / legend-perspective-review）
- 「HTMLゲームをexeにして」（html2exe-cli）
- 「企画書の文章のAIっぽさを消して」（humanizer-ja）

スキル名を指定して「○○スキルを使って」と言っても確実です。

## 注意

- スクリプト同梱のスキル（pixel-artify、flat-illustify、artifact-fix、pbr-ify、html2exe-cli）は、フォルダ内の `.py` をAIが実行します。Python 3 が必要です（画像系は Pillow / numpy 等）。
- illust-upscale は Real-CUGAN 本体が容量の都合で未同梱です。公式配布から入手してください。
- レジェンド視点スキルは、公開資料から作った「考え方の物差し」です。本人の見解・発言ではありません。
- 出てきた成果物は、必ず自分の目で確認してから使ってください。説明できないものは提出しないこと。
