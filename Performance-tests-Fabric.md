# Performance Testing for React Native Windows
Each test measures mount, unmount, re-render and component specific test scenario times also records baselines via snapshot matching.

### How to Run

```bash
cd packages/e2e-test-app-fabric
yarn perf                                              # all tests
yarn perf -- --testPathPattern=FlatList                 # single component
yarn perf:update                                       # update all baselines
yarn perf:update --testPathPattern=TouchableHighlight   # update one baseline
```

### CLI Generator

`yarn perf:create -- --name=ComponentName` scaffolds a new `.perf-test.tsx` file with the correct structure, required props detection, and category selection.



### What's Included

#### Perf Testing Framework (`@react-native-windows/perf-testing`)

| Module | Purpose |
|---|---|
| `ComponentPerfTestBase` | Abstract base class — components provide props/scenarios, framework handles measurement |
| `measurePerf()` | Core timing engine using `React.Profiler` (monotonic high-resolution clock, QueryPerformanceCounter on windows OS) |
| `toMatchPerfSnapshot()` | Custom Jest matcher — compares results against `.perf-baseline.json` snapshots |
| `PerfProfiler` | React wrapper that captures `actualDuration` from Profiler callbacks |
| `snapshotManager` | Reads/writes/updates baseline JSON files |
| Threshold presets | `strict`, `standard`, `relaxed`, `ci` — configurable tolerance bands |
| Scenarios | `MountScenario`, `UnmountScenario`, `RerenderScenario` |
| Reporters | `ConsoleReporter`, `MarkdownReporter`, `PerfJsonReporter` |
| CI utilities | `BaselineComparator` for CI regression detection |





