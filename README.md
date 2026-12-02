# Codex 全局规则

本仓库的 [AGENTS.md](AGENTS.md) 保存多个项目共用的 Codex 规则。以下命令适用于 Windows PowerShell。

## 首次安装

先进入准备存放仓库的目录，再克隆仓库。已有本地仓库时，直接进入仓库根目录即可。

```powershell
git clone https://github.com/Ywvan/code-agents.git
Set-Location code-agents
```

在仓库根目录运行以下命令。默认安装位置是 `$HOME\.codex\AGENTS.md`，设置了 `CODEX_HOME` 时使用该目录。复制会覆盖已有的本机规则，如需保留本机改动，请先备份或合并。

```powershell
$rulesDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$rulesFile = Join-Path $rulesDir 'AGENTS.md'
New-Item -ItemType Directory -Path $rulesDir -Force | Out-Null
Copy-Item -LiteralPath .\AGENTS.md -Destination $rulesFile
```

复制后，新开一个 Codex 会话即可加载规则。

## 后续同步

以下命令均在仓库根目录的 `main` 分支执行。新开 PowerShell 窗口后，先重新运行上面定义 `$rulesDir` 和 `$rulesFile` 的两行命令。

**本机改完，推送到 GitHub。** 将本机文件复制回仓库，核对暂存差异后提交，再同步远端并推送。

```powershell
Copy-Item -LiteralPath $rulesFile -Destination .\AGENTS.md
git add -- AGENTS.md
git diff --cached -- AGENTS.md
git commit --only -m '更新 Codex 全局规则' -- AGENTS.md
git pull --rebase origin main
git push origin main
```

如果拉取时出现冲突，合并双方规则并完成 rebase 后再推送。若拉取合入了其他人的规则改动，推送后按下方步骤将最终版本应用到本机。

**GitHub 更新后，应用到本机。** 先确认本机需要保留的改动已同步，再拉取并覆盖本机文件。

```powershell
git pull --ff-only origin main
if ($LASTEXITCODE -eq 0) { Copy-Item -LiteralPath .\AGENTS.md -Destination $rulesFile }
```
