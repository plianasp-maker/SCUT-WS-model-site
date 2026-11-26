# 华工五山校区 v68 · 完整 GLB 发布包

本版的模型是一份完整 GLB，不拆分为 .bin。渲染组件、Draco 解码器、参考照片及交互代码均已内嵌于 index.html。网站运行只需要以下两个文件处于同一目录：

| 文件 | 用途 | 大小 |
| --- | --- | --- |
| index.html | 网页首页及全部渲染、解码与交互代码 | 约 2.1 MB |
| SCUT-Wushan-Campus-v68.glb | 完整五山校区 v68 模型 | 104,446,940 字节，约 99.6 MiB |

附带 .nojekyll 和本说明。模型未删减，原有观察室功能保留。

## 使用 GitHub Desktop 上传超过 25 MB 的文件

这个 GLB 超过 GitHub 网页上传的 25 MiB 限制，但低于普通 Git 的 100 MiB 限制，因此使用 GitHub Desktop 即可直接提交。无需改用 Git LFS；请保留包内原始 GLB，不要转换为 LFS 指针。

1. 从 https://desktop.github.com/ 安装 GitHub Desktop，登录拥有该仓库的 GitHub 账号。
2. 点击 **File → Clone repository → URL**，粘贴：

   https://github.com/plianasp-maker/SCUT-WS-model-site.git

3. 选择电脑上的保存位置，点击 **Clone**。如果已克隆过此仓库，直接打开它，并先点击 Fetch origin / Pull origin，同步线上最新文件。
4. 在 Desktop 中选择 **Repository → Show in Explorer**，打开本地仓库文件夹。
5. 解压本发布包，将里面的 **index.html、SCUT-Wushan-Campus-v68.glb、.nojekyll、README.md** 复制到本地仓库根目录，选择替换同名文件。不要把 ZIP 或外面那层解压文件夹复制进去。不要删除仓库的 .git 目录。
6. 返回 GitHub Desktop，在 Changes 中检查文件，确保 **index.html 和完整 GLB 都被选中**。Summary 填写：

   Use complete v68 GLB and embed viewer resources

7. 点击 **Commit to main**，然后点击顶部 **Push origin**。看到文件超过 50 MiB 的提醒属于警告；本模型仍小于 100 MiB。如果 Push 失败，请根据实际错误排查，不要改回网页上传。
8. 打开仓库 Actions，等待本次 **pages build and deployment** 成功。原仓库已启用 Pages 时，通常无需改设置；若尚未启用，则 Settings → Pages → Deploy from a branch → main → /(root) → Save。
9. 访问 https://plianasp-maker.github.io/SCUT-WS-model-site/ ，按 **Ctrl+F5** 强制刷新。

## 旧版文件如何处理

旧的 wushan-v68-01.bin 至 11.bin、旧模型清单以及 wushan-*.js 可先保留。新首页完全不再读取这些文件，先确认新网页成功显示模型，再决定是否清理旧文件。无需删除仓库或重新创建站点。

## 使用说明

- 首次打开会下载约 104 MB 的完整 GLB，下载进度会显示；下载结束后还需要解析模型。加载速度取决于网络和电脑。
- 需使用支持 WebGL 的现代浏览器。出错后页面会停止转圈并显示原因。
- 请通过 GitHub Pages 地址访问。直接双击本地 index.html 会受到浏览器本地文件读取限制。
- 右上角“导入 GLB”只修改当前会话，不会更新仓库；线上更新仍需提交 GLB 和匹配的首页。
- 本包只准备了发布文件，不代表你的 GitHub 仓库已自动更新。需完成 Commit 和 Push，等待 Pages 部署成功后才会更新线上网址。

模型 SHA-256：6154c9daaebb1e60ce75b7d6ea4ec2f989acdae45521e0d187c66cba021ee038

官方说明：
- https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github
- https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop
- https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop
