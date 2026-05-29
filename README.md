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

| 文件 | 说明 | 位置 |
|------|------|------|
| `index.html` | 主页面（p5.js + GSAP + MediaPipe） | 本地 + 服务器 |
| `fuji-landscape.mp4` | 富士山横版视频 1366×768 | COS CDN |
| `fuji-bgm.mp3` | 背景配乐 | COS CDN |
| `hand_landmarker.task` | MediaPipe 手势识别模型 | COS CDN |

静态资源托管在腾讯云 COS：`https://single-az-1251416377.cos.ap-guangzhou.myqcloud.com/vibe-motion/`

## 部署

### 远端服务器

静态资源（视频、配乐、模型）托管在 COS，服务器只需部署 `index.html`：

```bash
python3 deploy.py
```

Nginx 配置：
```nginx
location ^~ /vibe-motion/ {
    alias /var/www/vibe-motion/;
    index index.html;
}
```

### 访问

- **线上**: <https://tuteng3.site/vibe-motion/>
- **本地**: <http://localhost:8088>

## 交互方式

- **桌面端**：鼠标拖拽幕布，向上/向下快速甩动触发飞起/掉落动画
- **移动端**：摄像头前捏合手势抓取幕布
- **点击屏幕**：首次点击触发背景音乐（手机浏览器自动播放限制）

## COS 资源更新

凭证在服务器 `/www/server/music_gen/.env`，使用 `cos-python-sdk-v5` 上传：

```python
from qcloud_cos import CosConfig, CosS3Client

config = CosConfig(
    Region='ap-guangzhou',
    SecretId=os.getenv('COS_SECRET_ID'),
    SecretKey=os.getenv('COS_SECRET_KEY'),
    Scheme='https'
)
client = CosS3Client(config)
bucket = 'single-az-1251416377'

client.upload_file(
    Bucket=bucket,
    Key='vibe-motion/filename.mp4',
    LocalFilePath='curtain-gesture/filename.mp4',
    ContentType='video/mp4',
    ACL='public-read'
)
```

## 技术栈

- [p5.js](https://p5js.org/) — Canvas 渲染 + Perlin 噪声
- [GSAP](https://gsap.com/) — Loading 动画 / UI 过渡
- [MediaPipe HandLandmarker](https://ai.google.dev/edge/mediapipe) — 手势识别
- Verlet 积分物理布料模拟（38×35 网格）
