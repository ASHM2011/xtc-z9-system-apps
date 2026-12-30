# CODE_MAP · XTCBleAddFriends

- 包名：`com.xtc.bleaddfriend`
- 版本：`5.0.61.Develop_Qcom_AW_BleAddFriend_J360_G46898779_D` ｜ 应用名：加好友
- 源码目录：`sys/XTCBleAddFriends/sources`
- java 文件数：4360

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.bleaddfriend.ui.AddFriendMainActivity`

### activity（13）
- 导出：5，其中无权限保护：5
- `com.xtc.web.core.jump.JumpManager` [exported]
- `com.xtc.web.client.activity.WebViewActivity` [exported] actions=browser
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.compliance.permission.view.request.RequestPermissionActivity` actions=ACTION_REQUEST_PERMISSION
- `com.xtc.compliance.permission.view.manage.ManagePermissionActivity` actions=ACTION_MANAGE_PERMISSION
- `com.xtc.bleaddfriend.ui.SinglePShowH5Activity` [exported]
- `com.xtc.bleaddfriend.ui.ShowH5Activity` [exported]
- `com.xtc.bleaddfriend.ui.ShowLuckyEggActivity`
- `com.xtc.bleaddfriend.ui.AboutBleAddFriendActivity`
- `com.xtc.bleaddfriend.ui.ScanActivity`
- `com.xtc.bleaddfriend.ui.AddFriendMainActivity` [exported] actions=MAIN,deeplink

### service（3）
- 导出：0，其中无权限保护：0
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.bleaddfriend.service.BleManagerService`
- `com.xtc.bleaddfriend.service.AddFriendsService`

### receiver（3）
- 导出：3，其中无权限保护：3
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.bleaddfriend.receiver.PushReceiver` [exported] actions=data

### provider（3）
- 导出：2，其中无权限保护：2
- `org.extra.tools.ContextProvider`
- `com.xtc.web.core.provider.JumpContentProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]

## 包结构（Top 25）
- `android.support.v4`：440
- `com.bumptech.glide`：290
- `com.xtc.ui`：262
- `android.support.v7`：177
- `rx.internal.operators`：163
- `com.j256.ormlite`：159
- `com.google.protobuf`：151
- `com.xtc.web`：135
- `com.xtc.bleaddfriend`：130
- `com.airbnb.lottie`：108
- `com.xtc.utils`：102
- `com.xtc.im`：98
- `com.xtc.httplib`：93
- `com.xtc.bigdata`：92
- `kotlin`：81
- `kotlin.collections`：77
- `kotlin.jvm.internal`：77
- `rx.internal.util`：68
- `com.xtc.ultraframework`：64
- `com.google.gson`：63
- `com.xtc.compliance`：56
- `androidx.annotation`：55
- `com.xtc.assistantapi`：54
- `com.xtc.shareapi`：54
- `android.support.annotation`：51

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `android.support.v4.animation.AnimatorProvider`
- `android.support.v4.animation.AnimatorUpdateListenerCompat`
- `android.support.v4.animation.GingerbreadAnimatorCompatProvider`
- `android.support.v4.animation.HoneycombMr1AnimatorCompatProvider`
- `android.support.v4.app.BackStackRecord`
- `android.support.v4.content.AsyncTaskLoader`
- `android.support.v4.content.FileProvider`
- `android.support.v4.content.ModernAsyncTask`
- `android.support.v4.media.VolumeProviderCompat`
- `android.support.v4.media.VolumeProviderCompatApi21`
- `android.support.v4.net.DatagramSocketWrapper`
- `android.support.v4.os.AsyncTaskCompat`
- `android.support.v4.os.AsyncTaskCompatHoneycomb`
- `android.support.v4.os.CancellationSignal`
- `android.support.v4.os.CancellationSignalCompatJellybean`
- `android.support.v4.view.ActionProvider`
- `android.support.v4.view.AsyncLayoutInflater`
- `android.support.v4.view.ViewPropertyAnimatorUpdateListener`
- `android.support.v4.view.accessibility.AccessibilityNodeProviderCompat`
- `android.support.v4.view.accessibility.AccessibilityNodeProviderCompatJellyBean`
- `android.support.v4.view.accessibility.AccessibilityNodeProviderCompatKitKat`
- `android.support.v4.view.accessibility.AccessibilityRecordCompat`
- `android.support.v4.view.accessibility.AccessibilityRecordCompatIcs`
- `android.support.v4.view.accessibility.AccessibilityRecordCompatIcsMr1`
- `android.support.v4.view.accessibility.AccessibilityRecordCompatJellyBean`
- `android.support.v7.util.AsyncListUtil`
- `android.support.v7.util.BatchingListUpdateCallback`
- `android.support.v7.util.ListUpdateCallback`
- `android.support.v7.widget.ShareActionProvider`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.j256.ormlite.stmt.PreparedUpdate`
- `com.j256.ormlite.stmt.UpdateBuilder`
- `com.j256.ormlite.stmt.mapped.MappedUpdate`
- `com.j256.ormlite.stmt.mapped.MappedUpdateId`
- `com.tencent.mmkv.MMKVContentProvider`
- `com.xtc.assistantapi.custom.message.ClickLinkPayload`
- `com.xtc.assistantapi.custom.message.RecoverClickLinkPayload`
- `com.xtc.assistantapi.message.Payload`
- `com.xtc.assistantapi.message.PayloadConfig`
- `com.xtc.bigdata.collector.encapsulation.entity.event.MonitorURLEvent`
- `com.xtc.bigdata.common.utils.AbsAsyncBroadcastReceiver`
- `com.xtc.bigdata.common.utils.ExecutorProvider`
- `com.xtc.bigdata.monitor.anr.ANRMonitor`
- `com.xtc.bigdata.monitor.anr.LooperMonitor`
- `com.xtc.bigdata.monitor.performance.PerfMonitor`
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver`
- `com.xtc.compliance.privacy.entity.UpdateConfig`
- `com.xtc.dns.provider.HttpDnsContentProvider`
- `com.xtc.httplib.annotation.NoNeedToken`
- `com.xtc.httplib.annotation.ShutdownLocationAllow`
- `com.xtc.httplib.auth.HttpTokenExpireManager`
- `com.xtc.httplib.bean.EncryptData`
- `com.xtc.httplib.confupdate.ConfUpdatesInfoManager`
- `com.xtc.httplib.confupdate.HttpConfUpdate`
- `com.xtc.httplib.constant.HttpTokenState`
- `com.xtc.httplib.constant.RsaEncryptType`
- `com.xtc.httplib.okhttp.ConfUpdateInterceptor`
- `com.xtc.httplib.okhttp.LogInterceptor`
- `com.xtc.httplib.okhttp.MonitorInterceptor`

