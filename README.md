# GitHub Pages 静态下载页

## 当前已上线
- 下载入口：https://jiangchensha.github.io/qinglan-ppt-download/
- 全套下载：https://jiangchensha.github.io/qinglan-ppt-download/full.html
- 毕业答辩：https://jiangchensha.github.io/qinglan-ppt-download/graduation.html
- 课程汇报：https://jiangchensha.github.io/qinglan-ppt-download/course.html
- 社团招新：https://jiangchensha.github.io/qinglan-ppt-download/club.html
- 学生会竞选：https://jiangchensha.github.io/qinglan-ppt-download/union.html
- 单套列表：https://jiangchensha.github.io/qinglan-ppt-download/single.html
- GitHub 仓库：https://github.com/jiangchensha/qinglan-ppt-download
- 2026-12-15 已在中国联通网络直连验证：全部 7 个页面返回 200，5 个 ZIP 均可完整下载且 SHA-256 与本地原件一致；全套 549KB 约 2.6 秒。

这是一个可直接放到 GitHub Pages 的纯静态 HTTPS 下载站，用来替代不稳定、被限速的免费隧道。

## 这个版本能做什么
- 提供稳定的 HTTPS 下载页，速度快、无需本机开机
- 按购买版本分页面：
  - `full.html`：全套 12 套 144 页
  - `graduation.html`：毕业答辩 3 套
  - `course.html`：课程汇报 3 套
  - `club.html`：社团招新 3 套
  - `union.html`：学生会竞选 3 套
  - `single.html`：12 套单套文件
- 每个页面都有直接下载按钮，ZIP / PPTX 已放在 `downloads/` 中

## 它不能做什么
- 这是静态站，不能验证一次性提取码，也不能记录订单交付状态
- 它不能替代闲鱼的收款和付款检测
- 如果你需要“提取码验证 + 下载记录 + 补发链接”，要用 `08_自动交付后台`，并部署到真正的公网服务器

## 部署步骤（需要你本人登录 GitHub）
1. 在本机浏览器打开 `https://github.com` 并登录你的 GitHub 账号；不要发密码或验证码给任何人。
2. 新建一个公开仓库，例如 `qinglan-ppt-download`。
3. 在仓库首页点击 **Add file → Upload files**。
4. 打开本文件夹 `09_GitHubPages静态下载页`，把里面的全部内容拖到上传区域：
   - `index.html`、`style.css`
   - `full.html`、`graduation.html`、`course.html`、`club.html`、`union.html`、`single.html`
   - `assets/` 文件夹
   - `downloads/` 文件夹
   上传后确认 `index.html` 位于仓库根目录，而不是多套一层文件夹。
5. 点击 **Commit changes** 提交。
6. 打开仓库 **Settings → Pages**：
   - Source 选择 **Deploy from a branch**
   - Branch 选择 `main`，目录选择 `/ (root)`
   - 点击 **Save**
7. 等待 1–3 分钟，页面上会出现网址：
   `https://你的GitHub用户名.github.io/qinglan-ppt-download/`
8. 用手机 4G/5G 网络测试：
   - 打开首页
   - 点开对应版本
   - 点击下载按钮，确认 ZIP 能完整下载并能解压

## 在闲鱼发货时的用法
- 如果买家买的是全套，就发送/选择：`https://你的GitHub用户名.github.io/qinglan-ppt-download/full.html`
- 买的是毕业答辩 3 套，就发送 `.../graduation.html`
- 买的是单套，就发送 `.../single.html`，并告诉买家下载对应风格
- 不要把 `index.html` 作为唯一链接给卖家页，直接给对应版本页面更合适
- 不建议把 GitHub 仓库地址公开写在闲鱼商品描述里，避免未付款用户直接进入

## 重要限制
- GitHub Pages 是公开静态托管，知道链接的人可以访问，无法做到真正的一次性提取码验证。
- 正式售卖如果发现链接被转发，或者需要下载记录、补发管理，应把动态后台迁移到稳定主机。
- GitHub Pages 在中国大陆部分网络下可能偶尔加载较慢；请用手机蜂窝网络实测。如果打不开，就需要换国内或香港的稳定托管。
