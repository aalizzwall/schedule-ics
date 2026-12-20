# 排班 ICS feed（去識別化：檔案內只有日期 + 班別/休別，不含姓名）

一人一份，檔名不分班別（换班別不换 URL）：

- `off-days.ics` — 主 feed
- `<10碼>.ics` — 其他人一份

`<10碼>` = 姓名 SHA256 前 10 碼，姓名對應只留本地，不在此 repo。

內容依班別：

- 純日班 / 純小夜 / 純大夜 → 休假日（全日事件：休息/例休/補休/特休/國定）
- 花花班（日班與大小夜混合） → 上班日 + 時間（日班 08:00-17:00、小夜 16:00-00:00、大夜 00:00-08:00）

Google Calendar → 其他日历 → 从 URL →

https://raw.githubusercontent.com/aalizzwall/schedule-ics/main/off-days.ics

Google 每 ~8-24h 重新抓。更新方式：`./push.sh <排班圖...>`。
