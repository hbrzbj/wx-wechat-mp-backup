# wechat-mp-backup — 把你自己的微信公众号历史文章全部导出

中文 | [English](README.en.md)

> 面向 **公众号管理员本人** 的一键备份工具：扫一次码登录后台，自动列出全部发表记录，
> 逐篇下载 **正文 Markdown + 全部图片 + 原始 HTML + 元数据**，可断点续跑。
> macOS / Linux / Windows 通用，**不需要 PC 微信、不需要抓包证书、不依赖任何第三方服务**。

## 🚀 最简单的用法：装进 Claude Code，说一句话就行（推荐，不懂技术也能用）

如果你在用 [Claude Code](https://claude.com/claude-code)，**不需要看懂任何脚本**。在 Claude Code 里输入两条命令安装：

```
/plugin marketplace add pixel-ju/wechat-mp-backup
/plugin install wechat-mp-backup@pixel-ju
```

然后直接对它说：

> **帮我导出我的公众号全部历史文章**

接下来发生的事：Claude 会自动装依赖、弹出浏览器让你**扫一次码**、拉取全部文章清单、逐篇下载文字和图片、
生成总索引，最后告诉你成功多少篇、哪些因微信侧原因拿不到。整个过程你只需要扫码那一下。

<details>
<summary>不用插件市场，手动把 skill 拷进去也可以</summary>

```bash
git clone https://github.com/pixel-ju/wechat-mp-backup
cp -r wechat-mp-backup/plugins/wechat-mp-backup/skills/wechat-mp-backup ~/.claude/skills/wechat-mp-backup
```
</details>

🛠 会一点命令行、不想装 Claude Code？直接跑脚本也很简单，见下方 [快速开始（脚本方式）](#快速开始脚本方式)。

## 为什么又造一个轮子

- 现有工具大多面向"抓别人的号"，依赖 Windows 版微信抓包，或者依赖 2026 年已被微信关闭的"后台搜索其他公众号"接口（如 wechat-article-exporter 已停止维护）。
- 而账号主人**备份自己的内容**是最正当、最常见的需求：账号被限制群发、想迁移平台、想留档。
- 本工具只使用你自己的后台权限（发表记录接口 + 公开文章页），是官方渠道能看到的数据，不越权、不抓包。

## 效果预览

一次跑完，`output/` 下每篇文章一个文件夹，Finder 里直接就能浏览：

![导出结果示例](assets/导出示例-文件夹.jpg)

真实导出样例见 [`examples/`](examples/)：这是一篇 2025 年的文章原样导出的结果，可以直接点开
[`article.md`](examples/2025-12-27_追寻价值之路%20_%20各种财务估值模型（DCF、DDM、RIV、AEG等）/article.md)
看 Markdown + 本地图片的效果，`page_raw.html` 则是微信原页面的完整备份。

## 能导出什么

每篇文章一个文件夹 `output/YYYY-MM-DD_标题/`：

| 文件 | 说明 |
|---|---|
| `article.md` | Markdown（含 front-matter：标题/作者/时间/原链接/摘要），图片已改为本地相对路径 |
| `article.html` | 清理过的正文 HTML，可直接浏览器打开 |
| `page_raw.html` | 微信原始整页 HTML 备份（100% 排版还原） |
| `images/` | 正文图片、背景图、封面 |
| `meta.json` | 元数据 + 图片清单 |

另有 `articles.json / articles.csv`（全部文章清单）、`download_log.json`（每篇成功/失败原因）、`INDEX.md`（总索引）。

## 快速开始（脚本方式）

```bash
git clone https://github.com/pixel-ju/wechat-mp-backup && cd wechat-mp-backup
pip install -r requirements.txt
# 需要本机装有 Google Chrome（推荐）；没有的话: playwright install chromium

python3 step1_list_articles.py      # 弹出浏览器 → 扫码登录 → 生成 articles.json/csv
python3 step2_download_articles.py  # 逐篇下载到 output/（可中断，重跑自动续）
python3 make_index.py               # 生成 INDEX.md 总索引
```

登录态会保存在 `mp_login_state.json`（已在 .gitignore 中，**切勿提交或分享**），几天内重跑无需再扫码。

### 常用参数

```bash
python3 step2_download_articles.py --limit 5            # 先试跑 5 篇
python3 step2_download_articles.py --url <文章链接>      # 单篇测试
python3 step2_download_articles.py --headed             # 显示浏览器窗口（排查问题用）
python3 step2_download_articles.py --include-deleted    # 也尝试后台标记已删除的文章（一般打不开）
python3 step3_wayback.py                                # 可选：去 Wayback Machine 找失败文章的存档
```

## 已知限制（微信侧的，不是工具能绕过的）

- 后台标记 `is_deleted` 的文章（作者自己删除的），公开链接显示"该内容已被发布者删除"，后台接口也返回 not found，**无法恢复**。
- 当年群发被拒/被平台屏蔽的文章，显示"此内容发送失败无法查看 / 该内容暂时无法查看"，同样无法获取。
- 纯文字、纯图片类型的群发消息不在"图文"范围内，不导出。
- 发表记录接口只覆盖群发 + 发布记录；素材库中的草稿如未发表也不在此列（可自行扩展）。
- 微信对频繁访问会弹"环境异常"验证页，脚本已内置随机等待与限频重试；请勿把间隔调得过短。

## 技术要点

- Playwright 驱动**系统 Chrome**（Playwright 自带 Chromium 在微信文章页会被拦截/崩溃，纯 `curl` 会得到验证页）。
- 列表：`cgi-bin/appmsgpublish?sub=list`（发表记录，含群发与发布），逐页保存原始响应到 `raw_pages/`。
- 正文：`#js_content`，图片取 `data-src`；同时处理 `background-image` 背景图与封面；隐藏样式清理后转 Markdown（markdownify）。

## 免责声明

仅用于备份**你自己有管理权限的公众号**内容。请勿用于抓取他人账号或任何违反微信平台规则的用途。

## 赞赏支持

如果这个工具帮你把多年的文章找了回来，欢迎请作者喝杯咖啡 ☕（微信扫码）：

<p align="center">
  <img src="assets/wechat-pay.png" alt="微信赞赏码" width="260">
</p>

也欢迎 Star ⭐、提 Issue 或 PR。

## License

MIT
