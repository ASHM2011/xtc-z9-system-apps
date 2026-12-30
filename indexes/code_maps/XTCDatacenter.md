# CODE_MAP · XTCDatacenter

- 包名：`com.xtc.datacenter`
- 版本：`13.0.50.Develop_Qcom_AW_DataCenter_J663_Gc74f942a80` ｜ 应用名：数据中心
- 源码目录：`sys/XTCDatacenter/sources`
- java 文件数：9426

## 入口 / 组件
- LAUNCHER Activity：无（系统服务型/无界面，或静态注册被剥离）

### activity（8）
- 导出：4，其中无权限保护：4
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.ui.NotificationActivity` [exported]
- `com.xtc.ui.AltitudeThemeTipActivity`
- `com.xtc.ui.TripSosActivity` [exported]
- `com.xtc.location.module.view.LocationPathActivity` [exported] actions=LOCATION_PATH
- `com.xtc.location.module.view.LocationStatusActivity` [exported] actions=LOCATION_STATUS
- `com.xtc.location.lct.test.TestLocationActivity`

### service（20）
- 导出：12，其中无权限保护：11
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.xtc.common.keepalive.KeepAliveHostService` [exported] actions=KEEP_ALIVE
- `com.xtc.dataservice.core.android.AndroidProvideService` [exported] actions=provide_client
- `com.xtc.dataservice.core.android.AndroidSessionService` [exported] actions=session_service
- `com.xtc.dataservice.core.android.AndroidHistoryService` [exported] actions=history_service
- `com.xtc.dataservice.core.android.AndroidSensorService` [exported] actions=sensor_service
- `com.xtc.protocol.receiver.SyncDataService`
- `com.xtc.protocol.SportHealthService` [exported] actions=SportHealthService,trigger,action_pull_protocol_data
- `com.amap.api.location.APSService`
- `com.tencent.map.geolocation.s`
- `com.baidu.location.f`
- `com.xtc.location.module.service.SyncDataService`
- `com.xtc.location.module.service.ExternalLctService` [exported] actions=LCT_STATUS,START_LOC
- `com.xtc.location.module.service.PathGuardLctService`
- `com.xtc.location.module.service.LockedUploadPhotoService` [exported] actions=LOCKED_UPLOAD_PHOTO
- `com.xtc.location.lct.service.impl.LctEngineService` actions=LctEngineService
- `com.xtc.location.module.service.WakeupService` [exported] actions=WAKE_UP
- `com.xtc.location.module.service.LocationService` [exported, perm=LOCATION] actions=LocationService
- `com.xtc.iot.ipcserver.XtcBleService` [exported] actions=XtcBleService
- `com.xtc.iot.XtcIotService` [exported] actions=ACTION_START_DELAY_TIMES_ALARM,ACTION_STOP_DELAY_TIMES_ALARM,ACTION_DELAY_BLUETOOTH_CLOSE_TIMES_FIRST

