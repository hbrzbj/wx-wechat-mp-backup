---
name: wechat-mp-backup
description: 备份/导出用户自己的微信公众号全部历史文章（文字+图片+原始HTML+Markdown）。当用户提到"公众号文章导出/备份/迁移/爬取自己的公众号/历史文章下载"时使用。需要用户能扫码登录 mp.weixin.qq.com 后台。
---

# 微信公众号历史文章备份

## 何时使用
用户是公众号管理员，想把自己账号里的历史文章（含图片）全部导出到本地或迁移到其他平台。

## 前置条件
- Python 3.9+，`pip install playwright requests beautifulsoup4 markdownify`
- 本机安装 Google Chrome（Playwright 自带 Chromium 在微信页面会崩溃/被拦，`curl` 会得到"环境异常"验证页）
- 用户能用管理员微信扫码

## 步骤
1. 复制本 skill 同目录下的 `step1_list_articles.py`、`step2_download_articles.py`、`make_index.py` 到工作目录。
2. 用 `nohup python3 -u step1_list_articles.py > step1.log 2>&1 &` 后台运行（`-u` 必须，否则日志不刷新），提示用户扫码；脚本检测到 URL 中的 `token=` 即为登录成功，并立刻保存 `mp_login_state.json`（之后不要再让用户扫码）。
3. 检查 `articles.json`：按年份统计、`is_deleted` 数量、空 `publish_info`（纯文字/图片群发，非图文，正常）。
4. `python3 step2_download_articles.py --limit 3` 试跑，检查 `output/` 中 md/图片，再全量后台运行；用 `until grep -qE ">>> 完成|Traceback" step2.log; do sleep 15; done` 等待。
5. `python3 make_index.py` 生成 INDEX.md，向用户汇报：成功篇数、图片数、失败原因分布（已删除 / 发送失败无法查看 / 暂时无法查看 均为微信侧不可恢复）。

## 坑
- 老账号后台"发表记录"里会有 `publish_info` 为空的条目，必须跳过而不是崩溃。
- `is_deleted` 的文章公开页与后台 `get_appmsg` 都拿不到，不必反复尝试；可选跑 `step3_wayback.py` 试 Wayback（archive.org 限流严）。
- 每篇之间随机等待 3–6 秒，被限频时脚本会自动等待 90 秒重试。
