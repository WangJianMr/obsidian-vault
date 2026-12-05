# Mac 端同步 Obsidian 知识库与 Antigravity 规则教程

> 本教程用于将 Windows 端已建立的 GitHub 私有仓库与 Mac 电脑同步，实现 **Obsidian 文档** 与 **Antigravity 全局开发规则** 的双端一致，并支持把 Mac 上已有的旧规则无损合并进来。

- **GitHub 私有仓库**：`https://github.com/WangJianMr/obsidian-vault`
- **克隆地址（HTTPS）**：`https://github.com/WangJianMr/obsidian-vault.git`
- **Mac 推荐存放路径**：`~/obsidian-vault`

---

## 第一步：将仓库克隆到 Mac

打开 Mac 的 **终端（Terminal）**，执行：

```bash
git clone https://github.com/WangJianMr/obsidian-vault.git ~/obsidian-vault
```

如果是私有仓库且本机尚未登录 GitHub：
- 终端可能会提示通过浏览器、GitHub CLI 或输入 **Personal Access Token（PAT）** 鉴权；如果配置过 SSH Key，也可以改用 `git@github.com:WangJianMr/obsidian-vault.git`。

接着进入仓库目录并配置本地 Git 提交者信息（如尚未设置全局 `user.name` / `user.email`）：

```bash
cd ~/obsidian-vault
git config user.name "WangJianMr"
git config user.email "WangJianMr@users.noreply.github.com"
```

---

## 第二步：检查并合并 Mac 上原有的 Antigravity 规则

> **重要**：一定要在建立软链接（第三步）**之前**先检查并迁移旧规则！如果 `~/.gemini/config/rules` 已经存在，直接建软链接会导致链接嵌套或遗漏旧规则。

在 Mac 终端执行以下命令查看现有规则位置：

```bash
ls -la ~/.gemini ~/.gemini/config ~/.gemini/config/rules 2>/dev/null
```

根据输出结果按对应情况处理：

### 情况 A：Mac 原来有 `~/.gemini/config/rules/*.md`

1. 将旧规则复制进仓库的 `rules/` 目录（`-n` 参数防止覆盖同名文件；如有同名文件请先手动改名或合并内容）：
   ```bash
   cp -n ~/.gemini/config/rules/*.md ~/obsidian-vault/rules/
   ```
2. 将原来的 `rules` 目录改名备份（为第三步腾出位置）：
   ```bash
   mv ~/.gemini/config/rules ~/.gemini/config/rules.bak
   ```

### 情况 B：Mac 原来用的是单文件 `~/.gemini/GEMINI.md` 或 `AGENTS.md`（或 `~/.gemini/config/` 下的同名文件）

1. 打开该文件查看内容，选择以下任一方式迁移：
   - **合并进通用规则**：将内容补充到 `~/obsidian-vault/rules/frontend-dev.md`（如放进第 8 节「持续沉淀记录」或对应章节）。
   - **单独保存为新规则文件**：将其保存为 `~/obsidian-vault/rules/mac-rules.md`，并务必在文件**最顶部**加上 YAML 头部（否则 `rules/` 目录下的文件不会被 Antigravity 加载）：
     ```markdown
     ---
     trigger: always_on
     description: "从 Mac 迁移的个人全局规则"
     ---
     ```
2. 迁移完成后，将旧的单文件改名备份，避免和 `rules/` 里的内容重复加载：
   ```bash
   # 根据实际存在的文件执行对应命令
   [ -f ~/.gemini/GEMINI.md ] && mv ~/.gemini/GEMINI.md ~/.gemini/GEMINI.md.bak
   [ -f ~/.gemini/AGENTS.md ] && mv ~/.gemini/AGENTS.md ~/.gemini/AGENTS.md.bak
   [ -f ~/.gemini/config/GEMINI.md ] && mv ~/.gemini/config/GEMINI.md ~/.gemini/config/GEMINI.md.bak
   [ -f ~/.gemini/config/AGENTS.md ] && mv ~/.gemini/config/AGENTS.md ~/.gemini/config/AGENTS.md.bak
   ```

