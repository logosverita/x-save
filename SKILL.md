---
name: x-save
description: "X(Twitter)のツイートを取得して保存（MD+HTML、非日本語は自動翻訳）"
argument-hint: "<Tweet URL>"
allowed-tools: [Bash, Read, Write, Glob]
---

# X(Twitter) ツイート保存

Twitter/X のツイートURLから内容を取得し、`${OUTPUT_DIR:-./output}/twitter/<screen_name>/` に **Markdown + HTML** ファイルとして保存する。本文が日本語でない場合は自動的に日本語へ翻訳し、翻訳版を本文、原文を末尾に保持する。

## 入力

`$ARGUMENTS` にTweet URLが1つ渡される。

## 実行手順

### 1. URLバリデーション

`$ARGUMENTS` からTweet URLを取得。以下のパターンを受け付ける：
- `https://x.com/<user>/status/<tweet_id>`
- `https://twitter.com/<user>/status/<tweet_id>`
- `https://mobile.twitter.com/<user>/status/<tweet_id>`
- `https://x.com/<user>/article/<tweet_id>`

URLが空または不正な場合はエラーメッセージを表示して終了：
「Tweet URLを引数として指定してください。例: `/x-save https://x.com/user/status/123`」

URLから `tweet_id`（数字）と `username` を抽出しておく。

### 2. ツイート取得

#### 2a. FxTwitter API（優先）

```bash
curl -s "https://api.fxtwitter.com/status/$TWEET_ID" \
  -o "$TMPDIR/fxtwitter_response.json" -w "%{http_code}" \
  2>"$TMPDIR/stderr_fxtwitter.log"
```

HTTPステータス200 かつ JSONレスポンスがある場合に成功。

レスポンスからPythonで以下を抽出（**言語判定フラグ付き**）：
```bash
python3 - "$TMPDIR/fxtwitter_response.json" << 'PYEOF'
import json, sys, re
from datetime import datetime, timezone

with open(sys.argv[1], "r") as f:
    data = json.load(f)

tweet = data.get("tweet", {})

# --- Article 判定 ---
article = tweet.get("article")
is_article = article is not None

if is_article:
    content = article.get("content", {})
    blocks = content.get("blocks", [])
    # entityMap は List[{key, value}] 形式
    emap_raw = content.get("entityMap", [])
    emap = {}
    if isinstance(emap_raw, list):
        for item in emap_raw:
            emap[str(item.get("key"))] = item.get("value", {})
    elif isinstance(emap_raw, dict):
        emap = {str(k): v for k, v in emap_raw.items()}

    article_title = article.get("title", "")
    md_lines = []
    ordered_counter = 0

    for block in blocks:
        btype = block.get("type", "unstyled")
        text = block.get("text", "")

        if btype == "header-one":
            md_lines.append(f"# {text}")
            ordered_counter = 0
        elif btype == "header-two":
            md_lines.append(f"## {text}")
            ordered_counter = 0
        elif btype == "header-three":
            md_lines.append(f"### {text}")
            ordered_counter = 0
        elif btype == "ordered-list-item":
            ordered_counter += 1
            md_lines.append(f"{ordered_counter}. {text}")
        elif btype == "unordered-list-item":
            md_lines.append(f"- {text}")
            ordered_counter = 0
        elif btype == "blockquote":
            md_lines.append(f"> {text}")
            ordered_counter = 0
        elif btype == "atomic":
            # atomic は entityRanges[].key で entityMap を参照する
            # 主に MARKDOWN（埋め込みプロンプト/コード）と DIVIDER（区切り線）が入る
            ordered_counter = 0
            ent_ranges = block.get("entityRanges") or []
            if not ent_ranges:
                continue
            ent_key = str(ent_ranges[0].get("key"))
            ent = emap.get(ent_key, {})
            etype = ent.get("type", "")
            edata = ent.get("data", {}) or {}
            if etype == "MARKDOWN":
                md_text = edata.get("markdown", "").strip()
                if md_text:
                    # 既に ``` で囲まれていればそのまま、なければコードブロックとして包む
                    if md_text.startswith("```") and md_text.rstrip().endswith("```"):
                        md_lines.append(md_text)
                    else:
                        md_lines.append(f"```\n{md_text}\n```")
            elif etype == "DIVIDER":
                # 区切り線はスキップ（見出し/段落の自然な改行で十分）
                continue
            elif etype == "IMAGE":
                src = edata.get("src") or edata.get("url") or ""
                alt = edata.get("alt", "")
                if src:
                    md_lines.append(f"![{alt}]({src})")
            elif etype == "LINK":
                href = edata.get("url") or edata.get("href", "")
                label = edata.get("text") or href
                if href:
                    md_lines.append(f"[{label}]({href})")
            # 未知エンティティは黙って読み飛ばす
        else:
            md_lines.append(text)
            ordered_counter = 0

    full_text = "\n\n".join(md_lines)
    title_for_filename = article_title
