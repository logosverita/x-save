# x-save

> **Language**: English | [日本語](./README.ja.md)

A Claude Code skill that saves X (Twitter) posts as Markdown + HTML, with automatic translation when the source isn't in Japanese, and full support for X Articles (long-form posts).

## What it does

- Fetches a tweet by URL using a dual API strategy:
  - **FxTwitter** (primary, handles X Articles)
  - **CDN syndication** (fallback, detects deleted / private posts)
- Detects source language via CJK character ratio (threshold 10%)
- If non-Japanese: Claude auto-translates while preserving Markdown structure (URLs, code, quotes left intact)
- Converts X Article Draft.js blocks into clean Markdown (headings, lists, code blocks, images, links)
- Emits both Markdown and a Twitter-themed HTML page (light/dark, metadata grid, quote/code styling)

## Requirements

```bash
# Both come pre-installed on macOS / most Linux
curl --version
python3 --version
```

No API keys required. Both endpoints are public:
- `https://api.fxtwitter.com/status/`
- `https://cdn.syndication.twimg.com/tweet-result`

## Installation

```bash
git clone https://github.com/logosverita/x-save.git ~/.claude/skills/x-save
```

Or symlink from a checkout:

```bash
ln -s "$PWD" ~/.claude/skills/x-save
```

## Usage

In Claude Code, paste a tweet URL or say:

> "Save this tweet: https://x.com/.../status/..."

Triggers also fire on `x-save`, `ツイートを保存`, etc.

## Configuration

The output location is controlled by the `OUTPUT_DIR` environment variable. Default: `./output/twitter/`.

```bash
export OUTPUT_DIR=~/notes/references
```

Files are written to `<OUTPUT_DIR>/twitter/<screen_name>/<tweet_id>.md` and `.html`.

## Related skills

- [yt-summary](https://github.com/logosverita/yt-summary) — YouTube transcript summarizer with screenshot highlights
- [video-transcribe](https://github.com/logosverita/video-transcribe) — Local audio/video transcription with whisper.cpp

## License

MIT — see [LICENSE](./LICENSE)

## Author

**Miyanogawa Yuya**
- Email: inspirationlife.jp@gmail.com
- X: [@logosverita](https://x.com/logosverita)
