# AIGC 在 WSL 中的提交、推送与 PR 清单

适用于直接克隆 `loopbranch/aigc` 并向 `origin` 推送任务分支。按顺序在同一个 Ubuntu 24.04 / WSL 2 Bash 会话里逐段执行。命令、钩子或必跑步骤失败时先停在该阶段，按 Sumi 简报处理。目标分支的 `AGENTS.md`、仓库规则和 Sumi 配置决定本次实际要求。

[推送流程图（含预估耗时）](aigc-push-workflow.png)

| 阶段 | 必跑 | 按条件执行 |
| --- | --- | --- |
| 准备 | 改代码前读取本清单，确认固定 WSL 工作树、当前 HEAD 和目标基准，保留现场改动 | 新任务同步主干，缺依赖时补齐，按项目要求核对 Sumi 接线 |
| 开发 | 默认 `delta` 检查 | 核心流程定向 BDD；按路径和影响范围触发 SQL、OpenSpec、样式、工具自测等检查 |
| 提交 | 暂存差异、核验署名、通过 `pre-commit`、复查实际提交 | 适用暂存文件由 lint-staged 自动修复并重新暂存 |
| 推送 | 核对基准和拟推送提交，完成 `runtime` 与适用评审，预检后正常推送 | 简报提出阻断时按规则独立复核；正式门禁由 Sumi 决定复用回执或临时检出 |
| PR | 创建或更新 PR，保存正文，发布并回读当前 head 的 Sumi 报告，查看远端检查 | PR head 更新后重新发布报告；远端必需检查由目标分支决定 |
| 合并、发布 | 执行项目规定的 `full` | 发布按发布流程使用 `--all` |

## 1. 进入固定工作树

新会话改代码前先读本清单，从 Windows 进入 WSL，在选定的固定工作树里改代码、运行仓库检查和使用项目依赖。

```powershell
wsl -d Ubuntu-24.04 -u loopbranch
```

日常开发复用两个长期 WSL 工作树。新开 Codex 会话也按任务是否并行选择工作树。

| 用途 | WSL 工作树 | 使用条件 |
| --- | --- | --- |
| **默认开发** | `/home/loopbranch/loopbranch-lab/aigc/.worktrees/aigc-dev-primary` | 单任务开发、检查、提交和推送都在这里完成，下一项任务可继续复用 |
| **并行开发** | `/home/loopbranch/loopbranch-lab/aigc/.worktrees/aigc-dev-parallel` | 主工作树已被另一项任务占用，而且确实要在另一个会话同时改代码或推进提交推送时使用 |

### 选目录并核对占用

优先确认上一个会话是否仍在改代码、跑检查或推送。Git 状态干净只代表没有文件改动，工作树仍可能正在使用。每个工作树同时只交给一项会写入的任务。如果两边都在使用，新会话先做只读排查或等待空出的工作树。

选定目录后，在同一个 WSL Bash 会话中执行下列命令。使用并行工作树时，将 `repo_dir` 改为注释里的路径再执行 `cd`。

```bash
export PATH="$HOME/.local/bin:$HOME/.local/lib/node22/bin:$PATH"
workspace_root="$HOME/loopbranch-lab/aigc/.worktrees"
repo_dir="$workspace_root/aigc-dev-primary"
# repo_dir="$workspace_root/aigc-dev-parallel"

cd -- "$repo_dir" &&
  git rev-parse --show-toplevel &&
  git worktree list &&
  git status --short --branch &&
  node --version &&
  pnpm --version
```

核对仓库根路径和当前 HEAD。检查暂存、未暂存及未跟踪文件，保留其他任务的现场。续做原任务时继续在原工作树和原分支或原游离 HEAD 上操作。新任务选用空闲且干净的工作树，按第 2 节同步目标基准。只改代码或部署验证时先保留现有任务分支，或在确认的基准上使用游离 HEAD。用户明确要求提交或推送后，再按第 2 节判断是否要建本地任务分支。

### 复用依赖和服务

