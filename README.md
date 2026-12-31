# 蜘蛛侠：崭新年之日 · 静态在线播放器

一个纯静态、无后端的视频播放器页面，部署在 GitHub Pages，打开即可播放。

## 使用方法

1. 打开 `index.html`，把脚本里的 `VIDEO_SRC` 改成可公网访问的 MP4 直链：
   ```js
   const VIDEO_SRC = "https://example.com/xxx.mp4";
   ```
2. 推送到 GitHub 公开仓库，在 **Settings → Pages** 选择 `main` 分支根目录即可发布。

## 目录结构

```
.
├── index.html   # 播放器页面（HTML + 内联 CSS/JS，单文件）
└── README.md
```

## 说明

- 仓库内只存放播放器页面；视频本体作为 GitHub Release 附件托管，页面 `VIDEO_SRC` 填写该附件的永久下载链接。
- 影视内容版权归原版权方所有，本项目仅作为技术 Demo，请勿用于二次传播。
