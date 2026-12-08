---
name: aigc-wsl-git-workflow
description: >-
  维护此技能、共用命令清单或 AIGC 推送流程图时同步其私有 GitHub 仓库。在 loopbranch/aigc 中修改代码或进行部署验证前选择并复用 WSL 开发工作树，也用于说明或执行提交、Sumi 提交检查和推送门禁、创建或更新 PR、发布及回读 Sumi 报告。适用于 Windows Codex 和 WSL 2。其他仓库使用其自己的流程。
---

# AIGC 提交、推送和 PR

新会话接到 AIGC 代码修改或部署验证任务时，先从磁盘读取命令清单，再进入固定 WSL 工作树。提交、推送和 PR 任务也读取同一清单。两个路径指向同一份文件。

- Windows：D:/Code/LoopBranch Lab/AIGC-WSL-提交推送与PR检查清单.md
- Ubuntu WSL：/mnt/d/Code/LoopBranch Lab/AIGC-WSL-提交推送与PR检查清单.md

技能仓库内也可直接查看[共用命令清单](AIGC-WSL-提交推送与PR检查清单.md)和[推送流程图](aigc-push-workflow.png)。推送流程图供排期和说明时参考。Windows 文件位于 D:/Code/LoopBranch Lab/aigc-push-workflow.png，WSL 通过 /mnt/d/Code/LoopBranch Lab/aigc-push-workflow.png 访问同一份图片。流程图更新时覆盖此文件，沿用固定文件名。实际检查以命令清单和当前仓库规则为准。

先核对实际工作树、目标基准和生效的 AGENTS.md。按清单第 1 节选定工作树，在 WSL 直接复用现有依赖，缺少锁文件所需依赖才执行 `pnpm install --frozen-lockfile --prefer-offline`。只改代码或部署验证时先保留当前任务分支或使用游离 HEAD，等用户明确要求提交或推送后再按清单第 2 节决定是否建分支。清单提供命令和检查阶段，当前目标分支的仓库规则、Sumi 配置和本次简报决定实际执行范围。清单若无法读取，按当前仓库规则继续，并说明参考文件不可用。

仅执行用户本次授权的动作。说明流程或查看状态时保持只读。执行提交、推送或 PR 时核验实际环境的 Git 署名，保留 Git 钩子与 PR head 报告回读。使用 WSL 时优先在已有且合适的 Linux 工作树中执行，保留用户现有改动。

## 推送阻断与接手

- 先定位实际卡点。分别核对工作区 `runtime`、评审票据、`gate --preflight`、正式 `pre-push`、GitHub 分支和 PR 报告。查看其他会话时，以最新日志与本轮回执为准，并用远端 head 核实是否已推送。PR 的可合并状态、评审发现和本地门禁进度分别报告。估时用本轮已完成步骤与同范围实跑耗时，单列正式门禁需要临时检出时的额外时间。
- `resume` 提示「运行输入或环境已变化」时，核对原运行和当前的 HEAD、比较基准、源码快照、计划及执行环境。仅凭通用提示无法定位哪项变化时，记录原因未定位，按简报原样重跑对应档位与基准。区分整轮续接、逐文件测试复用和正式门禁复用。重开 `runtime` 仍可能复用符合条件的测试和评审。新回执通过后走预检，由 Sumi 判断能否供 `pre-push` 与 `pr-report` 复用。
- 评审票据由宿主按实际项目目录和独立上下文接收。按实际 WSL 工作树的 `.agents/skills/sumi-push/SKILL.md` 与本轮派发动作选择入口。若 Windows 沙箱拒绝 WSL，或宿主无法在该目录启动评审，先核对拒绝发生在哪一层，再按权限和简报选获准的执行入口。已有票据先核对接受状态与接手方式，避免重复派发。
- 在已授权的交付范围内，定位首个可复现的失败，按当前 `control/rules/development.md` 和 `control/rules/testing.md` 处理评审复核、真实回归、基准失败或环境故障，再复跑受影响检查。到达简报的人为决策停点或修复超出任务范围时，报告证据和卡点并等待决策。
- 涉及浏览器验收时，把证据绑定到实际构建或提交，分别记录真实接口、受控浏览器响应和已执行的 BDD。受影响 BDD 清单只代表选测。复用验收脚本前核对本轮断言，脚本同样打印 `OK` 时仍要确认测到了当前修复。

## 维护技能和配套资料

- 维护源是 WSL 的 `/home/loopbranch/loopbranch-lab/aigc-wsl-git-workflow`，远端是私有仓库 `zzw2356655794/aigc-wsl-git-workflow` 的 `main`。Windows 与 WSL 安装目录共用仓库根目录的 `SKILL.md` 版本。命令清单和流程图的本机发布位置见上文。
- 修改技能副本、命令清单或流程图时，在同一次维护任务内核对已安装副本、工作树和远端。先保留并比较已有差异，干净时用 `git pull --ff-only origin main` 同步维护仓。合并本次有意变更到仓库对应文件，校验 Markdown 链接和修改过的资料。发现本机副本与仓库分别改过时先核对差异再更新。
- 按本机 Git 署名规则在此仓库核验、提交、复核署名并正常推送。回读远端 `main` 和本次改动文件后，把已发布版本同步到 Windows 和 WSL 的相应路径，再核对哈希一致。推送失败时保留本地改动和提交，报告具体卡点。此同步授权限于技能及配套资料仓库。
