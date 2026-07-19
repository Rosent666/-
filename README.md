# 深圳恒科空调维修服务有限公司 — 展示网站

## 零成本部署方案

### 方案一：GitHub Pages（推荐）

1. 在 GitHub 上创建一个新仓库（例如 `hengke-ac-site`）
2. 将 `hengke-ac-site/` 文件夹中的所有文件上传到该仓库
3. 进入仓库 Settings → Pages → 选择 `main` 分支，根目录 `/` → Save
4. 等待 1-2 分钟，你的网站将在 `https://你的用户名.github.io/hengke-ac-site/` 上线

### 方案二：Vercel（更简单）

1. 访问 https://vercel.com 并注册（可用 GitHub 账号登录）
2. 点击 "Add New" → "Project"
3. 导入包含本项目的仓库
4. 框架选择 "Other"，点击 Deploy
5. 几分钟后即可获得一个免费的 `.vercel.app` 域名

### 方案三：Netlify

1. 访问 https://netlify.com 并注册
2. 拖拽 `index.html` 文件到 Netlify 的部署区域
3. 自动生成免费域名

## 自定义域名说明

该网站仅包含一个 `index.html` 文件，所有样式和脚本都在一个文件中。

如需修改联系方式：
- 打开 `index.html`
- 搜索 `135-3778-0759` 替换为真实电话
- 搜索 `深圳市罗湖区东湖街道新平村105号101` 替换为真实地址
- 地图 iframe 可替换为真实的高德/百度地图嵌入链接
