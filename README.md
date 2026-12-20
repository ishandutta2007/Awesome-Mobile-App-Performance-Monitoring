<p align="center">
  <img src="assets/banner.svg" alt="Awesome Mobile App Performance Monitoring Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Mobile-App-Performance-Monitoring/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Mobile-App-Performance-Monitoring?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Mobile-App-Performance-Monitoring/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Mobile-App-Performance-Monitoring?style=flat-square&color=blue" alt="Last commit"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📱 Awesome Mobile App Performance Monitoring

> **Curated List of SaaS Products & Open-Source GitHub Projects**  
> *Focused on Mobile APM, App Startup & Frame-Rate Profiling, Crash/ANR Diagnostics, Memory Leak Detection & OTLP Telemetry*  
> **Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile App Performance Monitoring (APM)**. These tools measure and diagnose real-world mobile client performance across iOS, Android, React Native, Flutter, and Kotlin Multiplatform—tracking cold/warm app launch times, UI jank and frozen frames, Application Not Responding (ANR) stalls, Out-of-Memory (OOM) terminations, memory leaks, battery/CPU drain, and end-to-end API trace latency.

---

## 📑 Table of Contents

- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 🌐 Sector Overview & Market Dynamics

The global Application Performance Monitoring (APM) and mobile observability market is estimated at **$8B–$10B+** overall, with mobile-specific RUM, crash analytics, and client-side performance monitoring representing a rapidly growing **$2B+** segment driven by mobile-first consumer and enterprise apps. The sector is **moderately fragmented**: large full-stack observability incumbents (Datadog, Dynatrace, Cisco AppDynamics, New Relic) hold significant enterprise share, while developer-first and mobile-native specialists (Sentry, Embrace, Instabug/Luciq, Firebase Crashlytics) capture strong adoption among mobile engineering teams.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by company size (market cap / valuation / revenue, descending).*

