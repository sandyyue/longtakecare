# 长护险政策查询

纯前端展示站：数据来自 `public/data/policies.json`，可配合飞书多维表格导出后转换为此格式。

## 本地开发

```bash
npm install
npm run dev
```

## 构建

```bash
npm run build
```

构建后会将 `dist/index.html` 复制为 `dist/404.html`，便于 GitHub Pages 下刷新深链可用。

## 部署到 GitHub Pages

1. 仓库 **Settings → Pages**：Source 选 **GitHub Actions**。
2. 将默认分支设为 `main`（或修改 workflow 里分支名）。
3. 推送后由 `.github/workflows/pages.yml` 自动构建部署。
4. 访问地址一般为：`https://<用户名>.github.io/<仓库名>/`

若本地构建预览生产效果，请带与线上一致的 `base`：

```bash
VITE_BASE=/你的仓库名/ npm run build && npm run preview
```

## 数据维护

编辑 `public/data/policies.json`。字段说明见 `src/types/policy.ts`。上线前请替换示例为经核对的官方公开信息，并保留 `source_url` 与 `updated_at`。

## 协议

MIT
