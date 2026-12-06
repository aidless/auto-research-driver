# 五问审计 — auto-research-driver（2026-12-04）

作业载体：`python3 scripts/five_questions.py prompt --project auto-research-driver`
（五条 = 性能×100 / 删一半 / 边界与漏洞 / 无限时间重审 / 顶级工程师打磨 + 7 条反造假约束）

**基线（本轮实测）**

```
$ nice -n 10 python3 -m pytest tests/ -q
117 passed in 4.31s          # 审计开始时：113 passed
118 passed in 4.30s          # 修完 5 个回归测试后
```

- 规模：`wc -l` 全仓 .py 5906 行，其中 tests 2829 行（47.9%），非测试 3077 行。
- HEAD 之前：`5cf6f34`；本轮修复提交：`510c86a`（本地 commit，未 push）。
- 只做了亚分钟级 CPU 活：单元测试、200 目录合成基准、cProfile、CLI 端到端复现。全部 `nice -n 10`。

---

## Q1 性能×100

**结论：不采纳「性能×100」；已测量到瓶颈下界，100× 在原理上不可达，且本项目当前用户可见延迟由 Python 启动而非扫描决定。**

理由与证据：

1) 被测对象是告警扫描器 `scripts/scan_alarms.py`（唯一有循环的 CPU 活）。造 200 个 paper 目录（100 driver 接管 + 100 散装，其中 10 个含带 `! LaTeX Error` 的 24KB `main.log`）后计时：

```
$ nice -n 10 python3 -c "...scan_all(Path('/tmp/fq_bench/root'),30)..."
current run0: 82.3 ms, papers=200
current run1: 60.5 ms, papers=200
current run2: 56.7 ms, papers=200
# 首次冷跑（同一命令，audit 开始时）：208.7 ms
```

2) cProfile（0.975s in-profile 采样）热点是重复的 pathlib stat，不是算法：

```
3201  posix.stat
1501  Path.exists
 900  Path.glob
```
对应 `scripts/scan_alarms.py:110`（`is_paper_dir` 每次重新 stat）、`:124`（main.tex/main.pdf exists）、`:129`（refs.bib exists）、`:225`（每个 `*.log` 整文件 read_text）、`:245`（7 个 leak glob 逐个列举同一目录）、`:262`（state_file 再 exists 一次）。

3) 优化原型（`/tmp/fq_proto1.py`：每个 paper 一次 `os.scandir` 取代 ~8 轮 glob/stat，其余判定逻辑逐行照抄）：

```
fast run0: 21.5 ms
fast run1: 17.5 ms
fast run2: 17.6 ms
papers: 200 200 | identical: True        # 结果集与基线完全一致
base  run0: 67.4 ms / run1: 79.1 ms
```
→ warm 3.2–4.7×、冷 11.9×。

4) 但下界在那里：只做「200 次目录列举 + 读 100 个 state.json」不做任何判定：

```
floor(only scandir+read 100 state.json): 63.1 ms   # 冷
floor(only scandir+read 100 state.json):  9.4 ms   # warm
floor(only scandir+read 100 state.json):  8.3 ms   # warm
```
100× 要求 0.57–0.83 ms 扫完 200 目录，比 I/O 下界还低一个数量级 → **不采纳，因为不可达**。

5) 另一条更重要的测量：CLI 启动本身比扫描贵一个数量级，所以即便把扫描优化到 0，用户也感觉不到：

```
$ /usr/bin/time -f "%e s" nice -n 10 python3 -c "import sys;sys.path.insert(0,'scripts');import driver"
0.78 s / 0.61 s / 0.76 s
```

**采纳的部分（作为待办，不在本轮落地）**：把 `collect_papers/scan_driver_paper/scan_broad_paper/scan_all` 的文件探测层换成单次 `os.scandir`（原型已证结果等价、~3.5×）。本轮不改的理由：不是 bug，且跨 4 个函数重构，等价性只验证了结果集未覆盖边缘分支，超出「几行以内明显 bug」的改动授权。

---

## Q2 删掉一半代码保留功能

**结论：不采纳。做不到——删一半要实现 2953 行且功能不变，而全部非测试代码只有 3077 行；删测试被题面约束第 2 条禁止。**

证据：

```
$ wc -l tests/*.py scripts/*.py ci/*.py eval/*.py bin/*.py
 2829  tests/*.py            (47.9%)
 3077  scripts+ci+eval+bin   (52.1%)
 5906  total
```

- 路径 A「删测试凑数」：`tests/` 占 47.9%，删掉即达一半，但题面明令禁止删测试/放宽断言 → 作废。
- 路径 B「删实现」：要在 3077 行里精确删掉 1500+ 行仍保留 6 stage 状态机、告警规则、3 个 CI 脚本，实测没有这么大冗余。真正的零引用死代码只有 230 行（-3.9%）：