两边共用 Git 对象、远端跟踪引用、WSL 工具和 pnpm store。各自保留工作区文件、暂存区、`node_modules`、测试缓存和任务分支。优先使用当前工作树已装好的依赖。确认缺少锁文件要求的依赖后，按第 2 节补齐。Sumi 推送门禁的临时检出仍按正常流程由 Sumi 管理。

并行启动开发服务时，各自使用不同的本地端口。复用测试 PostgreSQL、Redis Cluster 或对象存储时，分别隔离临时数据库、Redis 键前缀和对象前缀，按测试夹具规则清理。固定的 49988 部署同一时间只交给一个会话。

### 交接与再次使用

交付后在原工作树用 `git status --short --branch` 确认还有没有待处理的内容，再让下一项任务接手。关闭会话不会自动清理工作树。保留工作树和已安装的依赖，未交付的改动留在原处，等原任务继续处理。

### 开始检查前确认远端和认证

在同一个 WSL Bash 会话中核对 `origin` 的拉取和推送地址，确认都指向本次授权的仓库。下面以直连 `loopbranch/aigc` 为例。Fork 工作流按仓库规则分别确认中心仓和个人推送远程。

```bash
git remote get-url origin &&
  git remote get-url --push origin
GIT_TERMINAL_PROMPT=0 git ls-remote --exit-code origin refs/heads/main
```

`ls-remote` 成功表示该远端可读取，实际写入仍由远端权限和保护规则决定。需要提交推送并交付 PR 时，在耗时检查前确认 `gh` 在 `PATH` 上、登录有效、实际账号和目标仓库符合本次授权。Sumi 使用的默认仓库也应与 PR 目标仓库一致。

```bash
command -v gh &&
  gh auth status --hostname github.com &&
  gh api user --jq .login &&
  gh repo view --json nameWithOwner,viewerPermission
```

直连工作流的 `nameWithOwner` 应为 `loopbranch/aigc`。若 Git 认证失败、`gh` 不可用或未登录、仓库或账号不符，先确认实际配置和可用权限，再继续相关交付步骤。仅授权查看或改代码时，认证状态用于说明后续交付条件，登录或更改远端配置按当前授权处理。

## 2. 新任务同步基准

新任务开始时同步 `origin/main`，PR 目标是其他分支时同时同步该目标。日常看到 `main` 有新提交时继续当前任务，推送前再按 Sumi 规则核对基准。已同步的远端引用可用于确认新任务的基准，本地 `main` 可以留在使用它的工作树。

以下命令适用于 WSL Git 已具备远程认证的情况。若拉取要求认证，可先通过已认证的 Windows Git 同步同一远程引用，再在 WSL 导入该引用。恢复拉取前暂停，基准未确认时先保留工作树。续做任务也要设置本段的目标分支变量，保留已有任务分支即可。

```bash
read -r -p '目标分支 [main]: ' base_branch
base_branch=${base_branch:-main}
base_ref="refs/remotes/origin/$base_branch"
refs_to_fetch=(main)
if [[ "$base_branch" != main ]]; then refs_to_fetch+=("$base_branch"); fi
git fetch origin "${refs_to_fetch[@]}" &&
  git log -1 --oneline "$base_ref"
```

新任务完成基准核对后，只在工作树空闲且干净时切换到目标基准。只改代码、部署或验证时，在现有适用的任务分支或游离 HEAD 上工作。需要把空闲工作树切到已核对的目标基准时，可以执行下面的命令。

```bash
git switch --detach "$base_ref"
```

### 用户要求提交或推送时才按需建分支

已有当前任务的分支时继续使用。需要新建本地任务分支时，先核对当前 HEAD、目标基准和差异，确认本次改动从正确的提交开始。已有本次未提交改动时，从当前 HEAD 建分支，保留暂存、未暂存和未跟踪文件。基准变化需要同步时，按仓库和 Sumi 要求处理，并保护已有改动。两个工作树不能同时签出同一个本地分支。续做时若该分支已在另一处签出，回到原工作树。

