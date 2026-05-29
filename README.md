# Vibe Motion Demo

视觉交互效果合集 - 物理幕布 + 手势捏合互动 + 光学伪装特效

## 项目

- **curtain-gesture** — 透明物理幕布，手势捏合互动，富士山视频 + 配乐

## 快速开始

```bash
cd curtain-gesture
python3 -m http.server 8088
# 打开 http://localhost:8088
```

需要摄像头权限（Chrome/Firefox/Edge 桌面端，或 Safari 移动端）。无摄像头时可使用鼠标/触屏拖拽幕布。

## 文件说明

| 文件 | 说明 |
|------|------|
| `index.html` | 主页面（p5.js + GSAP + MediaPipe） |
| `fuji-landscape.mp4` | 富士山横版视频 1366×768 |
| `fuji-bgm.mp3` | 背景配乐 |
| `hand_landmarker.task` | MediaPipe 手势识别模型 |

## 部署

### 远端服务器

```bash
# 上传文件
scp -r curtain-gesture/* root@119.29.178.222:/var/www/vibe-motion/

# Nginx 配置
location ^~ /vibe-motion/ {
    alias /var/www/vibe-motion/;
    index index.html;
}
```

或使用 `deploy.py`（不提交到 git，含凭证）：

```bash
python3 deploy.py
```

### 访问

- **线上**: <https://tuteng3.site/vibe-motion/>
- **本地**: <http://localhost:8088>

## 交互方式

- **桌面端**：鼠标拖拽幕布，向上/向下快速甩动触发飞起/掉落动画
- **移动端**：摄像头前捏合手势抓取幕布
- **点击屏幕**：首次点击触发背景音乐（手机浏览器自动播放限制）

## 技术栈

- [p5.js](https://p5js.org/) — Canvas 渲染 + Perlin 噪声
- [GSAP](https://gsap.com/) — Loading 动画 / UI 过渡
- [MediaPipe HandLandmarker](https://ai.google.dev/edge/mediapipe) — 手势识别
- Verlet 积分物理布料模拟（38×35 网格）