```
$ grep -rn "scan_papers" --include=*.py --include=*.md --include=*.yml . | grep -v "^./bin/scan_papers.py" | grep -v "\.bak-"
(无输出)                     # bin/scan_papers.py 20 行，零引用，且硬编码 F:\Research
$ grep -rn "simulate_ci" --include=*.py --include=*.md --include=*.yml . | grep -v "\.bak-"
./ci/README.md:30:...（run_tests.py 是唯一入口）   # 与 ci/simulate_ci.py 210 行功能重复
CHANGELOG.md:141:...simulate_ci.py...
```
`.github/workflows/ci.yml:82` 实际调用的是 `ci/run_tests.py`，`ci/simulate_ci.py` 无任何调用方。

- **采纳（待办，本轮不删）**：删 `bin/scan_papers.py` + `ci/simulate_ci.py` = 230 行 / -3.9%。本轮不删的理由：AGENTS.md 第 34 条「死代码只提不删」，且 `simulate_ci` 在 CI 历史文档里被引用，删除需先确认无外部使用者（离线不可查）。

---

## Q3 找出所有边界与漏洞

按严重度排列；**1–4 已在本轮修复并有回归测试**，5–8 只报告不改（理由逐条写）。

### 1) [严重·已修] 未签字的 checkpoint 可被「再跑一次」绕过
`scripts/driver.py:244-313` 的 `cmd_run` 在 stage 成功后 `mark_completed`（把 `state.stage` 推进到下一 stage），再检查 checkpoint；未签字则 `return 0` 暂停。但暂停只存在于**当前进程**：用户不带 `--from-stage` 再跑一次，`start = s.stage` 就是下一 stage，前面未签字的 gate 永远不再被问。

复现（修复前）：
```
$ python3 scripts/driver.py run --target-dir /tmp/fq1/t --idea "test idea" --skip-provider-check --to-stage s1_idea
  CHECKPOINT: S1 决策点：idea 拍板
  ... (rc=0)
$ python3 scripts/state.py show --target-dir /tmp/fq1/t | grep '"stage"'
  "stage": "s2_lit"            # 已被推进
$ python3 scripts/driver.py run --target-dir /tmp/fq1/t --skip-provider-check --to-stage s2_lit
  ... S2 直接执行完成 → "stage": "s3_outline", "user_signatures": {}
```
修复（`scripts/driver.py:255-276`）：续跑前对 `STAGES_ORDER[:start_idx]` 中每个 `prior in s.completed` 检查 `is_signed`，未签则打印 `ABORT: checkpoint s1_idea 未签字（…）；拒绝从 s2_lit 续跑。` + `sign first: driver sign …` + `(or pass --skip-checkpoints to override)`，`return 2`（与 `checkpoints.require_sign` 的 SystemExit(2) 同义：需要用户介入）。`--skip-checkpoints` 保留为显式逃生门。

修复后实测：
```
$ python3 scripts/driver.py run --target-dir /tmp/fq4 --skip-provider-check --to-stage s2_lit
ABORT: checkpoint s1_idea 未签字（S1 决策点：idea 拍板）；拒绝从 s2_lit 续跑。
  sign first: driver sign --target-dir /tmp/fq4 --checkpoint s1_idea
  (or pass --skip-checkpoints to override)
rc=2
$ python3 scripts/driver.py sign --target-dir /tmp/fq4 --checkpoint s1_idea && python3 scripts/driver.py run ... --to-stage s2_lit
signed: s1_idea
  CHECKPOINT: S2 确认点：refs.bib 校验通过      # 签字后放行，停在下一道门
```

### 2) [严重·已修] `load_state` 承诺「不抛异常」，两种输入直接崩
`scripts/state.py:190-197` 只捕 `(json.JSONDecodeError, KeyError, TypeError)`。

```
# 非 UTF-8 字节（磁盘损坏 / 半截写入）
$ printf '\xff\xfe\x00bad' > /tmp/fq2/.driver/state.json && python3 scripts/driver.py status --target-dir /tmp/fq2
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xff in position 0: invalid start byte
(exit 1)

# 合法 JSON 但顶层是 list
$ printf '[1,2,3]' > /tmp/fq3/.driver/state.json && python3 scripts/driver.py status --target-dir /tmp/fq3
AttributeError: 'list' object has no attribute 'items'      # scripts/state.py:148 from_dict
```
修复（`scripts/state.py:188-205`）：先 `isinstance(data, dict)` 判定再 `from_dict`，except 扩到 `(json.JSONDecodeError, KeyError, TypeError, AttributeError, UnicodeDecodeError)`。修复后：
```
$ python3 scripts/driver.py status --target-dir /tmp/fq6 ; echo rc=$?
WARN: state.json corrupt, backed up to state.json.corrupt; starting fresh
stage: s1_idea
rc=0
```

