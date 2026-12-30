# CODE_MAP · XTCMmiTest

- 包名：`com.xtc.mmitest`
- 版本：`1.22_a4de926` ｜ 应用名：MmiTest
- 源码目录：`sys/XTCMmiTest/sources`
- java 文件数：647

## 入口 / 组件
- LAUNCHER Activity：无（系统服务型/无界面，或静态注册被剥离）

### activity（10）
- 导出：1，其中无权限保护：1
- `com.xtc.mmitest.testui.OisTakePictureActivity`
- `com.xtc.mmitest.testui.OisStepCaliActivity`
- `com.xtc.mmitest.testui.OisCaliActivity`
- `com.xtc.mmitest.testui.OisTestActivity`
- `com.xtc.mmitest.testui.OisStillPictureActivity`
- `com.xtc.mmitest.testui.NfcTagActivity`
- `com.xtc.mmitest.testui.TakePictureActivity`
- `com.xtc.mmitest.testui.WifiQRCodeActivity`
- `com.xtc.mmitest.testui.MmiListActivity`
- `com.xtc.mmitest.testui.MmiMainActivity` [exported] actions=MAIN

### service（1）
- 导出：1，其中无权限保护：1
- `com.xtc.mmitest.MmiTestService` [exported] actions=START_TEST

### receiver（1）
- 导出：1，其中无权限保护：1
- `com.xtc.mmitest.FactoryResetReceiver` [exported] actions=FACTORY_RESET

## 包结构（Top 25）
- `com.google.zxing`：231
- `com.xtc.mmitest`：156
- `com.xtc.ultraframework`：95
- `com.google.gson`：69
- `org.simalliance.openmobileapi`：32
- `com.xtc.nfc`：22
- `com.nxp.sems`：13
- `com.xtcnfc.sems`：13
- `vendor.qti.hardware`：9
- `com.xtc.setting`：2
- `android.hidl.base`：2
- `com.bbk.hwversion`：1
- `com.xtc.xtcdiag`：1
- `defpackage`：1

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `com.google.gson.internal.PreJava9DateFormatProvider`
- `com.google.gson.reflect.TypeToken`
- `com.google.gson.stream.JsonToken`
- `com.google.zxing.aztec.encoder.BinaryShiftToken`
- `com.google.zxing.aztec.encoder.SimpleToken`
- `com.google.zxing.aztec.encoder.Token`
- `com.google.zxing.client.result.SMSMMSResultParser`
- `com.google.zxing.client.result.SMSParsedResult`
- `com.google.zxing.client.result.SMSTOMMSTOResultParser`
- `com.xtc.mmitest.jni.MmiTestJni`
- `com.xtc.mmitest.model.AudioRecordManager`
- `com.xtc.mmitest.model.Camera2Controller`
- `com.xtc.mmitest.model.Camera2Event`
- `com.xtc.mmitest.testcase.AudioRecord`
- `com.xtc.mmitest.testcase.CameraFlash`
- `com.xtc.mmitest.testcase.CameraSensorInfo`
- `com.xtc.mmitest.testcase.CameraTestCase`
- `com.xtc.mmitest.testcase.VibrationRecord`
- `com.xtc.mmitest.testcase.i25c.LocationTest`
- `com.xtc.mmitest.utils.Camera2Util`
- `com.xtc.mmitest.utils.CameraUtil`
- `com.xtc.mmitest.utils.Shell`
- `com.xtc.ultraframework.antiaddiction.AntiAddictionImplV27`
- `com.xtc.ultraframework.antiaddiction.AntiAddictionManager`
- `com.xtc.ultraframework.app.apm.AppPerformanceMonitorManagerProxy`
- `com.xtc.ultraframework.app.apm.UIMonitorListener`
- `com.xtc.ultraframework.app.apm.UIMonitorParameters`
- `com.xtc.ultraframework.app.backup.FullBackupAgentEx`
- `com.xtc.ultraframework.backup.BackupManagerEx`
- `com.xtc.ultraframework.camera.CameraServiceProxyEx`
- `com.xtc.ultraframework.hardware.CameraParametersEx`
- `com.xtc.ultraframework.location.LocationManagerEx`
- `com.xtc.ultraframework.location.XTCLocationManager`
- `com.xtc.ultraframework.security.AppSignatureManager`
- `com.xtc.ultraframework.security.SecurityKeyManager`
- `com.xtc.ultraframework.xtcloc.bean.GpsLocation`
- `org.simalliance.openmobileapi.AuthenticationProvider`
- `org.simalliance.openmobileapi.FileViewProvider`
- `org.simalliance.openmobileapi.PKCS15Provider`
- `org.simalliance.openmobileapi.Provider`
- `org.simalliance.openmobileapi.SecureStorageProvider`

