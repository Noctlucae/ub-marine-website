# U B Marine Electrical — 官网

- 正式网址：https://ubmarine.com.my/
- GitHub：https://github.com/Noctlucae/ub-marine-website
- Netlify 项目：thriving-puffpuff-cc23d6
- 发布分支：master。推送后由 Netlify 自动部署；额度不足、部署暂停或构建失败时，必须到后台确认，不能把 GitHub 推送成功当成上线成功。

## 文件

- `index.html`：中英双语官网、作品轮播、询价表、联络与导航。
- `privacy.html`：英文、马来文、中文隐私通知。
- `quote-thanks.html`：非 JavaScript 提交后的确认页，不参与搜索索引。
- `assets/`：现有公司照片及标志。
- `robots.txt` / `sitemap.xml`：搜索引擎抓取入口。
- `_redirects`：旧 Netlify 地址转向正式域名。
- `_headers`：既有响应安全头。

## 地址与联络

- 新厂／办公室：Lot 203, Block 5, Seduan Land District, 96000 Sibu, Sarawak, Malaysia。
- 新厂 Google Maps Place ID：`ChIJW9ESG5x59zERUG4FS0936yQ`。导航不固定起点，由访客在地图中选择。
- 旧厂／铁工车间：No. 28, Lorong 4, Jalan Ding Lik Kwong, Sungai Merah, 96000 Sibu, Sarawak。保留独立地图 `https://maps.app.goo.gl/bQZ2tp53v4z422Cp9`。
- 办公室电话：+60 16-886 9154。
- 主要联络邮箱：nsyit9@ubmarine.com.my；备用邮箱：ubest88@hotmail.com。
- 周一至周五 08:00–17:00，周六 08:00–16:30。

## 询价表

使用既有 Netlify Forms，表单名 `quote-request`，原有通知／转发设置不变。
启用 JavaScript 时，姓名、项目说明、询价同意为必填；电话／WhatsApp 与邮箱至少填一项。公司及服务类型选填。
未启用 JavaScript 时电话为必填。图纸、照片可展开选填，单个最多 5 MB，合计最多 7 MB。
提交失败保留输入；只有服务接受后才清空表单。

## 2026-12-18 优化

- 首页提供 WhatsApp 询价、表单及新厂导航。
- 600px 以下屏幕固定显示 WhatsApp、电话、导航，并为底部安全区域预留空间。点击导航先选择「新厂／办公室」或「旧厂／铁工车间」，选好后才打开对应地图；支持关闭、点外部及 Escape 返回。
- 简化询价，保留同意、隐私说明及现有上传限制。
- 公司域名邮箱为主要联络方式，Hotmail 保留为备用。
- 加入与可见公司资料一致的 LocalBusiness 结构化数据、robots.txt 与 sitemap.xml；不保证搜索排名。
- 入口照片、认证证书、项目案例资料按用户要求暂缓补充。现有作品照片和文字保留。

## 本地预览与发布检查

运行 `python3 -m http.server 5191 --bind 127.0.0.1`，打开 http://127.0.0.1:5191/。
静态预览服务器不处理询价 POST；可以验证失败提示和输入保留，不能用它证明生产收信成功。
发布前检查 `git diff --check`、脚本语法、中英切换、320/390px 手机布局、联系人菜单及电话／邮箱验证。
发布后核对正式域名 HTML、导航目的地、询价字段、隐私页地址、robots.txt 和 sitemap.xml，再记录成功状态。
