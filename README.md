# 缘之空 · 小米手环移植版

> 📦 **下载与更新**：[hezdaaa 的 gal 移植合集](https://github.com/hezdaaa/hezdaaa-gal-ports) · [Releases](https://github.com/hezdaaa/hezdaaa-gal-ports/releases)

将《**缘之空**》（ヨスガノソラ）移植到 **小米手环**（快应用，336×480 竖屏）的非官方粉丝项目。

---

## 📊 数据

| 项目 | 值 |
|---|---|
| 包名 | `com.yzk.xbpro` |
| 版本 | 1.0.1 |
| 剧本 | 39,481 页 / 80 个分块 |
| 播放器 | 基础版（无流程图 / 后日谈 / 立绘鉴赏） |
| 预编译包 | 暂无（需自行编译） |

## ✨ 功能

- 剧本分块按需加载（500 页/块）
- 存读档、已读标记
- 选项分支
- 立绘 / CG 显示
- 字号、文字速度、颜色等设置

## 📁 结构

```
.
├── src/                 # 快应用源码
│   ├── app.ux
│   ├── manifest.json
│   ├── common/          # 剧本分块、图片资源、公共模块
│   └── pages/           # index / detail / settings / cgs / about
├── sign/                # 本地签名证书（已 gitignore）
└── dist/                # 本地编译产物（已 gitignore）
```

## 🔨 编译

```bash
npm install
npx aiot build      # 调试包
npx aiot release    # 发布包（清空 dist/，旧包先备份）
```

需要 Node.js 18+ 与 `aiot-toolkit`。签名证书放在 `sign/`，不要提交到公开仓库。

## 📥 下载

安装包统一发布在合集的 [Releases](https://github.com/hezdaaa/hezdaaa-gal-ports/releases)。

## ⚠️ 免责声明

本项目为个人爱好者出于技术研究与学习目的制作的非官方移植，与原作制作公司/发行方无关。游戏剧本、角色、立绘、CG、背景等版权归原权利人所有；仓库内图片为手环分辨率/压缩后的测试资源，仅用于 UI 适配验证，禁止商业用途、公开传播与再分发获利。请确保已合法购买正版原作。若版权方认为内容侵权，请联系 **hezdaaa@gmail.com** / **307045479@qq.com**，作者会第一时间处理。
