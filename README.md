# 缘之空 · 小米手环移植版（基础版）

> 📦 [hezdaaa 的 gal 移植合集](https://github.com/hezdaaa/hezdaaa-gal-ports) · [下载 Releases](https://github.com/hezdaaa/hezdaaa-gal-ports/releases) · [通用移植指南](https://github.com/hezdaaa/hezdaaa-gal-ports/blob/main/移植指南.md)

## 版本

| 版本 | 分支 | 说明 |
|---|---|---|
| **基础版** | `main`（当前） | 早期播放器：剧本、立绘、CG、存读档、设置；无流程图/后日谈/立绘鉴赏 |
| **新版** | — | 暂无；后续可按合集的重制播放器重新移植 |

通用移植方法、常见坑和新作 checklist 统一放在合集仓库的 [移植指南](https://github.com/hezdaaa/hezdaaa-gal-ports/blob/main/移植指南.md)，本仓库只保留本作品源码。

## 📊 数据

| 项目 | 值 |
|---|---|
| 包名 | `com.yzk.xbpro` |
| 版本 | 1.0.1 |
| 剧本 | 39,481 页 / 80 个分块 |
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
├── package.json
└── .gitignore
```

`sign/`（签名证书）、`build/`、`dist/`、`node_modules/` 不入库。

## 🔨 构建

```bash
npm install
npx aiot build      # 调试包
npx aiot release    # 发布包
```

需要 Node.js 18+ 与 `aiot-toolkit`；签名证书放到 `sign/`。

## 📥 下载

安装包统一发布在合集的 [Releases](https://github.com/hezdaaa/hezdaaa-gal-ports/releases)。

## ⚠️ 免责声明

个人学习/技术研究用途的非官方移植，与原作公司/发行方无关。游戏素材版权归原权利人所有；仓库内图片为手环分辨率/压缩后的测试资源，禁止商业用途、公开传播与再分发获利。请确保已合法购买正版原作。侵权请联系 **hezdaaa@gmail.com** / **307045479@qq.com**，作者会第一时间处理。
