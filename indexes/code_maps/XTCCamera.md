# CODE_MAP · XTCCamera

- 包名：`com.xtc.camera.app`
- 版本：`13.1.43.Develop_AW_Camera_J561_Gead59b9_D_Camera` ｜ 应用名：相机
- 源码目录：`sys/XTCCamera/sources`
- java 文件数：6210

## 入口 / 组件
- **LAUNCHER Activity**：`com.github.moduth.blockcanary.ui.DisplayActivity`, `com.xtc.camera.app.module.video.view.CameraRecordVideoActivity`, `com.xtc.camera.app.module.takephoto.view.TakePhotoMainActivity`, `com.xtc.camera.app.module.integrate.main.view.CameraActivity`

### activity（16）
- 导出：10，其中无权限保护：10
- `com.xtc.web.core.jump.JumpManager` [exported]
- `com.xtc.web.client.activity.WebViewActivity` [exported] actions=browser
- `com.github.moduth.blockcanary.ui.DisplayActivity` [exported] actions=MAIN
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.camera.app.module.fasttransfer.view.FastTransferActivity`
- `com.xtc.camera.app.module.integrate.main.view.ShareActivity` [exported]
- `com.xtc.camera.app.module.integrate.main.view.AboutCameraActivity`
- `com.xtc.camera.app.module.integrate.main.view.TakePhotoModeActivity`
- `com.xtc.camera.app.module.integrate.main.view.ChooseCameraActivity` [exported] actions=CHOOSE_CAMERA_ACTIVITY
- `com.xtc.camera.app.module.integrate.main.view.CommonCameraActivity` [exported]
- `com.xtc.camera.app.module.video.view.CameraRecordVideoActivity` [exported] actions=VIDEO_CAPTURE,VIDEO_CAMERA,MAIN
- `com.xtc.camera.app.module.emoticon.EmoticonMainActivity` [exported] actions=EMOTICON_PHOTOGRAPH
- `com.xtc.camera.app.module.takephoto.view.TakePhotoMainActivity` [exported] actions=IMAGE_CAPTURE,STILL_IMAGE_CAMERA,photo
- `com.xtc.camera.app.module.integrate.main.view.CameraActivity` [exported] actions=MAIN,target,TargetActivity

### service（12）
- 导出：2，其中无权限保护：2
- `com.xtc.model.common.download.ModelDownloadService`
- `com.xtc.album.nsfw.rollback.service.AlbumNsfwRollBackService`
- `com.xtc.album.nsfw.recognize.service.AlbumNsfwRecognizeService`
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.downloadlib.service.NetworkMonitorService` [exported]
- `com.xtc.camera.app.module.integrate.main.VoiceAssistant.CameraVoiceAssistantService` [exported] actions=directive
- `com.xtc.camera.app.module.fasttransfer.manager.fileserver.services.TransferServerService`
- `com.xtc.camera.app.module.emoticon.util.EmoticonDownloadService`
- `com.xtc.camera.app.service.StickerUpdateCheckService`
- `com.xtc.camera.app.module.sticker.StickerDownloadService`
- `com.xtc.camera.app.service.SyncDataService`
- `com.baidu.speech.VoiceRecognitionService`

