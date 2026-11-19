capture_time : 2026-11-19 09:00
purpose      : 黑盒探测器失联告警的第一次测试
result       : 未观测到任何状态（告警状态读取返回空字符串）
root_cause   : 脚本里的状态读取函数写错，把 -join 挂在了 ForEach-Object 后面，
               被当成第二个位置参数，导致每次返回空，所有判断都失效
correction   : 修正函数后重测，得到 pending 20.4 秒、firing 71 到 90.5 秒、解除 30.2 秒，
               见 evidence/2026-11-19-0905-drill-blackbox-down/
keep_reason  : 保留这次无效测量，提醒'脚本没报错不等于测到了东西'
