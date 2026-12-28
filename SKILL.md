---
name: upgrade-libxposed-102
description: Comprehensive guide and standard procedure for developing new Android Xposed/LSPosed modules from scratch with modern LibXposed API 102 and upgrading legacy XposedBridge API (54-93) modules to API 102 (LSPosed 1.9.3+ / Vector / Modern Xposed Module API). Use whenever the user asks to create, build, scaffold, write, debug, or upgrade an Xposed/LSPosed module targeting LibXposed API 102.
---

# LibXposed API 102 模块开发与升级完全指南

本文档适用于 **从零开发全新的 LibXposed API 102 模块** 以及 **将传统 Xposed 模块（XposedBridge API 54–93）升级至现代 LibXposed API 102**（LSPosed 1.9.3+、Vector 等现代框架），覆盖工程脚手架、元数据规范、Hook 编程模型、`RemotePreferences` 跨进程配置、系统服务挂钩、避坑指南与 CI/CD 分发。

> **快速路由**：从零开发新模块可直接从 **第二节** 开始按四步搭好骨架；旧模块迁移先对照 **第一节** 核心差异再执行四步法。

---

## 一、新旧 API 核心变更对照（旧模块升级必读）

| 特性 / 维度 | 传统 Xposed (API 54-93) | 现代 LibXposed (API 102) |
| :--- | :--- | :--- |
| **依赖坐标** | `de.robv.android.xposed:api:82` (或 93) | Hook 侧：`compileOnly("io.github.libxposed:api:102.0.0")`<br>UI 通信侧：`implementation("io.github.libxposed:service:102.0.0")` |
| **入口基类/接口** | `IXposedHookLoadPackage`, `IXposedHookZygoteInit` | 继承 `io.github.libxposed.api.XposedModule` |
| **入口声明** | `assets/xposed_init` | `META-INF/xposed/java_init.list` |
| **模块属性配置** | `AndroidManifest.xml` 中的 `<meta-data>` | `META-INF/xposed/module.prop` |
| **作用域声明** | `xposedscope` resource array | `META-INF/xposed/scope.list` |
| **Hook 编程模型** | `XC_MethodHook` (`before` / `after`) 回调 | 类 OkHttp 的链式拦截器 `Hooker` (`chain.proceed()`)，支持单 Hook `ExceptionMode.PASSTHROUGH` |
| **热重载 (Hot Reload)**| 不支持（需重启目标应用甚至系统） | 原生支持（重写 `onHotReloading` / `onHotReloaded`） |
| **系统服务/Zygote** | `initZygote` 全局注入 | 专用 `onSystemServerStarting`；严格禁用全局 Zygote 注入 |
| **跨进程配置同步** | 传统 `XSharedPreferences`（Android 7+ 及 SELinux 严格环境失效） | **应用级首选**官方 `RemotePreferences`（`XposedService` 写 / `XposedModule` 只读）；`system_server` 场景可选 `Settings.Global` + `ContentObserver` |
| **特权安全防护** | 隐式跟随调用方身份，高版本易报 Permission Denial | 显式使用 `Binder.clearCallingIdentity()` 恢复系统最高特权 |
| **混淆/R8 支持** | 需严格保留 Hook 方法名与类名 | 原生支持 R8 混淆，声明适配规则即可 |

---

## 二、标准开发与迁移四步法（新建 & 升级通用）

### 第一步：工程骨架、仓库与依赖配置 (`settings.gradle.kts` / `build.gradle.kts`)

0. **从零新建模块的推荐目录结构与仓库配置**：
   - 推荐三层清晰分层，天然避免 UI 进程误碰 `compileOnly` 的 `libxposed.api`：
     ```text
     app/
     ├── build.gradle.kts
     ├── proguard-rules.pro
     └── src/main/
         ├── AndroidManifest.xml
         ├── java/io/github/example/module/
         │   ├── ModuleConfig.kt      # 共享纯配置层（零 libxposed.api 导入，UI 与 Hook 共用）
         │   ├── hook/MainHook.kt     # XposedModule 入口与 Hook 实现（仅宿主进程加载）
         │   └── ui/MainActivity.kt   # 模块设置页（仅用 libxposed:service，不碰 libxposed.api）
         └── resources/META-INF/xposed/
             ├── module.prop
             ├── java_init.list
             └── scope.list
     ```
   - `settings.gradle.kts` 中只需 `google()` 与 `mavenCentral()`（`io.github.libxposed:api` 与 `service` 均发布在 Maven Central，**新建纯 102 模块无需再配置旧版 `api.xposed.info` 仓库**）：
     ```kotlin
     dependencyResolutionManagement {
         repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
         repositories {
             google()
             mavenCentral()
         }
     }
     ```

