# nmlyz Tools — ホームページ

作った Web ツール・アプリのまとめページです。各ツールへ直リンクで飛べます。

公開先: https://nmlyz.github.io/main/

## 自動追加の仕組み（リポジトリ作成ルール）

このページは、開くたびに GitHub API で nmlyz のリポジトリ一覧を確認し、
**識別子が付いたリポジトリだけをツールとして自動表示**します。
ホームページ側を更新しなくても、ツールを作った瞬間に一覧へ追加されます。
取得結果はブラウザの localStorage にキャッシュされ、1時間以内の再アクセスでは再取得しません（「最新の状態に更新」ボタンで即時再取得）。

新しいツールのリポジトリを作るときは、必ず以下を付けること:

1. **topic `nmlyz-tool`**（これが表示対象の識別子）
2. カテゴリ topic を1つ: `tool-life`（生活・実用）/ `tool-game`（ゲーム）/ `tool-stream`（配信・Bot）
3. リポジトリの **description** と **homepage**（公開URL）を設定
4. ルートに **`tool.json`** を置く（表示名・説明・色・アイコン。無くても topic と description から自動表示される）

`tool.json` の形式:

```json
{
  "name": "表示名",
  "desc": "ツールの説明",
  "cat": "life",
  "tags": ["タグ1", "タグ2"],
  "url": "https://nmlyz.github.io/<repo>/",
  "color": "#5b8cff",
  "icon": "train"
}
```

icon は train / lock / puzzle / watch / comment / music / tool から選ぶ。

## 現在の掲載ツール（自動検出）
- Station Navi https://nmlyz.github.io/station-navi/
- ID保管庫 https://nmlyz.github.io/id-vault/
- パズドラ テンプレ編成 https://nmlyz.github.io/pad-team/
- 妖怪ウォッチ1 セーブエディタ https://nmlyz.github.io/yw1m-editor/
- TikTok LIVE コメントビューアー https://nmlyz.github.io/tt_comment/
- RoaBot（Discord音楽Bot、静的掲載）