确认需要从当前 HEAD 建分支后，输入项目允许的任务分支名。

```bash
read -r -p '新建任务分支（例如 codex/fix/home-sample-check）: ' task_branch
if [[ -n "$task_branch" && "$task_branch" != "$base_branch" && "$task_branch" != main ]]; then
  git switch -c "$task_branch"
else
  printf '%s\n' '请先核对任务分支名，当前未切换。'
fi
```

### 仅在缺依赖时补齐

改代码或验证前，在选定的 WSL 工作树核对现有依赖与当前锁文件是否匹配。匹配就直接复用。锁文件变化时先判断是否缺少所需版本，确认缺失后才安装，优先复用现有 pnpm store。接线未送达或有疑问时按项目要求运行 `doctor`。

```bash
# 仅在缺少锁文件所需依赖时执行
pnpm install --frozen-lockfile --prefer-offline

# 仅在项目要求核对 Sumi 接线时执行
node ./node_modules/@fantasticit/sumi/dist/bin.js doctor
```

## 3. 修改后跑开发检查

日常开发检查、提交和推送只同步 AIGC 的目标基准，复用已有 WSL 工作树、与锁文件匹配的依赖和 pnpm 缓存。日常门禁无需重复拉取或部署 xclaw、模板服务。定向 BDD 默认使用 AIGC 仓库自带的 `xclaw-stub` 和 `template-stub`，在当前工作树的隔离开发栈中验证。只有任务明确需要 49988 的构建验收或真实跨仓联调时，才按验收范围构建、部署并核对涉及的服务版本。

改动前按仓库要求读取开发约束、调用 Sumi 项目主题并确认适用的 UX 或 OpenSpec。涉及 SQL 时遵循 SQL 治理和本次授权。

修改完成后必跑默认 `delta`。它按改动执行适用的格式、ESLint、CodeCheck、受影响包的类型和 Vitest、样式与令牌、规格和治理检查。实际覆盖范围以简报为准。

选测范围明显变大时，先对照本轮合并基准、实际文件差异和 Sumi 的选测清单（有回执时查看 `aigc/vitest-affected/selection.json`）。区分本次必要的共享契约或服务端改动与误带的差异。验收和排期分别记录选中文件数、实际执行数和复用数，按真实影响确定范围。

```bash
node ./node_modules/@fantasticit/sumi/dist/bin.js run check
```

涉及核心流程时，在可用的本地开发栈上执行简报列出的定向 BDD。`delta` 和 `runtime` 的 BDD 选测只给出场景和命令，实际执行结果单独记录。下列命令适用于项目的通用入口。

```bash
pnpm test:bdd:affected
```

### WSL 检查并发和内存

两棵工作树共用 WSL 的内存。同一时间只启动一轮 AIGC Sumi 或独立 Vitest 检查。这也适用于定向复跑和会触发检查的推送门禁。超时、中断或失败后，先确认上一轮的 Sumi、Vitest 和派生 worker 都已退出，再开始复跑。父进程退出后也要核对是否留有孤立的 worker。依据上一轮的进程组、命令和工作树识别残留，只清理确认属于该轮的测试进程。

WSL 里运行测试优先设为单 worker。仓库入口使用 `AIGC_VITEST_MAX_WORKERS=1`，直接调用 Vitest 时用 `--maxWorkers=1`。临时目录里的测试夹具另行核对是否继承限制。优先把检查父进程及其子进程放在独立 cgroup 中设置内存上限，例如使用 `systemd-run --user` 的 `MemoryHigh` 和 `MemoryMax`。按当时可用内存为 49988 和公网预览留出余量。发现内存或 swap 吃紧、预览健康检查超时时，先暂停本轮检查并确认预览恢复，再复跑。

## 4. 暂存、核验署名、提交

先按第 2 节确认当前已在适用的任务分支。只暂存本次文件，检查包括已暂存内容在内的完整差异。下面的交互命令逐行接收路径，空行结束。