else:
    full_text = tweet.get("text", "")
    title_for_filename = ""
    article_title = ""

# --- メタデータ ---
author = tweet.get("author", {})
author_name = author.get("name", "")
screen_name = author.get("screen_name", "")

# 日付
created_timestamp = tweet.get("created_timestamp")
date_formatted = ""
date_ymd = ""
if created_timestamp:
    try:
        dt = datetime.fromtimestamp(int(created_timestamp), tz=timezone.utc)
        date_formatted = dt.strftime("%Y-%m-%d %H:%M")
        date_ymd = dt.strftime("%Y%m%d")
    except Exception:
        pass

if not date_formatted:
    created_at = tweet.get("created_at")
    if created_at:
        try:
            dt = datetime.strptime(created_at, "%a %b %d %H:%M:%S %z %Y")
            date_formatted = dt.strftime("%Y-%m-%d %H:%M")
            date_ymd = dt.strftime("%Y%m%d")
        except Exception:
            pass

# エンゲージメント
likes = tweet.get("likes", 0)
replies = tweet.get("replies", 0)
retweets = tweet.get("retweets", 0)

# --- 言語判定 (CJK ratio) ---
# Hiragana U+3040-309F, Katakana U+30A0-30FF, CJK U+4E00-9FFF
def is_japanese_text(s: str, threshold: float = 0.10) -> bool:
    if not s.strip():
        return True  # 空 → 翻訳不要
    cjk = sum(1 for ch in s if
              0x3040 <= ord(ch) <= 0x309F or
              0x30A0 <= ord(ch) <= 0x30FF or
              0x4E00 <= ord(ch) <= 0x9FFF)
    letters = sum(1 for ch in s if ch.isalpha() or
                  0x3040 <= ord(ch) <= 0x309F or
                  0x30A0 <= ord(ch) <= 0x30FF or
                  0x4E00 <= ord(ch) <= 0x9FFF)
    if letters == 0:
        return True
    return (cjk / letters) >= threshold

is_japanese = is_japanese_text(full_text)

result = {
    "text": full_text,
    "author_name": author_name,
    "screen_name": screen_name,
    "date_formatted": date_formatted,
    "date_ymd": date_ymd,
    "likes": likes,
    "replies": replies,
    "retweets": retweets,
    "is_article": is_article,
    "article_title": article_title,
    "title_for_filename": title_for_filename,
    "is_japanese": is_japanese,
    "source": "fxtwitter"
}
print(json.dumps(result, ensure_ascii=False))
PYEOF
```

抽出データを使って「3. 翻訳判定」へ進む。

#### 2b. syndication API（フォールバック）

FxTwitter API が HTTP 200 以外、またはJSONパースに失敗した場合にフォールバックする。

```bash
curl -s "https://cdn.syndication.twimg.com/tweet-result?id=$TWEET_ID&token=1" \
  -o "$TMPDIR/syndication_response.json" -w "%{http_code}" \
  2>"$TMPDIR/stderr_syndication.log"
```

レスポンスから Python で抽出（**FxTwitter と同じく言語判定フラグ付き**）：

```bash
python3 - "$TMPDIR/syndication_response.json" << 'PYEOF'
import json, sys
from datetime import datetime

with open(sys.argv[1], "r") as f:
    data = json.load(f)