1. **配置依赖项 (`app/build.gradle.kts`)**：
   ```kotlin
   dependencies {
       // 旧模块迁移需移除: compileOnly("de.robv.android.xposed:api:82")
       // Hook 侧 API（必须使用 compileOnly，运行时仅由框架在被注入进程提供）
       compileOnly("io.github.libxposed:api:102.0.0")
       // 模块 UI 侧服务通信库（需要 RemotePreferences / 作用域申请 / 激活检测时加入，使用 implementation 打包进 APK）
       implementation("io.github.libxposed:service:102.0.0")
       compileOnly("androidx.annotation:annotation:1.5.0")
   }
   ```

   > [!CAUTION]
   > **致命防坑：严禁在模块 UI 进程中直接引用任何 `io.github.libxposed.api.*` 相关类！**
   > - `libxposed:api` 是 `compileOnly` 依赖，不会被打包进模块 APK，仅在目标宿主进程被框架注入时才存在于 ClassLoader 中。
   > - 模块自身的 `MainActivity`、`Application`、`ContentProvider` 等组件运行在普通应用进程里。**哪怕只是在 `MainActivity` 中引用了 `MainHook.Companion` 的常量，或引用了构造参数持有 `XposedModule` 的类（如 `HookHelper.Mode`）**，ART 在类加载/校验阶段仍可能触发对 `Lio/github/libxposed/api/XposedModule;` 的解析，导致模块一打开就立即 `NoClassDefFoundError` 闪退！
   > - **正确做法**：将 UI 与 Hook 共用的配置键名、枚举、纯 `SharedPreferences` 解析逻辑抽离到独立的纯 Kotlin/Android 类（如 `ModuleConfig.kt`），保证该类**零导入** `io.github.libxposed.api.*`。

2. **`compileSdk ≥ 37` 硬性要求与 AGP / Java 17 编译兼容性**：

   > [!IMPORTANT]
   > **必坑提醒：引入 `io.github.libxposed:service:102.0.0` 时，`compileSdk` 必须 `≥ 37`！**
   > - `io.github.libxposed:service:102.0.0` 发布的 AAR 元数据（`minCompileSdk`）硬性要求宿主模块 **`compileSdk ≥ 37`**；若仍停留在 `compileSdk = 34/35/36`，Gradle 会在 `checkDebugAarMetadata` / `checkReleaseAarMetadata` 阶段直接报错中断构建。
   > - **`targetSdk` 不受强制绑定**：可按需保持 `35` 或 `36`（避免过早引入高版本行为变更），只需把 `compileSdk` 升至 `37`。
   > - **AGP 版本配套**：
   >   - **推荐**：直接升级到 **AGP 9.1+ / 9.2+**（如 `9.2.1`），原生支持 `compileSdk = 37`（或新版 DSL `compileSdk { version = release(37) { minorApiLevel = 0 } }`），不再需要任何抑制开关。
   >   - **老工程暂留 AGP 8.x**：AGP 8.13.x 官方测试上限为 `36.1`，需在 `gradle.properties` 中额外加上 `android.suppressUnsupportedCompileSdk=37` 才能通过编译。

   ```kotlin
   android {
       compileSdk = 37 // 引入 libxposed:service:102.0.0 时必须 ≥ 37

       defaultConfig {
           minSdk = 30
           targetSdk = 36 // targetSdk 可独立保持 35/36，无需强制同步到 37
       }

       compileOptions {
           sourceCompatibility = JavaVersion.VERSION_17
           targetCompatibility = JavaVersion.VERSION_17
       }

       // 防止多模块或依赖中存在同名 META-INF/xposed/* 元数据时被 AGP 冲突/丢弃
       packaging.resources.merges += "META-INF/xposed/*"
   }
   ```
   > 若使用 AGP 8.x 搭配传统 `kotlin-android` 插件，请同时保留 `kotlinOptions { jvmTarget = "17" }`（AGP 9.x 内置 Kotlin 默认跟随 `JavaVersion.VERSION_17`）。

3. **配置 ProGuard / R8 规则 (`proguard-rules.pro`)**：
   ```proguard
   -dontwarn io.github.libxposed.annotation.**
   -adaptresourcefilecontents META-INF/xposed/java_init.list
   -keep,allowoptimization,allowobfuscation public class * extends io.github.libxposed.api.XposedModule {
       public <init>();
   }
   ```

---

### 第二步：现代元数据文件配置 (`META-INF/xposed/`)

在模块源码目录 `src/main/resources/META-INF/xposed/` 下创建以下文件：

#### 1. `module.prop`（模块元数据）
```properties
minApiVersion=102
targetApiVersion=102
autoHotReload=true
exceptionMode=protective
```
- `minApiVersion`: 最低支持的 API 版本，设为 `102`。
- `targetApiVersion`: 目标 API 版本，设为 `102`。
- `autoHotReload`: 设为 `true` 表示模块更新安装时自动触发热重载。
- `exceptionMode`: `protective`（默认保护模式，Hook 抛异常会被框架捕获并回退执行原方法，避免宿主崩溃；**若某个 Hook 需要主动向宿主抛异常，必须为该 Hook 单独设置 `ExceptionMode.PASSTHROUGH`**，见下文第四步第 3 节）或 `passthrough`。

#### 2. `java_init.list`（入口类声明）
单行声明模块入口全限定类名（API 102 热重载仅支持恰好一个 Java 入口类）：
```text
io.github.example.module.hook.MainHook
```

#### 3. `scope.list`（作用域声明规范）
每行一个目标包名，声明模块默认需要注入的应用。根据模块类型严格按需声明作用域：

> [!IMPORTANT]
> **切勿盲目添加 `system` / `android` 作用域**：
> - **应用级 Hook 模块**（绝大多数模块，如针对特定第三方 App 增强）：**仅声明目标应用包名**（如 `com.tencent.mm`、`com.android.chrome`），禁止包含 `system` 或 `android`，避免对系统服务进行无谓注入和潜在性能开销。
> - **系统服务级 Hook 模块**（如修改全局输入法调度、全局窗口策略、系统服务拦截）：在 LibXposed API 102 中，**`system_server` 进程使用专用虚拟作用域 `system`**（配合 `onSystemServerStarting` 执行系统级挂钩）；而 `android` 在 API 102 规范中仅匹配声明了独立进程（如 `:ui`）的系统框架组件，**不再代表 `system_server`**。