| Platform | Description | Starting Price | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Firebase Crashlytics & Performance Monitoring](https://firebase.google.com)** | Google's mobile stability and performance suite tracking fatal crashes, ANRs, app launch latency, screen rendering FPS, and HTTP request timings. | **$0/mo** (No-cost products on Spark & Blaze plans; Blaze pay-as-you-go starts at $0 for Crashlytics/Perf) | **Free forever**: Unlimited crash & performance events (64 KB custom log/key limit per crash) | **~$3.4T–$4.3T** market cap (Alphabet/Google) |
| **[Cisco AppDynamics Mobile](https://www.appdynamics.com)** | Enterprise mobile APM platform linking client-side mobile screen load times, crashes, and carrier latency directly to backend business transactions. | **$6/mo per CPU core** (Infrastructure tier); **$33/mo per CPU core** (Premium APM) | **30-day free trial** (full platform access, no credit card required) | **~$470B–$516B** market cap; **$63.33B** FY26 revenue (Cisco) |
| **[Datadog Mobile RUM & APM](https://www.datadoghq.com)** | Full-stack mobile performance monitoring unifying iOS, Android, Flutter, and React Native view load timings, frozen frames, and backend APM traces. | **$0.15 per 1,000 sessions** (RUM Measure); **$3.00 per 1,000 sessions** (RUM Investigate) | **14-day free trial** (full unified platform access) | **~$60B–$74B** market cap; **$4.28B** TTM revenue |
| **[Dynatrace Mobile App Monitoring](https://www.dynatrace.com)** | AI-powered mobile APM and RUM platform correlating app startup times, UI responsiveness, crash rates, and third-party API calls with backend distributed traces. | **$0.00225 per session** (~$2.25 per 1,000 sessions; $0.0045/session with Session Replay) | **14–30 day free trial** (full-featured, plus interactive public Playground) | **~$13B–$14B** market cap; **$2.02B** FY26 revenue |
| **[New Relic Mobile](https://newrelic.com)** | Mobile APM solution monitoring crash rates, slow UI interactions, HTTP error spikes, and device/OS performance across mobile releases. | **$0.40 per GB** beyond 100 GB/mo (Standard/Pro; paid full-platform seats from ~$99/user/mo) | **Free forever**: **100 GB/mo** data ingest, 1 full platform user, unlimited basic users | **~$6.5B** acquisition valuation |
| **[Sentry](https://sentry.io)** | Application monitoring platform delivering mobile performance profiling, cold/warm start tracking, slow/frozen frame detection, ANR diagnostics, and crash reporting. | **$26/mo** billed annually ($29/mo monthly) for Team plan (50,000 errors/mo) | **Free forever**: 1 user, **5,000 errors/mo**, 5M spans, 50 replays, 5 GB logs, 30-day retention | **$3B** valuation; **$100M+** ARR |
| **[BugSnag (SmartBear)](https://www.bugsnag.com)** | Mobile app stability and performance monitoring suite tracking release crash-free metrics, app startup spans, network latency, and native NDK/Swift stack traces. | **Select/Preferred volume packs** starting at **~$59/mo** (50k+ monthly events) | **Free forever**: 1 user, **7,500 error events/mo**, ~1M performance spans/mo | **~$1.8B+** valuation; **$150M+** annual revenue (SmartBear) |
| **[Embrace](https://embrace.io)** | OpenTelemetry-based mobile observability platform capturing full user session timelines, OOMs, ANRs, startup bottlenecks, and network performance metrics. | **$0.80 per 1,000 sessions** (Pro tier, ~$80/mo minimum spend) | **Free forever**: Up to **1M sessions/year**, 5 users, 100 GB logs/year, 3-day retention | **~$80M+** funding raised; **~$17M–$24M** est. ARR |
| **[Instabug (Luciq)](https://www.luciq.ai)** | Mobile app performance monitoring and bug reporting platform measuring app launch times, UI hangs, network latencies, and device-level vitals. | **DAU & seat-based enterprise quotes** (self-serve tiers deprecated; ~$249/mo+ historical entry) | **14-day free trial** (no credit card required upfront) | **~$54M** funding raised; **$20M+** est. ARR |
| **[Raygun](https://raygun.com)** | Mobile crash reporting and real user performance monitoring tool surfacing slow app loads, UI stalls, and granular stack traces across mobile frameworks. | **$40/mo** base plan (100k events/errors; standalone modules from $12–$19/mo) | **14-day free trial** (no credit card required, multi-app & team access) | Private / bootstrapped SMB |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Sentry (`getsentry/sentry`)](https://github.com/getsentry/sentry)** [![GitHub_Stars](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers)  
  Open-source error tracking and mobile APM platform paired with open-source Android, iOS, React Native, and Flutter SDKs for transaction profiling and crash symbolication.

- **[SigNoz (`SigNoz/signoz`)](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  OpenTelemetry-native APM backend ingesting OTLP traces, metrics, and logs from `opentelemetry-android` and `opentelemetry-swift` into ClickHouse for mobile-to-backend tracing.

- **[LeakCanary (`square/leakcanary`)](https://github.com/square/leakcanary)** [![GitHub_Stars](https://img.shields.io/github/stars/square/leakcanary?style=social&color=white)](https://github.com/square/leakcanary/stargazers)  
  Industry-standard open-source memory leak detection library for Android automatically capturing and analyzing heap dumps during development and QA.

- **[OpenObserve (`openobserve/openobserve`)](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  High-performance open-source observability platform featuring native Android, iOS, and React Native RUM/APM SDKs with session replay and Parquet/S3 storage.

- **[DoKit / DoraemonKit (`didi/DoKit`)](https://github.com/didi/DoKit)** [![GitHub_Stars](https://img.shields.io/github/stars/didi/DoKit?style=social&color=white)](https://github.com/didi/DoKit/stargazers)  
  Open-source in-app mobile performance and debugging toolkit for iOS, Android, and Flutter displaying real-time FPS, CPU, RAM, network latency, and UI inspector overlays.

- **[Flipper (`facebook/flipper`)](https://github.com/facebook/flipper)** [![GitHub_Stars](https://img.shields.io/github/stars/facebook/flipper?style=social&color=white)](https://github.com/facebook/flipper/stargazers)  
  Extensible desktop-to-mobile profiling of layout hierarchies, network latency, and React Native/Android performance.

- **[Matrix (`Tencent/matrix`)](https://github.com/Tencent/matrix)** [![GitHub_Stars](https://img.shields.io/github/stars/Tencent/matrix?style=social&color=white)](https://github.com/Tencent/matrix/stargazers)  
  Production-grade open-source APM suite by Tencent for Android and iOS detecting UI jank, frame drops, ANRs, memory leaks, SQLite bottlenecks, and APK bloat.

- **[Perfetto (`google/perfetto`)](https://github.com/google/perfetto)** [![GitHub_Stars](https://img.shields.io/github/stars/google/perfetto?style=social&color=white)](https://github.com/google/perfetto/stargazers)  
  Open-source system-wide profiling and trace analysis suite for Android and Linux diagnosing CPU scheduling, main-thread UI stalls, GPU frame rendering, and memory usage.

- **[ACRA (`ACRA/acra`)](https://github.com/ACRA/acra)** [![GitHub_Stars](https://img.shields.io/github/stars/ACRA/acra?style=social&color=white)](https://github.com/ACRA/acra/stargazers)  
  Mature self-hosted Android crash report collection with customizable backend receivers (Acrarium).

- **[AndroidX Benchmark (`androidx/androidx`)](https://github.com/androidx/androidx)** [![GitHub_Stars](https://img.shields.io/github/stars/androidx/androidx?style=social&color=white)](https://github.com/androidx/androidx/stargazers)  
  Official open-source Jetpack Macrobenchmark and Microbenchmark libraries for measuring and preventing regressions in Android app startup time and scroll frame timing.

- **[MLeaksFinder (`Tencent/MLeaksFinder`)](https://github.com/Tencent/MLeaksFinder)** [![GitHub_Stars](https://img.shields.io/github/stars/Tencent/MLeaksFinder?style=social&color=white)](https://github.com/Tencent/MLeaksFinder/stargazers)  
  Open-source iOS Objective-C/Swift memory leak detection library identifying leaked `UIViewController`s and views at runtime without manual Instruments profiling.

- **[Chucker (`ChuckerTeam/chucker`)](https://github.com/ChuckerTeam/chucker)** [![GitHub_Stars](https://img.shields.io/github/stars/ChuckerTeam/chucker?style=social&color=white)](https://github.com/ChuckerTeam/chucker/stargazers)  
  On-device Android HTTP(S) payload and API latency inspection on OkHttp/Retrofit clients.

- **[KSCrash (`kstenerud/KSCrash`)](https://github.com/kstenerud/KSCrash)** [![GitHub_Stars](https://img.shields.io/github/stars/kstenerud/KSCrash?style=social&color=white)](https://github.com/kstenerud/KSCrash/stargazers)  
  Comprehensive open-source iOS/Apple crash and OOM diagnostic framework handling Mach exceptions, signals, C++ exceptions, and zombie objects.

- **[xCrash (`iqiyi/xCrash`)](https://github.com/iqiyi/xCrash)** [![GitHub_Stars](https://img.shields.io/github/stars/iqiyi/xCrash?style=social&color=white)](https://github.com/iqiyi/xCrash/stargazers)  
  Battle-tested open-source Android crash and ANR reporting library capturing Java exceptions, native C/C++ crashes, and ANR traces reliably even under OOM conditions.

- **[FBMemoryProfiler (`facebook/FBMemoryProfiler`)](https://github.com/facebook/FBMemoryProfiler)** [![GitHub_Stars](https://img.shields.io/github/stars/facebook/FBMemoryProfiler?style=social&color=white)](https://github.com/facebook/FBMemoryProfiler/stargazers)  
  Open-source iOS library for profiling memory allocations and detecting retain cycles at runtime.

- **[PLCrashReporter (`microsoft/plcrashreporter`)](https://github.com/microsoft/plcrashreporter)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/plcrashreporter?style=social&color=white)](https://github.com/microsoft/plcrashreporter/stargazers)  
  MIT-licensed in-process crash reporting engine for iOS, macOS, and tvOS powering leading commercial and self-hosted Apple crash analytics SDKs.

- **[Flashlight (`bamlab/flashlight`)](https://github.com/bamlab/flashlight)** [![GitHub_Stars](https://img.shields.io/github/stars/bamlab/flashlight?style=social&color=white)](https://github.com/bamlab/flashlight/stargazers)  
  Automated Lighthouse-style FPS, CPU, and RAM performance scoring on Android and React Native apps.

- **[Measure (`measure-sh/measure`)](https://github.com/measure-sh/measure)** [![GitHub_Stars](https://img.shields.io/github/stars/measure-sh/measure?style=social&color=white)](https://github.com/measure-sh/measure/stargazers)  
  Apache 2.0 open-source mobile APM and crash monitoring platform for Android, iOS, Flutter, and React Native featuring adaptive capture, cold/warm start traces, ANRs, and MCP AI debugging.

- **[OpenTelemetry Swift (`open-telemetry/opentelemetry-swift`)](https://github.com/open-telemetry/opentelemetry-swift)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-swift?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-swift/stargazers)  
  Official CNCF OpenTelemetry SDK for iOS, iPadOS, and tvOS capturing UIKit/SwiftUI view lifecycles, `URLSession` latency spans, and OTLP performance telemetry.

- **[OpenTelemetry Android (`open-telemetry/opentelemetry-android`)](https://github.com/open-telemetry/opentelemetry-android)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-android?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-android/stargazers)  
  Official CNCF OpenTelemetry mobile SDK automatically instrumenting Android app startup, slow/frozen frame rendering, Activity/Fragment lifecycles, crashes, and ANRs.

- **[Grafana Faro & Mobile O11y Demo (`grafana/mobile-o11y-demo`)](https://github.com/grafana/mobile-o11y-demo)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/mobile-o11y-demo?style=social&color=white)](https://github.com/grafana/mobile-o11y-demo/stargazers)  
  Reference architecture connecting native Android and iOS OpenTelemetry performance spans into Grafana Tempo and Loki.

- **[GlitchTip (`glitchtip/glitchtip-backend`)](https://gitlab.com/glitchtip/glitchtip-backend)** *(GitLab)*  
  Lightweight open-source Sentry-compatible error tracking and performance monitoring server compatible out-of-the-box with official Sentry mobile SDKs.

> 💡 **Frameworks for building custom systems**: Combine **OpenTelemetry Android / Swift** or **Measure** with **Matrix / LeakCanary** (for on-device profiling), **OpenTelemetry Collector**, and **SigNoz / OpenObserve / Grafana Tempo** for a complete, end-to-end mobile APM stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Mobile-App-Performance-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Mobile-App-Performance-Monitoring&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Mobile App Performance Monitoring**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your mobile engineering & SRE teams

☕ **Buy me a coffee / Sponsor**: [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
