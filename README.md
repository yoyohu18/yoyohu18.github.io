# yoyohu18.github.io

个人主页，纯静态，无构建步骤。改完直接 push 就上线。

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 主页，全部内容都在这里，直接改文字即可 |
| `cv.html` | 在线版简历（公开版，**不含手机号**） |
| `cv.pdf` | 由 `cv.html` 打印生成，两份内容必须保持一致 |
| `zh.html` / `cv-zh.html` / `cv-zh.pdf` | 中文版主页、简历和 PDF。**改英文版时要同步改中文版**，反过来也一样；PDF 用同样的命令从 `cv-zh.html` 生成 |
| `style.css` | 主页样式；顶部 `:root` 里改配色，`--accent` 是主色调 |
| `fonts/` | 主页字体 Archivo（自带，不依赖外网；许可见 `OFL.txt`） |
| `profile.jpg` | 头像，800×800。要换就用同名的正方形照片（≥600×600）覆盖；文件缺失时页面会退回显示 "JH" 字母块 |

内容源自 `桌面/简历整理/01_我的简历_2026/CV_HU_JINGHAN_EN.docx`。

## 改了简历之后：重新生成 cv.pdf

`cv.pdf` 不是手工维护的，是从 `cv.html` 打印出来的。改完 `cv.html` 跑这条命令重新生成：

```powershell
& "$env:LOCALAPPDATA\Google\Chrome\Application\chrome.exe" --headless=new --disable-gpu `
  --no-pdf-header-footer --print-to-pdf="C:\Users\YOYO\yoyohu817-crypto.github.io\cv.pdf" `
  "file:///C:/Users/YOYO/yoyohu817-crypto.github.io/cv.html"
```

（用 Chrome 而不是 Word 导出，是因为这台机器上的 Word COM 自动化会卡死。）

生成后打开 PDF 确认没把私人信息带进去（手机号、住址等，见下一节）。

## 公开版里刻意去掉的东西

原始 docx / 其他版本简历里有手机号、家庭住址、QQ 邮箱、生日和身高，**公开版一律不放**，
具体内容也不要写进这个仓库（包括本 README）。

只保留 NTU 邮箱、GitHub 和"Singapore"。要加回哪一项，改 `cv.html` 顶部的 `.contact` 那一行和
`index.html` 的 `.meta` 那一行，然后重新生成 PDF。

## 常改的地方

- **加项目**：复制 `index.html` 里任意一个 `<article class="project">` 块。右侧 `.results` 放关键结果，
  条形图的长度由 `--v` 控制（新值 ÷ 基线值）；细节写进 `<details>`。
- **加分节**：复制一整个 `<section class="sec">`，再在 `<nav>` 里加一条对应的 `<a href="#新id">`。
- **配色**：`style.css` 顶部的 `--accent`（链接、估计值、结果）和 `--load`（只用于载荷），
  深色模式在 `@media (prefers-color-scheme: dark)` 里。
- **项目图和视频**：放在每个项目的 `<div class="figs">` 里。图是内嵌 SVG，颜色跟随 `style.css`；
  视频和封面在 `media/`（已去掉声音和拍摄信息）。`go2-real` 是实机，`go2-mpc-push` 是 MuJoCo 仿真。`quadrotor-grasp` 是 Gazebo 仿真，剪自 demo_20261111_190446。
- **首屏演示**：`index.html` 底部脚本，是示意动画，不是真实飞行数据。
- 主页深浅色跟随访客系统设置；`cv.html` 固定浅色，因为它要能打印。

## 上线（GitHub Pages）

GitHub 用户名现在是 `yoyohu18`。要让地址是 `https://yoyohu18.github.io`（简历上写的就是这个），
仓库名必须是 `yoyohu18.github.io`，并且仓库要公开（免费账号的私有仓库不能开 Pages）。
到 Settings → Pages，Source 选 **Deploy from a branch**，分支 `main` / 根目录 `/`，一两分钟生效。
