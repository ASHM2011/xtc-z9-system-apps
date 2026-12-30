# CODE_MAP · XTCWeather

- 包名：`com.xtc.weather`
- 版本：`5.4.71.Develop_AW_Weather_J149_G7f3cfe0` ｜ 应用名：天气
- 源码目录：`sys/XTCWeather/sources`
- java 文件数：7246

## 入口 / 组件
- **LAUNCHER Activity**：`com.xtc.weather.module.weather.view.activity.Weather4GActivity`

### activity（10）
- 导出：4，其中无权限保护：4
- `com.xtc.ui.widget.selfstart.SelfStartActivity`
- `com.xtc.ui.widget.privacy.PrivacyUriActivity`
- `com.xtc.architecture.mvp.PermissionListActivity`
- `com.xtc.weather.module.weather.view.activity.PrecipitationCloudMapActivity` [exported] actions=OPEN_PRECIPIATION_CLOUD_MAP
- `com.xtc.weather.module.weather.view.activity.WeatherFuture24hActivity` [exported] actions=OPEN_FUTURE_HOURS
- `com.xtc.weather.module.weather.view.activity.AWeekWeatherActivity`
- `com.xtc.weather.module.weather.view.activity.AboutWeatherActivity`
- `com.xtc.weather.module.weather.view.activity.WeatherCitySelectActivity`
- `com.xtc.weather.module.weather.view.activity.WeatherAlarmActivity` [exported] actions=WEATHER_WARNING
- `com.xtc.weather.module.weather.view.activity.Weather4GActivity` [exported] actions=MAIN,directive,OPEN_WEATHER_APP

### service（4）
- 导出：1，其中无权限保护：1
- `com.xtc.bigdata.collector.exception.CrashIntentService`
- `com.baidu.location.f`
- `com.xtc.weather.module.weather.service.WeatherWidgetService`
- `com.xtc.weather.module.weather.service.WeatherService` [exported] actions=WeatherService

### receiver（6）
- 导出：6，其中无权限保护：5
- `com.xtc.xtcoco.CodeCoverageReceiver` [exported] actions=ec
- `com.xtc.bigdata.monitor.receiver.MonitorStartReceiver` [exported] actions=watchdogs,ACTION_CHANGE_REGION
- `androidx.profileinstaller.ProfileInstallReceiver` [exported, perm=DUMP] actions=INSTALL_PROFILE,SKIP_FILE,SAVE_PROFILE
- `com.xtc.weather.appwidget.ForecastNext6HoursWeatherWidgetProvider` [exported] actions=APPWIDGET_UPDATE,WidgetProvider,ACTION_CITY_CHANGE
- `com.xtc.weather.appwidget.WeatherWidgetProvider` [exported] actions=APPWIDGET_UPDATE,WidgetProvider,ACTION_CITY_CHANGE
- `com.xtc.weather.receiver.WeatherReceiver` [exported] actions=data,ACTION_LAUNCHER_START,CancleWarn

### provider（4）
- 导出：3，其中无权限保护：3
- `com.xtc.xtcoco.EcFileProvider` [exported]
- `com.xtc.dns.provider.HttpDnsContentProvider` [exported]
- `androidx.startup.InitializationProvider`
- `com.xtc.weather.quick_screen.WeatherWidgetProvider` [exported]

