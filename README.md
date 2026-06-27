(繁體中文｜[English](./README.en.md))

# MVVMR

> 把 **MVVMC 用 Pure SwiftUI 重新實作一遍** —— 同一套架構思想，從 UIKit 換到純 SwiftUI。

MVVMC 是一套架構**思想**（M / VM / V + 導航層 + `doAction` / `onRoute` 紀律），不綁 UI 框架。它的**第一版用 UIKit 實作**（因為當年 SwiftUI 導航還不夠用）。**MVVMR 是它的第二版實作：Pure SwiftUI。**

MVVMC 的 C 層是一塊 UIKit 橋接（`UIHostingController` + `UINavigationController`）。**Pure SwiftUI 本來就不需要它** —— `FeatureView` 自己持有 `@State` VM、wire `onRoute`；導航跑在 `NavigationStack` + 單一 `@Environment` `AppRouter` 上。M / VM 一行不改。

## 同一套 MVVMC，兩種底層

| MVVMC（思想） | UIKit 版實作 | Pure SwiftUI 版（= MVVMR） |
|---|---|---|
| **M / VM** | `@Observable`、`doAction`、發 `onRoute` intent | 一模一樣 |
| **V**（純顯示） | C 持 VM、wire `onRoute`；View 維持純 | `FeatureView` 自己持 `@State` VM、wire `onRoute` |
| **導航層** | `UIHostingController` + UIKit `AppRouter`（命令式 `push(vc)`） | `NavigationStack` + 單一 `@Environment` `AppRouter`；**路由是值** |

> 完整的 why / how 在文章；逐層工程細節在 [`CLAUDE.md`](./CLAUDE.md)。

## 跑起來

`.xcodeproj` 由 XcodeGen 從 `project.yml` 產生，不納入版控。clone 後：

```bash
xcodegen generate && open MVVMRDemo.xcodeproj
```

Demo 六頁（PostList / PostDetail / PostFilter / UserDetail / Profile / Settings），示範 push 導航、sheet + `onCallback`、deeplink（`fullScreenCover`）、tab 切換、點擊推播跳轉。

## Tech Stack

- iOS 17+，純 SwiftUI（零 `import UIKit`）
- `@Observable`（Swift Observation）、`NavigationStack(path:)`、`@Environment` 注入
- XcodeGen

## 延伸閱讀

- 📝 文章：[《如果用 Pure SwiftUI 來實作 MVVMC》](https://shinrenpan.github.io/2026-06-28/)
- 🔧 工程細節：[`CLAUDE.md`](./CLAUDE.md)
- 🆚 對照組（UIKit 版）：[MVVMC](https://github.com/shinrenpan/MVVMC)
