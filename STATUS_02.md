# 02｜线索录入与审核

仅由 02 窗口追加脱敏进展。首条回执前为待接入，建档不代表已接单。最新记录在末行。

| 更新时间（北京时间） | 实际交付与验证结果 | 真人可测项及前提 | 当前阻断 | 下一步 |
|---|---|---|---|---|
| 2026-12-24 10:47（CR-241 本地候选，成果时间 10:47） | 线上仍 v25 零漂移；本地修复 07 DEF-055：新增 draftResolved/assertionReady/confirmedReady 门禁，草稿未定位或读取失败时只显示「未能核实（来源草稿未定位或加载中）」并禁止与「确认未发起」并存；官方 Babel+Uglify 链逐字复现 v25 与 v27，候选 v28 source cc0c0aac…/compiled cd4bfa6b…；CR-241 13/13、07 补充 R14 14/14、全套隔离 283/283、页面冒烟 11/11 PASS；平台 runtimeSmokeVerified=false | 无新增真人可测项；候选未发布，线上 v25 仍含 DEF-054/055；原草稿继续暂停重提 | BLK-WAF-SAVE-SCHEMA（DEF-054，按停止重试要求本轮零保存尝试）、BLK-HUMAN-START、BLK-SSO、BLK-ROLE-BINDING、BLK-F13-SNAPSHOT、BLK-RETURN-VERIFY | 平台支持解除 WAF 后核准并原位发布 v28（不发布已知有遗漏的 v26），交 07 复验五类状态分层；真人单次发起/审批与唯一建档待事件 |
| 2026-12-24 10:58（CR-242 本地候选，成果时间 10:58） | 线上仍 v25 零漂移；在 v28 上复现并修复两项实质缺陷：①V17 查询 `success:false` 无 errorCode 的 fail-open（误判确认未发起且仍生成发起链接）；②草稿未定位/读取失败时退回办理按钮、审核依据与候选版本/审核单号外泄。官方 Babel+Uglify 链逐字复现 v25 后生成候选 v29 source 09603a7a…/compiled 548eba39…；CR-242 修复前 7/13→修复后 13/13、CR-241 13/13、07 R11~R14 14/14、全套隔离 310/310、页面冒烟 11/11 PASS；平台 runtimeSmokeVerified=false | 无新增真人可测项；候选未发布，线上 v25 仍含 DEF-054/055；原草稿继续暂停重提 | BLK-WAF-SAVE-SCHEMA（沿用停止重试要求，本轮零保存尝试）、BLK-HUMAN-START、BLK-SSO、BLK-ROLE-BINDING、BLK-F13-SNAPSHOT、BLK-RETURN-VERIFY | 平台支持解除 WAF 后按 SHA 互斥守卫原位发布已核准 v29（不发布 v26/v27/v28），交 07 复验五类分层及新两项 fail-open/动作门禁；真人单次发起/审批与唯一建档待事件 |