## 包结构（Top 25）
- `com.baidu.mapapi`：453
- `com.bumptech.glide`：353
- `com.baidu.platform`：350
- `com.xtc.ui`：263
- `androidx.core.view`：203
- `com.baidu.location`：175
- `rx.internal.operators`：163
- `com.airbnb.lottie`：161
- `com.google.protobuf`：161
- `com.j256.ormlite`：159
- `kotlinx.coroutines.flow`：157
- `com.xtc.weather`：150
- `com.baidu.mshield`：144
- `kotlinx.coroutines`：143
- `androidx.constraintlayout.core`：139
- `com.baidu.mapauto`：127
- `androidx.collection`：118
- `com.xtc.im`：108
- `com.xtc.utils`：107
- `com.xtc.bigdata`：105
- `androidx.lifecycle`：101
- `com.baidu.mapsdkplatform`：99
- `kotlin`：98
- `kotlin.collections`：98
- `com.xtc.httplib`：92

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `androidx.appcompat.widget.ShareActionProvider`
- `androidx.constraintlayout.core.parser.CLToken`
- `androidx.constraintlayout.motion.widget.DesignTool`
- `androidx.core.app.OnMultiWindowModeChangedProvider`
- `androidx.core.app.OnNewIntentProvider`
- `androidx.core.app.OnPictureInPictureModeChangedProvider`
- `androidx.core.app.OnUserLeaveHintProvider`
- `androidx.core.content.ContentProviderCompat`
- `androidx.core.content.FileProvider`
- `androidx.core.content.OnConfigurationChangedProvider`
- `androidx.core.content.OnTrimMemoryProvider`
- `androidx.core.location.LocationCompat`
- `androidx.core.location.LocationKt`
- `androidx.core.location.LocationListenerCompat`
- `androidx.core.location.LocationManagerCompat`
- `androidx.core.location.LocationRequestCompat`
- `androidx.core.net.DatagramSocketWrapper`
- `androidx.core.os.CancellationSignal`
- `androidx.core.provider.FontProvider`
- `androidx.core.view.ActionProvider`
- `androidx.core.view.MenuProvider`
- `androidx.core.view.ScrollFeedbackProviderCompat`
- `androidx.core.view.ViewPropertyAnimatorUpdateListener`
- `androidx.core.view.accessibility.AccessibilityNodeProviderCompat`
- `androidx.core.view.accessibility.AccessibilityRecordCompat`
- `androidx.core.view.insets.SystemBarStateMonitor`
- `androidx.fragment.app.BackStackRecord`
- `androidx.lifecycle.HasDefaultViewModelProviderFactory`
- `androidx.lifecycle.SavedStateHandlesProvider`
- `androidx.lifecycle.SavedStateHandlesProvider$viewModel$2`
- `androidx.lifecycle.ViewModelProvider`
- `androidx.lifecycle.ViewModelProviderGetKt`
- `androidx.lifecycle.viewmodel.ViewModelProviderImpl`
- `androidx.lifecycle.viewmodel.ViewModelProviderImpl_androidKt`
- `androidx.lifecycle.viewmodel.internal.DefaultViewModelProviderFactory`
- `androidx.lifecycle.viewmodel.internal.JvmViewModelProviders`
- `androidx.lifecycle.viewmodel.internal.SynchronizedObject`
- `androidx.lifecycle.viewmodel.internal.SynchronizedObjectKt`
- `androidx.lifecycle.viewmodel.internal.SynchronizedObject_jvmKt`
- `androidx.lifecycle.viewmodel.internal.ViewModelProviders`
- `androidx.lifecycle.viewmodel.internal.ViewModelProviders_jvmKt`
- `androidx.loader.content.AsyncTaskLoader`
- `androidx.loader.content.ModernAsyncTask`
- `androidx.profileinstaller.ProfileInstallReceiver`
- `androidx.profileinstaller.ProfileInstaller`
- `androidx.profileinstaller.ProfileInstallerInitializer`
- `androidx.recyclerview.widget.AdapterListUpdateCallback`
- `androidx.recyclerview.widget.AsyncDifferConfig`
- `androidx.recyclerview.widget.AsyncListDiffer`
- `androidx.recyclerview.widget.AsyncListUtil`
- `androidx.recyclerview.widget.BatchingListUpdateCallback`
- `androidx.recyclerview.widget.ListUpdateCallback`
- `androidx.startup.InitializationProvider`
- `com.baidu.location.BDAbstractLocationListener`
- `com.baidu.location.BDLocation`
- `com.baidu.location.BDLocationListener`
- `com.baidu.location.Jni`
- `com.baidu.location.LocationClient`
- `com.baidu.location.LocationClientOption`
- `com.baidu.location.LocationConst`