示例（普通应用级模块示例，无需包含 `system`）：
```text
com.tencent.mm
com.android.chrome
com.microsoft.emmx
```

示例（系统级服务模块示例，才包含 `system`）：
```text
system
```

---

### 第三步：清单文件配置 (`AndroidManifest.xml`) 与 隐藏桌面图标规范

配置模块的 `AndroidManifest.xml`：

#### 1. 基础模块元数据配置
- **从零新建纯 API 102 模块**：无需任何传统 `xposed*` `<meta-data>`，只需在 `<application>` 上配置标准 `android:label` 与 `android:description`，其余元数据完全由 `META-INF/xposed/module.prop` 提供。
- **旧模块升级 / 需兼容旧版管理器展示**：可按需保留以下可选 `<meta-data>`：
```xml
<application
    android:label="@string/app_name"
    android:description="@string/module_description" ...>
    <!-- 可选：仅用于兼容旧版 Xposed 管理器识别；纯 API 102 以 module.prop 为准 -->
    <meta-data
        android:name="xposedmodule"
        android:value="true" />
    <meta-data
        android:name="xposeddescription"
        android:value="@string/module_description" />
    <meta-data
        android:name="xposedminversion"
        android:value="102" />
</application>
```

#### 2. 隐藏桌面图标与 LSPosed 界面唤醒必备配置
许多模块支持“隐藏桌面图标”功能，仅通过 LSPosed / Xposed 管理器点击进入设置。为避免图标隐藏后 LSPosed 同样无法打开应用，必须严格遵循以下声明契约：

> [!CAUTION]
> **致命防坑：缺少 `MODULE_SETTINGS` 会导致用户被彻底锁在外面！**  
> LSPosed 管理器判断模块是否有配置页时，首先检索带有 `de.robv.android.xposed.category.MODULE_SETTINGS` 分类的 Activity；若缺失则回退调用 `PackageManager.getLaunchIntentForPackage`（依赖桌面 `LAUNCHER`）。  
> 一旦用户开启“隐藏桌面图标”禁用了 `LAUNCHER` 别名，且主 Activity 缺失 `MODULE_SETTINGS`，LSPosed 将判定该模块“无配置界面”，导致用户既无法在桌面找到图标，也无法在 LSPosed 中打开配置！

**标准实现模板**：
```xml
<!-- 1. 主配置 Activity：声明 MODULE_SETTINGS，作为 LSPosed 管理器唤醒的核心入口 -->
<activity
    android:name=".ui.MainActivity"
    android:exported="true"
    android:theme="@style/Theme.App">
    <!-- LSPosed / Xposed 官方模块设置识别入口（隐藏图标后仍能进入的关键） -->
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="de.robv.android.xposed.category.MODULE_SETTINGS" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
    <!-- Android 系统应用首选项设置入口 -->
    <intent-filter>
        <action android:name="android.intent.action.APPLICATION_PREFERENCES" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
    <!-- 系统兜底无图标 LaunchIntent 解析入口 -->
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.INFO" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>

<!-- 2. 桌面启动图标别名：隐藏桌面图标功能仅动态开启/关闭此别名组件 -->
<activity-alias
    android:name=".ui.LauncherAlias"
    android:enabled="true"
    android:exported="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:roundIcon="@mipmap/ic_launcher"
    android:targetActivity=".ui.MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity-alias>
```

**动态控制图标显示隐藏代码范式**：
```kotlin
fun setLauncherIconHidden(context: Context, hide: Boolean) {
    val pm = context.packageManager
    val aliasName = ComponentName(context, "${context.packageName}.ui.LauncherAlias")
    val state = if (hide) {
        PackageManager.COMPONENT_ENABLED_STATE_DISABLED
    } else {
        PackageManager.COMPONENT_ENABLED_STATE_ENABLED
    }
    pm.setComponentEnabledSetting(aliasName, state, PackageManager.DONT_KILL_APP)
}
```

---

### 第四步：Hook 逻辑编写与重构 (`XposedModule`)

#### 1. 基础入口结构（Kotlin 现代范式）

```kotlin
package io.github.example.module.hook

import android.util.Log
import io.github.libxposed.api.XposedInterface
import io.github.libxposed.api.XposedModule
import io.github.libxposed.api.XposedModuleInterface.ModuleLoadedParam
import io.github.libxposed.api.XposedModuleInterface.PackageReadyParam
import io.github.libxposed.api.XposedModuleInterface.SystemServerStartingParam

class MainHook : XposedModule() {

    override fun onModuleLoaded(param: ModuleLoadedParam) {
        super.onModuleLoaded(param)
        // 进程初始化，可读取 param.processName 与 param.isSystemServer；不要在此阶段加载目标 App 类
    }

    /**
     * system_server 专属初始化回调（需在 scope.list 中声明 system）
     */
    override fun onSystemServerStarting(param: SystemServerStartingParam) {
        super.onSystemServerStarting(param)
        SystemHook.initOnce(this, param.classLoader)
    }

    /**
     * 目标应用 ClassLoader 就绪时触发（普通应用级 Hook 入口）
     */
    override fun onPackageReady(param: PackageReadyParam) {
        super.onPackageReady(param)
        if (param.packageName == "system" || param.packageName == "android") return

        // 可选：未接入 libxposed:service 时，可用 Self-Hooking 做激活自检测
        // （若已接入 libxposed:service，直接通过 XposedServiceHelper.onServiceBind 判定激活状态即可）
        if (param.packageName == "io.github.example.module") {
            try {
                val clazz = Class.forName("io.github.example.module.ConfigManager", false, param.classLoader)
                val method = clazz.getDeclaredMethod("isModuleActive")
                hook(method)
                    .setPriority(XposedInterface.PRIORITY_HIGHEST)
                    .intercept { true }
            } catch (t: Throwable) {
                // XposedModule.log 签名: log(priority, tag, msg, throwable)
                log(Log.ERROR, "MainHook", "Self-hook failed", t)
            }
        }
    }
}
```

