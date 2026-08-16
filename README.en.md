# wechat-mp-backup — Export every article from your own WeChat Official Account

[中文说明](README.md) | English

> A one-shot backup tool for **WeChat Official Account (公众号) owners**: scan the QR code once, list every article you have ever published, and download each one as
> **Markdown + all images + raw HTML + metadata**. Resumable. macOS / Linux / Windows.
> **No Windows WeChat client, no packet-capture certificates, no third-party services.**

## 🚀 Easiest way: install into Claude Code and just ask (recommended, no tech skills needed)

If you use [Claude Code](https://claude.com/claude-code), you never need to touch a script. Install with two commands inside Claude Code:

```
/plugin marketplace add pixel-ju/wechat-mp-backup
/plugin install wechat-mp-backup@pixel-ju
```

Then simply say:

> **Export all articles from my WeChat Official Account**

Claude installs the dependencies, opens a browser for you to **scan the QR code once**, pulls the full article list, downloads every article with its images, builds an index, and reports how many succeeded and which ones WeChat itself no longer serves. Scanning the QR code is the only thing you do.

<details>
<summary>Manual skill install (without the plugin marketplace)</summary>

```bash
git clone https://github.com/pixel-ju/wechat-mp-backup
cp -r wechat-mp-backup/plugins/wechat-mp-backup/skills/wechat-mp-backup ~/.claude/skills/wechat-mp-backup
```
</details>

🛠 Comfortable with a terminal and not using Claude Code? Running the scripts directly is just as easy — see [Quick start (script mode)](#quick-start-script-mode) below.

## Why another tool

- Most existing tools target *other people's* accounts, need the Windows WeChat client for traffic capture, or rely on the "search other accounts from the editor" backend API that WeChat shut down in 2026 (e.g. wechat-article-exporter is no longer maintained).
- Meanwhile the most legitimate and common need — **backing up your own content** because your account got restricted, you want to migrate platforms, or you simply want an archive — was left without a lightweight, working, cross-platform option.
- This tool only uses your own admin session (the "publish history" API + the public article pages). Nothing more than what the official backend already shows you.

## Preview

Each article gets its own folder under `output/`, browsable straight from Finder / Explorer:

![export result](assets/导出示例-文件夹.jpg)

A real, untouched export lives in [`examples/`](examples/) — open
[`article.md`](examples/2025-12-27_追寻价值之路%20_%20各种财务估值模型（DCF、DDM、RIV、AEG等）/article.md)
to see Markdown with local images; `page_raw.html` is the full original WeChat page.

## What you get

`output/YYYY-MM-DD_<title>/`:

| File | Description |
|---|---|
| `article.md` | Markdown with front-matter (title / author / date / source URL / digest); image paths rewritten to local files |
| `article.html` | Cleaned body HTML, opens directly in a browser |
| `page_raw.html` | Untouched WeChat page — 100 % layout fidelity |
| `images/` | Inline images, background images and the cover |
| `meta.json` | Metadata + image manifest |

Plus `articles.json / articles.csv` (full article list), `download_log.json` (per-article status / failure reason) and `INDEX.md` (overview table).

## Quick start (script mode)

```bash
git clone https://github.com/pixel-ju/wechat-mp-backup && cd wechat-mp-backup
pip install -r requirements.txt
# Google Chrome installed locally is recommended; otherwise: playwright install chromium

python3 step1_list_articles.py      # opens a browser → scan QR → writes articles.json / .csv
python3 step2_download_articles.py  # downloads everything into output/ (safe to interrupt & rerun)
python3 make_index.py               # builds INDEX.md
```

Your login session is cached in `mp_login_state.json` (git-ignored — **never commit or share it**), so reruns within a few days need no new QR scan.

### Useful flags

```bash
python3 step2_download_articles.py --limit 5            # dry run on the first 5 articles
python3 step2_download_articles.py --url <article-url>  # single article
python3 step2_download_articles.py --headed             # show the browser window (debugging)
python3 step2_download_articles.py --include-deleted    # also try articles flagged deleted (usually unrecoverable)
python3 step3_wayback.py                                # optional: look up failed articles on the Wayback Machine
```

## Known limitations (WeChat-side, not something the tool can bypass)

- Articles flagged `is_deleted` in the backend (deleted by the author) show "该内容已被发布者删除" publicly and return *not found* from the backend API — **unrecoverable**.
- Articles whose mass-send was rejected or that were blocked by the platform ("此内容发送失败无法查看" / "该内容暂时无法查看") are also inaccessible.
- Text-only and image-only broadcasts are not "articles" and are not exported.
- The publish-history API covers mass-sends and publishes; unpublished drafts in the material library are out of scope (easy to extend).
- Hammering the pages triggers WeChat's "环境异常" verification page. The scripts already use random delays and back off on rate limits — please don't shorten them.

## How it works

- Playwright drives your **system Chrome** (Playwright's bundled Chromium crashes / gets blocked on WeChat article pages, and plain `curl` only gets the verification page).
- Listing: `cgi-bin/appmsgpublish?sub=list` (publish history, both mass-send and publish records); every raw page is saved to `raw_pages/`.
- Body: `#js_content`, images from `data-src`; `background-image` URLs and the cover are also fetched; hidden-visibility styles are stripped before conversion to Markdown (markdownify).

## Disclaimer

For backing up **accounts you administer** only. Do not use it to scrape other people's accounts or in any way that violates WeChat's terms.

## Support

If this tool brought years of your writing back, consider buying the author a coffee ☕ (WeChat Pay):

<p align="center">
  <img src="assets/wechat-pay.png" alt="WeChat Pay QR" width="260">
</p>

Stars ⭐, issues and PRs are welcome.

## License

MIT
