# 疯狂水世界 · H5 网页版 + 安卓 APK 自动构建项目

本项目把《疯狂水世界》复刻版封装为**开箱即用的 GitHub 自动化仓库**：
- 推送到 GitHub 后，**自动部署在线网页版（GitHub Pages）**，生成链接可直接发给微信好友/手机浏览器点开即玩（支持 PWA 添加到手机桌面）。
- 同时通过 **GitHub Actions + Capacitor**，**自动云端编译生成安卓安装包（`.apk`）**，无需在自己电脑安装 Android Studio！

> ⚠️ **本项目为非官方、非商业性的个人学习交流作品，与《疯狂水世界》原权利人无任何关联。使用前请务必阅读并同意 [`DISCLAIMER.md`](./DISCLAIMER.md)（《免责声明》）。**

---

## 在线地址

| 用途 | 地址 |
| --- | --- |
| 网页版（GitHub Pages） | <https://a348184642.github.io/crazy-water-world/> |
| 网页版免责声明 | <https://a348184642.github.io/crazy-water-world/disclaimer.html> |
| 安卓 APK（Actions 构建产物） | 仓库 **Actions → Build Android APK → Artifacts → `crazy-water-world-android-apk`** |

---

## 目录结构

```text
├── www/
│   ├── index.html                   # 精装美术版游戏主文件（已内联全部 3D 立绘与场景图，离线可玩）
│   ├── disclaimer.html              # 免责声明独立网页（游戏内「📜 声明」按钮可查看全文）
│   ├── icon.png                     # 512x512 游戏桌面图标
│   └── manifest.json                # PWA 配置文件
├── scripts/
│   └── apply-android-icons.mjs      # 自动替换安卓 App 桌面图标脚本
├── .github/workflows/
│   ├── deploy-pages.yml             # 自动部署网页版到 GitHub Pages
│   └── build-android.yml            # 自动云端编译安卓 APK
├── DISCLAIMER.md                    # 免责声明（完整版，中文 + English Summary）
├── capacitor.config.json            # Capacitor 安卓打包配置（包名、应用名）
└── package.json                     # 依赖配置
```

---

## 三步上手指南（零本地环境要求）

### 第 1 步：上传到 GitHub
1. 在 GitHub 新建一个仓库（例如 `crazy-water-world`，设为 **Public** 即可免费开启 GitHub Pages）。
2. 解压本压缩包，将里面的全部文件（**注意包含 `.github` 隐藏文件夹**）上传/推送到仓库的 `main` 分支：
   ```bash
   git init
   git add .
   git commit -m "init: 疯狂水世界网页版与安卓自动打包"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/crazy-water-world.git
   git push -u origin main
   ```

### 第 2 步：开启网页版（发给别人直接玩）
1. 打开 GitHub 仓库 → 点击顶部 **Settings（设置）** → 左侧点击 **Pages**。
2. 在 **Build and deployment → Source** 下拉框中选择 **GitHub Actions**。
3. 回到顶部 **Actions** 页面，等待 `Deploy Web Game to GitHub Pages` 变绿后，就能看到访问链接：
   `https://<你的用户名>.github.io/crazy-water-world/`
4. 把这个链接发给朋友，手机或电脑浏览器打开即可直接玩！

### 第 3 步：下载自动打包好的安卓 APK
1. 点击仓库顶部的 **Actions** 标签页。
2. 点击 `Build Android APK` 最近一次绿色成功的运行记录（首次编译约需 2~3 分钟）。
3. 滑到页面底部的 **Artifacts** 区域，点击下载 **`crazy-water-world-android-apk`**。
4. 解压得到 `crazy-water-world-android.apk`，传到安卓手机直接安装即可（如系统提示「未知来源应用」，允许安装即可）。

---

## 自定义修改说明
- **改游戏名 / 包名**：编辑 `capacitor.config.json` 中的 `appName` 和 `appId`。
- **更新游戏内容**：直接替换 `www/index.html` 并推送到 GitHub，网页版和安卓 APK 都会自动重新构建。
- **离线运行提示**：本游戏的所有 3D 场景与英雄立绘均已内置，首次联网加载 Tailwind 样式后，核心玩法与美术资源可流畅运行。
- **免责声明**：完整内容见 [`DISCLAIMER.md`](./DISCLAIMER.md)；网页版内点击顶部 **📜 声明** 按钮即可随时查看，独立页面为 `www/disclaimer.html`。

---

## 免责声明（摘要）

- **非官方同人作品**：本项目为个人出于学习、研究与技术交流目的制作的非官方、非商业性复刻作品，与《疯狂水世界》游戏的著作权人、开发商、发行商、运营方及其关联公司**无任何隶属、合作、授权、赞助或认可关系**。
- **知识产权归原权利人**：游戏名称、角色形象、美术素材、界面设计、文字设定、商标等一切知识产权均归原权利人所有，本项目不主张任何权利。
- **永久免费、禁止商用**：本项目不含内购、广告、充值或任何变现功能；严禁任何形式的售卖、付费分发、引流牟利或虚假宣传官方授权。
- **按现状提供、风险自担**：本项目按「现状（AS IS）」提供，不附带任何明示或默示担保；因使用或无法使用本项目造成的任何损失，作者不承担责任。
- **侵权即删**：如权利人认为本项目侵犯其合法权益，请通过仓库 **Issues** 联系作者，核实后将在第一时间删除相关内容或下线整个项目。
- **第三方依赖与隐私**：网页版依赖 Tailwind CSS CDN 与 Google Fonts，其权利归各自提供方所有；本项目不收集、不上传任何个人信息，存档仅保存在本机浏览器 `localStorage`。
- **体验正版**：请于下载、安装后 24 小时内自行删除本项目文件，并通过官方渠道体验原版游戏。

> 完整条款以 [`DISCLAIMER.md`](./DISCLAIMER.md) 为准；访问、下载、安装或使用本项目即视为您已完整阅读、理解并同意全部条款。