#### 2. 核心 Hook 语法对照

| 目标操作 | 传统 Xposed 写法 | LibXposed 102 现代写法 |
| :--- | :--- | :--- |
| **查找并 Hook 方法** | `XposedHelpers.findAndHookMethod(...)` | `val m = Clazz::class.java.getDeclaredMethod(...)`<br>`hook(m).setPriority(...).intercept { chain -> ... }` |
| **执行原方法** | 默认直接执行；调用 `param.getResult()` | `val result = chain.proceed()` |
| **修改参数并调用** | `param.args[0] = newVal` | `val result = chain.proceed(arrayOf(newVal, ...))` |
| **拦截并替换返回值** | `param.setResult(customVal)` | **直接返回自定义值**（不调用 `chain.proceed()`）：<br>`hook(m).intercept { customVal }` |
| **获取入参** | `param.args[i]` | `chain.getArg(i)` 或 `chain.args` |
| **获取 this 实例** | `param.thisObject` | `chain.thisObject` |
| **Hook 构造函数** | `findAndHookConstructor(...)` | `val ctor = ...`<br>`hook(ctor).intercept { chain -> ... }` |
| **设置执行优先级** | `XposedBridge.hookMethod(..., priority)` | `hook(m).setPriority(XposedInterface.PRIORITY_HIGHEST)` |
| **主动向宿主抛异常** | `param.setThrowable(ex)` | **必须单 Hook 开启透传**：<br>`hook(m).setExceptionMode(XposedInterface.ExceptionMode.PASSTHROUGH).intercept { throw ex }` |

> [!NOTE]
> **API 102 三条常见硬约束**：
> 1. **返回值类型必须严格匹配**：回调返回值类型需与被 Hook 方法一致（`void` 方法返回 `null` / `Unit`），否则抛 `ClassCastException`（在 `protective` 模式下会被静默吞掉并回退原方法）。
> 2. **无资源 Hook / 无字段 Hook**：API 102 不提供 `XResources` 与字段 Hook；资源改写需 Hook 取色/加载链路，字段修改需在方法拦截中结合反射完成。
> 3. **抽象/接口方法不可直接 Hook**：必须定位到具体实现类的方法，且私有方法反射前需先 `isAccessible = true`。

#### 3. 异常透传防坑：`exceptionMode=protective` 吞异常陷阱

> [!CAUTION]
> **致命防坑：`protective` 模式下，Hook 回调里主动 `throw` 的任何异常都会被框架当成“模块自身崩溃”直接吞掉并记日志，随后回退去执行原方法！**
> - `module.prop` 默认配置为 `exceptionMode=protective`。在此模式下，拦截器中主动抛出的异常（如拦截 `getPackageInfo` / `getApplicationInfo` / `getServiceInfo` / `createPackageContext` 抛出 `PackageManager.NameNotFoundException`，或主动抛出 `SecurityException` / `IOException`）**不会送达调用方**，而是被写入 `/data/adb/lspd/log/modules_*.log` 并直接执行原方法返回真实结果。
> - **典型症状**：模块自身的拦截计数在涨、日志明明命中了，但宿主依然拿到原方法的真实返回值并继续走后续逻辑。

**标准解法**：
1. **`module.prop` 保持全局 `exceptionMode=protective`**，保证其余普通 Hook 依然拥有防崩兜底保护。
2. **仅对需要主动抛异常给宿主的 Hook 单独设置 `.setExceptionMode(XposedInterface.ExceptionMode.PASSTHROUGH)`**。
3. **防御性包裹**：在 `PASSTHROUGH` 回调内，将取参、日志、统计计数等辅助逻辑全部用 `runCatching { ... }` 包裹，确保**只有预期抛出的异常**（及 `chain.proceed()` 原方法自身的异常）会透传给调用方，杜绝意外 NPE 导致宿主崩溃。

```kotlin
hook(method)
    .setExceptionMode(XposedInterface.ExceptionMode.PASSTHROUGH)
    .intercept { chain ->
        val targetPkg = runCatching { chain.getArg(0) as? String }.getOrNull()
        if (targetPkg != null && targetPkg in hiddenPackages) {
            runCatching { recordIntercept("pkgInfo", targetPkg) }
            // 仅此处预期的 NameNotFoundException 会透传给宿主调用方
            throw PackageManager.NameNotFoundException("Hidden: $targetPkg")
        }
        chain.proceed()
    }
```

> [!TIP]
> **排障口诀**：一旦发现“Hook 命中了但行为像没拦住”，第一时间检查 `/data/adb/lspd/log/modules_*.log`——若日志里持续刷出主动 `throw` 的异常或 `ClassCastException`，即是 `protective` 吞异常回退原方法或返回值类型不匹配所致。