### 3) [中·已修] 同源崩溃打断整轮只读扫描
`scripts/scan_alarms.py:97-102 safe_load_state` 只兜 JSON 解析异常，`scan_driver_paper` 随后 `state.get(...)`（`:152`）。

```
$ printf '[1,2,3]' > /tmp/fq_root/p1/.driver/state.json && python3 scripts/scan_alarms.py --root /tmp/fq_root
AttributeError: 'list' object has no attribute 'get'
```
修复（`scripts/scan_alarms.py:104-105`）：非 dict 一律返回 None，下游落到已有的 `orphan_state` critical 报警。修复后同一命令：`papers=1 alarms=1 critical=1`，报表正常产出。

### 4) [中·已修] 连续损坏时上一份损坏证据被覆盖
`scripts/state.py:193-195` 用固定的 `.json.corrupt` 名字 `rename`，POSIX 上静默覆盖。修复：备份已存在时改用 `state.json.corrupt.<unix_ts>`。实测：
```
$ ls /tmp/fq6/.driver/
state.json.corrupt  state.json.corrupt.1796447769     # 两次损坏，两份现场都在
```

### 5) [中·未修] docstring 声称有跨进程锁，代码里没有任何锁
`scripts/state.py:4` 写「atomic save（写 tmp + rename + file lock）」，`:7` 写「跨进程用 msvcrt.lockf（Windows）/ fcntl.flock（Unix）简单互斥」，`:201` 又写「无外部锁（单 driver 调用足够）」。实测：
```
$ grep -rn "fcntl\|msvcrt" scripts/
scripts/state.py:7:- 单进程不锁；跨进程用 msvcrt.lockf（Windows）/ fcntl.flock（Unix）简单互斥
```
只有这一行注释，零实现。后果：两个 `driver run` 并发同一 target 时 `load→改→save` 丢更新（后写覆盖前写）。**不修理由**：加锁是设计改动（锁文件位置、超时、Windows/POSIX 分支、僵尸锁清理），且 `driver.py:311` 明确 S6 不真投递、定位是单人串行跑；本轮只把不一致的 docstring 标出来，加锁列入待办。

### 6) [低·未修] `budget` 被改坏成 list 时 `mark_failed` 崩在 save 之后
```
$ printf '{"stage":"s1_idea","budget":[1]}' > /tmp/fq8/.driver/state.json
CRASH in mark_failed: AttributeError 'list' object has no attribute 'get'
persisted run_count: 1        # 状态已落盘，崩溃发生在 check_budget 阶段
```
`scripts/state.py:337-338` `state.budget.get(...)` 无类型防御，`from_dict` 也不做字段校验。**不修理由**：这不是单点 bug，是「state.json 无 schema 校验」这一整类问题；只给 `budget` 加 isinstance 是打补丁，正确修法是 `from_dict` 里的字段级 coerce（6 个字段），留待办。

### 7) [低·语义] `max_reruns` 的名字与比较不符
`scripts/state.py:337-338`：`max_reruns = per_stage.get(stage, rule["max"])`；`if state.run_count >= max_reruns:`。名字读作「允许 N 次重跑」，实际第 N 次失败就报警；S6 `max=1`（`scripts/checkpoints.py:71`）等于零容错。`SKILL.md:249` 的写法（`run_count >= budget[stage]`）与代码一致、与名字不一致 → 属于命名债，不改行为。

### 8) [低·可移植] `scan_alarms` 默认根目录是 Windows 绝对路径，Linux 上会落到相对目录
`scripts/scan_alarms.py:40-41`：`DEFAULT_RESEARCH_ROOT = Path(r"F:\Research")`（有 `--output-dir`，见 `:414`，不是缺开关，是默认值平台绑定）。本轮实测踩到：`--root /tmp/fq_root` 扫描后报表写进了 `./F:\Research\_ALARMS/`（字面目录名，已删除；`os.path.realpath` 确认落点）。同类风险：`*.log` 整文件 `read_text`（`:225`）无大小上限，一个 2GB 日志会吃掉内存（**未测**，只读代码判断）。

### 边界覆盖补充
`tests/` 现有 118 个测试已覆盖 stage 顺序校验、失败 rc 传播、corrupt 恢复、alarms 截断（50/20）、checkpoint pause。缺口：signed×stage 的组合矩阵只测了 2 例（本轮新增），`budget` 类型畸形、并发丢更新、超长日志三类无测试。

---

## Q4 假设无限时间，会怎么重审这个方案？

