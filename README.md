# general-skills

个人通用 Skill 仓库（zzti-bsj），由 Hermes Agent `@skill-manager` 担任管理者：负责 skill 的收录、检索、更新与维护。

## 目录结构

```
skills/
  <skill-name>/
    SKILL.md          # 技能本体（含 frontmatter: name / description）
    references/…      # 可选：参考文档
    scripts/…         # 可选：脚本
INDEX.md              # 技能登记表（唯一事实来源，每次变更必须同步更新）
```

目录名必须与 `SKILL.md` frontmatter 里的 `name:` 完全一致。本布局兼容 Hermes 的 skill tap 机制：

```bash
# 把本仓库注册为 skill 来源（本机已执行）
hermes skills tap add zzti-bsj/general-skills

# 之后即可搜索 / 安装
hermes skills search <关键词>
hermes skills install zzti-bsj/general-skills/skills/<skill-name>
```

## 管理约定（@skill-manager 执行）

1. **新增**：skill 目录放入 `skills/<name>/`，frontmatter `name` 与目录名一致，并在 `INDEX.md` 登记一行。
2. **更新**：直接改对应目录内容，commit message 写明改了什么；若 description 变化，同步 `INDEX.md`。
3. **删除**：删目录 + 删登记行，commit 注明原因。
4. **检索**：优先查 `INDEX.md`，再看对应 `SKILL.md`。
5. **提交规范**：`add: <skill-name>` / `update: <skill-name> <改动摘要>` / `remove: <skill-name> <原因>`。

## 本机网络须知

这台机器直连 `github.com:443` 不通（SSL 超时），push/pull 需走本地代理：

```bash
git -c http.proxy=http://127.0.0.1:7897 fetch origin
```

本仓库已配置 repo 级 `http.proxy = http://127.0.0.1:7897`，clone/push 直接可用；代理偶发抖动（SSL_ERROR_SYSCALL）时**多试几次即可**（实测第 5 次成功）。`api.github.com` 直连可达，可用于免 clone 的读写校验。

**已知坑**：`raw.githubusercontent.com` 直连和走代理都不通，因此 `hermes skills install zzti-bsj/general-skills/...`（hub 会从 raw 域名拉文件）会卡死重试直至超时——在本机同步/更新 skill 一律走 git pull，不要用 hub install。`hermes skills inspect` 走 API 可正常预览。
