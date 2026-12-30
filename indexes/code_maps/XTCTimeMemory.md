# CODE_MAP · XTCTimeMemory

- 包名：`com.xtc.timememory`
- 版本：`5.2.90.Develop_Qcom_AW_TimeMemory_J183_G3931934_D24fb1220` ｜ 应用名：时光记忆
- 源码目录：`sys/XTCTimeMemory/sources`
- java 文件数：6003

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.timememory.module.splash.view.SplashActivity`

### activity（41）
- 导出：8，其中无权限保护：8
- `com.xtc.web.core.jump.JumpManager` [exported]
- `com.xtc.web.client.activity.WebViewActivity` [exported] actions=browser
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.post.module.activity.RecordingActivity`
- `com.xtc.post.module.activity.BigPicturePageActivity`
- `com.xtc.post.module.activity.CheckSelfLetterActivity`
- `com.xtc.post.module.activity.LetterDetailActivity`
- `com.xtc.post.module.activity.PostContentActivity` [exported]
- `com.xtc.post.module.activity.PostListDetailActivity` [exported]
- `com.xtc.post.module.activity.DatePickActivity`
- `com.xtc.post.module.activity.DateSelectActivity`
- `com.xtc.post.module.activity.SelectLetterActivity`
- `com.xtc.post.module.activity.WritePostActivity` [exported]
- `com.xtc.post.module.activity.ContactManagerActivity` [exported] actions=contanct
- `com.xtc.post.module.activity.PostMainActivity`
- `com.xtc.timememory.module.state.view.SetStateActivity`
- `com.xtc.timememory.module.upload.view.SelectDataTypeActivity`
- `com.xtc.timememory.module.first_join.ActivityPageOne`
- `com.xtc.timememory.module.first_join.ActivityPageTwo`
- `com.xtc.timememory.module.first_join.ActivityPageThree`
- `com.xtc.timememory.module.memory.view.FamilysVisibleRangeActivity`
- `com.xtc.timememory.module.memory.widget.MonthPickerActivity`
- `com.xtc.timememory.module.upload.view.DatePickerActivity`
- `com.xtc.timememory.module.big_picture.BigPicturePageActivity`
- `com.xtc.timememory.module.visible.VisibleTypeActivity`
- `com.xtc.timememory.module.upload.view.SetPublishContentActivity`
- `com.xtc.timememory.module.upload.view.SelectPreContentActivity`
- `com.xtc.timememory.module.upload.view.ShareToPrivacyActivity`
- `com.xtc.timememory.module.record.view.ChattingRecordActivity`
- `com.xtc.timememory.module.photo.view.PreviewPhotoActivity`
- `com.xtc.timememory.module.video.view.PlayVideoActivity`
- `com.xtc.timememory.module.achievement.view.AchievementActivity`
- `com.xtc.timememory.module.upload.view.AboutActivity`
- `com.xtc.timememory.module.upload.view.PublishActivity`
- `com.xtc.timememory.module.vipinfo.MyVipActivity`
- `com.xtc.timememory.module.menu.MenuActivity`
- `com.xtc.timememory.module.notice.view.NoticeActivity`
- `com.xtc.timememory.module.memory.view.MemoryActivity` [exported] actions=activity
- `com.xtc.timememory.module.splash.view.SplashActivity` [exported] actions=MAIN

### service（8）
- 导出：3，其中无权限保护：3
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.downloadlib.service.NetworkMonitorService` [exported]
- `com.xtc.account.service.InitAccountService` [exported] actions=ACTION_INIT_ACCOUNT
- `com.xtc.timememory.module.record.service.RecordDownloadService`
- `com.xtc.timememory.module.photo.service.PhotoDownloadService`
- `com.xtc.timememory.module.video.service.VideoDownloadService`
- `com.xtc.timememory.module.push.service.IMService`
- `com.xtc.timememory.module.upload.service.PublishService` [exported] actions=service

### receiver（3）
- 导出：2，其中无权限保护：2
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.timememory.module.push.receiver.IMReceiver` actions=data

