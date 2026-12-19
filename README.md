# 排班 ICS feed（去識別化：檔案內只有日期 + 班別/休別，不含姓名）

每人一份：

- `off-days.ics` — 純日班（主 feed）
- `off-days-<10碼>.ics` — 純日班/純小夜/純大夜，只有休假日（全日）
- `work-days-<10碼>.ics` — 花花班，上班日 + 班別時間（日班 08:00-17:00、小夜 16:00-00:00、大夜 00:00-08:00）

`<10碼>` = 姓名 SHA256 前 10 碼，與姓名對應只留本地，不在此 repo。

Google Calendar → 其他日历 → 从 URL →

https://raw.githubusercontent.com/aalizzwall/schedule-ics/main/off-days.ics

Google 每 ~8-24h 重新抓。更新方式：`./push.sh <排班圖...>`。
