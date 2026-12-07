# 最终报告（docs/final-report.md）

> 验收交付前由两人核对补充：正式网站链接、仓库链接、发布 PR、部署版本、双方功能 PR 与互审结论。
> 本报告只记录真实已发生的内容；未实测项如实标注“未测”，不冒充通过。

## 交付链接
- 正式网站（自定义域名）：https://wangchengyang08.rangzijigenghao.online （Production，HTTP 200，已实测接口链路）
- 备用默认域名：https://smart-repair-nine.vercel.app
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
- 数据库：复用 Supabase 项目 `soabhtokvzuendcezubk`，`repairs`、`repair_suggestions` 两表已创建；生产实测登录、报修入库、建议保存、状态持久化均走通 Supabase。
- 生产环境变量：7 项已在 Vercel 保存并由生产部署读取（SESSION_SECRET、TEST_USERS、DOUBAO_BASE_URL、DOUBAO_API_KEY、DOUBAO_MODEL、SUPABASE_URL、SUPABASE_ANON_KEY）。
- 已在生产环境实测通过：未登录 401、双账号登录、同组共享、状态流转与同步、状态筛选、AI 建议生成/保存/复用、跨账号可读、非法状态 400、不存在单据 404（详见 test-record.md 生产留痕）。
- 剩余未测：受控模拟 AI / 数据库故障时的容错保留（代码已做分支，未人为注入故障）；前端页面在浏览器中的目视渲染与交互观感。

## 安全说明
- AI 密钥、数据库密钥仅应放在 Vercel 环境变量（服务端），未写入前端代码、仓库或本报告。
- 报告中不记录账号密码与真实个人资料。