---

## 三、官方跨进程配置与框架通信（`RemotePreferences` & `XposedService`）

LibXposed API 102 官方内置了 **`RemotePreferences`**（基于 `io.github.libxposed:service:102.0.0` + 框架 Binder 通道），由 LSPosed / Vector 守护进程统一托管模块配置，**无需 `WRITE_SECURE_SETTINGS`、无需勾选 `system` 作用域、无需 Root 权限读写文件、不受 SELinux 与 Android 11+ 分区沙箱限制**，是**应用级模块的首选标准跨进程配置方案**。

### 1. 跨进程配置方案选型对照

| 方案 | 适用场景 | 权限 / 作用域要求 | 优缺点 |
| :--- | :--- | :--- | :--- |
| **`RemotePreferences`（官方首选）** | 绝大多数**应用级 Hook 模块**，以及支持 `PROP_CAP_REMOTE` 的现代 API 102 框架 | 仅需 `implementation("io.github.libxposed:service:102.0.0")`，**无需 `system` 作用域或特殊权限** | 标准 `SharedPreferences` API、按模块包名沙箱隔离、UI 未打开过也能读默认值；Hook 侧**只读** |
| **`Settings.Global` + `ContentObserver`** | **`system_server` 级 Hook 模块**，或需兼容不支持 `RemotePreferences` 的嵌入式框架 | 写入端需 `WRITE_SECURE_SETTINGS`（ADB 授权或 Root） | 零常驻、支持 `system_server` 秒级热回调；配置全局可见，不适合存敏感数据 |

### 2. 三层架构模板（彻底杜绝 `NoClassDefFoundError`）

#### (1) 共享纯配置层（零 `libxposed.api` 依赖，UI 与 Hook 共用）
```kotlin
package io.github.example.module

import android.content.SharedPreferences

object ModuleConfig {
    const val PREF_GROUP = "module_config"
    const val KEY_ENABLED = "feature_enabled"
    const val KEY_TARGET_PACKAGES = "target_packages"

    fun isEnabled(prefs: SharedPreferences): Boolean =
        prefs.getBoolean(KEY_ENABLED, true)

    fun readTargets(prefs: SharedPreferences): Set<String> =
        prefs.getStringSet(KEY_TARGET_PACKAGES, emptySet())
            ?.toCollection(LinkedHashSet())
            .orEmpty()
}
```

#### (2) 模块 UI 侧（读写 `RemotePreferences` + 查询/申请作用域）
在 `MainActivity` 中通过 `XposedServiceHelper.registerListener` 绑定框架服务，调用 `service.getRemotePreferences(group)` 获取**可读写**的 `SharedPreferences`：
```kotlin
import io.github.libxposed.service.XposedService
import io.github.libxposed.service.XposedServiceHelper

class MainActivity : AppCompatActivity() {

    @Volatile
    private var xposedService: XposedService? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        XposedServiceHelper.registerListener(object : XposedServiceHelper.OnServiceListener {
            override fun onServiceBind(service: XposedService) {
                xposedService = service
                val prefs = runCatching {
                    service.getRemotePreferences(ModuleConfig.PREF_GROUP)
                }.getOrNull()
                val enabled = prefs?.let(ModuleConfig::isEnabled) ?: true
                val targets = prefs?.let(ModuleConfig::readTargets).orEmpty()
                val currentScope = runCatching { service.scope }.getOrDefault(emptyList())

                // 注意：onServiceBind 可能在 Binder 线程回调，更新 UI 必须切回主线程
                runOnUiThread {
                    renderUi(service.apiVersion, enabled, targets, currentScope)
                }
            }

            override fun onServiceDied(service: XposedService) {
                xposedService = null
                runOnUiThread { showDisconnectedState() }
            }
        })
    }

    private fun saveTargets(nextTargets: Set<String>): Boolean {
        val service = xposedService ?: return false
        return runCatching {
            service.getRemotePreferences(ModuleConfig.PREF_GROUP)
                .edit()
                // 写入 StringSet 必须传入新的 HashSet 副本，避免 SharedPreferences 内部引用比较漏写
                .putStringSet(ModuleConfig.KEY_TARGET_PACKAGES, HashSet(nextTargets))
                .putBoolean(ModuleConfig.KEY_ENABLED, nextTargets.isNotEmpty())
                .apply()
            true
        }.getOrDefault(false)
    }

    private fun requestMissingScope(missingPackages: List<String>) {
        val service = xposedService ?: return
        service.requestScope(missingPackages, object : XposedService.OnScopeEventListener {
            override fun onScopeRequestApproved(approved: MutableList<String>) {
                runOnUiThread { refreshScopeStatus(service) }
            }

            override fun onScopeRequestFailed(message: String) {
                runOnUiThread { showScopeError(message) }
            }
        })
    }
}
```

