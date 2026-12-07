# 更换太阳和黑洞图片

目前网站使用太阳版本 1 和黑洞版本 1。黑洞作为首页全幅背景，与导航、标题和简介融为同一片深空；桌面与手机按各自屏幕比例适配构图。中英文首页共用根目录的 [image-config.css](image-config.css)，只改这一个文件即可，两张图片可以分别选择版本。首屏布局样式在 `home-hero.css`。

## 先比较两个版本

| 位置 | 版本 1（当前采用） | 版本 2 |
| --- | --- | --- |
| 01 个人简介的太阳背景 | [太阳表面、金色等离子体与日珥](assets/celestial/sun-v1.webp) | [日全食、钻石环与轻盈日冕](assets/celestial/sun-v2.webp) |
| 首页开场的黑洞图片 | [明亮吸积盘、光子环与冷暖光线](assets/celestial/black-hole-v1.webp) | [梦幻星尘环、青紫色薄雾](assets/celestial/black-hole-v2.webp) |

四张网站用图均为 WebP，保存在 `assets/celestial/`。同一目录还保留了对应的 PNG 原图，方便以后导出或调整用途。图片由内置 image_gen 工具生成，完整生成提示词与素材说明见 [PROMPTS.md](assets/celestial/PROMPTS.md)。

## 切换到版本 2

1. 用 VS Code 或记事本打开网站根目录的 `image-config.css`。
2. 将想更换的那一行文件名中的 `v1` 改为 `v2`，变量名保持不变。
3. 保存文件，回到浏览器，按 **Ctrl + F5** 强制刷新。

如果太阳和黑洞都改成版本 2，文件内容如下：

```css
:root {
  --sun-image: url('assets/celestial/sun-v2.webp');
  --black-hole-image: url('assets/celestial/black-hole-v2.webp');
}
```

只换太阳，就只修改 `--sun-image`；只换黑洞，就只修改 `--black-hole-image`。想恢复版本 1，把相应文件名的 `v2` 改回 `v1` 即可，无需删除或重命名图片，也无需修改两份首页 HTML。

## 更新线上网站

本地保存后只会改变本地预览。要让访客看到新版本，还需按原有网站发布流程上传或提交修改后的 `image-config.css`，以及引用的 `assets/celestial/` 图片文件。首次发布本次图片改造时，也要发布更新后的 `index.html`、`index-zh.html`、`solar.js`、`solar.css` 和 `home-hero.css`。后续仅切换已有版本时，若四张 WebP 已在线上，通常只需发布 `image-config.css`。
