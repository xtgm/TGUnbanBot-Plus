# AGENTS.md

## 交付规则（永久生效）

1. **改动完成且验证通过后，直接推 GitHub，不用问。**
   - 远端：`origin` = `https://github.com/xtgm/TGUnbanBot-Plus.git`，分支 `main`
   - 流程：`git add <改动文件>` → `git commit` → `git push origin main` → `git ls-remote origin main` 核对远端 HEAD 与本地一致
   - 只暂存本次真正改动的文件，不 `git add -A`，不提交调试残留（`_*.py`、`_*.txt`、`_analysis/`、`_dbstat.json` 之类）

2. **改动范围只限用户点名的问题。** 用户没提的地方不动。

3. **部署 Cloudflare 之前必须问。** 推送 GitHub ≠ 部署线上。

4. 交付时给「文件:行号」清单，测试跑完给通过/失败数，失败必须与改前基线逐项比对。
