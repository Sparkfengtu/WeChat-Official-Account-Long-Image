# 零一玩家公众号长图

[下载 Codex Skill](./01player-wechat-longimage_skill.zip) · v1.1.0

解压后把整个 `01player-wechat-longimage` 文件夹放到 `~/.codex/skills/`，在新会话调用 `$01player-wechat-longimage`。升级前保留本地自定义修改。

## 本版改进

- 微信深灰背景按取样色透明化，可保护视频和附件，并在消息周围加入渐隐光晕。
- 已核实原文可用左右微信气泡排字，支持头像模糊和标签。清晰度报告列出位图放大倍数。
- 结营稿先写目的，逐张核对素材。局部改稿保留已确认的封面和配色。

## 命令行

进入解压后的技能目录，使用 Python 3.10+。已有 Chrome 或 Edge 可通过 `--browser` 指定路径。

```sh
python -m pip install Pillow playwright
python -m playwright install chromium
python scripts/render_longimage.py --manifest manifest.json --out outputs --prefix article
```

清单示例与坐标说明见包内 `references/manifest.md`。按实际素材修改示例文件名和保护区，填写已确认署名。发布前检查隐私与手机预览。输出包括完整 PNG、自包含 HTML、分段 PNG 和 JSON 检查报告。
