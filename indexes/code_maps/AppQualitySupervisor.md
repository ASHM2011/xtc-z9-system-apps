# CODE_MAP · AppQualitySupervisor

- 包名：`com.xtc.aqs`
- 版本：`2026033101-102921` ｜ 应用名：AppQualitySupervisor
- 源码目录：`sys/AppQualitySupervisor/sources`
- java 文件数：31

## 入口 / 组件
- LAUNCHER Activity：无（系统服务型/无界面，或静态注册被剥离）

### service（1）
- 导出：1，其中无权限保护：0
- `com.xtc.aqs.AQSService` [exported, perm=BIND_SERVICE]

## 包结构（Top 25）
- `com.xtc.aqs`：25
- `com.xtc.platformapi`：6

## 关注类（按名字命中支付/安全/上传/安装/连接等关键词，前 60）
- `com.xtc.aqs.AppQualityDataUploader`
- `com.xtc.aqs.AppRecord`
- `com.xtc.aqs.activity.LaunchTimeMonitor`
- `com.xtc.aqs.battery.BatteryMonitor`
- `com.xtc.aqs.cpu.CpuMonitor`
- `com.xtc.aqs.memory.MemoryMonitor`
- `com.xtc.aqs.stability.StabilityMonitor`
- `com.xtc.aqs.utils.BatteryMonitorThread`
- `com.xtc.aqs.utils.CpuMonitorThread`
- `com.xtc.aqs.utils.MemoryMonitorThread`
- `com.xtc.aqs.utils.Shell`

