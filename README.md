# 🎄 圣诞树 v17.6 · Grand Luxury Tree

手势控制 3D 粒子圣诞树（单文件 HTML），基于 Three.js + MediaPipe Hands。

**在线玩：** https://0cean283.github.io/christmas-tree-v17.6/

## 玩法

- 手势（需允许摄像头）：张开手掌 = 散开，握拳 = 聚合，捏合 = 抓照片
- 键盘：`空格` 聚合 / `Z` 散开 / `X` 抓照片 / 方向键旋转
- 手机：单指拖动旋转、双指捏合缩放，底部按钮聚合/散开/抓图/镜头/设置
- 设置里可改祝福语、字体、粒子密度、雪花，上传照片和背景音乐

## 说明

- 依赖 CDN：three@0.160 与 @mediapipe/tasks-vision@0.10.3（fastly.jsdelivr.net 镜像），手势模型走 jsDelivr gh 镜像，字体走自托管镜像，国内网络可直接打开
- 首次加载需联网拉取依赖，网络差会停在 SYSTEM INITIALIZING，建议 Wi-Fi
- 照片预置位：`assets/photo.jpg`（存在时自动挂到树上）

源自 Hwescon/christmas-tree-v17.6（飞书文档 V17.6 代码修复版）。