```bash
stage_task_files() {
  local changed_path
  while IFS= read -r -p '暂存路径（空行结束）: ' changed_path &&
        [[ -n "$changed_path" ]]; do
    git add -- "$changed_path" || return 1
  done
}

stage_task_files &&
  git diff --cached --check &&
  git diff --cached
```

在实际创建提交的工作树和环境中检查 Author 及 Committer。以下校验针对本机新写改动与新建合并提交，仅输出核对结果。凡会创建提交的 merge、cherry-pick、rebase 或 amend，执行前也要按核验规则确认身份。移植他人已有提交时，验证新 Committer 并保留经核实的原 Author。

```bash
verify_git_identity() {
  local field identity
  for field in GIT_AUTHOR_IDENT GIT_COMMITTER_IDENT; do
    identity=$(git var "$field") || return 1
    printf '%s\n' "$identity" | python3 -c '
import hashlib
import re
import sys
field = sys.argv[1]
match = re.fullmatch(r"zzw <([^<>]+)> \d+ [+-]\d{4}", sys.stdin.read().strip())
expected = "e86a3534bc26925911248a2ce9296f4d34e69cff8c5ede30e7a322de300c9603"
if not match or hashlib.sha256(match[1].strip().lower().encode()).hexdigest() != expected:
    sys.exit(f"{field} 不匹配，停止提交")
print(f"{field} 已核验")
' "$field" || return 1
  done
}

read -r -p '提交信息（例如 fix(home): 修复首页筛选回显）: ' commit_message
if verify_git_identity && git diff --cached --check && git commit -m "$commit_message"; then
  git show --stat --oneline HEAD
  git show --format=short HEAD
fi
```

`pre-commit` 自动执行 `run check --pre-commit`。适用暂存文件可能被自动修复并重新暂存，提交后以 `git show` 展示的内容为准。

## 5. 核对推送基准，完成 runtime 和评审

推送前按仓库 Git 规则和 Sumi 简报确认最新目标引用、实际比较基准及待推送范围。已有 PR 时以其合并基准为准。Sumi 若给出带 `--base` 的命令，按给出的基准完成检查与评审。需要同步分支且涉及重写提交时，先核验署名，并按仓库规则处理已有远端分支。

以下函数逐笔检查相对目标基准新增的提交，适用于全部由本机新写的任务分支。含从他人处移植的提交时按上一节的署名规则逐笔人工核对。下文若出现新提交，推送前重新核对实际提交。

```bash
verify_task_commits() {
  local fork_point commits commit
  fork_point=$(git merge-base "$base_ref" HEAD) || return 1
  commits=$(git rev-list "$fork_point..HEAD") || return 1
  [[ -n "$commits" ]] || { printf '%s\n' '当前分支没有相对基准的新提交。'; return 1; }
  git log --format='%h %an / %cn %s' "$fork_point..HEAD" || return 1
  while IFS= read -r commit; do
    git show -s --format='%an%n%ae%n%cn%n%ce' "$commit" | python3 -c '
import hashlib
import sys
author, author_email, committer, committer_email = sys.stdin.read().splitlines()
expected = "e86a3534bc26925911248a2ce9296f4d34e69cff8c5ede30e7a322de300c9603"
if author != "zzw" or committer != "zzw" or any(
    hashlib.sha256(email.strip().lower().encode()).hexdigest() != expected
    for email in (author_email, committer_email)
):
    sys.exit(f"{sys.argv[1]} 署名不匹配，停止推送")
print(f"{sys.argv[1][:9]} 署名已核验")
' "$commit" || return 1
  done <<< "$commits"
}

verify_task_commits
```

### 先处理低成本检查

改动涉及 SCSS 时，先对本次变更的 SCSS 文件执行 `pnpm exec stylelint -- <本次修改的 SCSS 路径>`。涉及样式模块及其生成声明时，按项目现行脚本执行 `pnpm run scss:types --check`，需要更新时用 `pnpm run scss:types` 后检查生成文件差异。确认相关问题收敛后再跑长测，最终门禁仍按原范围执行。路径、命令和触发条件以当前仓库为准。