#### (3) Hook 侧（`XposedModule` 只读 + 异常兜底）
在 `XposedModule` 子类的 `onPackageReady()`（或 `onPackageLoaded()`）中直接调用 `getRemotePreferences(group)` 读取配置：
```kotlin
class MainHook : XposedModule() {

    private fun readConfigSafely(): Set<String> = runCatching {
        val prefs = getRemotePreferences(ModuleConfig.PREF_GROUP)
        ModuleConfig.readTargets(prefs)
    }.onFailure {
        // 兼容无 PROP_CAP_REMOTE 的嵌入式框架（可能抛 UnsupportedOperationException）
        log(Log.WARN, "MainHook", "RemotePreferences unavailable, fallback to defaults", it)
    }.getOrDefault(emptySet())

    override fun onPackageReady(param: PackageReadyParam) {
        super.onPackageReady(param)
        val targets = readConfigSafely()
        // 如需运行时热响应配置变更，可对 prefs 注册 OnSharedPreferenceChangeListener
        // getRemotePreferences(ModuleConfig.PREF_GROUP).registerOnSharedPreferenceChangeListener { p, key -> ... }
    }
}
```

### 3. `RemotePreferences` 必知避坑清单

1. **Hook 侧严格只读**：`XposedModule.getRemotePreferences()` 返回的 `SharedPreferences` 仅允许读取，调用 `.edit()` 会抛出 `UnsupportedOperationException`。若需将 Hook 运行态回传给模块 UI（如诊断报告），请使用 `ContentProvider.call()` 或显式 `BroadcastReceiver`（注意目标模块 App 处于 stopped 状态时静态广播无法送达，优先用已导出的 `ContentProvider` 或动态 Ping 广播）。
2. **`onServiceBind` / `onServiceDied` 线程安全**：`XposedServiceHelper` 的回调运行在 Binder 线程，任何 UI 操作必须切回 `runOnUiThread`。
3. **`putStringSet` 必须传新副本**：遵循 Android `SharedPreferences` 契约，写入集合时始终使用 `HashSet(next)`，切勿直接传入并继续修改同一个 `MutableSet` 实例。
4. **冷启动配置 vs 热更新**：
   - 若 Hook 逻辑在每次方法拦截时动态读取配置，可在 Hook 侧通过 `registerOnSharedPreferenceChangeListener` 实时刷新内存缓存；
   - 若配置决定了在 `onPackageReady()` 阶段**是否安装某些 Hook**，修改配置后对**已运行的宿主进程不会自动生效**，需在模块 UI 中明确提示用户“强行停止并重启目标应用”（或通过检测运行态回执中的配置签名自动提示“配置已变更，待重启生效”）。
5. **始终用 `runCatching` 兜底**：当运行在低于 API 102 或未声明 `PROP_CAP_REMOTE` 的精简/嵌入式框架时，`getRemotePreferences()` 会抛出 `UnsupportedOperationException`，用 `runCatching` 回退到内置默认值可确保模块优雅降级。
6. **服务绑定是异步且单监听槽的**：`XposedService` 通过 AAR 自动合并的 `XposedProvider` 异步完成绑定，打开设置页瞬间 `xposedService` 可能短暂为 `null`，务必依赖 `onServiceBind` 回调刷新 UI（不要只在 `onCreate`/`onResume` 同步读一次）。若模块有多个页面需要访问服务，应在 `Application` 中统一注册一次 `XposedServiceHelper.registerListener()` 再向各页面分发，避免多个 Activity 互相覆盖监听。

---

## 四、系统服务级 Hook（SystemServer Hooking）与特权防御

### 1. 系统 Context 安全获取与延迟初始化
在 `system_server` 中，无法直接使用普通 `ApplicationContext`。通过双重保底机制安全获取系统 Context：
```kotlin
object HookUtils {
    fun getSystemContext(): Context? {
        // 保底策略 1: AppGlobals.getInitialApplication()
        try {
            val appGlobalsClass = Class.forName("android.app.AppGlobals")
            val method = appGlobalsClass.getDeclaredMethod("getInitialApplication")
            val app = method.invoke(null) as? Context
            if (app != null) return app
        } catch (ignored: Throwable) {}

        // 保底策略 2: ActivityThread.currentActivityThread().getSystemContext()
        try {
            val activityThreadClass = Class.forName("android.app.ActivityThread")
            val currentActivityThreadMethod = activityThreadClass.getDeclaredMethod("currentActivityThread")
            val activityThread = currentActivityThreadMethod.invoke(null)
            if (activityThread != null) {
                val getSystemContextMethod = activityThreadClass.getDeclaredMethod("getSystemContext")
                val ctx = getSystemContextMethod.invoke(activityThread) as? Context
                if (ctx != null) return ctx
            }
        } catch (ignored: Throwable) {}
        return null
    }
}
```

### 2. 跨进程特权隔离与权限恢复（Binder Identity 防御）
**核心问题**：在 Android 14/15/16（如 ColorOS 16 / HyperOS / One UI）下，挂钩系统服务（如 AMS/ATMS/IMMS）的方法经常运行在处理客户端 IPC 的 Binder 线程中，当前线程 UID 属于调用方应用（如 UID 10234）。  
若此时直接调用系统敏感 API（如 `Settings.Secure.putStringForUser`），系统将抛出 `SecurityException: Permission Denial` 崩溃。

**标准解法**：必须使用特权提升与恢复模式：
```kotlin
val token = Binder.clearCallingIdentity()
try {
    // 恢复为 system_server (UID 1000) 特权身份执行敏感调用
    Settings.Secure.putStringForUser(resolver, key, value, userId)
} finally {
    Binder.restoreCallingIdentity(token)
}
```

