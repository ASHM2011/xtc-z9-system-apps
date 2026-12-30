# XTC Z9 系统应用索引（36 个）

> 本仓库单独收录 XTC Z9（ND01 / `msm8937_32go_nd01`，Android 8.1.0）的 36 个系统级应用反编译源码。
> 代码来自 `/system`、`/vendor` 的 `oat/arm/*.vdex`（quickened dex），经 carve + 修复 adler32/sha1 后用 jadx 反编译为明文 Java。
> 完整 158 个应用（含第三方、XTC 数据区 App、玩机工具）见主仓库：<https://github.com/ASHM2011/xtc-z9-reverse>
> 总 java 文件数：**198,095**（36 个系统应用）

## 1. XTC 系统级应用（36）

| 名称 | 包名 | 版本 | java 数 | 权限 | 组件(总/导/无权限) | 敏感权限 | 源码 |
|---|---|---|---|---|---|---|---|
| AppQualitySupervisor  | `com.xtc.aqs` | 2026033101-102921 | 31 | 0 | 1/1/0 |  | `sys/AppQualitySupervisor/sources` |
| XTCAlarmClock - 闹钟 | `com.xtc.alarmclock` | 5.4.60.Develop_Qcom_AW_AlarmClock_J368_G0bd64389 | 2786 | 18 | 27/12/11 | 悬浮窗,录内音,音频配置,开机,机主信息,任务,广域读,广域写,改WiFi,DNS读,写媒体 | `sys/XTCAlarmClock/sources` |
| XTCAlbum - 相册 | `com.xtc.album` | 1.2.83.Develop_AW_Album_J304_Gf39631c | 10084 | 23 | 67/34/32 | 读存储,写存储,改WiFi,开机,改WiFi配置,用户管理,悬浮窗,通讯录,收短信,读短信,广域读,广域写,DNS读,写媒体 | `sys/XTCAlbum/sources` |
| XTCAppUpdate - 应用中心 | `com.xtc.appupdate` | 5.7.81.Develop_Qcom_AW_AppUpdate_J453_Gf51e81c2_D8fd5bc17 | 3761 | 17 | 47/22/21 | 改WiFi,写存储,读存储,悬浮窗,重启,改电话状态,广域读,广域写,DNS读,写媒体 | `sys/XTCAppUpdate/sources` |
| XTCBleAddFriends - 加好友 | `com.xtc.bleaddfriend` | 5.0.61.Develop_Qcom_AW_BleAddFriend_J360_G46898779_D | 4360 | 16 | 22/10/9 | 机主信息,改WiFi,蓝牙特权,广域读,广域写,DNS读,悬浮窗 | `sys/XTCBleAddFriends/sources` |
| XTCCamera - 相机 | `com.xtc.camera.app` | 13.1.43.Develop_AW_Camera_J561_Gead59b9_D_Camera | 6210 | 28 | 43/27/26 | 录音,机主信息,读存储,写存储,改WiFi,开机,粗定位,改WiFi配置,用户管理,悬浮窗,相机,广域读,广域写,DNS读,写媒体 | `sys/XTCCamera/sources` |
| XTCCardPack - NFC公交地铁卡 | `com.xtc.cardpack` | 7.7.50.Develop_AW_CardPack_J196_Gf1153e2 | 5941 | 21 | 36/19/17 | 写安全设置,真实任务,机主信息,NFC,智能卡,读存储,写存储,音频配置,广域读,广域写,DNS读,改WiFi | `sys/XTCCardPack/sources` |
| XTCCloudService - 天才云 | `com.xtc.cloudservice` | 1.2.51.Develop_AW_CloudService_J87_Gb001caa_Da152d2fe | 5906 | 16 | 29/14/13 | 全包可见,读存储,写存储,机主信息,广域读,广域写,改WiFi,写媒体,DNS读 | `sys/XTCCloudService/sources` |
| XTCDatacenter - 数据中心 | `com.xtc.datacenter` | 13.0.50.Develop_Qcom_AW_DataCenter_J663_Gc74f942a80 | 9426 | 34 | 59/41/38 | 体征,粗定位,定位,相机,改WiFi,机主信息,写存储,写设置,录音,悬浮窗,通讯录,读存储,挂载,广域读,广域写,DNS读 | `sys/XTCDatacenter/sources` |
| XTCFunPhoto - 爱趣拍 | `com.xtc.funphoto` | 7.4.50.Develop_AW_FunPhoto_J252_Gfb3ce4d | 10738 | 18 | 38/19/18 | 录音,相机,音频配置,写存储,读存储,广域读,广域写,悬浮窗,系统相机,DNS读 | `sys/XTCFunPhoto/sources` |
| XTCHealthCheck - 健康监测 | `com.xtc.healthcheck` | 1.9.25.Develop_Qcom_AW_Health_J328_G185741b | 5068 | 12 | 44/20/19 | 体征,广域读,广域写,DNS读,改WiFi,悬浮窗 | `sys/XTCHealthCheck/sources` |
| XTCIntelligentIdentify - 智能识物 | `com.xtc.intelligentIdentify` | 6.5.51.Develop_Qcom_AW_IntelligentIdentify_J290_G377fb6f | 5029 | 14 | 12/6/5 | 相机,系统相机,广域读,广域写,DNS读,改WiFi | `sys/XTCIntelligentIdentify/sources` |
| XTCLauncher - 手表桌面 | `com.xtc.i3launcher` | 14.6.56.Develop_Qcom_AW_Launcher_J2650_G95a202a2d9 | 15250 | 78 | 278/197/183 | 强停,蓝牙特权,初始化数据,通讯录,改通讯录,录音,拨号,机主信息,监听拨号,读存储,写存储,改WiFi,发短信,读短信,收短信,定位,粗定位,关机,相机,音频配置,杀后台,挂载,Usage,改配置,流量史,改时间,装包,重启,清数据,改电话状态,连接内部,活动监视,悬浮窗,开机,写设置,写安全设置,特权拨号,通话记录,写通话记录,全包可见,广域读,广域写,DNS读,任务,读日志,写媒体 | `sys/XTCLauncher/sources` |
| XTCMessage - 短信 | `com.xtc.message` | 5.8.02.Develop_AW_Message_J134_G9ab3018 | 4892 | 15 | 36/17/12 | 读短信,收短信,发短信,写设置,任务,通讯录,广域读,广域写,DNS读 | `sys/XTCMessage/sources` |
| XTCMigration - 换表助手 | `com.xtc.migration` | 7.8.00.Develop_Qcom_AW_Migration_J384_Gcb82cab6 | 2858 | 17 | 17/9/8 | 改WiFi,写存储,读存储,定位,粗定位,写设置,机主信息,广域读,广域写,写媒体,DNS读 | `sys/XTCMigration/sources` |
| XTCMmiTest - MmiTest | `com.xtc.mmitest` | 1.22_a4de926 | 647 | 36 | 12/3/3 | 相机,机主信息,开机,改电话状态,拨号,改WiFi,定位,粗定位,写存储,挂载,特权拨号,录内音,录音,悬浮窗,强停,读存储,写设置,写安全设置,关机,重启,NFC | `sys/XTCMmiTest/sources` |
| XTCMoment - 好友圈 | `com.xtc.moment` | 5.5.70.Develop_AW_Moment_J649_G1fdb7ff_Dc3e4609c | 10197 | 25 | 65/30/29 | 写存储,读存储,定位,粗定位,通讯录,任务,杀后台,全包可见,广域读,广域写,改WiFi,悬浮窗,DNS读,写媒体 | `sys/XTCMoment/sources` |
| XTCMotion - 计步 | `com.xtc.motion` | 5.2.50.AW_Motion_J43_Ge0c254d_De5133630 | 4377 | 13 | 13/5/4 | 通讯录,广域读,广域写,DNS读,写媒体,改WiFi | `sys/XTCMotion/sources` |
| XTCPersonalCenter - 个人中心 | `com.xtc.personalcenter` | 1.3.95.Develop_Qcom_AW_PersonalCenter_New_J328_G6bebc2c32_Dcfe06620 | 7409 | 21 | 57/19/18 | 改WiFi,写存储,重启,悬浮窗,通讯录,写设置,写安全设置,广域读,广域写,DNS读,读存储,写媒体 | `sys/XTCPersonalCenter/sources` |
| XTCPhotoLearn - 拍立查 | `com.xtc.photolearn` | 12.8.80.Develop_Qcom_AW_PhotoLearn_J305_G7bf954e3 | 4695 | 12 | 23/10/9 | 相机,广域读,广域写,系统相机,DNS读 | `sys/XTCPhotoLearn/sources` |
| XTCSelfTest - SelfTest | `com.xtc.selftest` | 2026090906-173423 | 3238 | 24 | 210/15/15 | 粗定位,定位,改WiFi,机主信息,相机,录音,音频配置,写设置,写安全设置,写存储,体征,重启 | `sys/XTCSelfTest/sources` |
| XTCSetting - 手表设置 | `com.xtc.setting` | 14.6.10.Develop_Qcom_AW_Setting_J1163_G874330e92 | 6381 | 38 | 196/88/86 | 拨号,改WiFi,改时间,关机,粗定位,定位,开机,挂载,写存储,重启,悬浮窗,机主信息,读短信,写设置,写安全设置,广域读,广域写,读存储,写媒体,DNS读 | `sys/XTCSetting/sources` |
| XTCSport - 运动 | `com.xtc.sport` | 11.6.33.Develop_AW_Sport_J645_Ga36bcdc_D | 5798 | 25 | 126/16/15 | 通讯录,粗定位,定位,相机,体征,读存储,写存储,杀后台,广域读,广域写,DNS读,改WiFi,悬浮窗 | `sys/XTCSport/sources` |
| XTCSysAgent - systemAgent | `com.xtc.systemagent` | 2.4.27.AW_SysAgent_J99_G97de394 | 2500 | 38 | 15/11/10 | 开机,体征,改时间,拨号,机主信息,监听拨号,装包,读存储,写存储,初始化数据,重启,清数据,改WiFi,发短信,读短信,收短信,定位,粗定位,强停,改电话状态,写媒体,DNS读,写设置,读日志 | `sys/XTCSysAgent/sources` |
| XTCSystemUI - SystemUI | `com.android.systemui` | 1.8.00.Develop_AW_XtcSystemUI_J168_Gc23339b | 5079 | 42 | 16/8/5 | 开机,读存储,写存储,写媒体,dump,写设置,写安全设置,改WiFi,悬浮窗,录音,广域读,广域写,DNS读 | `sys/XTCSystemUI/sources` |
| XTCSystemUpdate - 系统升级 | `com.xtc.systemupdate_i11` | 5.8.51.Develop_Qcom_AW_SystemUpdate_J346_G4300435 | 3633 | 25 | 32/26/24 | 开机,改WiFi,机主信息,重启,写存储,挂载,悬浮窗,写媒体,定位,广域读,广域写,DNS读,读存储 | `sys/XTCSystemUpdate/sources` |
| XTCTheme - 个性主题 | `com.xtc.theme` | 14.6.50.Develop_Qcom_AW_Theme_J879_G56acf56a3 | 8267 | 18 | 110/59/58 | 写存储,读存储,杀后台,强停,广域读,广域写,写媒体,改WiFi,悬浮窗,DNS读 | `sys/XTCTheme/sources` |
| XTCTimeManager - 时间大师 | `com.xtc.timemanager` | 1.3.52.Develop_Qcom_AW_TimeManager_J34_G1727ab7_Da6765e37 | 2524 | 14 | 53/23/22 | 读存储,开机,通讯录,广域读,广域写,DNS读,写媒体 | `sys/XTCTimeManager/sources` |
| XTCTimeMemory - 时光记忆 | `com.xtc.timememory` | 5.2.90.Develop_Qcom_AW_TimeMemory_J183_G3931934_D24fb1220 | 6003 | 15 | 56/16/15 | 任务,读存储,广域读,广域写,改WiFi,DNS读,写媒体,悬浮窗 | `sys/XTCTimeMemory/sources` |
| XTCVAssistant - 天才助手 | `com.xtc.vassistant` | 1.9.01.Develop_AW_Vassistant_J378_G2f40ec0 | 8547 | 14 | 38/19/18 | 录音,重启,写安全设置,读存储,广域读,广域写,DNS读 | `sys/XTCVAssistant/sources` |
| XTCValidationTest  | `com.xtc.validationtest` | 1.0.020210120 | 72 | 9 | 4/1/1 | 粗定位,改WiFi,机主信息,相机 | `sys/XTCValidationTest/sources` |
| XTCVideoChat - 视频通话 | `com.xtc.videochat` | 7.1.08.Develop_AW_VideoChat_J696_Gd2e550e | 4528 | 17 | 18/8/7 | 写设置,强停,相机,录音,机主信息,读存储,通讯录,广域读,广域写,写媒体,系统相机,DNS读,悬浮窗 | `sys/XTCVideoChat/sources` |
| XTCWeather - 天气 | `com.xtc.weather` | 5.4.71.Develop_AW_Weather_J149_G7f3cfe0 | 7246 | 15 | 24/14/12 | 粗定位,定位,广域读,广域写,DNS读 | `sys/XTCWeather/sources` |
| XTCWeichat - 微聊 | `com.xtc.weichat` | 5.8.71.Develop_Qcom_AW_Weichat_J1008_Gb2d7fc36f7 | 8075 | 34 | 132/56/53 | 写存储,录音,音频配置,任务,通讯录,杀后台,粗定位,定位,改配置,全包可见,读存储,改WiFi,悬浮窗,蓝牙特权,广域读,广域写,机主信息,DNS读,写媒体 | `sys/XTCWeichat/sources` |
| XtcInCallUI - Phone | `com.xtc.xtcdialer` | 8.1.0 | 78 | 44 | 3/2/0 | 拨号,通讯录,改通讯录,通话记录,写通话记录,账户,定位,粗定位,监听拨号,NFC,机主信息,音频配置,改电话状态,写存储,写设置,开机,发短信,悬浮窗,用户管理,相机,跨用户 | `sys/XtcInCallUI/sources` |
| XTCService  | `com.xtc.xws` | 11.3.17.Develop_J282 | 6461 | 26 | 11服务/17接收器/9提供器 | 见 §2.1.1 | `sys/XTCService/sources` |