### receiver（24）
- 导出：19，其中无权限保护：18
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `com.xtc.dataservice.common.service.ScheduleServiceImpl$TriggerReceiver` [exported]
- `com.xtc.dataservice.config.android.PushConfigRefreshReceiver` [exported] actions=conf_update,FIRST_BIND_WATCH
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.dataservice.event.auto.AutoRebootReceiver` actions=action_Auto_Reboot
- `com.xtc.dataservice.event.im.DataCenterImReceiver` [exported] actions=data
- `com.xtc.dataservice.sync.common.DataServiceImReceiver` [exported] actions=data
- `com.xtc.remote_config.PushConfigImReceiver` [exported] actions=conf_update,data
- `com.xtc.protocol.receiver.McuCommandIMPushReceiver` [exported] actions=data
- `com.xtc.protocol.receiver.SyncDataReceiver` [exported] actions=SYNC_DATA_DATACENTER
- `com.xtc.protocol.receiver.OnBindReceiver` [exported] actions=FIRST_BIND_WATCH
- `com.xtc.location.gps.ConfigurationReceiver` [exported] actions=Config_Gps,Reset_Interval,Set_Interval
- `com.xtc.location.receiver.SyncDataReceiver` [exported] actions=SYNC_DATA_DATACENTER
- `com.xtc.location.receiver.NaviReceiver` [exported, perm=NAVI] actions=board
- `com.xtc.location.receiver.LctLauncherReceiver` [exported] actions=SYSTEM_ALARM_LCT_INIT
- `com.xtc.location.receiver.LocationHeartBeatReceiver` [exported] actions=trigger
- `com.xtc.location.receiver.AlarmReceiver` [exported] actions=SYSTEM_GUARD_GET_BASE_DATA,SYSTEM_GUARD_SEND_BASE_DATA,SYSTEM_TIMELY_LOCATION_STOP
- `com.xtc.location.lct.receiver.LctWatchLossReceiver` actions=LOSS
- `com.xtc.location.lct.receiver.LctPowerSaveReceiver` [perm=Lct] actions=POWER_SAVE_CHANGE
- `com.xtc.location.lct.statenew.receiver.TrackLocationReceiver` [perm=Lct] actions=action_Track_Location
- `com.xtc.location.lct.receiver.LctReceiver` [perm=Lct] actions=action_SCHEDULE_LCT,USER_LCT,action_PASSIVE_LCT
- `com.xtc.location.receiver.LocationReceiver` [exported] actions=data,REQUEST_LOCATION,requestLocation
- `com.xtc.iot.IotImReceiver` [exported] actions=data
- `com.xtc.datacenter.DataCenterTestReceiver` [exported] actions=Test

### provider（7）
- 导出：6，其中无权限保护：6
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `com.xtc.protocol.provider.SportSummaryProvider` [exported]
- `com.xtc.protocol.provider.XtcSensorProvider` [exported]
- `com.xtc.protocol.provider.HeartRateContentProvider` [exported]
- `com.xtc.location.provider.SdkLocationProvider` [exported]
- `com.xtc.datacenter.SensitiveProvider` [exported]
- `com.xtc.datacenter.MultiDexInitProvider`

## 包结构（Top 25）
- `com.xtc.datacenter`：4641
- `kotlin.reflect.jvm`：403
- `com.xtc.location`：400
- `c.t.m`：260
- `android.support.v4`：234
- `com.xtc.dataservice`：196
- `com.sharedream.geek`：162
- `com.j256.ormlite`：159
- `com.qiniu.android`：151
- `kotlinx.coroutines.flow`：150
- `com.baidu.location`：133
- `com.baidu.mapauto`：126
- `org.conscrypt`：123
- `com.baidu.mshield`：118
- `com.xtc.ui`：113
- `com.xtc.im`：107
- `com.xtc.ultraframework`：102
- `com.baidu.placesemantic`：98
- `com.google.gson`：73
- `com.xtc.datacollector`：71
- `kotlinx.coroutines.channels`：60
- `com.xtc.business_guard`：58
- `android.support.v7`：53
- `android.support.annotation`：51
- `com.xtc.protocol`：49

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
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
- `android.support.v7.widget.ShareActionProvider`
- `com.amap.api.location.AMapLocation`
- `com.amap.api.location.AMapLocationClient`
- `com.amap.api.location.AMapLocationClientOption`
- `com.amap.api.location.AMapLocationListener`
- `com.amap.api.location.AMapLocationQualityReport`
- `com.amap.api.location.IReGeoLocationCallback`
- `com.amap.api.location.UmidtokenInfo`
- `com.baidu.bdhttpdns.BDHttpDns`
- `com.baidu.bdhttpdns.BDHttpDnsResult`
- `com.baidu.lbsapi.auth.HttpAsyncTask`
- `com.baidu.lbsapi.auth.HttpSyncTask`
- `com.baidu.location.BDAbstractLocationListener`
- `com.baidu.location.BDLocation`
- `com.baidu.location.BDLocationListener`
- `com.baidu.location.Jni`
- `com.baidu.location.LocationClient`
- `com.baidu.location.LocationClientOption`
- `com.baidu.location.LocationConst`
- `com.baidu.location.indoor.mapversion.IndoorJni`
- `com.baidu.mapapi.JNIInitializer`
- `com.baidu.mapapi.NetworkUpdate2MapListener`
- `com.baidu.mapapi.http.AsyncHttpClient`
- `com.baidu.mapapi.http.wrapper.AsyncResponse`
- `com.baidu.mapapi.http.wrapper.SignUtils`
- `com.baidu.mapsdkplatform.comapi.NativeLoader`
- `com.baidu.mapsdkplatform.comapi.util.IAdvPermissionUpdateListener`
- `com.baidu.mapsdkplatform.comapi.util.SyncSysInfo`
- `com.baidu.mapsdkplatform.comapi.util.SysUpdateObservable`
- `com.baidu.mapsdkplatform.comapi.util.SysUpdateObserver`
- `com.baidu.mapsdkplatform.comjni.base.location.JNILocation`
- `com.baidu.mapsdkplatform.comjni.tools.JNITools`
- `com.baidu.mapsdkplatform.comjni.util.JNIHandler`
- `com.baidu.mapsdkplatform.comjni.util.JNIMD5`
- `com.baidu.mapsdkplatform.comjni.util.JNISysOSAPI`
- `com.baidu.mshield.MyProvider`
- `com.baidu.mshield.x0.jni.Native`
- `com.baidu.placesemantic.data.LocationData`
- `com.baidu.placesemantic.data.PlaceDataEncrypt`
- `com.baidu.placesemantic.inner.jni.Jni`
- `com.baidu.placesemantic.inner.jni.PlaceNative`
- `com.baidu.platform.comapi.license.LicenseAuthManagerProvider`
- `com.baidu.platform.comjni.JNIBaseApi`
- `com.baidu.platform.comjni.NativeComponent`
- `com.baidu.xclient.gdid.jni.Native`
- `com.google.gson.internal.PreJava9DateFormatProvider`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.j256.ormlite.stmt.PreparedUpdate`