### 3. `system_server` 场景备选配置热同步（`Settings.Global` + `ContentObserver`）
对于作用域为 `system`、直接在 `system_server` 中运行的系统级模块（普通应用级模块优先使用上文第三节的官方 `RemotePreferences`），可采用 `Settings.Global` + `ContentObserver` 实现秒级热同步：
- **控制台 App 端**：将配置序列化为 JSON 字符串，直接写入 `Settings.Global`（需 `WRITE_SECURE_SETTINGS`）：
  ```kotlin
  Settings.Global.putString(context.contentResolver, "module_config_key", jsonString)
  ```
- **系统挂钩端 (`system_server`)**：注册 `ContentObserver` 监听配置变化，秒级热重载：
  ```kotlin
  val uri = Settings.Global.getUriFor("module_config_key")
  context.contentResolver.registerContentObserver(uri, false, object : ContentObserver(Handler(Looper.getMainLooper())) {
      override fun onChange(selfChange: Boolean) {
          reloadConfigFromGlobalSettings()
      }
  })
  ```
- **优势**：无需常驻后台 Service，无需无障碍辅助功能，开销为零，防杀后台，全 Android 版本兼容。

---

## 五、轻量级反射增强工具模板（替代废弃的 XposedHelpers）

由于 LibXposed 102 不再捆绑 `XposedHelpers`，且引入旧版 jar 会污染类路径，推荐在项目中维护独立的轻量反射工具类：

```kotlin
object ReflectionUtils {
    fun findFirstMethodNamed(clazz: Class<*>, name: String): Method? {
        var current: Class<*>? = clazz
        while (current != null && current != Any::class.java) {
            for (m in current.declaredMethods) {
                if (m.name == name) {
                    m.isAccessible = true
                    return m
                }
            }
            current = current.superclass
        }
        return null
    }

    fun findMethodExact(clazz: Class<*>, name: String, vararg paramTypes: Class<*>): Method {
        val m = clazz.getDeclaredMethod(name, *paramTypes)
        m.isAccessible = true
        return m
    }
}
```

---

## 六、高频 Hook 场景与性能深度优化模式

### 针对高频调用（如 `isEnabled`、`View` 绘制、触摸派发）的黄金优化法则：

1. **零开销快速路径（嗅探直通）**：
   若方法是状态查询方法（如 `isEnabled()`、`isLoaded()`），先调用轻量级的原生字段读取 `chain.proceed()`。如果真实状态本身即为假，直接返回假，跳过所有后续逻辑与堆栈检查。

2. **Android 14+ (API 34+) 采用 `StackWalker` 惰性遍历**：
   传统 `new Throwable().getStackTrace()` 会导致全线程栈深度展开（Native Unwind）和几百个字符串分配，极易引起 GC 掉帧。
   使用 Java 9 / Android 14+ 的 `java.lang.StackWalker`，按需逐层扫描，零全栈分配。

3. **Android < 34 动态栈定位（杜绝硬编码）**：
   仅单次执行 `new Throwable().getStackTrace()`，向下遍历查找目标方法所在的系统类（如 `AccessibilityManager`），紧随其后的栈帧即为真实调用者。绝不硬编码 `[3]` 或 `[4]`，保证跨 LSPosed 版本稳定运行。

#### 性能优化示范代码：
```java
// 检查 Android 14+ StackWalker
private static final boolean HAS_STACK_WALKER;
static {
    boolean has;
    try {
        Class.forName("java.lang.StackWalker");
        has = (Build.VERSION.SDK_INT >= 34);
    } catch (Throwable t) {
        has = false;
    }
    HAS_STACK_WALKER = has;
}

// 高频方法 Hook 示范
Method isEnabled = AccessibilityManager.class.getDeclaredMethod("isEnabled");
hook(isEnabled).intercept(chain -> {
    Object real = chain.proceed();
    if (Boolean.FALSE.equals(real)) {
        return false; // 系统本就是关的，零开销直通返回
    }
    return isCallerWhitelisted() ? real : false;
});

private static boolean isCallerWhitelisted() {
    if (HAS_STACK_WALKER) {
        try {
            return Api34StackWalker.check();
        } catch (Throwable ignored) {}
    }
    return checkLegacy();
}

@RequiresApi(Build.VERSION_CODES.UPSIDE_DOWN_CAKE)
private static final class Api34StackWalker {
    private static final StackWalker WALKER = StackWalker.getInstance(StackWalker.Option.RETAIN_CLASS_REFERENCE);

    static boolean check() {
        return Boolean.TRUE.equals(WALKER.walk(frames -> {
            boolean foundTarget = false;
            var it = frames.iterator();
            while (it.hasNext()) {
                var f = it.next();
                if ("android.view.accessibility.AccessibilityManager".equals(f.getClassName())) {
                    foundTarget = true;
                } else if (foundTarget) {
                    return isPackageAllowed(f.getClassName());
                }
            }
            return false;
        }));
    }
}
```

---

## 七、CI/CD 与 LSPosed 官方模块仓库集成规范

### 1. 官方仓库提交与包名 (`applicationId`) 强制要求
向官方模块仓库（`https://github.com/Xposed-Modules-Repo/submission`）提 Issue `[submission] <package_name>` 申请收录前，包名必须满足以下全部校验规则（否则会被 `XposedBot` 直接拒收）：

- **结构与字符规范**：
  - 至少 **3 段**（如 `io.github.<username>.<module>`），每段仅允许字母、数字、下划线且**不能以数字开头**（正则 `^[a-zA-Z_][a-zA-Z_0-9]*$`）。
  - 任意一段均**不能为 `example`**。
  - **禁用前缀黑名单**：`com.android`、`com.google`、`org.lsposed`、`io.github.lsposed`、`com.xiaomi`、`com.chrome`。