用实际门禁环境确认 Node 版本和项目需要的能力。运行时 API 缺失时，先按项目约定选取兼容的 Node，仅定向复验受影响文件，再启动门禁。无需改写测试或变更本地部署使用的 Node。

完成工作区 `runtime`，处理简报要求的行为、质量和安全评审及适用复核。提交评审结果后按简报重跑对应流程。输入条件匹配时，由 Sumi 和项目测试插件复用已有回执；失效、缺失或简报要求补验时重跑对应检查。

复评修复开始前，把阻断项对应到可复现的用户路径和拟改文件。多个准则命中同一回归时，复用同一份复现证据，并分别完成对应条目的复评。若修复必须跨出评审已定位的文件范围，先说明调用链和原因，按简报核对边界。触发修复范围越界或复评止损停点时，按 Sumi 要求等确认后再继续。

```bash
node ./node_modules/@fantasticit/sumi/dist/bin.js run check --tier runtime
```

### 核对续接计划和评审票据

- 对同一准备推送的提交，先处理当前回执中的全部影响记录和评审待办。每份票据以 Sumi 的接受结果为准，评审建议按本轮简报处置。
- 若 `resume` 提示计划变化，比较原运行和续接运行的 `.sumi/runs/<运行号>/plan.json`，同时核对 HEAD、基准、源码快照和环境。用 `inputLabels` 判断调用方输入，用 `labels` 判断规划后的有效标签。OpenSpec 自动推导出的 `change` 即使出现在 `labels`，也可能未出现在 `inputLabels`。
- 预检命令未带 `--label` 时保留原命令。评审和影响记录签收后，如确需新开运行，用预检给出的同一条命令。显式补上推导出的标签可能另外跑通一轮，但正式门禁仍会以输入标签不等价为由拒绝复用。

| 检查或评审结论 | 处理方式 |
| --- | --- |
| 非阻断问题 | 说明判定依据和实际影响，记为 `follow-up`。全部必跑步骤通过且无未解决阻断时可以继续 |
| 必跑检查失败，或评审确认阻断 | 处理原因并复验，以有效的通过回执放行。留言用于记录证据与结论 |
| 疑似主干已有问题 | 在 Sumi 选定的基准上用相同环境和命令复验，记录基准 SHA、命令、用例和失败症状。对照当前分支的回执及实际改动，确认本次未引入或加重的问题，按主干存量或环境问题说明，避免归因于本次改动。若两边同一用例都失败但症状不同，分别记录，根因仍待核实。门禁通过后可将已确认的非阻断问题记为 `follow-up`。必跑项仍失败时，按仓库已有基线或豁免规则处理并复验；无适用规则时如实记录阻断。标记和说明无法替代通过回执，当前 PR 只纳入相关修复 |
| 旧测试或约束与新设计冲突 | 先核实新设计是否生效、优先级是否明确。确认后按现行设计更新对应 OpenSpec 和测试断言，保留仍适用的回归覆盖，注明设计或决策依据并复验；必跑门禁持续失败按阻断处理 |

## 6. 预检并正式推送

只有已核对身份、实际推送基准和最终提交，且 `runtime` 与评审结论通过时执行。预检要求补齐 `--base` 或其他内容时，按简报处理后重新预检。推送保留 Git 钩子。

```bash
current_branch=$(git branch --show-current)
if [[ -n "$base_branch" && -n "$current_branch" &&
      "$current_branch" != "$base_branch" && "$current_branch" != main ]] &&
   [[ -z "$(git status --porcelain)" ]]; then
  node ./node_modules/@fantasticit/sumi/dist/bin.js gate --preflight
else
  printf '%s\n' '请先核对任务分支、目标分支和未提交改动，当前未推送。'
fi
```

### 读完预检输出再启动推送

预检放行后，记录回执编号和输出中的「推送时会在检出中重跑实时复核步骤」。若列出 `aigc/vitest-affected`，工作区检查通过以后仍要给正式钩子的受影响测试留时间。预检尚未放行时，按它给出的原命令处理，保留原参数和标签。