### 情况 C：Mac 上还没有任何旧规则

无需备份或迁移，直接进入第三步。

> **跨平台路径提醒**：检查迁移过来的规则内容，如果里面写了 Mac 绝对路径（例如 `/Users/你的用户名/...`），建议顺手改成 `~/` 开头或相对路径，这样在 Windows 和 Mac 上都能通用。

---

## 第三步：建立软链接，让 Antigravity 自动加载规则

执行以下两条命令，将仓库里的 `rules/` 目录软链接到 Antigravity 的全局规则目录：

```bash
mkdir -p ~/.gemini/config
ln -s ~/obsidian-vault/rules ~/.gemini/config/rules
```

验证软链接是否建立成功：

```bash
ls -la ~/.gemini/config/rules
```

看到类似 `~/.gemini/config/rules -> /Users/<你的用户名>/obsidian-vault/rules` 的指向，且能列出 `frontend-dev.md` 即表示成功。

然后打开 Mac 上的 **Antigravity**：
- 进入左侧栏 **Customizations → Installed → 展开 Skills & Rules → 筛选 Rules**，确认能看到 `frontend-dev.md`（以及你合并进来的规则）。

---

## 第四步：推送合并后的规则（仅情况 A / B 需要）

如果第二步合并了 Mac 原有规则，在 Mac 终端提交并推回 GitHub：

```bash
cd ~/obsidian-vault
git status
git add .
git commit -m "docs: merge existing mac rules"
git push
```

回到 Windows 电脑后，在 PowerShell 中拉取最新规则即可立即生效：

```powershell
git -C "E:\obsidian-vault" pull
```

---

## 第五步：在 Mac 的 Obsidian 中打开知识库

1. 打开 Mac 上的 **Obsidian**。
2. 点击 **打开本地仓库（Open folder as vault）** → **打开（Open）**。
3. 在文件选择框按 `Cmd + Shift + G`，输入 `~/obsidian-vault` 并回车确认。
4. 打开后即可看到 `README.md`、`rules/frontend-dev.md`、`docs/`、`daily/`。

> **注意**：在 Obsidian 里查看或编辑 `rules/*.md` 时，文件顶部会显示 `trigger`、`description` 等**文档属性（Properties）**，请保留不要删除，这是 Antigravity 识别规则的必需配置。

---

## 第六步（可选）：安装 Obsidian Git 插件实现自动同步

如果不想每次手动在终端敲 `git pull` / `git push`：

1. 在 Obsidian 打开 **设置（Settings）→ 第三方插件（Community plugins）**，关闭安全模式。
2. 点击 **浏览（Browse）**，搜索 **`Git`**（原名 Obsidian Git），安装并启用。
3. 在插件设置中开启：
   - **Auto pull on startup**（启动 Obsidian 时自动拉取）
   - **Auto commit-and-sync interval**（例如每 10 分钟自动提交并推送）

---

## 附：日常同步速查与常见问题

### 日常手动同步命令
```bash
# 1. 开始写文档或写代码前先拉取最新内容
cd ~/obsidian-vault && git pull

# 2. 修改文档或规则后提交推送
cd ~/obsidian-vault
git add .
git commit -m "docs: update notes"
git push
```

### 常见问题排查
- **不小心把软链接建到了已有目录里面**（出现 `~/.gemini/config/rules/rules`）：
  ```bash
  rm ~/.gemini/config/rules/rules
  mv ~/.gemini/config/rules ~/.gemini/config/rules.bak
  ln -s ~/obsidian-vault/rules ~/.gemini/config/rules
  ```
- **新加的规则文件在 Antigravity 里没出现**：
  检查文件是否直接放在 `rules/` 根目录（不支持多级子目录自动扫描），且文件第一行必须是以 `---` 开头的 YAML frontmatter（包含 `trigger:`）。
