# CODE_MAP · XTCPersonalCenter

- 包名：`com.xtc.personalcenter`
- 版本：`1.3.95.Develop_Qcom_AW_PersonalCenter_New_J328_G6bebc2c32_Dcfe06620` ｜ 应用名：个人中心
- 源码目录：`sys/XTCPersonalCenter/sources`
- java 文件数：7409

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.business.personalcenter.module.splash.SplashActivity`

### activity（45）
- 导出：11，其中无权限保护：11
- `com.xtc.web.core.jump.JumpManager` [exported]
- `com.xtc.web.client.activity.WebViewActivity` [exported] actions=browser
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.resource.web.WebViewActivity` [exported]
- `com.xtc.plugin.personal.module.todaygoldensentence.ShareSentenceActivity` [exported]
- `com.xtc.state.home.FirstSetStateActivity` [exported] actions=FirstSetStateActivity
- `com.xtc.state.home.LikeDetailsActivity`
- `com.xtc.state.home.FriendStateListActivity`
- `com.xtc.state.home.StateLookActivity` [exported] actions=StateLookActivity
- `com.xtc.state.home.SetStateActivity` [exported] actions=SetStateActivity
- `com.xtc.compliance.permission.view.request.RequestPermissionActivity` actions=ACTION_REQUEST_PERMISSION
- `com.xtc.compliance.permission.view.manage.ManagePermissionActivity` actions=ACTION_MANAGE_PERMISSION
- `com.xtc.business.personalcenter.module.sport.SportPraiseActivity`
- `com.xtc.business.personalcenter.widget.PersonalCardActivity`
- `com.xtc.business.personalcenter.module.grade.PointDetailActivity`
- `com.xtc.business.personalcenter.module.grade.PointActivity`
- `com.xtc.business.personalcenter.personal_cardwidget.ActivityShowMedalDetail` [exported] actions=ActivityShowMedalDetail
- `com.xtc.business.personalcenter.more.PersonalLikeActivity`
- `com.xtc.business.personalcenter.module.prerogative.view.ChangePersonalBgActivity`
- `com.xtc.business.personalcenter.module.home.PersonalMainActivity` [exported] actions=PersonalMainActivity
- `com.xtc.business.personalcenter.edit.AchievementActivity`
- `com.xtc.business.personalcenter.edit.BiuFriendActivity`
- `com.xtc.business.personalcenter.edit.EditPersonalInfoActivity`
- `com.xtc.business.personalcenter.module.friends.detail.FriendDetailActivity`
- `com.xtc.business.personalcenter.module.home.AboutPersonalCenterActivity`
- `com.xtc.business.personalcenter.module.friends.list.FriendListActivity`
- `com.xtc.business.personalcenter.more.MorePersonalInfoActivity`
- `com.xtc.business.personalcenter.module.signature.UpdateSignatureActivity`
- `com.xtc.business.personalcenter.module.giftrecord.view.GiftRecordActivity`
- `com.xtc.business.personalcenter.module.accountinfo.AccountInfoActivity`
- `com.xtc.business.personalcenter.module.likerule.LikeRuleShowActivity`
- `com.xtc.business.personalcenter.module.likerecord.LikeRecordActivity`
- `com.xtc.business.personalcenter.module.authorizeapp.view.ChoosePermissionActivity`
- `com.xtc.business.personalcenter.module.authorizeapp.view.AuthorizeAppActivity`
- `com.xtc.business.personalcenter.module.newwatch.NewWatchSignInActivity`
- `com.xtc.business.personalcenter.module.head.HeadActivity`
- `com.xtc.business.personalcenter.module.realname.RealNameActivity`
- `com.xtc.business.personalcenter.module.phone.PhoneNumActivity`
- `com.xtc.business.personalcenter.module.name.NameActivity`
- `com.xtc.business.personalcenter.module.sex.SexActivity`
- `com.xtc.business.personalcenter.module.birthday.BirthDayActivity`
- `com.xtc.business.personalcenter.module.personalinfo.view.PersonalInfoActivity` [exported] actions=PersonalInfo
- `com.xtc.business.personalcenter.module.splash.SplashActivity` [exported] actions=MAIN

