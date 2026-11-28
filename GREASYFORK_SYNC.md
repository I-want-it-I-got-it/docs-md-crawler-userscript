# GreasyFork 自动同步

已添加 GitHub Actions workflow：`.github/workflows/greasyfork-sync.yml`

**触发条件：**
- Push 到 `main` 分支
- 仅当 `docs-md-crawler.user.js` 文件变更时
- 且 `// @version` 版本号发生变化时

**你需要做的配置（一次性）：**

### 1. GreasyFork 端
1. 打开你的脚本编辑页 → 找到 **同步设置**（Syncing）
2. 设置同步源 URL 为：
   ```
   https://raw.githubusercontent.com/I-want-it-I-got-it/docs-md-crawler-userscript/main/docs-md-crawler.user.js
   ```
3. 到 **用户页面 → Set up webhook**，生成一个 webhook secret
4. 记下生成的 **webhook payload URL** 和 **secret**

### 2. GitHub 端
仓库 → Settings → Secrets and variables → Actions → New repository secret，添加两个：

| Secret 名称 | 值 |
|---|---|
| `GREASYFORK_WEBHOOK_URL` | GreasyFork 生成的 webhook payload URL |
| `GREASYFORK_WEBHOOK_SECRET` | GreasyFork 生成的 secret |

### 3. 后续发布流程
1. 修改脚本时，**递增 `// @version`**（如 0.3.0 → 0.3.1）
2. Commit & Push 到 `main`
3. GitHub Actions 自动检测到版本号变化 → 调用 GreasyFork webhook → GreasyFork 拉取最新脚本

**注意：**
- 如果只改代码不改版本号，workflow 会跳过（GreasyFork 不会识别为更新）
- 当前脚本版本：`0.3.0`
- 配置 secrets 后，下次改版本号 push 即会自动同步