# 本文: note_tweet があれば長文ツイートの全文を優先
text = data.get("text", "")
note_tweet = data.get("note_tweet")
if note_tweet:
    nt_text = note_tweet.get("text")
    if nt_text:
        text = nt_text
    else:
        for key in ("note_tweet_results", "entity_set"):
            if key in note_tweet:
                nested = note_tweet[key]
                if isinstance(nested, dict) and "text" in nested:
                    text = nested["text"]
                    break

user = data.get("user", {})
author_name = user.get("name", "")
screen_name = user.get("screen_name", "")

created_at_raw = data.get("created_at", "")
date_formatted = ""
date_ymd = ""
if created_at_raw:
    try:
        dt = datetime.fromisoformat(created_at_raw.replace("Z", "+00:00"))
        date_formatted = dt.strftime("%Y-%m-%d %H:%M")
        date_ymd = dt.strftime("%Y%m%d")
    except Exception:
        pass

favorite_count = data.get("favorite_count", 0)
conversation_count = data.get("conversation_count", 0)
is_article = "article" in data

def is_japanese_text(s, threshold=0.10):
    if not s.strip():
        return True
    cjk = sum(1 for ch in s if
              0x3040 <= ord(ch) <= 0x309F or
              0x30A0 <= ord(ch) <= 0x30FF or
              0x4E00 <= ord(ch) <= 0x9FFF)
    letters = sum(1 for ch in s if ch.isalpha() or
                  0x3040 <= ord(ch) <= 0x309F or
                  0x30A0 <= ord(ch) <= 0x30FF or
                  0x4E00 <= ord(ch) <= 0x9FFF)
    if letters == 0:
        return True
    return (cjk / letters) >= threshold

result = {
    "text": text,
    "author_name": author_name,
    "screen_name": screen_name,
    "date_formatted": date_formatted,
    "date_ymd": date_ymd,
    "likes": favorite_count,
    "replies": conversation_count,
    "retweets": 0,
    "is_article": is_article,
    "article_title": "",
    "title_for_filename": "",
    "is_japanese": is_japanese_text(text),
    "source": "syndication"
}
print(json.dumps(result, ensure_ascii=False))
PYEOF
```

**注意**: syndication で `is_article: true` が返った場合、本文は取得できないため「ツイートを取得できませんでした（X Article は FxTwitter API 経由でのみ全文取得可能です）」とエラー報告して終了。

syndication も失敗した場合は「ツイートを取得できませんでした。削除済みまたは非公開の可能性があります。」とエラー報告して終了。

### 3. 翻訳判定（Claude 自身が実施）

抽出結果の `is_japanese` フィールドを確認する。

- **`is_japanese: true`** → 翻訳をスキップ。`translated_title = article_title`、`translated_body = full_text` をそのまま使う。
- **`is_japanese: false`** → Claude（実行中のあなた）が以下を翻訳：
  1. **タイトル**（Article の場合は `article_title`、通常ツイートは不要）
  2. **本文**（Markdown 構造を保持したまま自然な日本語に翻訳）

#### 翻訳ガイドライン

- **Markdown 構造を維持**: 見出し（`#`, `##`, `###`）、リスト（`-`, `1.`）、引用（`>`）、空行はそのまま保持
- **自然な日本語**: 直訳ではなく、文脈に沿った読みやすい訳
- **専門用語**: 一般化された英語カタカナ語（例: "vault" → "ヴォールト"／"保管庫" など文脈で選択）
- **固有名詞・ツール名**: そのまま英語表記（例: Obsidian、Claude、N8N、Readwise）
- **URL・コードブロック（``` で囲まれた領域）・引用テンプレート**: 翻訳しない、原文のまま。X Article では `atomic` ブロック経由で埋め込まれたプロンプト/コード（`MARKDOWN` エンティティ）が該当する

翻訳結果を一時ファイルに書き出す：
- `$TMPDIR/translated_title.txt`
- `$TMPDIR/translated_body.md`

### 4. ファイル名生成

```
${OUTPUT_DIR:-./output}/twitter/<screen_name>/YYYYMMDD-<tweet_id>-<短縮タイトル>.{md,html}
```

- `YYYYMMDD`: 取得した日付。取得できない場合は実行日。
- `tweet_id`: URLから抽出した数字ID（一意性を保証）。
- `短縮タイトル`: 翻訳後のタイトルから生成（日本語可）：
  1. Article の場合: 翻訳後の `article_title`（30文字以内に短縮）
  2. 通常ツイートの場合: 翻訳後本文の冒頭30文字
- ファイル名に使えない文字（`/ \ : * ? " < > |`）を除去
- 改行を除去、スペースを `-` に置換、末尾の `-` を除去