在已核对的同一 WSL shell 中启动正常推送：

```bash
git push -u origin HEAD
```

正式 `pre-push` 按提交树、基准、档位、执行计划和安装状态判断是否复用回执。钩子按实时复核清单现场执行相应步骤。若回执无法复用，钩子会在独立检出中执行适用的门禁。临时检出的准备命令保持 `pnpm install --frozen-lockfile --prefer-offline`，它按锁文件建立自己的 `node_modules`，复用同一 WSL 用户的 pnpm store（已核实为 `/home/loopbranch/.local/share/pnpm/store/v10`），仅联网补齐缺失包。

需要数据库或 Redis 的受影响集成测试，复用 WSL 中已启动并明确传入本轮门禁的测试 PostgreSQL 实例和 Redis Cluster。临时检出不会自动查找、启动或重建这两项服务。各测试夹具按需在同一实例内创建隔离的临时数据库，在共用集群中使用独立 Redis 键前缀和测试数据，结束后按夹具规则清理这些临时资源。

### 提前核对工具入口

在等待耗时检查前，从实际运行门禁的 WSL 用户和 Bash 环境记录以下只读信息。工作区检查、预检和推送优先沿用同一套 `PATH`、Node 和 pnpm 入口。预期使用隔离 Node 时，先在这个 shell 中确认入口已生效。

```bash
inspect_gate_tools() (
  cd -- "$1" || exit
  git rev-parse --show-toplevel HEAD
  sha256sum pnpm-lock.yaml
  printf 'PATH=%s\n' "$PATH"

  local tool tool_path
  for tool in node pnpm ffmpeg ffprobe; do
    tool_path=$(type -P "$tool") || {
      printf '%s 未在 PATH 中找到\n' "$tool"
      continue
    }
    printf '%s: %s -> ' "$tool" "$tool_path"
    readlink -f -- "$tool_path"
  done

  if type -P node >/dev/null; then
    node -p 'process.execPath + " " + process.version'
  fi
  if type -P pnpm >/dev/null; then
    pnpm --version
  fi
  local sumi_entry=node_modules/@fantasticit/sumi/dist/bin.js
  if [[ -f "$sumi_entry" ]]; then
    readlink -f -- "$sumi_entry"
  else
    printf '%s 未安装\n' "$sumi_entry"
  fi
)

inspect_gate_tools "$PWD"
# 若钩子日志已给出对应的保留检出，并确认该检出已准备好：
# inspect_gate_tools "$gate_worktree"
```

如果实际生效的钩子会优先使用项目的 `node_modules/.bin`，可在已安装依赖的任务工作树里，把该目录的绝对路径加到当前 Bash 的 `PATH` 前部。先用上面的函数核对，再从这个环境运行工作区检查、预检、推送和报告。只在确认与实际钩子解析一致时采用。

```bash
# 在实际任务工作树根目录执行，仅影响当前 shell 及其子进程。
export PATH="$(pwd -P)/node_modules/.bin:$PATH"
inspect_gate_tools "$PWD"
```

对照工作区与隔离检出的 `result.json` 中 `installation` 的 `manager`、`lock`、`state`、`tools`、`runtime` 和等价键。锁文件、Node 版本相同且 `tools` 仍有差异时，优先核对工具命令的实际解析和 shim。安装等价以 Sumi 的判定为准。

临时检出路径以 Sumi 日志为准。确认对应的提交和依赖已准备好，再在该检出执行探查。按同一工具分别比较入口、链接目标、版本和锁文件，结合钩子准备日志判断工作区和独立检出的安装差异。Sumi 在两棵树中的绝对路径通常不同，可比较各自检出内的相对入口和实际依赖版本。若钩子进程使用不同的 `PATH`，以实际钩子日志及运行环境为准。只记录上述工具所需信息，避免导出整个进程环境。临时检出尚未出现时，提前核对工作区和启动环境即可，无需为探查另起检查。