1. **不采纳「换框架」**。理由：本项目的价值不是算法而是「可审计的流程证据」——`state.json`（stage/completed/run_count/user_signatures/alarms）+ `_ALARMS` 报表 + 签字门控，2600 行自建、零第三方依赖、CI 3 分钟跑完。换成 LangGraph/Temporal 会引入依赖与迁移成本，换不回任何可测量的收益（本仓唯一的 CPU 活 57–82ms）。重审结论：架构方向对，缺的是**并发与数据契约**两处硬化。
2. **采纳（设计级）单一真值源**。budget 表存了两份：`scripts/state.py:61-68 DEFAULT_STAGE_BUDGET` 与 `scripts/checkpoints.py:47-72 STAGE_BUDGET_RULES`，靠人肉同步。实测当前数值一致（s1:2 s2:3 s3:2 s4:3 s5:4 s6:1），但改一处忘另一处就会让「是否超预算」和「报警文案」分叉。正确做法：`state.py` 从 `checkpoints` 导入。
3. **采纳（设计级）state schema 版本号**。`DriverState.to_dict` = `asdict(self)`（`scripts/state.py`），没有 `schema_version`；`from_dict` 全靠 `.get(k, default)` 容错。缺字段能兼容，**删字段/改语义时无法识别旧文件**。加一个 `schema_version: int` 就不必再靠 `last_error=corrupt:` 兜底。
4. **采纳（设计级）把「门控正确性」变成可测指标**。现状 118 个测试测的是函数，没测「状态转移矩阵」。既然是无限时间，值得写一个 6 stage × {signed, unsigned} × {from_stage 给/不给, --skip-checkpoints on/off} 的参数化矩阵（本轮新增的 2 个测试是起点），这才是 driver 的核心不变量。
5. **不采纳「S5 审查换成真评审模型」**。`review_mode=simulator` 是显式边界（README 已写明不证明会中），把它自动化会把「不可测的接受率」伪装成可测指标，违反反造假约束。
6. **采纳（运营级）并发设计**：若真要并行跑多个 paper，需要 per-paper 锁 + 全局只读报表，见 Q3-5。

---

## Q5 顶级工程师打磨一遍（本轮已做）

**已做**（全部在本轮提交 `510c86a`，`git show --stat`：6 files changed, 136 insertions(+), 3 deletions(-)）：
- 逃生门/门控的错误信息带上确切的下一步命令（`driver sign --target-dir … --checkpoint …`），与原有 pause 文案风格一致；返回码用 2 表达「需用户介入」，与 `require_sign` 一致，不与「stage 失败 1」混淆。
- 崩溃路径统一收敛到已有的 `corrupt:` 分支，不新增第二套错误处理叙事；备份命名保留历史证据。
- 回归测试按仓库既有风格写在 `tests/`（plain assert + 注册进 `main()`），不引入 pytest fixture，不破坏「零依赖」卖点：`113 → 118 passed`。
- 只 `git add` 本轮的 6 个文件，`git diff --cached --stat` 复核后提交（未 push）。

**未做/待办**（按性价比排序）：
1. 命名：`max_reruns` → `max_attempts`（`scripts/state.py:337`）；同步 `SKILL.md:249`。
2. 文档失真：README 两处写 `113 tests`，实际 118；`scripts/state.py:4,7` 的「file lock」描述要删或补实现。
3. 死代码：`bin/scan_papers.py`（20 行，硬编码 `F:\Research`）、`ci/simulate_ci.py`（210 行，与 `ci/run_tests.py` 重复）。
4. 单一真值源：budget 表两份（见 Q4-2）。
5. `scan_alarms` 的 `*.log` 读取加 `max_bytes`，并给 `--root` 与默认输出目录解耦一个平台无关默认值。
6. 给 `state.json` 加 `schema_version`，`from_dict` 里做字段级类型 coerce（顺带修 Q3-6）。

---

## 本轮新增待办

| # | 待办 | 依据 | 优先级 |
|---|---|---|---|
| 1 | `state.py` 从 `checkpoints.py` 导入 budget 表，删掉重复的 `DEFAULT_STAGE_BUDGET` | Q4-2（`state.py:61-68` vs `checkpoints.py:47-72`） | 高 |
| 2 | 删除死代码 `bin/scan_papers.py` + `ci/simulate_ci.py`（先确认无外部使用者） | Q2、Q5-3 | 中 |
| 3 | 给 `state.json` 加 `schema_version` + `from_dict` 字段类型 coerce | Q3-6、Q4-3 | 中 |
| 4 | 跨进程锁：实现 flock（POSIX）/ msvcrt（Windows）或删掉 `state.py:4,7` 的虚假描述 | Q3-5 | 中 |
| 5 | 6 stage × signed/unsigned 状态转移矩阵测试 | Q4-4 | 中 |
| 6 | `scan_alarms` 改单次 scandir（原型已验证 3.2–4.7×、结果等价） | Q1-3/4 | 低（用户不可见） |
| 7 | `max_reruns` 改名 `max_attempts`；README 113→118；日志读取加大小上限 | Q3-7、Q5-1/2/5 | 低 |