#### Component Test Suites (14 suites, 134 tests)
| Category | Component | Tests | Key Scenarios |
|---|---|---|---|
| **Core** | View | 8 | default, nested, styled, accessible, nativeID, testID, pointerEvents, **stress-views-500** |
| | Text | 7 | default, long text, nested, styled, selectable, accessible, **multiple-text-100** |
| | TextInput | 7 | default, placeholder, multiline, secure, styled, accessible, **multiple-text-inputs-100** |
| | Button | 9 | default, colored, disabled, accessible, long title, custom a11y, styled container, all props, **multiple-buttons-100** |
| | Image | 11 | default, remote URI, sized, resizeMode, accessible, tinted, background, blurred, multiple sources, all props, **multiple-images-100** |
| | ScrollView | 11 | default, horizontal, many children, pagingEnabled, styled, accessible, stickyHeaders, nestedScroll, invertedStickyHeaders, contentInset, **with-children-500** |
| | Switch | 11 | default, enabled-on, disabled, custom colors, accessible, styled, ios_backgroundColor, all props, toggled-on, toggled-off, **multiple-switches-100** |
| | Modal | 9 | default, visible, transparent, slide, fade, fullscreen, accessible, onShow, all props |
| | ActivityIndicator | 11 | default, animating, large, custom color, small, styled, accessible, non-animating, custom size, all props, **multiple-indicators-100** |
| **Interactive** | Pressable | 11 | default, disabled, styled, accessible, pressed-style, ripple, hitSlop, delayLongPress, unstable_pressDelay, all props, **multiple-pressables-100** |
| | TouchableOpacity | 12 | default, active-opacity, disabled, styled, accessible, long-press, press-in/out, hitSlop, custom-a11y, all-props, focus, **multiple-touchables-100** |
| | TouchableHighlight | 12 | default, custom-underlay, opacity, disabled, styled, accessible, long-press, show/hide-underlay, hitSlop, all-props, focus, **multiple-touchables-100** |
| **Lists** | FlatList | 14 | 10/100/500/**1000** items, horizontal, separator, header+footer, empty, getItemLayout, inverted, numColumns(3), sections |
| | SectionList | 14 | 3×5, 5×10, 10×20, 20×10, **50×20** sections, separators, header+footer, section-footer, sticky-headers, empty, inverted, renderSectionHeader, all-features |

#### Test Architecture

```
ComponentPerfTest extends ComponentPerfTestBase
  ├── componentName()   → 'FlatList'
  ├── baseProps()       → minimal valid props
  ├── scenarios()       → [{ name, props, description }]
  └── (optional) renderChildren(), wrapComponent()

measurePerf(test, scenario)
  ├── renders via PerfProfiler
  ├── captures actualDuration from React.Profiler
  ├── runs mount / unmount / rerender cycles
  └── returns PerfMetrics

expect(metrics).toMatchPerfSnapshot()
  ├── loads/creates .perf-baseline.json
  ├── compares against thresholds
  └── updates baseline when --updateSnapshot
```
==========================================



## Folder Structure

```
packages/e2e-test-app-fabric/
├── jest.perf.config.js                          # Jest config (maxWorkers:1, .perf-test pattern)
├── jest.perf.setup.ts                           # Test setup (registers toMatchPerfSnapshot matcher)
└── test/__perf__/
    ├── core/                                    # 9 core component tests
    │   ├── View.perf-test.tsx
    │   ├── Text.perf-test.tsx
    │   ├── TextInput.perf-test.tsx
    │   ├── Button.perf-test.tsx
    │   ├── Image.perf-test.tsx
    │   ├── ScrollView.perf-test.tsx
    │   ├── Switch.perf-test.tsx
    │   ├── Modal.perf-test.tsx
    │   ├── ActivityIndicator.perf-test.tsx
    │   └── __perf_snapshots__/                  # Baseline JSONs (one per test)
    ├── interactive/                             # 3 interactive component tests
    │   ├── Pressable.perf-test.tsx
    │   ├── TouchableOpacity.perf-test.tsx
    │   ├── TouchableHighlight.perf-test.tsx
    │   └── __perf_snapshots__/
    └── list/                                    # 2 list component tests
        ├── FlatList.perf-test.tsx
        ├── SectionList.perf-test.tsx
        └── __perf_snapshots__/

packages/@react-native-windows/perf-testing/src/
├── index.ts                                     # Public API exports
├── base/
│   └── ComponentPerfTestBase.ts                 # Abstract base class for tests
├── core/
│   ├── measurePerf.ts                           # Timing engine (React.Profiler + performance.now)
│   ├── PerfProfiler.tsx                         # React.Profiler wrapper
│   └── statistics.ts                            # mean, median, stdDev
├── interfaces/
│   ├── IComponentPerfTest.ts                    # Test interface contract
│   ├── PerfMetrics.ts                           # Result shape
│   └── PerfThreshold.ts                         # Threshold config shape
├── matchers/
│   ├── toMatchPerfSnapshot.ts                   # Custom Jest matcher
│   └── snapshotManager.ts                       # Baseline file read/write
├── scenarios/
│   ├── MountScenario.ts
│   ├── UnmountScenario.ts
│   └── RerenderScenario.ts
├── config/
│   ├── defaultConfig.ts                         # Default runs, warmup, thresholds
│   └── thresholdPresets.ts                      # strict / standard / relaxed / ci
├── reporters/
│   ├── ConsoleReporter.ts                       # Terminal output
│   └── MarkdownReporter.ts                      # .md report generation
└── ci/
    ├── PerfJsonReporter.ts                      # JSON results for CI artifacts
    └── BaselineComparator.ts                    # Regression detection

vnext/Scripts/perf/
├── create-perf-test.js                          # CLI scaffold generator (yarn perf:create)
├── compare-results.js                           # CI baseline comparison
└── post-pr-comment.js                           # GitHub PR comment poster
```

#### Approach Used: Statistical Stability Model

Simple median-vs-median comparison is unreliable at millisecond scale — system noise causes random failures. We use three gates, each proven in production at scale:

1. **CV Gate** — If coefficient of variation (`stdDev/mean`) exceeds threshold, the measurement is too noisy to compare; warn instead of fail.

2. **Mann-Whitney U Test** — Non-parametric rank-based hypothesis test on raw `durations[]`. Only flags a regression when the difference is statistically significant (p < 0.05), not just numerically larger. Chosen over t-test because perf data is rarely normally distributed.

3. **Gate / Track Mode** — Stable tests use `gate` (block CI). Inherently variable bulk scenarios use `track` (warn only, never block).

#### References

| Who | What | Link |
|---|---|---|
| **Google** | Chrome Catapult uses Mann-Whitney U in `getDifferenceSignificance()` to detect perf regressions across histogram samples | [chromium.googlesource.com/catapult — How to Write Metrics](https://chromium.googlesource.com/catapult/+/HEAD/docs/how-to-write-metrics.md) |
| **Microsoft** | BenchmarkDotNet uses CV-based noise detection and statistical significance gates to suppress unstable benchmark results | [benchmarkdotnet.org — How It Works](https://benchmarkdotnet.org/articles/guides/how-it-works.html) |
| **Meta** | React Profiler `actualDuration` provides component-level render timing — the same API this framework builds on | [react.dev — Profiler API](https://react.dev/reference/react/Profiler) |

---

#### Benchmark Gates & Regression Thresholds

### How a regression is detected

Every test result passes through this decision pipeline (in `toMatchPerfSnapshot` and `BaselineComparator`):

```
measured durations[]
       │
       ▼
  CV > maxCV?  ──yes──▶  SKIP (too noisy to judge) → warn only
       │ no
       ▼
  Mann-Whitney U
  p ≥ 0.05?   ──yes──▶  PASS (not statistically significant)
       │ no
       ▼
  % change > maxDurationIncrease%
  AND absolute Δ > minAbsoluteDelta ms?
       │
    yes │ no
       ▼    ▼
  mode?    PASS
   │
  gate ──▶ FAIL CI
  track ─▶ WARN only
```

Both the **percentage** and **absolute delta** gates must trip simultaneously. This prevents a 1 ms → 2 ms jump (100 % but only 1 ms) from blocking CI.

### Threshold Presets

| Preset | Max Regression | Min Δ (ms) | Max Renders | Min Runs | Max CV | Mode |
|--------|---------------|------------|-------------|----------|--------|------|
| **core** | 10 % | 3 | 2 | 10 | 0.40 | gate |
| **list** | 15 % | 5 | 5 | 5 | 0.50 | gate |
| **interactive** | 20 % | 5 | 10 | 10 | 0.50 | gate |
| **community** | 25 % | 5 | 15 | 5 | 0.60 | track |
| **default** | 10 % | 3 | 5 | 10 | 0.50 | gate |

