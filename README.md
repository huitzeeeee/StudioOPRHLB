# Studio OPR – SJK(C) Hwa Lian, Banir
纯前端静态网页。校徽、图标、11 种报告主题、A4 预览、PDF 打印、本机草稿和档案全部保留。没有 Apps Script 、Google Drive 后台、登录、API key 或环境变量。
 
## 使用 GitHub + Vercel
1. 解压 ZIP，将 `public` 文件夹及 `vercel.json` 上传到一个新的 GitHub repository。
2. Vercel Dashboard > Add New... > Project > Import Git Repository。
3. Project Name 使用 `studio-opr-hwa-lian`（实际域名须视可用性）。
4. Framework Preset: Other；Root Directory: ./；Build Command: 不需；Output Directory: public。
5. Deploy。完成后检查 Settings > Domains，选择正式生产网址（不使用带个人账号名的 preview 链接）。
6. 确认公开网页无需 Vercel 登录，并测试标题编辑、照片预览和 A4 PDF 打印。

## 使用命令行（电脑已安装 Node.js）
在这个解压后的项目目录执行：
`npx vercel --prod`
根据提示登入 Vercel、选择学校项目名称、部署项目文件。不必配置任何环境变量。
 
## 注意
- 学校须根据 Vercel Hobby 免费计划适用范围及实际制度选择合适的账号/方案。
- 报告内容仅保存在浏览器本机；换设备或从 ChatGPT Site 转到 Vercel 后不会自动迁移。
- 若之前有本机档案，可从原网站 Export JSON，再在新版 Import JSON。
- 这份安装包没有真实的教师或学生资料；公开工具网站不会上传老师填写的内容或照片。
- 当前没有真实 Vercel 部署，正式 URL 要在账号完成部署后确认。
