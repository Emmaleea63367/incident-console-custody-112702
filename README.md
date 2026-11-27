# 应急控制台的限权接管与交还

值班和故障记录由监控与排班方维护，设备各自确认是否允许诊断、改动或交还。模拟办理只使用设备回执和预登记身份。

资料中的对象、身份及记录均为虚构。各来源使用 UTF-8 JSON Lines，一行是一个原始对象。`seq` 是全局到达序号，按演练资料的可知顺序排列。事实发生时刻、确认时刻与适用时段以同行中的独立字段为准，用相对演练起点的整数分钟表达。JSON `null` 保留来源的缺省或未确认值。除非来源明确使用相同标识，编号只在所属来源和实体域内有意义。

## 来源

- `sources/roster.jsonl`　值班台核定 person、可值守资源、身份用途和班次区间。
- `sources/confirmations.jsonl`　身份核验台给出的本人确认结果。confirmation 是回执编号，无可登录秘密。
- `sources/incidents.jsonl`　监控记录，normal-auth-up 表示普通身份服务恢复，故障本身按资源独立更新。
- `sources/controls.jsonl`　设备提供的控制限制。exclusive 是需独占的动作，epoch 是设备收到的接管代次，fences 表示设备确认不再执行会干扰现任的旧代次动作。仅拒绝新送入的旧请求时不作该确认。
- `sources/actions.jsonl`　设备动作回执。received 和 applied 为独立承诺，unknown 缺少兑现事实。
- `sources/handbacks.jsonl`　交接方独立跟踪接管、转移和设备确认交还。state 为实际登记状态。

## 查看记录

使用 Python 3.11.2 标准库，无需安装第三方包。以下命令列出可读取的来源、查看单个来源记录并检查资料格式。读取命令按输入顺序输出 JSON，可通过 `--through` 限制已到达的记录。

```bash
python3 source_records.py
python3 source_records.py roster
python3 -m unittest discover -s tests -v
```