### provider（4）
- 导出：3，其中无权限保护：3
- `com.xtc.web.core.provider.JumpContentProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.timememory.timememory_cardwidget.recentThreeMemory.RecentThreeMemoryProvider` [exported]
- `android.support.v4.content.FileProvider`

## 包结构（Top 25）
- `android.support.v4`：440
- `com.bumptech.glide`：290
- `com.xtc.ui`：262
- `com.xtc.timememory`：192
- `android.support.v7`：187
- `com.alibaba.fastjson`：172
- `kotlinx.coroutines.flow`：167
- `rx.internal.operators`：163
- `com.j256.ormlite`：159
- `com.google.protobuf`：151
- `com.qiniu.android`：151
- `com.alibaba.sdk`：148
- `kotlinx.coroutines`：138
- `com.xtc.web`：132
- `org.conscrypt`：123
- `com.xtc.post`：122
- `com.airbnb.lottie`：108
- `com.xtc.utils`：104
- `com.xtc.cardwidget`：102
- `kotlin.collections`：100
- `kotlin`：96
- `com.xtc.im`：95
- `com.xtc.httplib`：93
- `com.xtc.bigdata`：92
- `kotlin.jvm.internal`：83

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
- `com.alibaba.fastjson.parser.JSONToken`
- `com.alibaba.fastjson.parser.deserializer.ExtraTypeProvider`
- `com.alibaba.fastjson.serializer.ASMSerializerFactory`
- `com.alibaba.fastjson.support.jaxrs.FastJsonProvider`
- `com.alibaba.sdk.android.oss.common.auth.HmacSHA1Signature`
- `com.alibaba.sdk.android.oss.common.auth.OSSAuthCredentialsProvider`
- `com.alibaba.sdk.android.oss.common.auth.OSSCredentialProvider`
- `com.alibaba.sdk.android.oss.common.auth.OSSCustomSignerCredentialProvider`
- `com.alibaba.sdk.android.oss.common.auth.OSSFederationCredentialProvider`
- `com.alibaba.sdk.android.oss.common.auth.OSSFederationToken`
- `com.alibaba.sdk.android.oss.common.auth.OSSPlainTextAKSKCredentialProvider`
- `com.alibaba.sdk.android.oss.common.auth.OSSStsTokenCredentialProvider`
- `com.alibaba.sdk.android.oss.common.utils.HttpdnsMini`
- `com.alibaba.sdk.android.oss.internal.BaseMultipartUploadTask`
- `com.alibaba.sdk.android.oss.internal.MultipartUploadTask`
- `com.alibaba.sdk.android.oss.internal.OSSAsyncTask`
- `com.alibaba.sdk.android.oss.internal.ObjectURLPresigner`
- `com.alibaba.sdk.android.oss.internal.ResumableUploadTask`
- `com.alibaba.sdk.android.oss.internal.SequenceUploadTask`
- `com.alibaba.sdk.android.oss.model.AbortMultipartUploadRequest`
- `com.alibaba.sdk.android.oss.model.AbortMultipartUploadResult`
- `com.alibaba.sdk.android.oss.model.CompleteMultipartUploadRequest`
- `com.alibaba.sdk.android.oss.model.CompleteMultipartUploadResult`
- `com.alibaba.sdk.android.oss.model.GeneratePresignedUrlRequest`
- `com.alibaba.sdk.android.oss.model.InitiateMultipartUploadRequest`
- `com.alibaba.sdk.android.oss.model.InitiateMultipartUploadResult`
- `com.alibaba.sdk.android.oss.model.ListMultipartUploadsRequest`
- `com.alibaba.sdk.android.oss.model.ListMultipartUploadsResult`
- `com.alibaba.sdk.android.oss.model.MultipartUpload`
- `com.alibaba.sdk.android.oss.model.MultipartUploadRequest`
- `com.alibaba.sdk.android.oss.model.ResumableUploadRequest`