例:
- 通常: `${OUTPUT_DIR:-./output}/twitter/jack/20060321-20-just-setting-up-my-twttr.md`
- Article（翻訳済み）: `${OUTPUT_DIR:-./output}/twitter/cyrilXBT/20260507-2052235121416188114-毎日賢くなるObsidianヴォールトの作り方.md`

### 5. MD ファイル生成

Write ツールで `.md` ファイルを保存する。

#### 翻訳ありの場合（非日本語ツイート）

```markdown
# <翻訳後タイトル>

- **URL**: <Tweet URL>
- **投稿者**: <表示名> (@<handle>)
- **投稿日**: YYYY-MM-DD HH:MM
- **取得方法**: fxtwitter / syndication
- **種別**: X Article / 通常ツイート
- **言語**: 原文 = English（自動翻訳）

## 本文（日本語訳）

<翻訳後本文>

---

## 原文（Original）

<原文タイトル がある場合は記載>

<原文本文>
```

#### 日本語ツイートの場合（翻訳なし）

```markdown
# <タイトル>

- **URL**: <Tweet URL>
- **投稿者**: <表示名> (@<handle>)
- **投稿日**: YYYY-MM-DD HH:MM
- **取得方法**: fxtwitter / syndication
- **種別**: X Article / 通常ツイート
- **言語**: 日本語

## 本文

<本文>
```

### 6. HTML ファイル生成

`.md` と同じ basename で `.html` を保存する。Python で MD を HTML に変換する：

