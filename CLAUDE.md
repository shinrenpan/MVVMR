# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Repository context

This repo is **MVVMC implemented in Pure SwiftUI**. [MVVMC](https://github.com/shinrenpan/MVVMC) is an architecture *idea* — M / VM / V + a navigation layer + the `doAction` / `onRoute` discipline — not tied to any UI framework. Its **first implementation used UIKit** (because early SwiftUI navigation wasn't good enough). **MVVMR is its second implementation: Pure SwiftUI.** iOS-only. No UIKit dependency.

Concretely: MVVMC's C layer was a UIKit bridge (`UIHostingController` + `UINavigationController`). **Pure SwiftUI simply doesn't need it** — the `FeatureView` holds its own `@State` view model and wires `onRoute`; navigation runs on `NavigationStack` + a single `@Environment` `AppRouter`. Same MVVMC discipline (M / VM unchanged, `doAction`, `onRoute` intent), different substrate.

| | |
|---|---|
| What this is | MVVMC, implemented in Pure SwiftUI |
| Baseline | MVVMC `v1.1.0` |
| Platform | iOS 17+, Pure SwiftUI, zero UIKit |
| Article | [如果用 Pure SwiftUI 來實作 MVVMC](https://shinrenpan.github.io/2026-06-28/) |

---

## Why (the motivation)

The symmetry is the whole point:

- **MVVMC was born because early SwiftUI navigation wasn't good enough.** It needed programmatic navigation + lifecycle control SwiftUI couldn't give, so it reached for UIKit — `UIHostingController` to host SwiftUI views, `UINavigationController` to drive navigation. **The C layer is that UIKit patch.**
- **That premise is now reversing.** `NavigationStack` + value-based navigation made SwiftUI navigation good enough; meanwhile UIKit drifts toward maintenance-only. The reason MVVMC reached for UIKit is disappearing — and keeping UIKit becomes *the* risk (basing a product on something that may fade). To SwiftUI, UIKit is the next ReactiveCocoa; the MVVMC article makes this exact "don't build on what will disappear" argument for ReactiveCocoa → Combine.
- **So MVVMR re-implements MVVMC in Pure SwiftUI** — peeling off the UIKit patch that's no longer needed. This is a *bet* that UIKit will fade, stated honestly as a bet, not a fact.

> Background: the MVVMC rationale article — [為什麼我在 SwiftUI 專案裡自創了一套 MVVMC 架構](https://shinrenpan.github.io/2026-04-24/) — the "own your architecture, don't base it on what will disappear" stance MVVMR extends from third-party libs to UIKit itself.

---

## Architecture: MVVMC, in Pure SwiftUI

Same MVVMC idea, different substrate. The layer-by-layer mapping is the clearest way to see it:

| MVVMC (the idea) | UIKit implementation | Pure SwiftUI implementation (= MVVMR) |
|---|---|---|
| **M** | `State` / Domain / DTO | identical |
| **VM** | `@Observable @MainActor`, `doAction`, fires `onRoute` / `onCallback` intent | identical |
| **V** (display only) | C holds the VM & wires `onRoute`; the View stays pure | the **`FeatureView` itself** holds its `@State` VM & wires `onRoute` (no C bridge to hold it) |
| **navigation layer** | `UIHostingController` + UIKit `AppRouter`, imperative `push(vc)` | `NavigationStack` + single `@Environment` `AppRouter`; **routes are values** (navigation as data) |

Files:

| File | Responsibility |
|---|---|
| `FeatureViewModel+Models.swift` | M — State / Domain / DTOs |
| `FeatureViewModel.swift` | VM — `@Observable @MainActor`, `doAction`, fires `onRoute`/`onCallback`; **never touches AppRoute/AppRouter** |
| `FeatureView.swift` | V — holds `@State` VM, reads `@Environment` router, wires `onRoute`, manages local modals |
| `AppRouter.swift` | single `@Observable` router (via `@Environment`): unified `to`/`back`, per-tab paths + deeplink cover |
| `AppRoute.swift` | value-type routes (`Hashable`) — the unit of "navigation as data" |
| `RouteView.swift` | maps an `AppRoute` value → its destination View |
| `RootView.swift` | owns + injects the `AppRouter`, renders state (`NavigationStack` / `TabView` / `.fullScreenCover` / `.onOpenURL`) |

> **No per-feature Router — and that's not something we removed; Pure SwiftUI just doesn't need it.** MVVMC's C held the VM and wired navigation *because UIKit needed a host*. In SwiftUI a View holds its own `@State` VM idiomatically, so the wiring lands in the `FeatureView` naturally. The only "R" is the single `AppRouter`. `AppRoute` + `RouteView` have **no MVVMC counterpart** — they exist only because SwiftUI navigation is value-based.

### What's identical, what's just-different-in-SwiftUI

- **Identical to MVVMC**: M & VM verbatim (`doAction` single entry, `Action` enum, `onRoute`/`onCallback` intent, **VM never touches navigation**); `isFirstAppear`; Mock/Preview conventions; the **decision-vs-execution split** (VM fires intent, the View executes via `router.to`).
- **Different because SwiftUI**: the `FeatureView` holds its own `@State` VM + wires `onRoute` (in UIKit that lived in C). Not a cost paid to remove C — just what implementing "V + navigation trigger" looks like in Pure SwiftUI.

> **Caveat — the one place to be careful in V.** `UIHostingController` guaranteed its SwiftUI root was realized once pushed; `NavigationStack` does **not**. A state-enum-driven view whose body resolves to *empty content* in some state (e.g. an `if let` with no `else` in the initial `.prepare` state) never fires `.task` / `.onAppear` → blank screen. **Every state branch must return a concrete view.** (The UserDetail case — covered in the article.)

---

## How code is written here

### FeatureView — holds VM, reads router, wires onRoute

Each feature's `FeatureView` holds its ViewModel via `@State`, reads the router via `@Environment`, wires `onRoute` in `.onAppear` (synchronous, ≈ `viewDidLoad` — before `.task`). `onCallback` is async end-to-end, so the sheet closure `await`s directly (no `Task {}`).

```swift
struct PostListView: View {
  @Environment(AppRouter.self) private var router
  @State private var viewModel = PostListViewModel()
  @State private var showingFilter = false        // local modal — stays in the View

  var body: some View {
    content                                         // the actual List / loading / error states
      .sheet(isPresented: $showingFilter) {
        NavigationStack {
          PostFilterView { callback in              // onCallback resolved here (async)
            showingFilter = false
            switch callback {
            case let .didSelectUser(user):
              await viewModel.doAction(.view(.didFilterUser(user.id)))
            case .showAll:
              await viewModel.doAction(.view(.clearFilter))
            case .didCancel:
              break
            }
          }
        }
      }
      .onAppear {                                   // wire onRoute synchronously (≈ viewDidLoad)
        viewModel.onRoute = { route in
          switch route {
          case let .toDetail(post):
            router.to(.postDetail(id: post.id, title: post.title, body: post.body))
          case let .toUserDetail(userId):
            router.to(.userDetail(id: userId))
          case .toFilter:
            showingFilter = true
          case .toProfile:
            router.switchTab(.profile)
          }
        }
      }
      .task { await viewModel.doAction(.view(.isFirstAppear)) }
  }
}
```

### App + RootView — own, inject, render

The router is **owned by `MVVMRDemoApp`** and **injected** (`.environment`); `RootView` reads it via `@Environment`. Non-View consumers (e.g. `NotificationCoordinator`) get it in `.task`, since `@Environment` only reaches the View tree. All route → screen mapping lives in `RouteView`.

```swift
@main struct MVVMRDemoApp: App {
  @State private var router = AppRouter()
  @State private var notifications = NotificationCoordinator()
  var body: some Scene {
    WindowGroup {
      RootView()
        .environment(router)                 // inject into the View tree
        .task {
          notifications.router = router      // non-View consumer gets it manually
          UNUserNotificationCenter.current().delegate = notifications
        }
    }
  }
}

struct RootView: View {
  @Environment(AppRouter.self) private var router
  var body: some View {
    @Bindable var router = router
    TabView(selection: $router.tab) {
      NavigationStack(path: $router.postsPath) {
        PostListView()
          .navigationDestination(for: AppRoute.self) { RouteView(route: $0) }
      }
      // ...
    }
    .fullScreenCover(item: $router.deeplinkRoute) { route in
      NavigationStack { RouteView(route: route) }   // + Close toolbar item
    }
    .onOpenURL { url in
      guard let route = AppRoute(url: url) else { return }
      router.deeplink(route)
    }
  }
}
```

### AppRouter — the single navigation entry point

One `@Observable @MainActor final class`, owned by the App and injected via `@Environment` (not a singleton). It centrally holds all global-navigation state and exposes a unified `to` / `back` — callers say `router.to(route)` without touching `path`. This mirrors MVVMC's one-place navigation.

```swift
@MainActor
@Observable
final class AppRouter {
  // Centralized global-navigation state (navigation as data: routes are values)
  var tab: AppTab = .posts
  var postsPath: [AppRoute] = []
  var profilePath: [AppRoute] = []
  var deeplinkRoute: AppRoute?            // full-screen cover — independent context

  func to(_ route: AppRoute)    { /* append to current tab's path */ }
  func back()                   { /* cover first, else pop current tab's path */ }
  func backToRoot()             { /* clear current tab's path */ }
  func switchTab(_ tab: AppTab) { self.tab = tab }
  func deeplink(_ route: AppRoute) { deeplinkRoute = route }   // full-screen cover
}
```

---

## Conventions & rules

- **Global navigation vs local modal.** Global navigation (push / back / tab / deeplink-cover) goes through `AppRouter`. A callback-bearing local modal (PostFilter, Settings) is a `.sheet` that **stays in its parent `FeatureView`** (`@State showingXxx` + `onCallback`) — in SwiftUI a `.sheet` belongs declaratively to the View it's attached to; it's local, not global. (MVVMC routed sheets through `AppRouter` only because UIKit `present` needed a presenter — SwiftUI has no such need.)
- **`back()` is for programmatic back only.** `NavigationStack` already gives users the system back button + edge-swipe. `back()` covers deeplink-dismiss / special flows; it reads `AppRouter`'s own state (cover first, else pop path) — no `from:` source. *(Note: `back()` covers nav-path + deeplink-cover, not local sheets — those dismiss themselves via `showingXxx = false`.)*
- **`onCallback`** lives in the parent `FeatureView`: dismiss the sheet, pass the result straight into `viewModel.doAction`. No `AppRouter` involvement.
- **Platform integration stays UIKit-free.** Push response: `NotificationCoordinator: NSObject, UNUserNotificationCenterDelegate` (UserNotifications framework, *not* UIKit, no `@UIApplicationDelegateAdaptor`/AppDelegate); `MVVMRDemoApp` hands it the router in `.task`. Opening a URL: `@Environment(\.openURL)`, not `UIApplication.shared.open` — the VM fires intent, the View runs `openURL`. Net: **zero `import UIKit`** (grep-verified). Prefer framework-level APIs over UIKit; keep the call in the View, not the VM.
- **Dropped from MVVMC's UIKit `AppRouter` — don't add back:** custom transitions (`TransitionStyle` / `AppTransitionAnimator`), `UINavigationControllerDelegate` wiring, interactive-pop gesture tuning, keyWindow deeplink. These were UIKit-bound; native SwiftUI transitions (`navigationTransition`) can be a later enhancement, not a v1 concern.
