# 🎄 星光圣诞树 · Starlight Christmas Tree

把好朋友的照片挂满一棵会发光的 3D 粒子圣诞树。可以用手指、鼠标或摄像头手势控制，电脑、手机和平板都能打开。

**▶ 在线体验：[xifeng12.github.io/starlight-christmas-tree](https://xifeng12.github.io/starlight-christmas-tree/)**

<img src="docs/desktop.jpg" alt="电脑端效果" width="820">

<img src="docs/phone-tablet.jpg" alt="手机和平板效果" width="820">

## 特色

- **粒子圣诞树**：上万颗粒子组成九层下垂的枝叶，有彩灯追逐、光波和星芒闪烁，还能"炸开"成旋转的星系。
- **好友相框**：上传照片后变成拍立得相框挂在树上，带名字，随风轻轻摆动。
- **四种主题**：友情、爱情、亲情、经典，配色、天空、飘落的图案都会跟着变。
- **拍照留念**：导出的图片自带标题、日期和照片数量，可以直接发朋友圈。手机上会打开系统分享面板。
- **导出分享版**：把照片和主题打包进一个新的 html 文件，朋友打开就能看到同样的树。
- **手机和平板适配**：按设备自动选择画质（高、中、低三档），运行中按实际帧率自动降档。支持单指旋转、双指缩放、轻点放光波和放大相框。
- **摄像头手势**：✊ 握拳聚成树，🖐 张手散开，👌 捏合放大相框，👋 左右挥手切换照片。优先用 MediaPipe AI 识别（从国内镜像加载），加载失败时自动换成内置的肤色识别。
- **单文件、可离线**：Three.js 已经内嵌在 html 里，不依赖境外 CDN。只有摄像头手势第一次使用时需要下载约 13 MB 模型。

<img src="docs/phone-focus.jpg" alt="手机上放大相框" width="260"> <img src="docs/snapshot-sample.jpg" alt="拍照留念导出的图片" width="260">

## 怎么用

1. 打开 [christmas_tree_friends.html](christmas_tree_friends.html)（或上面的在线链接）。
2. 点「回忆相册」上传好友照片，照片会自动裁成方形并保存在当前浏览器里。
3. 想让朋友也看到这些照片，在相册里点「导出分享版」，把得到的 `圣诞树分享版.html` 发给朋友，或上传到任意 https 网站。

> 照片只保存在你自己的浏览器里，不会上传到任何服务器。所以直接发在线链接，朋友看到的是默认的卡通头像；要带上照片，请用「导出分享版」。

### 操作

| 操作 | 电脑 | 手机 / 平板 |
| --- | --- | --- |
| 旋转视角 | 鼠标拖拽 | 单指拖动 |
| 缩放 | 滚轮 | 双指捏合 |
| 光波 | 点击树身 | 轻点树身 |
| 放大相框 | 点击相框 / ← → 切换 | 轻点相框 |
| 聚拢 / 散开 | 空格键 | 底部按钮 |
| 隐藏界面 | H | 「隐藏界面」按钮 |
| 音乐 | M | 右上角音乐按钮 |

### 打开方式

| 方式 | 3D 树和触屏 | 照片保存 | 摄像头手势 |
| --- | --- | --- | --- |
| https 网站（如 GitHub Pages） | ✅ | ✅ | ✅ |
| 电脑开本地服务，手机连同一 Wi-Fi 访问 | ✅ | ✅ | ❌ 需要 https |
| 直接双击 / 在手机上点开文件 | 视浏览器而定 | 可能不保存 | ❌ |

本地预览：

```bash
python -m http.server 8741
```

然后访问 `http://localhost:8741/`。手机测试时把 `localhost` 换成电脑的局域网 IP。

> 在微信、QQ 里点开 html 附件通常只是预览，不会运行脚本。请用 Safari、Chrome 等浏览器打开。

## 文件

```
christmas_tree_friends.html   整个应用（HTML + CSS + JS，内嵌 Three.js r170）
index.html                    跳转到上面的文件，让 Pages 链接更短
docs/                         README 截图
```

## 致谢

- [Three.js](https://threejs.org/)（MIT）：3D 渲染与后期
- [MediaPipe Hands](https://developers.google.com/mediapipe)（Apache 2.0）：摄像头手势识别

Merry Christmas! 🎅
