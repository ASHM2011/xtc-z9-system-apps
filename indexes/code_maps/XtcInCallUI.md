# CODE_MAP · XtcInCallUI

- 包名：`com.xtc.xtcdialer`
- 版本：`8.1.0` ｜ 应用名：Phone
- 源码目录：`sys/XtcInCallUI/sources`
- java 文件数：78

## 入口 / 组件
- LAUNCHER Activity：无（系统服务型/无界面，或静态注册被剥离）

### service（1）
- 导出：1，其中无权限保护：0
- `com.xtc.xtcdialer.XtcInCallServiceImpl` [exported, perm=BIND_INCALL_SERVICE] actions=InCallService

### receiver（2）
- 导出：1，其中无权限保护：0
- `com.xtc.xtcdialer.XtcCallReceiver` [exported, perm=XTC_CALL] actions=ACTION_THERMAL_HANG_UP,ACTION,END_CALL
- `com.xtc.xtcdialer.XtcDialerApplication$NotificationBroadcastReceiver` actions=ACTION_HANG_UP_ONGOING_CALL

## 包结构（Top 25）
- `android.support.v4`：40
- `com.xtc.xtcdialer`：22
- `android.support.annotation`：6
- `com.android.ex`：5
- `com.xtc.telephony`：3
- `org.codeaurora.ims`：2

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `android.support.v4.media.session.MediaSessionCompat$Token`
- `com.xtc.xtcdialer.AudioModeProvider`

