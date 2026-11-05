🌐 [中文](Home) · [English](Build.en)

# 🛠️ 构建与运行

## 本机构建（无开发者账号）

没有开发者账号也能在本机跑起来（ad-hoc 签名，不能分发、不能公证）：

```bash
make app-bundle     # → dist/JLU Gate.app（菜单栏常驻，macOS 26，Liquid Glass）
open "dist/JLU Gate.app"

make app-compat      # → dist/JLU Gate (Compat).app（macOS 14，普通材质，老系统用）
open "dist/JLU Gate (Compat).app"
```

### 两个包的区别

| | 新版 `JLU Gate.app` | 旧版适配 `JLU Gate (Compat).app` |
|---|---|---|
| 最低系统 | macOS 26 | macOS 14 (Sonoma) |
| 界面 | Liquid Glass | 普通材质（`.regularMaterial`） |
| 源码 | `App/` | `App-Compat/`（和 `App/` 同源，只换 `AppearanceCompat`） |
| bundle id | `dev.jlugate.app` | `dev.jlugate.app`（同名，别同时装） |

> 旧版适配的来龙去脉：`glassEffect` 是 macOS 26 独占 API，老系统上调用会 unrecognized selector 直接崩。`App-Compat/` 把 Liquid Glass 全换成普通材质，其余代码一字不改，跑在 macOS 14 上不崩。

## 正式签名与公证（需要开发者账号）

有账号、要签名和公证时，走 XcodeGen（新版在 `App/`，旧版在 `App-Compat/`）：

```bash
brew install xcodegen
cd App && xcodegen generate && open JLUGate.xcodeproj        # 新版
cd App-Compat && xcodegen generate && open JLUGate.xcodeproj # 旧版适配
```

## 打包发布

```bash
make package         # → dist/JLU Gate x.x.x.zip + .dmg（新版，DMG 环境不支持时只出 ZIP）
make package-compat  # → dist/JLU Gate x.x.x (Compat).zip（旧版适配，只出 ZIP）
```

CI 的 Release workflow（`.github/workflows/release.yml`）会在打 `v*` 标签时自动构建两份 zip 并挂到同一个 GitHub Release。
