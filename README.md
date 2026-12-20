# Awesome-Mobile-App-Performance-Monitoring

# Top Mobile App Performance Monitoring Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Mobile APM, App Startup & Frame-Rate Profiling, Crash/ANR Diagnostics, Memory Leak Detection & OTLP Telemetry*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile App Performance Monitoring (APM)**. These tools measure and diagnose real-world mobile client performance across iOS, Android, React Native, Flutter, and Kotlin Multiplatform—tracking cold/warm app launch times, UI jank and frozen frames, Application Not Responding (ANR) stalls, Out-of-Memory (OOM) terminations, memory leaks, battery/CPU drain, and end-to-end API trace latency.

**Examples** include Dynatrace Mobile App Monitoring, Sentry, Embrace, Firebase Crashlytics, Instabug (Luciq), Datadog Mobile RUM, New Relic Mobile, Bugsnag, AppDynamics, and Raygun (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for OpenTelemetry mobile instrumentation, self-hosted APM and crash analytics backends (Measure, Sentry OSS, SigNoz, OpenObserve), mobile frame/jank profilers (Matrix, LeakCanary, Perfetto), and native crash/ANR engines — ideal for mobile performance engineers, SREs, and app developers building vendor-independent mobile APM pipelines.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Mobile App Monitoring](https://dynatrace.com)**  
  AI-powered mobile APM and RUM platform correlating app startup times, UI responsiveness, crash rates, and third-party API calls with backend distributed traces.

- **[Sentry](https://sentry.io)**  
  Application monitoring platform delivering mobile performance profiling, cold/warm start tracking, slow/frozen frame detection, ANR diagnostics, and crash reporting.

- **[Embrace](https://embrace.io)**  
  OpenTelemetry-based mobile observability platform capturing full user session timelines, OOMs, ANRs, startup bottlenecks, and network performance metrics.

- **[Firebase Crashlytics & Performance Monitoring](https://google.com)**  
  Google's mobile stability and performance suite tracking fatal crashes, ANRs, app launch latency, screen rendering FPS, and HTTP request timings.

- **[Instabug (Luciq)](https://instabug.com)**  
  Mobile app performance monitoring and bug reporting platform measuring app launch times, UI hangs, network latencies, and device-level vitals.

- **[Datadog Mobile RUM & APM](https://datadoghq.com)**  
  Full-stack mobile performance monitoring unifying iOS, Android, Flutter, and React Native view load timings, frozen frames, and backend APM traces.

- **[New Relic Mobile](https://newrelic.com)**  
  Mobile APM solution monitoring crash rates, slow UI interactions, HTTP error spikes, and device/OS performance across mobile releases.

- **[BugSnag (SmartBear)](https://bugsnag.com)**  
  Mobile app stability and performance monitoring suite tracking release crash-free metrics, app startup spans, network latency, and native NDK/Swift stack traces.

- **[Cisco AppDynamics Mobile](https://appdynamics.com)**  
  Enterprise mobile APM platform linking client-side mobile screen load times, crashes, and carrier latency directly to backend business transactions.

- **[Raygun](https://raygun.com)**  
  Mobile crash reporting and real user performance monitoring tool surfacing slow app loads, UI stalls, and granular stack traces across mobile frameworks.

## Open-Source GitHub Projects

- **[Measure (`measure-sh/measure`)](https://github.com)**  
  Apache 2.0 open-source mobile APM and crash monitoring platform for Android, iOS, Flutter, and React Native featuring adaptive capture, cold/warm start traces, ANRs, and MCP AI debugging.

- **[OpenTelemetry Android (`open-telemetry/opentelemetry-android`)](https://github.com)**  
  Official CNCF OpenTelemetry mobile SDK automatically instrumenting Android app startup, slow/frozen frame rendering, Activity/Fragment lifecycles, crashes, and ANRs.

- **[OpenTelemetry Swift (`open-telemetry/opentelemetry-swift`)](https://github.com)**  
  Official CNCF OpenTelemetry SDK for iOS, iPadOS, and tvOS capturing UIKit/SwiftUI view lifecycles, URLSession latency spans, and OTLP performance telemetry.

- **[Matrix (`Tencent/matrix`)](https://github.com)**  
  Production-grade open-source APM suite by Tencent for Android and iOS detecting UI jank, frame drops, ANRs, memory leaks, SQLite bottlenecks, and APK bloat.

- **[LeakCanary (`square/leakcanary`)](https://github.com)**  
  Industry-standard open-source memory leak detection library for Android automatically capturing and analyzing heap dumps during development and QA.

- **[Perfetto (`google/perfetto`)](https://github.com)**  
  Open-source system-wide profiling and trace analysis suite for Android and Linux diagnosing CPU scheduling, main-thread UI stalls, GPU frame rendering, and memory usage.

- **[Sentry (`getsentry/sentry`)](https://github.com)**  
  Open-source error tracking and mobile APM platform paired with open-source Android, iOS, React Native, and Flutter SDKs for transaction profiling and crash symbolication.

- **[SigNoz (`SigNoz/signoz`)](https://github.com)**  
  OpenTelemetry-native APM backend ingesting OTLP traces, metrics, and logs from `opentelemetry-android` and `opentelemetry-swift` into ClickHouse for mobile-to-backend tracing.

- **[OpenObserve (`openobserve/openobserve`)](https://github.com)**  
  High-performance open-source observability platform featuring native Android, iOS, and React Native RUM/APM SDKs with session replay and Parquet/S3 storage.

- **[GlitchTip (`glitchtip/glitchtip-backend`)](https://gitlab.com)**  
  Lightweight open-source Sentry-compatible error tracking and performance monitoring server compatible out-of-the-box with official Sentry mobile SDKs.

- **[PLCrashReporter (`microsoft/plcrashreporter`)](https://github.com)**  
  MIT-licensed in-process crash reporting engine for iOS, macOS, and tvOS powering leading commercial and self-hosted Apple crash analytics SDKs.

- **[KSCrash (`kstenerud/KSCrash`)](https://github.com)**  
  Comprehensive open-source iOS/Apple crash and OOM diagnostic framework handling Mach exceptions, signals, C++ exceptions, and zombie objects.

- **[xCrash (`iqiyi/xCrash`)](https://github.com)**  
  Battle-tested open-source Android crash and ANR reporting library capturing Java exceptions, native C/C++ crashes, and ANR traces reliably even under OOM conditions.

- **[DoKit / DoraemonKit (`didi/DoKit`)](https://github.com)**  
  Open-source in-app mobile performance and debugging toolkit for iOS, Android, and Flutter displaying real-time FPS, CPU, RAM, network latency, and UI inspector overlays.

- **[Mobile OTel SDK (`barrysolomon/mobile-otel`)](https://github.com)**  
  OpenTelemetry-native mobile performance and RUM SDK for Android, iOS, and React Native featuring on-device crash-safe ring buffers and policy-driven trace export.

- **[FBMemoryProfiler & MLeaksFinder](https://github.com)**  
  Open-source iOS Objective-C/Swift memory leak detection libraries identifying leaked UIViewControllers and views at runtime without manual Instruments profiling.

- **[AndroidX Benchmark (`androidx/androidx`)](https://github.com)**  
  Official open-source Jetpack Macrobenchmark and Microbenchmark libraries for measuring and preventing regressions in Android app startup time and scroll frame timing.

### Additional Strong Open-Source Options

- **[ACRA (`ACRA/acra`)](https://github.com)** for mature self-hosted Android crash report collection with customizable backend receivers (Acrarium).
- **[Chucker (`ChuckerTeam/chucker`)](https://github.com)** for on-device Android HTTP(S) payload and API latency inspection on OkHttp/Retrofit clients.
- **[Flipper (`facebook/flipper`)](https://github.com)** for extensible desktop-to-mobile profiling of layout hierarchies, network latency, and React Native/Android performance.
- **[Grafana Faro & Mobile O11y Demo (`grafana/mobile-o11y-demo`)](https://github.com)** for connecting native Android and iOS OpenTelemetry performance spans into Grafana Tempo and Loki.
- **[Flashlight (`bamlab/flashlight`)](https://github.com)** for automated Lighthouse-style FPS, CPU, and RAM performance scoring on Android and React Native apps.

**Frameworks for building custom systems**: Combine **OpenTelemetry Android / Swift** or **Measure** with **Matrix / LeakCanary** (for on-device profiling), **OpenTelemetry Collector**, and **SigNoz / OpenObserve / Grafana Tempo** for a complete, end-to-end mobile APM stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
