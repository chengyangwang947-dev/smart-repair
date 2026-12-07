# 最终报告（docs/final-report.md）

> 验收交付前由两人核对补充：正式网站链接、仓库链接、发布 PR、部署版本、双方功能 PR 与互审结论。
> 本报告只记录真实已发生的内容；未实测项如实标注“未测”，不冒充通过。

## 交付链接
- 正式网站：https://smart-repair-nine.vercel.app （Vercel 生产部署，状态 Ready；当前开发环境网络无法访问 *.vercel.app，需在本人网络打开复测）
- 共同仓库：https://github.com/chengyangwang947-dev/smart-repair
- 部署标识：9N9gFCf4Zk9CDqRKpd3zSTo1YZ7f（Production，Redeploy of BG7bVdNKb，已读取最新项目环境变量）；上一版 BG7bVdNKbZWz4KTL5BHamE7dQGFf
- 最终发布 PR：（work → main，待双人协作流程补充）

## 功能概览
- 登录 / 退出：测试账号由环境变量 TEST_USERS 提供，会话 Cookie 带 HMAC 签名；未登录不可读写。
- 报修：表单提交姓名、办公区、设备、故障描述；必填校验；列表按状态筛选（待处理 / 处理中 / 已完成 / 全部）。
- 详情与状态流转：详情弹窗展示报修信息，可切换 pending / processing / done。
- AI 排查建议：详情页点击按钮生成三条通俗、安全的建议，服务端调用豆包 Ark；建议随报修单保存；已有建议直接复用，避免重复消耗。
- 数据层：Supabase REST，两张表 repairs、repair_suggestions（建表脚本 supabase/schema.sql），同组按 group_id 隔离。

## 贡献与互审记录
- 说明：本仓库当前为单助理会话一次性搭建，尚未走完双人分支 / PR / 互审流程。
- A（页面与上线）功能 PR：（待补充）；B 的检查结论：（待补充）
- B（数据与 AI）功能 PR：（待补充）；A 的检查结论：（待补充）

## 提示词记录
- 首条自主提示词：（课堂两人各自保留，待补充）
- 代表性反馈 1：（现象 → 如何影响结果，待补充）
- 代表性反馈 2：（现象 → 如何影响结果，待补充）

## 关键文档
- 分工卡：[team-plan.md](./team-plan.md)
- AI 功能约定卡：[ai-agreement.md](./ai-agreement.md)
- 验收表：[test-record.md](./test-record.md)
- 需求变更（状态筛选）：前端筛选 tabs 与后端 status 过滤已实现；讨论与决定记录待补充
- 排错记录：合并冲突 / AI 调用失败等实际记录待补充

## 未完成 / 未验证事项（如实标注）
- 数据库：已复用恢复后的 Supabase 项目 `soabhtokvzuendcezubk`，`repairs`、`repair_suggestions` 两张表已在 SQL 编辑器创建并经 `information_schema` 核实存在，RLS 与 anon 策略已配置。
- 生产环境变量：7 项已在 Vercel 保存（SESSION_SECRET、TEST_USERS、DOUBAO_BASE_URL、DOUBAO_API_KEY、DOUBAO_MODEL、SUPABASE_URL、SUPABASE_ANON_KEY）；重新部署 9N9gFCf4Z 已按最新项目设置发布，函数可读取到这些变量。
- 端到端联调：双账号共享、状态同步、建议持久保存、跨账号可见、受控失败处理尚未在生产环境实测（详见 test-record.md 待联调清单）。
- 生产网址在本人网络的可访问性待复测；当前开发环境对 *.vercel.app 存在网络分流，无法在此环境验证线上页面。

## 安全说明
- AI 密钥、数据库密钥仅应放在 Vercel 环境变量（服务端），未写入前端代码、仓库或本报告。
- 报告中不记录账号密码与真实个人资料。
