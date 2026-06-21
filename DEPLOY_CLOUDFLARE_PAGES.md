# GitHub + Cloudflare Pages 发布步骤

## 方案 A：推荐，Cloudflare Pages 连接 GitHub 仓库

### 1. 本地生成 Quartz 5 项目

macOS / Linux：

```bash
cd STM32F103RCT6_Quartz5_CFPages_发布包
bash scripts/bootstrap-quartz5.sh
```

Windows PowerShell：

```powershell
cd STM32F103RCT6_Quartz5_CFPages_发布包
powershell -ExecutionPolicy Bypass -File scripts/bootstrap-quartz5.ps1
```

生成目录：

```text
../stm32f103rct6-quartz-site
```

### 2. 本地预览

```bash
cd ../stm32f103rct6-quartz-site
npm i
npx quartz plugin install --from-config
npx quartz build --serve
```

浏览器打开：

```text
http://localhost:8080
```

### 3. 修改 Quartz 配置

打开：

```text
quartz.config.yaml
```

至少检查：

```yaml
configuration:
  pageTitle: "STM32F103RCT6 从基础功能到机器人综合应用"
  baseUrl: "你的域名或 pages.dev 域名"
```

如果暂时没有自定义域名，可以等 Cloudflare 生成 `*.pages.dev` 后再回来修改 `baseUrl`。

### 4. 推送到 GitHub

如果已经有空仓库：

```bash
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git branch -M v5
git add .
git commit -m "publish stm32f103rct6 quartz site"
git push -u origin v5
```

如果你喜欢 `main` 分支也可以，但 Cloudflare Pages 的生产分支要对应改成 `main`。

### 5. Cloudflare Pages 设置

进入 Cloudflare Dashboard：

```text
Workers & Pages → Create application → Pages → Connect to Git
```

选择 GitHub 仓库后，构建配置填写：

```text
Production branch: v5
Framework preset: None
Build command: npx quartz plugin install && npx quartz build
Build output directory: public
Root directory: 留空
```

如果需要完整 Git 历史时间戳，可以把 Build command 改为：

```text
git fetch --unshallow && npx quartz plugin install && npx quartz build
```

### 6. 发布后

Cloudflare 会生成：

```text
https://<项目名>.pages.dev
```

拿到这个地址后，建议回到 `quartz.config.yaml` 把 `baseUrl` 改成不带协议的域名，例如：

```yaml
baseUrl: "stm32f103rct6.pages.dev"
```

然后重新提交推送，触发 Cloudflare Pages 自动部署。

---

## 方案 B：GitHub Actions + Wrangler Direct Upload

这个方案适合不想让 Cloudflare 直接绑定 GitHub 仓库的情况。  
配置更复杂，需要 Cloudflare API Token 和 Account ID。

使用方法：

1. 把 `optional-github-actions/deploy-cloudflare-pages.yml` 复制到仓库的 `.github/workflows/deploy-cloudflare-pages.yml`
2. 在 GitHub 仓库 Secrets 中添加：
   - `CLOUDFLARE_ACCOUNT_ID`
   - `CLOUDFLARE_API_TOKEN`
3. 修改 workflow 里的 Pages 项目名。
4. Push 后由 GitHub Actions 构建并上传到 Cloudflare Pages。

---

## 常见错误

### Cloudflare 构建失败：Node 版本过低

Quartz 5 要求较新的 Node 版本。可在 Cloudflare Pages 环境变量中添加：

```text
NODE_VERSION = 22
```

### 首页 404

确保存在：

```text
content/index.md
```

本发布包已经自动准备了该文件。

### 搜索、RSS、站点地图异常

检查 `quartz.config.yaml` 的：

```yaml
baseUrl
```

应当是最终站点域名，不带 `https://`。

### Obsidian 双链不跳转

检查目标笔记文件名是否唯一。  
如果多个文件重名，建议改成唯一文件名。