- **所有权二选一校验**：
  - **无自有域名（推荐）**：使用 `io.github.<github_username>.<module>`（个人或已公开成员关系的 GitHub 组织名）。若 GitHub 用户名包含连字符 `-`，包名中**必须将 `-` 替换为 `_`**（例如 `foo-bar` → `io.github.foo_bar.myapp`）。
  - **自有域名**：使用自己实际拥有的反向域名（包名中的 `_` 对应域名中的 `-`），并在该**根域名**添加 DNS TXT 记录：`lsposed-modules-repo-verification=<your_github_username>`。
- **仓库名与包名严格一致**：审批通过后机器人会创建 `https://github.com/Xposed-Modules-Repo/<package_name>` 并邀请你为 Maintainer。

### 2. 分发仓库元数据文件与上架必备项

> [!IMPORTANT]
> **官方分发仓 (`Xposed-Modules-Repo/<package_name>`) 只用于发布元数据与 Release APK，不要直接推送整个项目源码**（源码放在个人主仓，通过 `SOURCE_URL` 指向）。

| 项目 / 文件 | 必填 | 格式与作用说明 |
| :--- | :--- | :--- |
| **GitHub 仓库 `Description`** | **必填** | **模块的展示名称**。受 Maintainer 权限限制**无法通过 API 修改，必须手动在浏览器网页端设置**；留空将导致模块永不上架 |
| **GitHub 仓库 `Website`** | 推荐 | 模块支持页 / Issues 反馈链接 |
| **`README.md`** | **必填** | 模块完整介绍（支持 Markdown） |
| **`SUMMARY`** | 推荐 | 首页列表页简短摘要，**纯文本，不支持 Markdown**（文件名全大写无后缀） |
| **`SCOPE`** | 可选 | 推荐作用域清单，**必须为 JSON 字符串数组**（注意与 APK 内换行分隔的 `META-INF/xposed/scope.list` 格式不同），例：`["com.example.target"]` 或 `["system"]` |
| **`SOURCE_URL`** | 推荐 | 指向真实源码仓库的**单行 URL**（无多余空行，如 `https://github.com/<user>/<repo>`） |
| **`ADDITIONAL_AUTHORS`** | 可选 | 额外协作者列表（JSON） |
| **`HIDE`** | 可选 | 仓库中存在该文件时，临时从官方模块列表中隐藏 |

```text
# SUMMARY 示例（纯文本）
Lightweight LibXposed API 102 module for ...

# SCOPE 示例（JSON 数组）
[
  "com.example.target"
]

# SOURCE_URL 示例（单行 URL）
https://github.com/yourname/your-source-repo
```

### 3. Release 校验与 Tag 规范
- **至少发布 1 个带有效 APK 的 Release**：且必须与非空 `Description`、`README.md` 同时满足，模块才会出现在官网与管理器仓库列表中。
- **Tag 命名规范**：源码主仓常用 `v<versionName>`（如 `v1.0.0`），而 `Xposed-Modules-Repo` 分发仓规范为 **`<versionCode>-<versionName>`**（`versionName` 中空格替换为 `_`，如 `1-1.0.0`）。
- **机器人自动校验与改 Tag**：创建 Release 时若**同步上传有效 APK**，`XposedBot` 会自动解析 APK 校验 `META-INF/xposed/module.prop`（须含 `minApiVersion=` 与 `targetApiVersion=`）及 `META-INF/xposed/java_init.list`（或 `native_init.list`），校验通过后自动修正 Tag；**若缺失元数据或 APK 无效，Release 会被强制打回 Draft**。
- **勿只编辑替换附件**：仅修改已有 Release 的 APK 附件不会触发 GitHub Webhook 刷新索引，发新版本请始终创建新 Release 并一次附带签名 APK。

### 4. GitHub Actions 自动化关键防坑实践
- **PAT 权限要求**：向 `Xposed-Modules-Repo` 组织仓推送元数据或发布 Release，须使用 **Classic PAT（完整 `repo` 权限）**；Fine-grained PAT 在组织仓常因缺少审批而 403。
- **跨仓库推送权限陷阱（403 Permission Denied）**：
  使用 PAT 向 `Xposed-Modules-Repo` 推送时，`actions/checkout` 会默认持久化主仓库内置的 bot 凭证。必须设置 `persist-credentials: false`，并在推送前移除本地 `.extraheader`：
  ```yaml
  - name: Checkout Source
    uses: actions/checkout@v4
    with:
      persist-credentials: false

  - name: Push Metadata to LSPosed Repo
    env:
      LSP_TOKEN: ${{ secrets.LSP_REPO_TOKEN }}
    run: |
      git config --local --unset-all http.https://github.com/.extraheader || true
      git remote add lsposed "https://${LSP_TOKEN}@github.com/Xposed-Modules-Repo/<package_name>.git"
      git push lsposed main:main
  ```
- **文档修改免跑 CI**：
  在 `ci.yml` 中声明 `paths-ignore: ['**.md', 'art/**', 'docs/**', 'LICENSE', '.gitignore']`，修改 README 或文档资源时跳过昂贵的 Gradle 编译流程。
- **签名机密安全注入与清理**：
  将 JKS 证书 Base64 编码保存在 GitHub Secrets（`KEYSTORE_BASE64`），CI 构建前动态生成，构建完成后在 `always()` 阶段彻底清除，避免凭据泄漏。