```bash
python3 << 'PYEOF'
import re, html, sys

# 入力: メタデータと本文をここで定義
title = """<翻訳後タイトル または 原文タイトル>"""
url = """<Tweet URL>"""
author_name = """<表示名>"""
screen_name = """<handle>"""
date_formatted = """<YYYY-MM-DD HH:MM>"""
source = "fxtwitter"
kind = "X Article"  # or "通常ツイート"
language_note = "原文 = English（自動翻訳）"  # or "日本語"
body_md = """<本文 Markdown（翻訳済み）>"""
original_md = """<原文 Markdown または 空文字列>"""

def md_to_html(md: str) -> str:
    """最小限の Markdown → HTML 変換。
    対応: # / ## / ###、- リスト、1. リスト、> 引用、``` コードブロック、空行段落、太字 **bold**。
    """
    lines = md.split("\n")
    out = []
    in_ul = False
    in_ol = False
    in_code = False
    code_buf = []
    in_p = []

    def flush_p():
        nonlocal in_p
        if in_p:
            txt = " ".join(in_p)
            txt = re.sub(r"\*\*(.+?)\*\*", r"<strong>\1</strong>", txt)
            out.append(f"<p>{txt}</p>")
            in_p = []

    def close_lists():
        nonlocal in_ul, in_ol
        if in_ul:
            out.append("</ul>")
            in_ul = False
        if in_ol:
            out.append("</ol>")
            in_ol = False

    for raw in lines:
        line = raw.rstrip()

        # コードフェンス開閉
        if line.strip() == "```":
            if in_code:
                code_html = html.escape("\n".join(code_buf))
                out.append(f"<pre><code>{code_html}</code></pre>")
                code_buf = []
                in_code = False
            else:
                flush_p(); close_lists()
                in_code = True
            continue
        if in_code:
            code_buf.append(raw)
            continue

        esc = html.escape(line)

        if not line.strip():
            flush_p()
            close_lists()
            continue

        m = re.match(r"^(#{1,3})\s+(.+)", line)
        if m:
            flush_p(); close_lists()
            level = len(m.group(1))
            text = html.escape(m.group(2))
            out.append(f"<h{level}>{text}</h{level}>")
            continue

        m = re.match(r"^>\s+(.+)", line)
        if m:
            flush_p(); close_lists()
            out.append(f"<blockquote>{html.escape(m.group(1))}</blockquote>")
            continue

        m = re.match(r"^-\s+(.+)", line)
        if m:
            flush_p()
            if in_ol:
                out.append("</ol>")
                in_ol = False
            if not in_ul:
                out.append("<ul>")
                in_ul = True
            li_html = html.escape(m.group(1))
            li_html = re.sub(r"\*\*(.+?)\*\*", r"<strong>\1</strong>", li_html)
            out.append(f"<li>{li_html}</li>")
            continue

        m = re.match(r"^\d+\.\s+(.+)", line)
        if m:
            flush_p()
            if in_ul:
                out.append("</ul>")
                in_ul = False
            if not in_ol:
                out.append("<ol>")
                in_ol = True
            li_html = html.escape(m.group(1))
            li_html = re.sub(r"\*\*(.+?)\*\*", r"<strong>\1</strong>", li_html)
            out.append(f"<li>{li_html}</li>")
            continue

        in_p.append(esc)

    if in_code and code_buf:
        # 未クローズのコードブロックは強制クローズ
        code_html = html.escape("\n".join(code_buf))
        out.append(f"<pre><code>{code_html}</code></pre>")
    flush_p()
    close_lists()
    return "\n".join(out)

body_html = md_to_html(body_md)
original_html = md_to_html(original_md) if original_md.strip() else ""

template = f"""<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{html.escape(title)}</title>
<style>
  :root {{
    --bg: #fafaf7;
    --fg: #1a1a1a;
    --muted: #666;
    --accent: #1d9bf0;
    --border: #e0e0d8;
    --quote-bg: #f0efe9;
    --code-bg: #f4f3ee;
  }}
  @media (prefers-color-scheme: dark) {{
    :root {{
      --bg: #15171a;
      --fg: #e8e6e3;
      --muted: #999;
      --border: #2a2d31;
      --quote-bg: #1f2226;
      --code-bg: #1a1d20;
    }}
  }}
  * {{ box-sizing: border-box; }}
  body {{
    margin: 0;
    padding: 2rem 1rem;
    background: var(--bg);
    color: var(--fg);
    font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Yu Gothic", "Noto Sans JP", sans-serif;
    font-size: 16px;
    line-height: 1.8;
  }}
  .container {{
    max-width: 720px;
    margin: 0 auto;
  }}
  h1 {{
    font-size: 1.8rem;
    line-height: 1.4;
    margin: 0 0 1.5rem;
    border-bottom: 2px solid var(--accent);
    padding-bottom: 0.5rem;
  }}
  h2 {{ font-size: 1.4rem; margin: 2.5rem 0 1rem; }}
  h3 {{ font-size: 1.15rem; margin: 2rem 0 0.8rem; }}
  .meta {{
    background: var(--quote-bg);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 1rem 1.25rem;
    margin-bottom: 2rem;
    font-size: 0.9rem;
  }}
  .meta dl {{ margin: 0; display: grid; grid-template-columns: max-content 1fr; gap: 0.4rem 1rem; }}
  .meta dt {{ color: var(--muted); font-weight: 600; }}
  .meta dd {{ margin: 0; word-break: break-all; }}
  .meta a {{ color: var(--accent); text-decoration: none; }}
  .meta a:hover {{ text-decoration: underline; }}
  p {{ margin: 0 0 1rem; }}
  blockquote {{
    margin: 1rem 0;
    padding: 0.75rem 1rem;
    background: var(--quote-bg);
    border-left: 4px solid var(--accent);
    border-radius: 0 4px 4px 0;
    color: var(--muted);
  }}
  pre {{
    margin: 1rem 0;
    padding: 1rem 1.25rem;
    background: var(--code-bg);
    border: 1px solid var(--border);
    border-radius: 6px;
    overflow-x: auto;
    font-size: 0.88rem;
    line-height: 1.6;
  }}
  pre code {{
    font-family: "SF Mono", Menlo, Consolas, "Liberation Mono", monospace;
    white-space: pre-wrap;
    word-break: break-word;
  }}
  ul, ol {{ padding-left: 1.5rem; margin: 0 0 1rem; }}
  li {{ margin-bottom: 0.4rem; }}
  hr {{ margin: 3rem 0; border: 0; border-top: 1px solid var(--border); }}
  .original {{ color: var(--muted); }}
  .original h2 {{ color: var(--fg); }}
  .original pre {{ color: var(--fg); }}
