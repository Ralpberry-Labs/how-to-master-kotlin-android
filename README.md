# How to Master Kotlin and Android Development: The Complete 2027 Roadmap

**A staged, free-first path from your first line of Kotlin to shipping production Android apps with Jetpack Compose, coroutines, modern architecture and Kotlin Multiplatform.**

Want to learn Kotlin and become an Android developer in 2027? This roadmap tells you what to learn and in what order, how long each stage takes, which official courses and books are actually worth your time, which libraries the community uses today, and which projects to build to prove it — with every link checked.

> Last reviewed: December 2026

---

## Table of contents

- [Where things stand (late 2026)](#where-things-stand-late-2026)
- [The roadmap at a glance](#the-roadmap-at-a-glance)
- [Stage 0: Setup](#stage-0-setup)
- [Stage 1: Kotlin fundamentals](#stage-1-kotlin-fundamentals)
- [Stage 2: Idiomatic and advanced Kotlin](#stage-2-idiomatic-and-advanced-kotlin)
- [Stage 3: Coroutines and Flow](#stage-3-coroutines-and-flow)
- [Stage 4: Android fundamentals with Jetpack Compose](#stage-4-android-fundamentals-with-jetpack-compose)
- [Stage 5: Architecture, state and navigation](#stage-5-architecture-state-and-navigation)
- [Stage 6: Data: networking, persistence, background work](#stage-6-data-networking-persistence-background-work)
- [Stage 7: Testing and quality](#stage-7-testing-and-quality)
- [Stage 8: Performance, security and accessibility](#stage-8-performance-security-and-accessibility)
- [Stage 9: Shipping to Google Play and beyond](#stage-9-shipping-to-google-play-and-beyond)
- [Stage 10: Kotlin Multiplatform and AI features](#stage-10-kotlin-multiplatform-and-ai-features)
- [The modern Android stack: library picks](#the-modern-android-stack-library-picks)
- [Compose vs XML Views](#compose-vs-xml-views)
- [Best courses](#best-courses)
- [Best books](#best-books)
- [YouTube channels, newsletters and communities](#youtube-channels-newsletters-and-communities)
- [Projects to build (beginner to advanced)](#projects-to-build-beginner-to-advanced)
- [Study plans](#study-plans)
- [Interview preparation](#interview-preparation)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)

---

## Where things stand (late 2026)

A quick snapshot so you learn the current way, not a 2019 tutorial's way:

- **Kotlin** is Google's preferred language for Android. The latest stable line is **Kotlin 2.4** (2.4.21, October 2026), with 2.5 in pre-release. Kotlin 2.x ships the K2 compiler; 2.4 made **context parameters** stable. See the [Kotlin releases page](https://kotlinlang.org/docs/releases.html).
- **Jetpack Compose** is the recommended UI toolkit for new apps. XML Views are still everywhere in existing codebases.
- **Navigation 3** (`androidx.navigation3`), a Compose-first navigation library where you own the back stack, is stable (1.2.x at time of writing). See the [Navigation 3 guide](https://developer.android.com/guide/navigation/navigation-3).
- **Kotlin Multiplatform (KMP)** and **Compose Multiplatform** let you share logic (and optionally UI) across Android, iOS, desktop and web.
- **AI** is part of the toolchain (Gemini in Android Studio) and of apps (on-device Gemini Nano, Firebase AI Logic).
- **Distribution rules are tighter:** new personal Play Console accounts need a closed test with at least 12 testers for 14 consecutive days before production ([Play Console Help](https://support.google.com/googleplay/android-developer/answer/14151465)), and [Android developer verification](https://developer.android.com/developer-verification) began enforcement for certified devices in some regions on September 30, 2026, expanding globally in 2027.

## The roadmap at a glance

| Stage | Topic | Time (~10 h/week) | Milestone |
|---|---|---|---|
| 0 | Setup | 1 day | Android Studio running an emulator |
| 1 | Kotlin fundamentals | 2–3 weeks | Kotlin Koans basics done |
| 2 | Idiomatic Kotlin | 2 weeks | you use sealed types, extensions, scope functions naturally |
| 3 | Coroutines & Flow | 2 weeks | you can explain structured concurrency |
| 4 | Android + Compose basics | 4–6 weeks | Android Basics with Compose finished |
| 5 | Architecture & navigation | 3 weeks | multi-screen app with ViewModels + UDF |
| 6 | Data layer | 3 weeks | offline-first app with Room + network |
| 7 | Testing | 2 weeks | unit + UI tests in CI |
| 8 | Performance, security, a11y | 2 weeks | baseline profile, R8 on, TalkBack pass |
| 9 | Ship | 2 weeks | app on Google Play (or closed test) |
| 10 | KMP & AI | ongoing | shared module running on Android and iOS |

Total: **~6–9 months** part-time to junior-job-ready, assuming you build projects along the way.

## Stage 0: Setup

- Install [Android Studio](https://developer.android.com/studio) (includes the SDK, emulator and Kotlin plugin).
- Learn Kotlin without Android at first: the browser [Kotlin Playground](https://play.kotlinlang.org/) or a plain IntelliJ IDEA project.
- Use Gradle **Kotlin DSL** (`build.gradle.kts`) and **version catalogs** (`libs.versions.toml`) from day one: [migrate to Kotlin DSL](https://developer.android.com/build/migrate-to-kotlin-dsl), [version catalogs](https://developer.android.com/build/migrate-to-catalogs), [build docs](https://developer.android.com/build).

## Stage 1: Kotlin fundamentals

Learn:

- `val` vs `var`, type inference, basic types, string templates
- `if`/`when` as expressions, ranges, loops
- functions, default and named arguments, single-expression functions
- **null safety**: `?`, `?.`, `?:`, `!!` (and why to avoid it) — [null safety docs](https://kotlinlang.org/docs/null-safety.html)
- classes, constructors, properties, `data class`, `object`, `companion object`
- collections (`List`, `Set`, `Map`, mutable vs read-only) and lambdas: `map`, `filter`, `fold`, `groupBy`

Resources:

| Resource | Cost | Why |
|---|---|---|
| [Kotlin tour](https://kotlinlang.org/docs/kotlin-tour-welcome.html) | free | official, short, runs in the browser |
| [Kotlin Koans](https://play.kotlinlang.org/koans) | free | small exercises that teach idioms |
| [Kotlin Onboarding: Introduction](https://plugins.jetbrains.com/plugin/21067-kotlin-onboarding-introduction) (JetBrains Academy plugin) | free | project-based lessons inside the IDE |
| [Exercism Kotlin track](https://exercism.org/tracks/kotlin) | free | exercises with optional human mentoring |
| [Kotlin docs](https://kotlinlang.org/docs/home.html) | free | the reference |
| [Hyperskill Kotlin](https://hyperskill.org/tracks/18) | paid (some free access) | long structured track with projects |

**Best pick:** Kotlin tour → Kotlin Koans → 20 Exercism exercises.

## Stage 2: Idiomatic and advanced Kotlin

- extension functions and properties
- scope functions: `let`, `run`, `apply`, `also`, `with` — and when *not* to use them
- higher-order functions, `inline`, `reified`
- `sealed` classes/interfaces for modelling state; `enum class`; value classes
- generics and variance (`in`/`out`)
- delegation (`by lazy`, `by` interface delegation)
- sequences vs collections
- context parameters (stable in Kotlin 2.4) — [docs](https://kotlinlang.org/docs/context-parameters.html)
- Kotlin [coding conventions](https://kotlinlang.org/docs/coding-conventions.html)
- annotation processing with [KSP](https://kotlinlang.org/docs/ksp-overview.html) (used by Room, Hilt, Moshi)
- [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization) — [guide](https://kotlinlang.org/docs/serialization.html)

**Best book for this stage:** *Effective Kotlin* (paid) — see [Best books](#best-books).

## Stage 3: Coroutines and Flow

Asynchronous code is where most Android bugs live. Learn it before you learn Android lifecycle details.

- `suspend` functions, `launch` vs `async`, `Job`, `Deferred`
- **structured concurrency**, `CoroutineScope`, cancellation (cooperative), `SupervisorJob`
- dispatchers: `Main`, `IO`, `Default`; `withContext`
- exception handling and `CoroutineExceptionHandler`
- **Flow**: cold streams, operators (`map`, `filter`, `combine`, `flatMapLatest`, `debounce`)
- `StateFlow` and `SharedFlow` — hot streams for UI state and events
- testing with `runTest` and [Turbine](https://github.com/cashapp/turbine)

Resources: [Coroutines guide](https://kotlinlang.org/docs/coroutines-guide.html), [Flow docs](https://kotlinlang.org/docs/flow.html), [Coroutines on Android](https://developer.android.com/kotlin/coroutines), [Kotlin flows on Android](https://developer.android.com/kotlin/flow), [kotlinx.coroutines repo](https://github.com/Kotlin/kotlinx.coroutines), and *Kotlin Coroutines: Deep Dive* (paid).

## Stage 4: Android fundamentals with Jetpack Compose

Core Android concepts (still essential under Compose):

- app components: Activity, Service, BroadcastReceiver, ContentProvider; the manifest; intents
- [lifecycle](https://developer.android.com/topic/libraries/architecture/lifecycle), configuration changes, process death
- resources, themes, density-independent pixels
- [permissions](https://developer.android.com/guide/topics/permissions/overview)
- [debugging](https://developer.android.com/studio/debug) and Logcat; the [profilers](https://developer.android.com/studio/profile)

Compose essentials:

- composables, recomposition, the [Compose mental model](https://developer.android.com/develop/ui/compose/mental-model)
- layouts: `Column`, `Row`, `Box`, `LazyColumn`, modifiers and their order
- [state](https://developer.android.com/develop/ui/compose/state): `remember`, `rememberSaveable`, state hoisting
- [side effects](https://developer.android.com/develop/ui/compose/side-effects): `LaunchedEffect`, `DisposableEffect`, `rememberCoroutineScope`
- [Material 3](https://developer.android.com/develop/ui/compose/designsystems/material3) theming ([m3.material.io](https://m3.material.io/))
- [previews](https://developer.android.com/develop/ui/compose/tooling/previews)
- [edge-to-edge and insets](https://developer.android.com/develop/ui/compose/system/insets)
- [adaptive layouts](https://developer.android.com/develop/ui/compose/layouts/adaptive) for tablets, foldables and desktop windows

| Resource | Cost | Why |
|---|---|---|
| [Android Basics with Compose](https://developer.android.com/courses/android-basics-compose/course) | free | Google's official beginner course; assumes no Android experience |
| [Jetpack Compose for Android Developers](https://developer.android.com/courses/jetpack-compose/course) | free | for people who know Android/Kotlin already |
| [Android codelabs](https://developer.android.com/get-started/codelabs) | free | focused hands-on tutorials |
| [Compose docs](https://developer.android.com/develop/ui/compose/documentation) | free | reference |
| [compose-samples](https://github.com/android/compose-samples) | free | official sample apps |

**Best pick:** do *Android Basics with Compose* end to end, including every practice problem.

## Stage 5: Architecture, state and navigation

Follow Google's [Guide to app architecture](https://developer.android.com/topic/architecture) and [architecture recommendations](https://developer.android.com/topic/architecture/recommendations):

- **Layers:** UI layer (composables + [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)), optional domain layer (use cases), data layer (repositories + data sources).
- **Unidirectional data flow (UDF):** state flows down, events flow up. Expose `StateFlow<UiState>` from the ViewModel; collect with `collectAsStateWithLifecycle()`.
- **Single source of truth:** usually the local database.
- **Dependency injection:** [Hilt](https://developer.android.com/training/dependency-injection/hilt-android) (Google-recommended) or [Koin](https://insert-koin.io/) (simpler, KMP-friendly).
- **Navigation:** [Navigation 3](https://developer.android.com/guide/navigation/navigation-3) for new Compose apps; Navigation Compose (Navigation 2) is still widely used in existing apps.
- **Modularization** once the app grows: [modularization guide](https://developer.android.com/topic/modularization).

Study [Now in Android](https://github.com/android/nowinandroid) — Google's fully featured reference app (Compose, Hilt, Room, modularization, baseline profiles, tests). Also see [architecture-samples](https://github.com/android/architecture-samples).

Patterns you'll hear: MVVM (default today), MVI (stricter UDF with reducers), Clean Architecture (layering by dependency rule). Don't over-architect a 3-screen app.

## Stage 6: Data: networking, persistence, background work

| Need | Default pick | Alternatives |
|---|---|---|
| HTTP client | [Retrofit](https://github.com/square/retrofit) + [OkHttp](https://github.com/square/okhttp) | [Ktor client](https://ktor.io/docs/client-create-new-application.html) (best for KMP) |
| JSON | [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization) | Moshi |
| Local database | [Room](https://developer.android.com/training/data-storage/room) (KMP-capable) | SQLDelight |
| Key-value settings | [DataStore](https://developer.android.com/topic/libraries/architecture/datastore) | SharedPreferences (legacy) |
| Images | [Coil](https://coil-kt.github.io/coil/) | Glide |
| Pagination | [Paging 3](https://developer.android.com/topic/libraries/architecture/paging/v3-overview) | manual |
| Background work | [WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent) | foreground services for user-visible work |
| Backend-as-a-service | [Firebase](https://firebase.google.com/docs/android/setup) | Supabase, your own Ktor server |

Note: Retrofit and OkHttp, originally from Square, are now hosted under the `lysine-dev` GitHub organization (the old `square/` URLs redirect); Maven coordinates still use `com.squareup`.

Learn **offline-first**: read from Room, sync from network into Room, observe Room with Flow.

## Stage 7: Testing and quality

- [Testing fundamentals](https://developer.android.com/training/testing/fundamentals) and the [testing guide](https://developer.android.com/training/testing)
- local unit tests (JUnit), coroutine tests (`runTest`), Flow tests ([Turbine](https://github.com/cashapp/turbine)), mocks ([MockK](https://mockk.io/)) — prefer **fakes** over mocks for repositories
- [Compose UI testing](https://developer.android.com/develop/ui/compose/testing) with semantics
- screenshot tests (e.g., Roborazzi or Paparazzi) for design regressions
- static analysis: [ktlint](https://github.com/ktlint/ktlint), [detekt](https://detekt.dev/), Android Lint
- CI: run tests and lint on every pull request

## Stage 8: Performance, security and accessibility

- [Compose performance](https://developer.android.com/develop/ui/compose/performance): stable types, `key` in lazy lists, deferring state reads, avoiding unnecessary recomposition
- [Baseline Profiles](https://developer.android.com/topic/performance/baselineprofiles/overview) for faster startup
- **R8 shrinking and obfuscation** for every release build ([app optimization](https://developer.android.com/build/shrink-code)): `isMinifyEnabled = true`, `isShrinkResources = true`, keep rules only where libraries need them, and keep `mapping.txt` to de-obfuscate crash traces
- [Android vitals](https://developer.android.com/topic/performance/vitals): ANRs, crashes, startup time
- [security best practices](https://developer.android.com/topic/security/best-practices): no secrets in the APK, HTTPS only, encrypted storage where needed, exported components locked down
- [Compose accessibility](https://developer.android.com/develop/ui/compose/accessibility): content descriptions, touch targets ≥48dp, test with TalkBack

## Stage 9: Shipping to Google Play and beyond

1. Create a developer account in the [Play Console](https://play.google.com/console) (one-time fee).
2. Meet the [target API level requirements](https://developer.android.com/google/play/requirements/target-sdk) (they rise every year).
3. Build an **Android App Bundle (AAB)** with Play App Signing; Play generates per-device APKs.
4. New personal accounts: run a **closed test with ≥12 testers opted in for 14 consecutive days** before applying for production ([details](https://support.google.com/googleplay/android-developer/answer/14151465)).
5. Fill in the Data safety form, content rating and store listing.
6. Roll out in stages; watch Android vitals.

Read the [publishing overview](https://developer.android.com/studio/publish).

**Distributing outside Play?** [Android developer verification](https://developer.android.com/developer-verification) requires developers distributing to certified devices to register. Enforcement started September 30, 2026 in Brazil, Indonesia, Singapore and Thailand and expands globally in 2027. Students and hobbyists can use [limited distribution accounts](https://developer.android.com/developer-verification/guides/limited-distribution) to share apps with a small number of devices.

## Stage 10: Kotlin Multiplatform and AI features

**Kotlin Multiplatform** — share business logic (networking, database, ViewModels) between Android and iOS while keeping native UI, or share UI too with Compose Multiplatform:

- [KMP overview](https://www.jetbrains.com/kotlin-multiplatform/) and [get started](https://www.jetbrains.com/help/kotlin-multiplatform-dev/get-started.html)
- [Compose Multiplatform](https://www.jetbrains.com/compose-multiplatform/) ([GitHub](https://github.com/JetBrains/compose-multiplatform))
- [KMP on Android developers site](https://developer.android.com/kotlin/multiplatform) — which Jetpack libraries support KMP (Room, DataStore, ViewModel, Lifecycle, and more)
- KMP-friendly stack: Ktor, kotlinx.serialization, Room or SQLDelight, Koin

**AI in Android apps:**

- [AI on Android overview](https://developer.android.com/ai)
- [Gemini Nano](https://developer.android.com/ai/gemini-nano) — on-device model on supported devices (private, offline)
- [Firebase AI Logic](https://firebase.google.com/docs/ai-logic) — call cloud Gemini models from the app without running your own backend
- [Gemini in Android Studio](https://developer.android.com/gemini-in-android) — AI assistance and agent features in the IDE; Google also publishes [Android agent skills](https://github.com/android/skills) for coding agents

Use AI assistants to speed up boilerplate, but read and understand every line — especially coroutine and lifecycle code, where generated code is often subtly wrong.

## The modern Android stack: library picks

| Area | Best pick (new app, 2027) | Why |
|---|---|---|
| Language | Kotlin 2.x | K2 compiler, official |
| UI | Jetpack Compose + Material 3 | recommended, less code |
| Navigation | Navigation 3 | Compose-first, you own the back stack |
| Architecture | MVVM + UDF, repositories | Google's guide |
| DI | Hilt (Android-only) / Koin (KMP) | |
| Async | Coroutines + Flow | standard |
| Network | Retrofit + OkHttp, or Ktor for KMP | mature |
| JSON | kotlinx.serialization | Kotlin-first, KMP |
| DB | Room | official, KMP-capable |
| Settings | DataStore | coroutine-based |
| Images | Coil | Kotlin + coroutines, KMP |
| Background | WorkManager | guaranteed execution |
| Testing | JUnit + Turbine + Compose test + fakes | |
| Lint/format | ktlint + detekt | |
| Build | Gradle Kotlin DSL + version catalog | |

## Compose vs XML Views

| | Jetpack Compose | XML Views |
|---|---|---|
| Status | recommended for new UI | maintained; huge legacy footprint |
| Code | declarative Kotlin | XML + imperative Kotlin/Java |
| State | built-in, recomposition | manual view updates / data binding |
| Learning curve | new mental model | more APIs, more boilerplate |
| Interop | `AndroidView` / `ComposeView` both ways | |
| Jobs | new projects, most job posts | maintenance of older apps |

**Advice:** learn Compose first; learn enough XML/Views to read and migrate older code ([migration guide](https://developer.android.com/develop/ui/compose/migrate)).

## Best courses

| Course | Cost | Level | Notes |
|---|---|---|---|
| [Android Basics with Compose](https://developer.android.com/courses/android-basics-compose/course) | free | beginner | **best starting point** |
| [Jetpack Compose for Android Developers](https://developer.android.com/courses/jetpack-compose/course) | free | intermediate | |
| [All Android courses](https://developer.android.com/courses) | free | all | official catalog |
| [Kotlin tour](https://kotlinlang.org/docs/kotlin-tour-welcome.html) + [Koans](https://play.kotlinlang.org/koans) | free | beginner | |
| [Meta Android Developer Professional Certificate](https://www.coursera.org/professional-certificates/meta-android-developer) (Coursera) | paid (audit options vary) | beginner | structured, certificate |
| [Hyperskill Kotlin](https://hyperskill.org/tracks/18) | paid | beginner–intermediate | project-based |
| [Philipp Lackner's courses](https://www.youtube.com/@PhilippLackner) | free videos; paid courses | intermediate | very current Compose/KMP content |

## Best books

All paid unless noted.

| Book | Best for | Link |
|---|---|---|
| *Kotlin in Action*, 2nd ed. (Aigner, Elizarov, Isakova, Jemerov) | deep understanding of the language, written by Kotlin team members | [Manning](https://www.manning.com/books/kotlin-in-action-second-edition) |
| *Atomic Kotlin* (Eckel, Isakova) | beginners; short atoms with exercises | [atomickotlin.com](https://www.atomickotlin.com/) |
| *Effective Kotlin* (Moskała) | idioms and best practices | [Kt. Academy](https://kt.academy/book/effectivekotlin) |
| *Kotlin Coroutines: Deep Dive* (Moskała) | coroutines and Flow in depth | [Kt. Academy](https://kt.academy/book/coroutines) |
| *Jetpack Compose Internals* (Castillo) | how the compiler and runtime work | [Leanpub](https://leanpub.com/composeinternals) |
| *Head First Kotlin* (Griffiths) | visual, beginner friendly | O'Reilly |
| *Android Programming: The Big Nerd Ranch Guide*, 5th ed. | classic structured Android intro (Compose chapters included) | Big Nerd Ranch / InformIT |

**Free reading:** the official [Kotlin docs](https://kotlinlang.org/docs/home.html) and [Android developer guides](https://developer.android.com/topic/architecture) are high quality and current — often better than any book for Android specifics.

## YouTube channels, newsletters and communities

**YouTube**

- [Android Developers](https://www.youtube.com/@AndroidDevelopers) — official
- [Kotlin by JetBrains](https://www.youtube.com/@Kotlin) — official, KotlinConf talks
- [Philipp Lackner](https://www.youtube.com/@PhilippLackner) — Compose, architecture, KMP
- [Stevdza-San](https://www.youtube.com/@StevdzaSan) — Compose and KMP tutorials
- [Coding in Flow](https://www.youtube.com/@codinginflow) — practical Android

**Newsletters and blogs**

- [Android Weekly](https://androidweekly.net/)
- [Kotlin Weekly](https://www.kotlinweekly.net/)
- [Android Developers Blog](https://android-developers.googleblog.com/)
- [Kotlin Blog](https://blog.jetbrains.com/kotlin/)

**Communities and events**

- [r/androiddev](https://www.reddit.com/r/androiddev/)
- [Kotlin Slack](https://surveys.jetbrains.com/s3/kotlin-slack-sign-up) and the [Kotlin community page](https://kotlinlang.org/community/)
- [KotlinConf](https://kotlinconf.com/), [droidcon](https://www.droidcon.com/) (talks are posted online)

**Roadmaps:** [roadmap.sh/android](https://roadmap.sh/android), [skydoves/android-developer-roadmap](https://github.com/skydoves/android-developer-roadmap).

## Projects to build (beginner to advanced)

| # | Project | Skills | Level |
|---|---|---|---|
| 1 | Tip calculator / unit converter | Compose state, text input | beginner |
| 2 | Dice or quiz game | state hoisting, ViewModel | beginner |
| 3 | Notes app | Room, Flow, CRUD, navigation | beginner–intermediate |
| 4 | Habit tracker with reminders | WorkManager, notifications, DataStore | intermediate |
| 5 | News or movie browser (public API) | Retrofit/Ktor, Paging 3, Coil, error/loading states | intermediate |
| 6 | Offline-first to-do sync | repository pattern, sync with conflicts | intermediate |
| 7 | Weather app with location | permissions, location, adaptive layouts | intermediate |
| 8 | Chat app | Firebase or WebSockets, real-time Flow | advanced |
| 9 | Multi-module app with tests + CI | modularization, Hilt, test pyramid, baseline profile | advanced |
| 10 | KMP app on Android + iOS | shared data layer, Compose Multiplatform | advanced |
| 11 | On-device AI feature | Gemini Nano or Firebase AI Logic (summarize notes, smart replies) | advanced |

Portfolio tip: three polished apps with tests, a clear README, screenshots and a short architecture diagram beat ten tutorial clones.

## Study plans

**3-month fast track (20 h/week):** Stages 1–3 in month 1; Stage 4 in month 2 with projects 1–3; Stages 5–7 in month 3 with projects 5–6.

**6–9 month part-time (10 h/week):** follow [the roadmap table](#the-roadmap-at-a-glance); one project per stage from Stage 4 onward; ship one app in a closed test.

**Experienced developer switching to Android (4–6 weeks):** Kotlin tour + Koans (week 1), coroutines (week 2), *Jetpack Compose for Android Developers* (weeks 3–4), read Now in Android and build project 9 (weeks 5–6).

## Interview preparation

Topics frequently covered in Android interviews:

- Kotlin: null safety, `data`/`sealed`/`value` classes, scope functions, inline/reified, generics variance, collections vs sequences
- Coroutines: structured concurrency, cancellation, dispatchers, exception handling, `StateFlow` vs `SharedFlow`, cold vs hot flows
- Android: lifecycle, configuration changes, process death and `SavedStateHandle`, ViewModel scope, intents, services, permissions
- Compose: recomposition, stability, state hoisting, side effects, `remember` vs `rememberSaveable`, lazy list keys
- Architecture: MVVM/MVI, UDF, repository, DI, modularization, offline-first
- Performance: startup, jank, memory leaks, baseline profiles, R8
- Testing strategy and system design of a mobile feature (e.g., "design an offline-capable feed")

Free question bank: [amitshekhariitbhu/android-interview-questions](https://github.com/amitshekhariitbhu/android-interview-questions). Many companies also run a general DSA round.

## FAQ

**Is Kotlin enough to get an Android job, or do I need Java?**
Kotlin is enough for new development. Reading Java helps with older codebases and libraries, and you'll pick it up quickly.

**How long does it take to learn Android development?**
Roughly 6–9 months part-time to junior level with projects; 3–4 months full-time.

**Should I learn Jetpack Compose or XML first?**
Compose. Learn enough XML later to maintain older screens.

**Kotlin Multiplatform vs Flutter vs React Native?**
KMP shares Kotlin code with native UIs (or Compose Multiplatform UI); Flutter uses Dart and its own renderer; React Native uses JavaScript/TypeScript with native components. If you already know Kotlin and Android, KMP is the most natural extension.

**Do I need a powerful computer?**
Android Studio plus the emulator are memory-hungry; 16 GB RAM is comfortable. With less, test on a physical device over USB or Wi-Fi instead of the emulator.

**Is there an official Google Android certification?**
Google's Associate Android Developer exam has been retired ([notice](https://developers.google.com/certification/associate-android-developer)). Portfolios and published apps matter more to employers; the Coursera professional certificates are an option if you want a credential.

**Can I publish an app for free?**
Play Console has a one-time registration fee. Outside Play, developer verification rules apply on certified devices as they roll out; limited distribution accounts exist for students and hobbyists.

**Is Android development still worth learning in 2027?**
Android runs on billions of devices and the platform keeps expanding (foldables, tablets, cars, XR, wearables). Strong Kotlin skills also transfer to backend (Ktor, Spring) and multiplatform work.

## Where to go next

- **Kotlin Multiplatform** — share code with iOS and desktop.
- **Backend Kotlin** — [Ktor](https://ktor.io/) server or Spring Boot with Kotlin.
- **Android for large screens, Wear OS, Android Auto and XR** — all Compose-based now.
- **Open source** — contribute to Compose samples, Coil, or KMP libraries; read [ProAndroidDev](https://proandroiddev.com/) articles.
- **Performance engineering** — Macrobenchmark, Perfetto traces, baseline profiles at scale.

## Contributing

Spotted an outdated API, a broken link, or a better free resource? Open an issue or pull request. Keep additions current (Compose-first), mark paid resources as paid, and only link legally free books.

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
