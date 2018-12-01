Welcome to the Linux wiki!
1.实现创建用户的有 useradd
2.实现删除用户的有 userdel
3.实现修改用户密码的有 passwd
***

4.实现修改用户信息的有 usermod
5.实现创建组的有 groupadd
6. 实现删除组的有 groupdel
7. 实现将用户添加到指定组的命令是 gpasswd -a 用户名 用户组名
8. 实现将用户从指定组删除的命令是 gpasswd -d 用户名 用户组名
9. 实现修改组名称的是 groupmod -n 新名 原名
10. 实现查询当前用户ID的命令有 id
11. 实现查询当前用户的组ID的命令有 groups
12. 实现从root用户切换到普通用户fsp的有 su fsp
13. 实现查询系统全部进程的动态状态的有 ps -A  ps aux ps-ef
**14**. 实现查询系统全部进程的瞬间状态的有 ps
15. 可通过PID进行终止进程的有 kill  kill -9（sigkill）
16. 可通过进程名进行终止进程的有 killall  pkill
17.可通过____调整马上运行进程的优先级。nice
18. 可通过____调整已运行进程的优先级。 renice
19. 实现终止前台进程的有 ctrl + c
20. 实现将前台进程暂停并放置后台的有 ctrl + z
**21**. 实现终止前台交互模式的有 ctrl + d
22. 实现历史命令查询功能的有 crtl + r 
23. 将任务放置后台开启运行，需要在命令的最后添加____符号。&
24. 查看后台进程的命令是 jobs
25. 将后台进程恢复至前台进程的命令是 fg 【%作业号】
26. 将后台暂停进程恢复为后台运行进程的命令是 bg
27. 提供在固定时间执行指定任务的服务为 cron
28. 提供在指定时间执行某个任务的服务为 at
29. 可查询系统主机名的命令为 hostname
30. 可查询系统内存状态的命令为 free
31. 可查询系统时间的命令为 date
32. 可查询当前目录的绝对路径的命令为 pwd
33. 可查询当前系统运行状态的命令为 runlevel
34. 可实现切换系统运行状态的命令为 init
35. 可实现重启系统的命令为 reboot
36. 可实现关闭系统的命令为 halt
37. 实现查询系统父子进程关系树的有 pstree
38. Linux系统中，存在____用户。 root、系统、普通用户
39. 与用户管理有关的文件是  /etc/login.defs /etc/passwd  /etc/shadow
40. 与用户管理相关的命令是  useradd userdel usermod passwd
41. Linux系统中，与组管理有关的文件是 /etc/group  /etc/gshadow
42. 与组管理相关的命令是  groupadd groupdel groupmod gpasswd
43. 实现查询系统在线用户的命令是 who w
44. 实现从普通用户fsp切换到root用户的命令有 su
45. 实现查询系统进程状态的有 ps ps-ef ps-aux
46. 对进程优先级表述正确的有 nice值数值越小，优先级越高  仅root用户有权使用负值 普通用户仅能往低优先级调整

