# 梦蝶（MengDie）

夸克网盘桌面客户端：扫码登录、文件浏览、在线播放、批量下载、磁力串流。
基于 Kotlin + Compose Desktop（JVM），当前仅提供 Windows 桌面端。

> **本软件不提供任何音视频内容。**
> 所有文件均来自用户自己的网盘账号，或用户主动添加的本地 / 网络地址。

## 能力

- **夸克网盘**：扫码登录、目录浏览、在线播放、批量下载、转存
- **播放器**：内嵌 mpv，硬件解码，直链加速（实测峰值 10.9MB/s）
- **磁力**：边下边播，Gopeed 内核
- **内置浏览器**：地址栏空白，由用户自行输入网址

## 速度策略（当前最优，勿动）

- **下载器**：夸克 256KB 缓冲 + HTTP/2 + 1024 在飞 + 慢连接 24KB/s·8s 抢占
- **播放器**：HTTP/2 + 1024 并发；缓存不足时冲刺取数，超过 256MB 回落巡航
- **全局看门狗** `util/GlobalWatchdog.kt`：失败风暴或停滞时分级拉回
  （熔断冷却 → 换连接/切协议 → 重置管线）
- **日志** `util/Log.kt`：单后台线程异步批量写盘，按 TAG 限流

## 构建

```bash
# 本机 JDK
export JAVA_HOME="C:/Users/Administrator/AppData/Local/jdk-portable/jdk-17.0.14+7"
# 编译
java -cp gradle/wrapper/gradle-wrapper.jar org.gradle.wrapper.GradleWrapperMain :desktop:compileKotlin --offline --console=plain
# 打包可运行 jar
java -cp gradle/wrapper/gradle-wrapper.jar org.gradle.wrapper.GradleWrapperMain :desktop:packageUberJarForCurrentOS --offline --console=plain
# 产物：desktop/build/compose/jars/MengDie-windows-x64-1.0.0.jar
```

## 说明

- 本软件免费提供，不收费、不含广告。
- 不收集用户数据，网盘凭证仅保存在本机。
- 请仅用于管理你有权访问的文件。