### receiver（5）
- 导出：5，其中无权限保护：5
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.camera.app.receiver.CameraImReceiver` [exported] actions=data
- `com.xtc.camera.app.receiver.SyncDataReceiver` [exported] actions=SYNC_DATA_CAMERA
- `com.xtc.camera.app.receiver.ModuleSwitchReceiver` [exported] actions=INIT_ACTION,FUN_DATA_INIT_COMPLETE

### provider（10）
- 导出：10，其中无权限保护：10
- `com.xtc.web.core.provider.JumpContentProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.camera.app.module.emoticon.provider.EmoticonProvider` [exported] actions=provider
- `com.xtc.camera.app.provider.CameraSettingProvider` [exported]
- `com.xtc.camera.app.module.config.provider.RotationProvider` [exported]
- `com.xtc.camera.app.module.config.provider.RKProvider` [exported]
- `com.xtc.camera.app.module.config.provider.WakeUpProvider` [exported]
- `com.xtc.camera.app.module.config.provider.WatermarkProvider` [exported]
- `com.xtc.camera.app.module.beauty.provider.BeautyProvider` [exported]
- `com.xtc.camera.app.module.config.provider.CameraConfigProvider` [exported]

## 包结构（Top 25）
- `com.xtc.camera`：553
- `org.apache.commons`：329
- `com.bumptech.glide`：288
- `android.support.v4`：234
- `com.googlecode.mp4parser`：221
- `org.checkerframework.checker`：208
- `android.support.v7`：186
- `com.j256.ormlite`：179
- `kotlinx.coroutines.flow`：171
- `rx.internal.operators`：163
- `com.alibaba.fastjson`：157
- `com.google.protobuf`：151
- `com.qiniu.android`：145
- `kotlinx.coroutines`：141
- `com.qiniu.pili`：133
- `org.conscrypt`：120
- `com.coremedia.iso`：114
- `org.mp4parser.aspectj`：113
- `com.airbnb.lottie`：108
- `com.xtc.bigdata`：92
- `com.qiniu.droid`：83
- `kotlin.jvm.internal`：83
- `kotlinx.coroutines.channels`：79
- `com.google.gson`：73
- `org.greenrobot.greendao`：73

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `android.arch.lifecycle.ViewModelProvider`
- `android.support.v4.app.BackStackRecord`
- `android.support.v4.content.AsyncTaskLoader`
- `android.support.v4.content.FileProvider`
- `android.support.v4.content.ModernAsyncTask`
- `android.support.v4.net.DatagramSocketWrapper`
- `android.support.v4.os.CancellationSignal`
- `android.support.v4.view.ActionProvider`
- `android.support.v4.view.AsyncLayoutInflater`
- `android.support.v4.view.ViewPropertyAnimatorUpdateListener`
- `android.support.v4.view.accessibility.AccessibilityNodeProviderCompat`
- `android.support.v4.view.accessibility.AccessibilityRecordCompat`
- `android.support.v7.recyclerview.extensions.AsyncDifferConfig`
- `android.support.v7.recyclerview.extensions.AsyncListDiffer`
- `android.support.v7.util.AdapterListUpdateCallback`
- `android.support.v7.util.AsyncListUtil`
- `android.support.v7.util.BatchingListUpdateCallback`
- `android.support.v7.util.ListUpdateCallback`
- `android.support.v7.widget.ShareActionProvider`
- `com.alibaba.android.mnnkit.monitor.LogInfo`
- `com.alibaba.android.mnnkit.monitor.MNNMonitor`
- `com.alibaba.fastjson.parser.JSONToken`
- `com.alibaba.fastjson.parser.deserializer.ExtraTypeProvider`
- `com.alibaba.fastjson.serializer.ASMSerializerFactory`
- `com.alibaba.fastjson.support.jaxrs.FastJsonProvider`
- `com.aliyun.sls.android.sdk.core.AsyncTask`
- `com.aliyun.sls.android.sdk.core.auth.CredentialProvider`
- `com.aliyun.sls.android.sdk.core.auth.FederationToken`
- `com.aliyun.sls.android.sdk.core.auth.HmacSHA1Signature`
- `com.aliyun.sls.android.sdk.core.auth.PlainTextAKSKCredentialProvider`
- `com.aliyun.sls.android.sdk.core.auth.StsTokenCredentialProvider`
- `com.baidu.asr.authlibrary.TemporaryToken`
- `com.baidu.asr.authlibrary.TokenCallback`
- `com.baidu.asr.authlibrary.UpdateTokenCallback`
- `com.baidu.speech.core.BDSCoreJniInterface`
- `com.baidu.speech.easr.easrNativeJni`
- `com.baidu.speech.utils.auth.FileAsyncHttpResponseHandler`
- `com.baidu.speech.utils.auth.RangeFileAsyncHttpResponseHandler`
- `com.bumptech.glide.load.resource.gif.GifBitmapProvider`
- `com.bumptech.glide.manager.ConnectivityMonitor`
- `com.bumptech.glide.manager.ConnectivityMonitorFactory`
- `com.bumptech.glide.manager.DefaultConnectivityMonitor`
- `com.bumptech.glide.manager.DefaultConnectivityMonitorFactory`
- `com.bumptech.glide.manager.NullConnectivityMonitor`
- `com.bumptech.glide.signature.ApplicationVersionSignature`
- `com.bumptech.glide.signature.EmptySignature`
- `com.bumptech.glide.signature.MediaStoreSignature`
- `com.bumptech.glide.util.FixedPreloadSizeProvider`
- `com.bumptech.glide.util.ViewPreloadSizeProvider`
- `com.chillingvan.canvasgl.androidCanvas.AndroidCanvasHelperAsync`
- `com.chillingvan.canvasgl.androidCanvas.AndroidCanvasHelperSync`
- `com.chillingvan.canvasgl.glcanvas.UploadedTexture`
- `com.coremedia.iso.boxes.ItemLocationBox`
- `com.coremedia.iso.boxes.RecordingYearBox`
- `com.coremedia.iso.boxes.SyncSampleBox`
- `com.coremedia.iso.boxes.threegpp26244.LocationInformationBox`
- `com.github.moduth.blockcanary.LooperMonitor`
- `com.github.moduth.blockcanary.Uploader`
- `com.google.gson.internal.PreJava9DateFormatProvider`
- `com.google.gson.reflect.TypeToken`

