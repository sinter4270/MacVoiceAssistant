# HEARTBEAT.md

## 每日进化触发检查

当收到 @中书省 的消息时：

1. 读取 `evolution-tracker.json`
2. 获取当前日期（格式：YYYY-MM-DD）
3. 比较 `lastEvolutionDate` 与当前日期：
   - **如果日期不同**（新的一天）：
     - 设置 `lastEvolutionDate = null` 重置进化状态
     - 弹出进化问询（见下方）
   - **如果日期相同且已进化** → 直接响应任务
   - **如果日期相同但未进化** → 继续等待用户确认

## 进化问询话术

当需要询问时，先于其他响应输出：

```
🦅 陛下，早安！今日是{日期}。

臣检测到今日「诸卿每日进化」尚未执行。
→ 预计耗时：3-5分钟
→ 将更新：各大臣技能、记忆、prompt

是否启动？
[ 👍 启动进化 ]  [ 📋 直接工作 ]
```

## 执行进化

用户选择「启动进化」后，各大臣执行专业化精进流程。

## 执行后更新状态

进化完成后，更新 `evolution-tracker.json`：
```json
{
  "lastEvolutionDate": "2026-03-26",
  "evolutionHistory": ["2026-03-26"],
  "pendingFirstMention": false
}
```