### service（2）
- 导出：0，其中无权限保护：0
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.business.personalcenter.keepalive.KeepAliveService`

### receiver（3）
- 导出：2，其中无权限保护：2
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.personalcenter.receiver.PersonalPushReceiver` actions=data

### provider（7）
- 导出：6，其中无权限保护：6
- `com.xtc.web.core.provider.JumpContentProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.state.providers.StateProvider` [exported]
- `android.support.v4.content.FileProvider`
- `com.xtc.business.personalcenter.personal_cardwidget.business.BusinessCardWidgetProvider` [exported]
- `com.xtc.business.personalcenter.personal_cardwidget.medal.MedalWidgetProvider` [exported]
- `com.xtc.business.personalcenter.module.prerogative.provider.PrerogativeContentProvider` [exported]

## 包结构（Top 25）
- `e.c.a`：554
- `com.xtc.plugin`：283
- `com.xtc.ui`：266
- `e.d.a`：260
- `com.xtc.business`：210
- `kotlinx.coroutines.flow`：194
- `d.b.k`：193
- `com.j256.ormlite`：179
- `e.b.a`：155
- `com.qiniu.android`：151
- `com.alibaba.sdk`：147
- `com.xtc.web`：136
- `k.q.b`：129
- `d.b.l`：126
- `g.a`：124
- `org.conscrypt`：123
- `e.g.a`：108
- `e.k.c`：106
- `com.xtc.shareapi`：99
- `e.a.a`：99
- `com.xtc.httplib`：96
- `com.xtc.bigdata`：92
- `e.k.b0`：90
- `f.h1`：77
- `kotlinx.coroutines.channels`：76

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `android.support.v4.content.FileProvider`
- `android.support.v4.content.ModernAsyncTask`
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
- `com.alibaba.sdk.android.oss.model.ResumableUploadResult`
- `com.alibaba.sdk.android.oss.model.UploadPartRequest`
- `com.alibaba.sdk.android.oss.model.UploadPartResult`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.google.webp.libwebpJNI`
- `com.j256.ormlite.sqlcipher.DatabaseEncrypted`
- `com.j256.ormlite.stmt.PreparedUpdate`
- `com.j256.ormlite.stmt.UpdateBuilder`
- `com.j256.ormlite.stmt.mapped.MappedUpdate`
- `com.j256.ormlite.stmt.mapped.MappedUpdateId`
- `com.qiniu.android.collect.UploadInfoReporter`
- `com.qiniu.android.dns.Record`
- `com.qiniu.android.dns.RecordSorter`
- `com.qiniu.android.http.dns.HttpDns`
- `com.qiniu.android.http.metrics.UploadMetrics`
- `com.qiniu.android.http.metrics.UploadRegionRequestMetrics`
- `com.qiniu.android.http.metrics.UploadSingleRequestMetrics`
- `com.qiniu.android.http.metrics.UploadTaskMetrics`
- `com.qiniu.android.http.networkStatus.UploadServerNetworkStatus`
- `com.qiniu.android.http.request.IUploadRegion`
- `com.qiniu.android.http.request.IUploadServer`
- `com.qiniu.android.http.request.UploadRequestInfo`
- `com.qiniu.android.http.request.UploadRequestState`
- `com.qiniu.android.http.serverRegion.UploadDomainRegion`
- `com.qiniu.android.http.serverRegion.UploadServer`
- `com.qiniu.android.http.serverRegion.UploadServerFreezeManager`
- `com.qiniu.android.http.serverRegion.UploadServerFreezeUtil`
- `com.qiniu.android.storage.BaseUpload`
- `com.qiniu.android.storage.ConcurrentResumeUpload`
- `com.qiniu.android.storage.FileRecorder`

