# x-save

> **Language**: [English](./README.md) | 日本語

X (Twitter) 投稿を Markdown + HTML で保存する Claude Code スキル。日本語以外なら自動翻訳し、X Articles (長文記事) にも対応。

## できること

- ツイート URL からデュアル API で取得:
  - **FxTwitter** (優先、X Articles 対応)
  - **CDN syndication** (フォールバック、削除済み/非公開判定)
- CJK 文字比率 (閾値 10%) で言語自動判定
- 非日本語なら Claude が Markdown 構造を保ったまま翻訳 (URL・コード・引用は触らない)
- X Article の Draft.js block を Markdown に変換 (見出し・リスト・コードブロック・画像・リンク)
- Markdown と Twitter テーマの HTML (ライト/ダーク、メタデータグリッド、引用/コードスタイリング) を出力

## 必要環境

```bash
# macOS / ほとんどの Linux に標準搭載
curl --version
python3 --version
```

API キー不要。両エンドポイントとも認証不要の公開 API:
- `https://api.fxtwitter.com/status/`
- `https://cdn.syndication.twimg.com/tweet-result`

## インストール

```bash
git clone https://github.com/logosverita/x-save.git ~/.claude/skills/x-save
```

シンボリックリンク:

```bash
ln -s "$PWD" ~/.claude/skills/x-save
```

## 使い方

Claude Code でツイート URL を貼り付け、または:

> 「このツイートを保存: https://x.com/.../status/...」

`x-save`、`ツイートを保存` などのフレーズで発動。

## 設定

出力先は `OUTPUT_DIR` 環境変数で制御。デフォルトは `./output/twitter/`。

```bash
export OUTPUT_DIR=~/notes/references
```

`<OUTPUT_DIR>/twitter/<screen_name>/<tweet_id>.md` と `.html` に保存される。

## 関連スキル

- [yt-summary](https://github.com/logosverita/yt-summary) — YouTube 字幕要約 + スクリーンショット埋め込み
- [video-transcribe](https://github.com/logosverita/video-transcribe) — ローカル動画/音声を whisper.cpp で文字起こし

## ライセンス

MIT — [LICENSE](./LICENSE) 参照

## 著者

**Miyanogawa Yuya (宮野川 裕也)**
- Email: inspirationlife.jp@gmail.com
- X: [@logosverita](https://x.com/logosverita)
