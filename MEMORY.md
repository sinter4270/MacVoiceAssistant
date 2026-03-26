# MEMORY.md - 长期记忆

_最后更新：2026-03-26_

## 用户信息

- 用户：吕帅龙
- 时区：Asia/Shanghai
- 平台：macOS 15.0.1 (Arm64)
- OpenClaw 版本：2026.3.23-2

## 系统配置

- 模型：MiniMax-M2.7 (context window 204800)
- 频道：Discord（11个账号全部在线）
- Gateway：运行中 (port 18789)

## 关于 Memory 插件

- 初始化日期：2026-03-26
- 状态：刚完成初始化，之前因文件不存在显示 unavailable

## 三省六部 Discord 联动系统（明朝内阁制）

- **司礼监** → 接旨（用户入口）
- **内阁** → 前置优化 + 生成执行计划
- **六部** → 执行任务
- **都察院** → push 后自动后置审查

完整流程：用户 → 司礼监接旨 → 内阁优化 → 司礼监派发 → 六部执行 → 都察院审查

## 项目：danghuangshang

- GitHub: https://github.com/wanikua/danghuangshang
- 包含三省六部 Discord 自动化协作系统
- 关键文档：docs/sansheng-flow.md、docs/discord-safety.md
- 安全配置核心：`allowBots: "mentions"` 防循环

## 待补充

- 用户的具体项目信息
- 偏好设置
- 重要决策记录
