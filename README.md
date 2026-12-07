# Obsidian 知识库与 Antigravity 规则库

本仓库用于统一管理个人开发文档、笔记以及 Antigravity 全局前端开发规则，支持 Windows 与 macOS 跨设备 Git 同步。

## 目录结构

- `rules/`：Antigravity 全局规则（如 `frontend-dev.md`、`work-log.md`）
- `docs/`：技术文档、方案设计、架构与学习笔记
- `daily/`：按项目名分目录的每日工作日志（`daily/<项目名>/YYYY-MM-DD.md`，仅本地保存，不提交 Git）

## 1. 在 Obsidian 中打开

1. 启动 `E:\obsidian\Obsidian.exe`（macOS 启动 Obsidian 应用）。
2. 选择 **打开本地仓库（Open folder as vault）**，选中本仓库目录（Windows：`E:\obsidian-vault`；macOS：克隆后的目录如 `~/obsidian-vault`）。

## 2. 接入 Antigravity 自动加载规则

通过目录联接/软链接让 Antigravity 自动读取本仓库中的 `rules/`，无需复制文件：

- **Windows（PowerShell）**：
  ```powershell
  New-Item -ItemType Junction -Path "$env:USERPROFILE\.gemini\config\rules" -Target "E:\obsidian-vault\rules"
  ```
- **macOS（Terminal）**：
  ```bash
  mkdir -p ~/.gemini/config
  ln -s ~/obsidian-vault/rules ~/.gemini/config/rules
  ```

## 3. 日常同步

```bash
git pull
git add .
git commit -m "docs: update notes"
git push
```

> 也可以在 Obsidian 社区插件中安装 **Git**（原 Obsidian Git）实现定时自动拉取与推送。
