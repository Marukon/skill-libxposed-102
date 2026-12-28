# Skill: LibXposed API 102 开发与升级指南 (`upgrade-libxposed-102`)

[![API](https://img.shields.io/badge/LibXposed-API%20102-brightgreen)](https://github.com/libxposed/api)
[![Target](https://img.shields.io/badge/Target-LSPosed%201.9.3%2B-blue)](https://github.com/LSPosed/LSPosed)
[![Android](https://img.shields.io/badge/Android-9.0--16%20(ColorOS%2016)-orange)](https://developer.android.com)
[![License](https://img.shields.io/badge/License-Apache%202.0-orange)](LICENSE)
[![Type](https://img.shields.io/badge/Agent%20Skill-Antigravity%20%7C%20Claude%20%7C%20Cursor-purple)](#)

这是一个面向 AI 编程智能体（AI Coding Agents / Harnesses，如 Google Antigravity, Claude Code, Cursor, Cline 等）的专业技能包（Skill）。

当智能体接入本技能后，无论是 **从零开发全新的 LibXposed API 102 模块**（如 “帮我从头写一个基于 API 102 的 LSPosed 模块”），还是 **将旧版 Xposed 模块升级迁移到 102**（如 “将该模块升级到现代 LSPosed API 102”），都能直接按统一规范完成工程搭建、代码重构、元数据生成、跨进程配置与性能优化，无需人工每次重复提供 API 规范或排坑提示。

---

## 📦 技能能力一览

- **从零搭建 & 自动升级双模式**：既提供纯 LibXposed API 102 新项目的标准三层目录骨架与 `settings.gradle.kts` / `build.gradle.kts` 配置，也提供从旧版 `de.robv.android.xposed:api`（54–93）的完整迁移对照表。
- **依赖配置与类隔离防护**：区分 `compileOnly("io.github.libxposed:api:102.0.0")` 与 `implementation("io.github.libxposed:service:102.0.0")`，适配 Java 17、`compileSdk ≥ 37` 与 AGP 8.x/9.x，并明确 UI 与 Hook 的类隔离规范以杜绝 `NoClassDefFoundError` 闪退。
- **现代元数据生成**：规范化生成 `META-INF/xposed/` 目录下的 `module.prop`、`java_init.list` 与 `scope.list`（区分应用级作用域与 `system_server` 专用 `system` 作用域）。
- **官方 `RemotePreferences` 跨进程配置**：内置基于 `XposedService` / `XposedModule` 的 API 102 标准配置同步模板（免特殊权限、沙箱隔离、动态监听与降级兜底），并给出与 `Settings.Global` 方案的选型对照。
- **异常透传实战防坑**：详解 `exceptionMode=protective` 吞异常陷阱与单 Hook `ExceptionMode.PASSTHROUGH` + `runCatching` 防御性写法，避免模拟 `NameNotFoundException` 等异常时被框架吞掉回退。
- **系统服务级 Hook**：提供 `system_server` 专用入口 (`onSystemServerStarting`)、系统 Context 双重安全捕获与延迟初始化范式。
- **跨进程特权隔离防护**：提供针对 Android 14/15/16（包括 ColorOS 16 / HyperOS 等定制 ROM）下的 `Binder.clearCallingIdentity` 特权提升范式，根除系统级 Hook 常见权限拒绝异常（`Permission Denial`）。
- **零常驻配置热同步**：针对 `system_server` 场景保留基于 `Settings.Global` 配合 `ContentObserver` 的免常驻、零功耗、抗杀后台实时热重载方案。
- **模块状态自检测**：支持基于 `XposedServiceHelper.onServiceBind` 的标准连接检测，以及无 `service` 依赖时的 Self-Hooking 激活自检测。
- **Hook 模型重构 & 反射工具库**：涵盖现代链式拦截器（`Hooker` / `Chain`）写法与常见硬约束，并提供轻量零依赖的反射辅助类（替代已废弃的 `XposedHelpers`）。
- **性能深度优化**：针对 `isEnabled`、视图绘制等系统高频调用，自动注入优化模板（Android 14+ `StackWalker` 惰性遍历、底层零开销直通嗅探与动态栈帧定位），彻底杜绝 GC 卡顿掉帧。
- **CI/CD 与官方分发仓库集成**：内置提交至 LSPosed 官方模块仓库（`Xposed-Modules-Repo`）的完整契约（包名/域名验证规则、`SUMMARY`/`SCOPE`/`SOURCE_URL`/`README.md` 元数据文件、网页端 `Description` 与 `<versionCode>-<versionName>` Release 校验、Classic PAT 跨仓推送 403 避坑与 JKS 机密清理）。

---

## 🚀 安装指南 (如何让 AI 智能体识别并安装)

### 方式 1：全局安装（所有项目通用，推荐）

#### Windows (PowerShell):
```powershell
# 克隆至 Antigravity / Gemini CLI 全局配置目录
git clone https://github.com/Marukon/skill-upgrade-libxposed-102.git "$HOME\.gemini\config\skills\upgrade-libxposed-102"
```

#### Linux / macOS (Bash):
```bash
# 克隆至全局配置目录
git clone https://github.com/Marukon/skill-upgrade-libxposed-102.git "$HOME/.gemini/config/skills/upgrade-libxposed-102"
```

---

### 方式 2：项目本地安装（随项目 Git 仓库共享给团队）

在你的 Android 模块工程根目录下执行：

```bash
# 作为 Git 子模块引入到项目 agents 目录
git submodule add https://github.com/Marukon/skill-upgrade-libxposed-102.git .agents/skills/upgrade-libxposed-102
```

---

### 方式 3：Claude Code / 通用 Agent 安装

```bash
# 安装到通用 agent skills 目录
mkdir -p .claude/skills && git clone https://github.com/Marukon/skill-upgrade-libxposed-102.git .claude/skills/upgrade-libxposed-102
```

---

## 💡 使用方法

安装完成后，在与 AI 智能体（如 Antigravity / agy / Claude 等）对话时，直接下达指令即可触发：

- **从零开发新模块**：
  > “帮我从头开发一个基于 LibXposed API 102 的 LSPosed 模块，实现 XXX 功能，带设置页和 RemotePreferences 配置。”
- **旧模块升级迁移**：
  > “请阅读当前项目，将该 Xposed 模块升级到 LibXposed API 102 现代规范，并优化性能。”

智能体会自动检索到本技能的描述，动态激活并读取 `SKILL.md`，按规范完成开发或迁移。

---

## 📂 仓库目录规范

```text
skill-upgrade-libxposed-102/
├── README.md               # 本项目说明
├── SKILL.md                # 根目录放置一份，保证各类 Agent 扫描器均可直接识别
├── skills/
│   └── upgrade-libxposed-102/
│       └── SKILL.md        # 标准 Antigravity / Claude 技能目录
└── LICENSE
```

---

## 📄 开源协议
Apache License 2.0