钩子若报「安装状态不同：工具解析或入口」，保留工作区通过回执、正式推送日志和钩子指定的检出。对照两侧，定位是入口或 shim、工具版本还是依赖安装的问题，再修正启动环境或按锁文件补齐安装。只有通用提示时保留原因未定位，避免猜测具体工具或为修复记录而重跑工作区。已在正式钩子中执行的复核，直接查该轮回执和进度。

### 估算正式推送耗时

- 临时检出复用了工作区回执时，按预检清单估算准备时间和现场复核。清单含 Vitest 时，按本轮选中文件、预计实跑比例、耗时较长的浏览器集成文件和需运行的规则自检估算。
- 尚未验证复用时，同时给出「只跑实时复核」和「独立检出冷跑适用 runtime」两个区间。冷跑参考同工具链、相近用例范围的实跑耗时，包含临时检出准备、依赖安装、可能的定向复跑和剩余自检。运行中用 `selection.json`、`progress.json` 和 `result.json` 更新估计。只有对应步骤实际出现时才把它计入剩余时间。
- 用 GitHub 分支的提交确认推送完成。创建 PR 和发布报告单独计时，以当前 PR head 的报告回读为准。

### 推送复盘

2026-12-29 的一次前端交付从首份检查回执到创建 PR 约用 6 小时，PR 创建请求用时约 8 秒。主要耗时是同一范围的长测重复执行。最终门禁选中 37 个文件、782 条用例。单次实跑约 13–24 分钟，规则自检约 7–12 分钟。仅把这组数据作为同范围排期的参考。

| 卡点 | 可复用做法 |
| --- | --- |
| 长测后才发现样式和生成声明错误 | 把改动命中的样式和 SCSS 类型检查前置。先确认 Node 版本支持当前依赖使用的运行时能力，环境修复后先跑失败文件 |
| 自动推导的 OpenSpec 标签导致续接计划改变 | 按第 5 节比较 `inputLabels`，用预检原命令生成匹配回执。一次显式补标签的运行虽通过，仍未被正式推送采用 |
| 工作区和 Git 钩子解析到不同的项目工具 | 用同一工作树的绝对 `node_modules/.bin` 路径对齐当前 shell，比较两侧的工具解析分项，定位差异后定向复验原失败自检。项目锁文件和 Node 版本一致仍需核对工具入口 |
| 评审发现真实业务边界问题 | 以可复现的用户路径确定修复范围。本例只修正文件标题末尾版本号被当作扩展名的问题，复用现有按媒体类型补齐扩展名的逻辑，再复评对应条目 |
| 正式钩子失败，同时有未签收的评审 | 保留钩子给出的检出和回执，一次盘点失败、待办和阻断。若简报给出隔离检出的票据，按其指定工作目录完成签收并记下结果，再启动会重置该目录的重试。工作区通过与预检放行均不能替代已撤销的正式验收 |
| 浏览器用例偶发超时 | 先采用门禁的定向重跑。持续失败时按相同基准、环境及症状定位，避免在尚未判断原因前改业务设计或扩大测试范围 |
| 草稿推送未必更快 | 先读目标分支的 `draftTier` 和流程触发条件。本例的 `delta` 仍进入同一组选测和自检，尝试提前交付反而增加时间 |

## 7. 创建或更新 PR，发布并回读报告

沿用开始检查前核对的 `gh` 登录和目标仓库。准备 UTF-8 正文，写明改动目的、实际行为、已验证结果和未验证项。首次创建用下面一段；已有 PR 沿用对应编号，需要修改正文时用 `gh pr edit <编号> --repo loopbranch/aigc --body-file <UTF-8 文件>`。

```bash
read -r -p 'PR 标题: ' pr_title
read -r -p 'UTF-8 PR 正文文件路径: ' pr_body
gh pr create --repo loopbranch/aigc --base "$base_branch" \
  --head "$(git branch --show-current)" --title "$pr_title" --body-file "$pr_body"
```

