# yoyohu817-crypto.github.io

个人主页，纯静态，无构建步骤。改完直接 push 就上线。

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 主页，全部内容都在这里，直接改文字即可 |
| `cv.html` | 在线版简历（公开版，**不含手机号**） |
| `cv.pdf` | 由 `cv.html` 打印生成，两份内容必须保持一致 |
| `style.css` | 主页样式；顶部 `:root` 里改配色，`--accent` 是主色调 |
| `profile.jpg` | 头像（**还没放**）——放一张正方形、≥600×600 的照片进来即可自动显示；没有的话页面会退回显示 "JH" 字母块 |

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

- **加项目**：复制 `index.html` 里任意一个 `<article class="entry">` 块，改内容。
- **加分节**：复制一整个 `<section>`，编号 `<span class="num">06</span>`，
  再把 `<nav>` 里加一条对应的 `<a href="#新id">`。
- **配色**：`style.css` 的 `--accent`（浅色模式）和 `@media (prefers-color-scheme: dark)`
  里的 `--accent`（深色模式）。现在是砖橙色。
- 主页深浅色跟随访客系统设置；`cv.html` 固定浅色，因为它要能打印。

## 上线（GitHub Pages）

GitHub 用户名现在是 `yoyohu18`。要让地址是 `https://yoyohu18.github.io`（简历上写的就是这个），
仓库名必须是 `yoyohu18.github.io`，并且仓库要公开（免费账号的私有仓库不能开 Pages）。
到 Settings → Pages，Source 选 **Deploy from a branch**，分支 `main` / 根目录 `/`，一两分钟生效。