</style>
</head>
<body>
<div class="container">
  <h1>{html.escape(title)}</h1>
  <div class="meta">
    <dl>
      <dt>URL</dt><dd><a href="{html.escape(url)}">{html.escape(url)}</a></dd>
      <dt>投稿者</dt><dd>{html.escape(author_name)} (@{html.escape(screen_name)})</dd>
      <dt>投稿日</dt><dd>{html.escape(date_formatted)}</dd>
      <dt>種別</dt><dd>{html.escape(kind)}</dd>
      <dt>取得方法</dt><dd>{html.escape(source)}</dd>
      <dt>言語</dt><dd>{html.escape(language_note)}</dd>
    </dl>
  </div>
  <article>
    {body_html}
  </article>
  {"<hr><section class='original'><h2>原文（Original）</h2>" + original_html + "</section>" if original_html else ""}
</div>
</body>
</html>
"""

with open(sys.argv[1] if len(sys.argv) > 1 else "/tmp/out.html", "w") as f:
    f.write(template)
PYEOF
```

実装上は、Python を `python3 - <出力パス>` のように呼び、`f.write()` で HTML を書き出すか、もしくは Write ツールでテンプレ生成済み文字列を直接保存する。

### 6.5 reference インデックス再生成

HTML 保存後、`${OUTPUT_DIR:-./output}/index.html`（全資料のリンク集）を再生成する。失敗しても本処理は完了扱い（非ブロッキング）：

```bash
python3 # (optional) your own index rebuild script 2>/dev/null || true
```

### 7. 完了報告

保存した `.md` と `.html` の両方のパス、取得方法、翻訳有無、および再生成した `${OUTPUT_DIR:-./output}/index.html` を表示して完了。

例：
```
保存しました：
- MD : ${OUTPUT_DIR:-./output}/twitter/cyrilXBT/20260507-2052235121416188114-毎日賢くなるObsidianヴォールトの作り方.md
- HTML: ${OUTPUT_DIR:-./output}/twitter/cyrilXBT/20260507-2052235121416188114-毎日賢くなるObsidianヴォールトの作り方.html
- 取得: fxtwitter / 翻訳: 英→日
- index: ${OUTPUT_DIR:-./output}/index.html を更新
```

## エラーハンドリング

| エラー | メッセージ |
|--------|-----------|
| URL未指定 | 「Tweet URLを引数として指定してください。例: `/x-save https://x.com/user/status/123`」 |
| URL形式不正 | 「有効なTwitter/X URLではありません。`https://x.com/<user>/status/<id>` 形式のURLを指定してください。」 |
| ツイート取得不可 | 「ツイートを取得できませんでした。削除済みまたは非公開の可能性があります。」 |
| Article（syndication経由） | 「ツイートを取得できませんでした（X Article は FxTwitter API 経由でのみ全文取得可能です）」 |

## 注意事項

- stderrは `2>/dev/null` で捨てず、必ず一時ファイルに保存して失敗時に参照する
- FxTwitter API を優先し、失敗時のみ syndication API にフォールバック
- FxTwitter の `tweet.article` フィールドが存在する場合は X Article — blocks を Markdown に変換
- **`atomic` ブロックは必ず `entityRanges[].key` で `content.entityMap` を引いて解決する**。`MARKDOWN` エンティティはコードブロックとして本文に挿入、`DIVIDER` はスキップ、`IMAGE`/`LINK` は対応する Markdown 構文に変換。これを怠るとプロンプト例などの埋め込みコンテンツが丸ごと欠落する
- syndication API は Article の全文取得に非対応。Article が検出された場合はエラー終了
- **言語判定**: CJK 文字（ひらがな・カタカナ・漢字）が全 letters の 10% 以上で日本語と判定
- **翻訳は Claude 自身が実施**: 外部 API 不要。Markdown 構造を保持し自然な日本語に翻訳
- **MD と HTML の両方を必ず保存**: 同じ basename で `.md` と `.html`
- **HTML はスタンドアロン**: 外部 CSS 不要、ダークモード対応、日本語フォント優先