创建或更新后发布报告，PR head 变化后重发。回读本地及远端 SHA、PR 正文和状态。

报告通常复用正式门禁回执，仍会执行项目配置的实时复核。如果单文件签名记录无法复用，Vitest 可能实跑全部受影响文件。本例在 PR 创建后约 15 分钟发布报告，其中实时复核约 14 分钟。把这段时间与推送分别估算。

```bash
read -r -p 'PR 编号: ' pr_number
node ./node_modules/@fantasticit/sumi/dist/bin.js pr-report "$pr_number" &&
  git rev-parse HEAD &&
  gh pr view "$pr_number" --repo loopbranch/aigc \
    --json url,body,baseRefName,headRefName,headRefOid,mergeStateStatus,reviewDecision,statusCheckRollup
```

交付前确认 PR 目标和正文正确，远端 head 与本地提交及回读的 Sumi 通过报告一致。记录实跑、复用、跳过和待验证的项目，并分别说明 GitHub 检查、评审及合并状态。

## 8. 只在合并或发布阶段执行 full

日常推送和创建 PR 使用 `runtime`。任务包含合并或发布时，按项目规则选用下面对应的 `full` 命令，执行适用的全量类型、Vitest、样式、BDD、覆盖率，以及业务影响评审和漏检审查。目前变异测试暂缓。

```bash
# 合并前
node ./node_modules/@fantasticit/sumi/dist/bin.js run check --tier full

# 发布前
node ./node_modules/@fantasticit/sumi/dist/bin.js run check --all --tier full
```

## 9. 推送失败排查表

| 症状 | 先查哪里 | 后续处理 |
| --- | --- | --- |
| 钩子或评审接线失败 | 在同一工作树查看 `core.hooksPath`，确认生效的 `pre-commit` 和 `pre-push` 存在且可执行；核对 Sumi 简报的待提交票据、当前检出和模型来源 | 按简报或 `doctor` 恢复项目接线。已有评审先核对原票与宿主记录，再补齐缺失结果。保留钩子并按要求复验 |
| WSL 内存或 swap 吃紧，49988 或公网预览超时 | 核对其他工作树是否也在跑检查，检查上一轮 Sumi、Vitest 和孤立 worker 是否仍在运行 | 按第 3 节收尾，确认预览恢复后再以单 worker 和独立内存上限复跑 |
| 工作区通过，临时检出失败 | 保留失败检出和回执，核对实际 head、锁文件、子模块、Node/pnpm 与 FFmpeg/FFprobe 版本、Git 元数据或 `/tmp` 写入权限、磁盘与内存。pnpm store 命中只代表包缓存可用 | 用同一 WSL 用户和工具链定位首个失败点，按仓库门禁排障处理，再恢复原门禁。已有 pnpm store 继续复用 |
| 检查通过，推送报非快进或远端拒绝 | 拉取并比较任务分支的本地与远端提交，核对 PR 的 head、base、权限和分支保护规则 | 保留远端新增提交，按仓库规则同步。涉及重写已有远端历史时按本次授权处理。head 或门禁基准改变后重新核对适用回执，PR head 改变后重新发布报告 |
| 定向 BDD 缺配置、服务或端口 | 核对当前工作树的 `.env.local`、测试数据库、Redis、对象存储、替身服务、浏览器及端口，按测试简报确认真正受影响的场景 | 按项目 Runbook 准备隔离测试环境，复验定向场景。环境未就绪时如实写明未执行项与对门禁的影响 |

详细环境处理见仓库的 [本地门禁排障](https://github.com/loopbranch/aigc/blob/main/control/design/system/local-gate-troubleshooting.md) 和 [本地开发 Runbook](https://github.com/loopbranch/aigc/blob/main/control/design/system/local-development-runbook.md)。

仓库依据：`control/config.yaml`、`control/flows/check.flow.yaml`、`control/rules/git-workflow.md`、`control/rules/testing.md`、`scripts/prepare-gate.mjs` 和 `.agents/skills/sumi-push/SKILL.md`。
