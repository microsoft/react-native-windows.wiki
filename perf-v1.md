# Performance Testing Architecture for React Native Windows

## RFC: Component Performance Testing Infrastructure

**Author:** React Native Windows Team  
**Status:** Draft  
**Created:** January 22, 2026  
**Last Updated:** January 22, 2026

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Goals & Non-Goals](#goals--non-goals)
3. [Architecture Overview](#architecture-overview)
4. [Package Structure](#package-structure)
5. [Implementation Plan](#implementation-plan)
6. [Phase 1: Infrastructure Package](#phase-1-infrastructure-package)
7. [Phase 2: Test Application](#phase-2-test-application)
8. [Phase 3: CI/CD Integration](#phase-3-cicd-integration)
9. [Phase 4: Codegen & Extensibility](#phase-4-codegen--extensibility)
10. [API Reference](#api-reference)
11. [Usage Examples](#usage-examples)
12. [Open Questions](#open-questions)

---

## Executive Summary

This document outlines the architecture for a comprehensive performance testing infrastructure for React Native Windows. The system enables:

- **Automated performance regression detection** on every PR
- **Component-wise performance baselines** (mount, unmount, re-render times)
- **Lightweight perf snapshots** similar to Jest snapshots
- **Easy extensibility** for new components via codegen
- **CI integration** that fails builds on performance regressions

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Two-layer architecture** | Infrastructure ships to consumers; tests are internal |
| **Jest snapshot pattern** | Familiar DX, git-tracked baselines, easy updates |
| **10% default threshold** | Balance between noise filtering and real regression detection |
| **Interface-based extensibility** | Easy to add new components without modifying core |

---

## Goals & Non-Goals

### Goals

1. ✅ Detect performance regressions in component render times
2. ✅ Provide consistent metrics: mount, unmount, re-render, render count
3. ✅ Support component-specific performance scenarios
4. ✅ Integrate with existing CI/CD pipeline
5. ✅ Easy to add tests for new components (codegen)
6. ✅ Git-tracked baselines (perf snapshots)
7. ✅ Clear pass/fail on PRs with actionable feedback

### Non-Goals

1. ❌ Real-time production performance monitoring
2. ❌ Network/API performance testing
3. ❌ Memory leak detection (separate concern)
4. ❌ Cross-platform comparison (iOS/Android)
5. ❌ Micro-benchmarking of native C++ code

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CONSUMER SPACE                                  │
│  (Apps using RNW get access to perf-testing utilities)                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │              @react-native-windows/perf-testing                      │  │
│   │                     (Ships with RNW)                                 │  │
│   │                                                                      │  │
│   │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │  │
│   │  │    Core      │  │  Interfaces  │  │      Jest Matchers       │  │  │
│   │  │  Measurement │  │  & Types     │  │  toMatchPerfSnapshot()   │  │  │
│   │  └──────────────┘  └──────────────┘  └──────────────────────────┘  │  │
│   │                                                                      │  │
│   │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │  │
│   │  │    Base      │  │  Scenarios   │  │      Configuration       │  │  │
│   │  │   Classes    │  │  Library     │  │  & Threshold Presets     │  │  │
│   │  └──────────────┘  └──────────────┘  └──────────────────────────┘  │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                     ▲                                       │
└─────────────────────────────────────┼───────────────────────────────────────┘
                                      │
                                      │ uses
                                      │
┌─────────────────────────────────────┼───────────────────────────────────────┐
│                           INTERNAL SPACE                                     │
│              (Does NOT ship to consumers - like e2e-test-app)               │
├─────────────────────────────────────┼───────────────────────────────────────┤
│                                     │                                        │
│   ┌─────────────────────────────────┴───────────────────────────────────┐   │
│   │                    perf-test-app (or e2e-test-app-fabric)           │   │
│   │                                                                      │   │
│   │  ┌────────────────────────────────────────────────────────────────┐ │   │
│   │  │                      __perf__/ (Test Files)                     │ │   │
│   │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │ │   │
│   │  │  │    core/    │  │  extended/  │  │  Component-specific     │ │ │   │
│   │  │  │  View.perf  │  │  FlatList   │  │  scenarios & tests      │ │ │   │
│   │  │  │  Text.perf  │  │  Refresh    │  │                         │ │ │   │
│   │  │  └─────────────┘  └─────────────┘  └─────────────────────────┘ │ │   │
│   │  └────────────────────────────────────────────────────────────────┘ │   │
│   │                                                                      │   │
│   │  ┌────────────────────────────────────────────────────────────────┐ │   │
│   │  │              __perf_snapshots__/ (Baselines - Committed)        │ │   │
│   │  │  ┌─────────────────────────────────────────────────────────┐   │ │   │
│   │  │  │  View.perf-test.tsx.perf.snap                           │   │ │   │
│   │  │  │  Text.perf-test.tsx.perf.snap                           │   │ │   │
│   │  │  │  ...                                                     │   │ │   │
│   │  │  └─────────────────────────────────────────────────────────┘   │ │   │
│   │  └────────────────────────────────────────────────────────────────┘ │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                         codegen/ (Internal)                          │   │
│   │  ┌─────────────────┐  ┌─────────────────────────────────────────┐   │   │
│   │  │  generate-perf  │  │  templates/                              │   │   │
│   │  │  -test.ts       │  │    component.perf-test.template.tsx     │   │   │
│   │  └─────────────────┘  └─────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      │ runs on
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                              CI/CD PIPELINE                                   │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────────────────────┐  │
│  │  PR Trigger    │→ │  Run Perf      │→ │  Compare to Baseline           │  │
│  │  (change file) │  │  Tests         │  │  Pass/Fail (>10% = fail)       │  │
│  └────────────────┘  └────────────────┘  └────────────────────────────────┘  │
│                                                        │                      │
│                                                        ▼                      │
│                                          ┌────────────────────────────────┐  │
│                                          │  PR Comment with Results       │  │
│                                          │  "View mount: +5% ✅"          │  │
│                                          │  "Text mount: +12% ❌"         │  │
│                                          └────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Package Structure

### Layer 1: Infrastructure (Ships to Consumers)

```
packages/
└── @react-native-windows/
    └── perf-testing/                    # 📦 SHIPS WITH RNW
        ├── package.json
        ├── tsconfig.json
        ├── just-task.js
        ├── .eslintrc.js
        ├── README.md
        │
        └── src/
            ├── index.ts                 # Public exports
            │
            ├── core/                    # Measurement engine
            │   ├── measurePerf.ts       # Main measurement function
            │   ├── PerfProfiler.tsx     # React.Profiler wrapper
            │   └── statistics.ts        # Math utilities
            │
            ├── interfaces/              # Type contracts
            │   ├── index.ts
            │   ├── IComponentPerfTest.ts
            │   ├── IScenario.ts
            │   ├── PerfMetrics.ts
            │   └── PerfThreshold.ts
            │
            ├── base/                    # Extendable base classes
            │   ├── ComponentPerfTestBase.ts
            │   └── ScenarioBase.ts
            │
            ├── scenarios/               # Reusable test scenarios
            │   ├── MountScenario.ts
            │   ├── UnmountScenario.ts
            │   ├── RerenderScenario.ts
            │   └── index.ts
            │
            ├── matchers/                # Jest integration
            │   ├── index.ts
            │   ├── toMatchPerfSnapshot.ts
            │   └── snapshotManager.ts
            │
            ├── config/                  # Configuration
            │   ├── defaultConfig.ts
            │   ├── thresholdPresets.ts
            │   └── index.ts
            │
            └── reporters/               # Output formatting
                ├── ConsoleReporter.ts
                ├── MarkdownReporter.ts
                └── index.ts
```

### Layer 2: Tests (Internal - Does NOT Ship)

```
packages/
└── perf-test-app/                       # 🔒 INTERNAL ONLY
    ├── package.json                     # private: true
    ├── jest.config.js
    ├── jest.setup.ts
    │
    ├── test/
    │   ├── __perf__/                    # Perf test files
    │   │   ├── helpers/
    │   │   │   ├── PerfTestHelpers.ts
    │   │   │   └── PerfNavigation.ts
    │   │   │
    │   │   ├── core/                    # Core component tests
    │   │   │   ├── View.perf-test.tsx
    │   │   │   ├── Text.perf-test.tsx
    │   │   │   ├── TextInput.perf-test.tsx
    │   │   │   ├── Image.perf-test.tsx
    │   │   │   ├── ScrollView.perf-test.tsx
    │   │   │   └── Touchable.perf-test.tsx
    │   │   │
    │   │   └── extended/                # Extended component tests
    │   │       ├── FlatList.perf-test.tsx
    │   │       ├── SectionList.perf-test.tsx
    │   │       └── RefreshControl.perf-test.tsx
    │   │
    │   └── __perf_snapshots__/          # Committed baselines
    │       ├── core/
    │       │   ├── View.perf-test.tsx.perf.snap
    │       │   ├── Text.perf-test.tsx.perf.snap
    │       │   └── ...
    │       └── extended/
    │           └── ...
    │
    ├── codegen/                         # Internal tooling
    │   ├── generate-perf-test.ts
    │   ├── registry.ts
    │   └── templates/
    │       ├── basic.template.tsx
    │       ├── list.template.tsx
    │       └── input.template.tsx
    │
    └── scripts/
        ├── run-perf-tests.sh
        └── update-baselines.sh
```

### Alternative: Tests Inside e2e-test-app-fabric

If we want to minimize new packages, tests can live in `e2e-test-app-fabric`:

```
packages/
└── e2e-test-app-fabric/
    └── test/
        ├── __snapshots__/              # Existing visual snapshots
        ├── ViewComponentTest.test.ts   # Existing E2E tests
        │
        ├── __perf__/                   # 🆕 Perf tests (new)
        │   ├── core/
        │   │   └── View.perf-test.tsx
        │   └── extended/
        │       └── FlatList.perf-test.tsx
        │
        └── __perf_snapshots__/         # 🆕 Perf baselines (new)
            └── core/
                └── View.perf-test.tsx.perf.snap
```

---

## Implementation Plan

### Overview Timeline

| Phase | Description | Duration | Dependencies |
|-------|-------------|----------|--------------|
| **Phase 1** | Infrastructure Package | 1-2 weeks | None |
| **Phase 2** | Core Component Tests | 1 week | Phase 1 |
| **Phase 3** | CI/CD Integration | 1 week | Phase 2 |
| **Phase 4** | Codegen & Extended Tests | 1 week | Phase 3 |

---

## Phase 1: Infrastructure Package

### Step 1.1: Create Package Structure

```bash
# Create the package directory
mkdir -p packages/@react-native-windows/perf-testing/src/{core,interfaces,base,scenarios,matchers,config,reporters}
```

**Files to create:**

1. `package.json` - Package configuration
2. `tsconfig.json` - TypeScript configuration
3. `just-task.js` - Build task configuration
4. `.eslintrc.js` - Linting configuration

### Step 1.2: Implement Core Interfaces

**File: `src/interfaces/PerfMetrics.ts`**

```typescript
/**
 * Performance metrics collected from a test run
 */
export interface PerfMetrics {
  /** Test scenario name */
  name: string;
  
  /** Mean duration across all runs (ms) */
  meanDuration: number;
  
  /** Median duration across all runs (ms) */
  medianDuration: number;
  
  /** Standard deviation (ms) */
  stdDev: number;
  
  /** Average render count per run */
  renderCount: number;
  
  /** Number of test runs */
  runs: number;
  
  /** Timestamp of measurement */
  timestamp: string;
}
```

**File: `src/interfaces/PerfThreshold.ts`**

```typescript
/**
 * Thresholds for pass/fail determination
 */
export interface PerfThreshold {
  /** Max allowed duration increase from baseline (percentage) */
  maxDurationIncrease?: number;  // Default: 10
  
  /** Absolute max duration (ms) - fails if exceeded regardless of baseline */
  maxDuration?: number;
  
  /** Max allowed render count */
  maxRenderCount?: number;
  
  /** Minimum runs required for valid measurement */
  minRuns?: number;  // Default: 10
}

/**
 * Default thresholds for all components
 */
export const DEFAULT_THRESHOLD: PerfThreshold = {
  maxDurationIncrease: 10,  // 10% regression = failure
  maxRenderCount: 5,
  minRuns: 10,
};
```

**File: `src/interfaces/IComponentPerfTest.ts`**

```typescript
import { PerfMetrics } from './PerfMetrics';
import { PerfThreshold } from './PerfThreshold';

/**
 * Contract that all component perf tests must implement
 */
export interface IComponentPerfTest {
  /** Component name (e.g., 'View', 'Text') */
  readonly componentName: string;
  
  /** Category for organization */
  readonly category: 'core' | 'extended' | 'custom';
  
  /** TestID to find component in rendered tree */
  readonly testId: string;
  
  /** Default threshold for this component */
  readonly defaultThreshold: PerfThreshold;
  
  // Standard scenarios (required)
  measureMount(): Promise<PerfMetrics>;
  measureUnmount(): Promise<PerfMetrics>;
  measureRerender(): Promise<PerfMetrics>;
  
  // Extension point
  getCustomScenarios?(): IScenario[];
}

/**
 * A single test scenario
 */
export interface IScenario {
  name: string;
  description: string;
  run(): Promise<PerfMetrics>;
}
```

### Step 1.3: Implement Core Measurement

**File: `src/core/measurePerf.ts`**

```typescript
import * as React from 'react';
import { PerfMetrics } from '../interfaces/PerfMetrics';
import { mean, median, standardDeviation } from './statistics';

export interface MeasurePerfOptions {
  /** Scenario name for identification */
  name: string;
  
  /** Number of measurement runs */
  runs?: number;
  
  /** Warmup runs (not recorded) */
  warmupRuns?: number;
  
  /** Custom scenario to run after render */
  scenario?: (screen: any) => Promise<void>;
  
  /** Whether to measure unmount time */
  measureUnmount?: boolean;
}

/**
 * Core measurement function
 * Renders a component multiple times and collects performance metrics
 */
export async function measurePerf(
  component: React.ReactElement,
  options: MeasurePerfOptions
): Promise<PerfMetrics> {
  const { 
    name, 
    runs = 10, 
    warmupRuns = 1,
    scenario,
    measureUnmount = false 
  } = options;
  
  const durations: number[] = [];
  let totalRenderCount = 0;
  
  // Warmup runs (not recorded)
  for (let i = 0; i < warmupRuns; i++) {
    await runSingleMeasurement(component, scenario, measureUnmount);
  }
  
  // Actual measurement runs
  for (let i = 0; i < runs; i++) {
    const result = await runSingleMeasurement(component, scenario, measureUnmount);
    durations.push(result.duration);
    totalRenderCount += result.renderCount;
  }
  
  return {
    name,
    meanDuration: mean(durations),
    medianDuration: median(durations),
    stdDev: standardDeviation(durations),
    renderCount: Math.round(totalRenderCount / runs),
    runs,
    timestamp: new Date().toISOString(),
  };
}

async function runSingleMeasurement(
  component: React.ReactElement,
  scenario?: (screen: any) => Promise<void>,
  measureUnmount: boolean = false
): Promise<{ duration: number; renderCount: number }> {
  // Implementation uses React.Profiler
  // ... (detailed implementation)
  return { duration: 0, renderCount: 0 };
}
```

### Step 1.4: Implement Jest Matcher

**File: `src/matchers/toMatchPerfSnapshot.ts`**

```typescript
import * as fs from 'fs';
import * as path from 'path';
import { PerfMetrics } from '../interfaces/PerfMetrics';
import { PerfThreshold, DEFAULT_THRESHOLD } from '../interfaces/PerfThreshold';

interface SnapshotEntry {
  metrics: PerfMetrics;
  threshold: PerfThreshold;
  capturedAt: string;
}

declare global {
  namespace jest {
    interface Matchers<R> {
      toMatchPerfSnapshot(threshold?: Partial<PerfThreshold>): R;
    }
  }
}

expect.extend({
  toMatchPerfSnapshot(
    received: PerfMetrics,
    customThreshold?: Partial<PerfThreshold>
  ) {
    const testPath = expect.getState().testPath!;
    const testName = expect.getState().currentTestName!;
    
    // Determine snapshot file path
    const snapshotDir = path.join(
      path.dirname(testPath),
      '__perf_snapshots__'
    );
    const snapshotFile = path.join(
      snapshotDir,
      `${path.basename(testPath)}.perf.snap`
    );
    
    const isUpdateMode = process.argv.includes('-u') || 
                         process.argv.includes('--updateSnapshot');
    
    // Load or create snapshots
    let snapshots: Record<string, SnapshotEntry> = {};
    if (fs.existsSync(snapshotFile)) {
      snapshots = JSON.parse(fs.readFileSync(snapshotFile, 'utf-8'));
    }
    
    const snapshotKey = `${testName} 1`;
    const baseline = snapshots[snapshotKey];
    const threshold: PerfThreshold = { ...DEFAULT_THRESHOLD, ...customThreshold };
    
    // UPDATE MODE: Save new baseline
    if (isUpdateMode || !baseline) {
      if (!fs.existsSync(snapshotDir)) {
        fs.mkdirSync(snapshotDir, { recursive: true });
      }
      
      snapshots[snapshotKey] = {
        metrics: received,
        threshold,
        capturedAt: new Date().toISOString(),
      };
      
      fs.writeFileSync(snapshotFile, JSON.stringify(snapshots, null, 2));
      
      return {
        pass: true,
        message: () => `✅ Perf snapshot ${baseline ? 'updated' : 'created'}: ${received.name}`,
      };
    }
    
    // COMPARE MODE: Check against baseline
    const errors: string[] = [];
    
    // Check duration regression
    if (threshold.maxDurationIncrease) {
      const percentChange = ((received.meanDuration - baseline.metrics.meanDuration) 
                            / baseline.metrics.meanDuration) * 100;
      
      if (percentChange > threshold.maxDurationIncrease) {
        errors.push(
          `Duration regression: +${percentChange.toFixed(1)}% ` +
          `(baseline: ${baseline.metrics.meanDuration.toFixed(2)}ms → ` +
          `current: ${received.meanDuration.toFixed(2)}ms, ` +
          `threshold: ${threshold.maxDurationIncrease}%)`
        );
      }
    }
    
    // Check absolute duration limit
    if (threshold.maxDuration && received.meanDuration > threshold.maxDuration) {
      errors.push(
        `Duration exceeded: ${received.meanDuration.toFixed(2)}ms > ` +
        `${threshold.maxDuration}ms (absolute limit)`
      );
    }
    
    // Check render count
    if (threshold.maxRenderCount && received.renderCount > threshold.maxRenderCount) {
      errors.push(
        `Render count exceeded: ${received.renderCount} > ` +
        `${threshold.maxRenderCount}`
      );
    }
    
    if (errors.length > 0) {
      return {
        pass: false,
        message: () => 
          `❌ Performance regression detected in "${received.name}":\n\n` +
          errors.map(e => `  • ${e}`).join('\n') +
          `\n\n📊 Baseline captured: ${baseline.capturedAt}` +
          `\n💡 Run with -u flag to update baseline if intentional.`,
      };
    }
    
    // Calculate improvement for positive feedback
    const improvement = ((baseline.metrics.meanDuration - received.meanDuration) 
                        / baseline.metrics.meanDuration) * 100;
    
    return {
      pass: true,
      message: () => 
        `✅ "${received.name}" within threshold ` +
        `(${received.meanDuration.toFixed(2)}ms, ` +
        `${improvement > 0 ? `-${improvement.toFixed(1)}% faster` : 'no change'})`,
    };
  },
});
```

### Step 1.5: Implement Base Class

**File: `src/base/ComponentPerfTestBase.ts`**

```typescript
import { measurePerf } from '../core/measurePerf';
import { 
  IComponentPerfTest, 
  IScenario, 
  PerfMetrics, 
  PerfThreshold,
  DEFAULT_THRESHOLD 
} from '../interfaces';

/**
 * Abstract base class for all component perf tests.
 * Extend this class to create tests for specific components.
 */
export abstract class ComponentPerfTestBase implements IComponentPerfTest {
  abstract readonly componentName: string;
  abstract readonly category: 'core' | 'extended' | 'custom';
  abstract readonly testId: string;
  
  /** Override to customize thresholds */
  get defaultThreshold(): PerfThreshold {
    return DEFAULT_THRESHOLD;
  }
  
  /** Creates the component element to test */
  abstract createComponent(props?: Record<string, unknown>): React.ReactElement;
  
  // ─── STANDARD SCENARIOS ───
  
  async measureMount(): Promise<PerfMetrics> {
    return measurePerf(this.createComponent(), {
      name: `${this.componentName} mount`,
      runs: 10,
      warmupRuns: 1,
    });
  }
  
  async measureUnmount(): Promise<PerfMetrics> {
    return measurePerf(this.createComponent(), {
      name: `${this.componentName} unmount`,
      runs: 10,
      measureUnmount: true,
    });
  }
  
  async measureRerender(): Promise<PerfMetrics> {
    return measurePerf(this.createComponent(), {
      name: `${this.componentName} rerender`,
      runs: 10,
      scenario: async () => {
        // Default re-render trigger - override in subclass
      },
    });
  }
  
  // ─── EXTENSIBILITY ───
  
  /** Override to add component-specific scenarios */
  getCustomScenarios(): IScenario[] {
    return [];
  }
  
  // ─── TEST RUNNER HELPER ───
  
  /**
   * Generates Jest test suite for this component
   * Call this in your test file
   */
  generateTestSuite(): void {
    const self = this;
    
    describe(`${this.componentName} Performance`, () => {
      test('mount time', async () => {
        const perf = await self.measureMount();
        expect(perf).toMatchPerfSnapshot();
      });
      
      test('unmount time', async () => {
        const perf = await self.measureUnmount();
        expect(perf).toMatchPerfSnapshot();
      });
      
      test('rerender time', async () => {
        const perf = await self.measureRerender();
        expect(perf).toMatchPerfSnapshot();
      });
      
      // Custom scenarios
      const customScenarios = self.getCustomScenarios();
      if (customScenarios.length > 0) {
        describe('Custom Scenarios', () => {
          for (const scenario of customScenarios) {
            test(scenario.name, async () => {
              const perf = await scenario.run();
              expect(perf).toMatchPerfSnapshot();
            });
          }
        });
      }
    });
  }
}
```

### Step 1.6: Export Public API

**File: `src/index.ts`**

```typescript
/**
 * @react-native-windows/perf-testing
 * 
 * Performance testing utilities for React Native Windows components.
 */

// Core measurement
export { measurePerf, MeasurePerfOptions } from './core/measurePerf';

// Interfaces
export { PerfMetrics } from './interfaces/PerfMetrics';
export { PerfThreshold, DEFAULT_THRESHOLD } from './interfaces/PerfThreshold';
export { IComponentPerfTest, IScenario } from './interfaces/IComponentPerfTest';

// Base classes
export { ComponentPerfTestBase } from './base/ComponentPerfTestBase';

// Scenarios
export { MountScenario } from './scenarios/MountScenario';
export { RerenderScenario } from './scenarios/RerenderScenario';

// Jest matchers (auto-registers when imported)
import './matchers';

// Configuration
export { DEFAULT_THRESHOLD as defaultThreshold } from './interfaces/PerfThreshold';
```

---

## Phase 2: Test Application

### Step 2.1: Create Test Package (or Add to e2e-test-app-fabric)

**Option A: Separate package (recommended for isolation)**

```bash
mkdir -p packages/perf-test-app/test/__perf__/{core,extended}
mkdir -p packages/perf-test-app/test/__perf_snapshots__/{core,extended}
mkdir -p packages/perf-test-app/codegen/templates
```

**Option B: Add to e2e-test-app-fabric**

```bash
mkdir -p packages/e2e-test-app-fabric/test/__perf__/{core,extended}
mkdir -p packages/e2e-test-app-fabric/test/__perf_snapshots__/{core,extended}
```

### Step 2.2: Create Jest Configuration

**File: `jest.perf.config.js`**

```javascript
/**
 * Jest configuration for performance tests
 */
module.exports = {
  preset: '@rnx-kit/jest-preset',
  
  // Only run perf tests
  testMatch: ['**/__perf__/**/*.perf-test.{ts,tsx}'],
  
  // Perf tests need more time
  testTimeout: 120000,
  
  // Run sequentially for consistent measurements
  maxWorkers: 1,
  
  // Setup file registers matchers
  setupFilesAfterEnv: ['./jest.perf.setup.ts'],
  
  // Custom snapshot resolver for .perf.snap files
  snapshotResolver: './perf-snapshot-resolver.js',
  
  // Transform configuration
  transform: {
    '^.+\\.(ts|tsx)$': 'babel-jest',
  },
  
  // Reporter for CI output
  reporters: [
    'default',
    ['./perf-reporter.js', { outputFile: '.perf-results/results.json' }],
  ],
};
```

### Step 2.3: Create Core Component Tests

**File: `test/__perf__/core/View.perf-test.tsx`**

```typescript
/**
 * Performance tests for View component
 * 
 * @format
 */

import * as React from 'react';
import { View, StyleSheet } from 'react-native';
import { 
  ComponentPerfTestBase, 
  IScenario,
  measurePerf,
  PerfMetrics 
} from '@react-native-windows/perf-testing';

class ViewPerfTest extends ComponentPerfTestBase {
  readonly componentName = 'View';
  readonly category = 'core' as const;
  readonly testId = 'perf-test-view';
  
  createComponent(props?: Record<string, unknown>): React.ReactElement {
    return (
      <View 
        testID={this.testId} 
        style={styles.container} 
        {...props} 
      />
    );
  }
  
  // View-specific scenarios
  getCustomScenarios(): IScenario[] {
    return [
      {
        name: 'nested-views-50',
        description: 'Render 50 nested View components',
        run: () => this.measureNestedViews(50),
      },
      {
        name: 'nested-views-100',
        description: 'Render 100 nested View components',
        run: () => this.measureNestedViews(100),
      },
      {
        name: 'with-shadow',
        description: 'View with shadow styles',
        run: () => this.measureWithShadow(),
      },
      {
        name: 'with-border-radius',
        description: 'View with complex border radius',
        run: () => this.measureWithBorderRadius(),
      },
    ];
  }
  
  private async measureNestedViews(count: number): Promise<PerfMetrics> {
    const NestedViews = () => (
      <View testID={this.testId} style={styles.container}>
        {Array.from({ length: count }, (_, i) => (
          <View key={i} style={styles.nested} />
        ))}
      </View>
    );
    
    return measurePerf(<NestedViews />, {
      name: `${this.componentName} nested-${count}`,
      runs: 5,  // Fewer runs for expensive scenarios
    });
  }
  
  private async measureWithShadow(): Promise<PerfMetrics> {
    return measurePerf(
      <View testID={this.testId} style={[styles.container, styles.shadow]} />,
      {
        name: `${this.componentName} shadow`,
        runs: 10,
      }
    );
  }
  
  private async measureWithBorderRadius(): Promise<PerfMetrics> {
    return measurePerf(
      <View testID={this.testId} style={[styles.container, styles.borderRadius]} />,
      {
        name: `${this.componentName} border-radius`,
        runs: 10,
      }
    );
  }
}

// ─── TEST SUITE ───

const viewPerfTest = new ViewPerfTest();

describe('View Performance', () => {
  // Standard scenarios
  test('mount time', async () => {
    const perf = await viewPerfTest.measureMount();
    expect(perf).toMatchPerfSnapshot();
  });
  
  test('unmount time', async () => {
    const perf = await viewPerfTest.measureUnmount();
    expect(perf).toMatchPerfSnapshot();
  });
  
  test('rerender time', async () => {
    const perf = await viewPerfTest.measureRerender();
    expect(perf).toMatchPerfSnapshot();
  });
  
  // Custom scenarios
  describe('View-Specific Scenarios', () => {
    test('nested-views-50', async () => {
      const scenario = viewPerfTest.getCustomScenarios()[0];
      const perf = await scenario.run();
      expect(perf).toMatchPerfSnapshot({ maxDurationIncrease: 15 });
    });
    
    test('nested-views-100', async () => {
      const scenario = viewPerfTest.getCustomScenarios()[1];
      const perf = await scenario.run();
      expect(perf).toMatchPerfSnapshot({ maxDurationIncrease: 15 });
    });
    
    test('with-shadow', async () => {
      const scenario = viewPerfTest.getCustomScenarios()[2];
      const perf = await scenario.run();
      expect(perf).toMatchPerfSnapshot();
    });
    
    test('with-border-radius', async () => {
      const scenario = viewPerfTest.getCustomScenarios()[3];
      const perf = await scenario.run();
      expect(perf).toMatchPerfSnapshot();
    });
  });
});

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: 'white',
  },
  nested: {
    height: 10,
    backgroundColor: 'lightgray',
    margin: 1,
  },
  shadow: {
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.25,
    shadowRadius: 3.84,
    elevation: 5,
  },
  borderRadius: {
    borderRadius: 10,
    borderWidth: 2,
    borderColor: 'blue',
  },
});
```

### Step 2.4: Create Text Component Test

**File: `test/__perf__/core/Text.perf-test.tsx`**

```typescript
/**
 * Performance tests for Text component
 * 
 * @format
 */

import * as React from 'react';
import { Text, StyleSheet } from 'react-native';
import { 
  ComponentPerfTestBase, 
  IScenario,
  measurePerf,
  PerfMetrics 
} from '@react-native-windows/perf-testing';

class TextPerfTest extends ComponentPerfTestBase {
  readonly componentName = 'Text';
  readonly category = 'core' as const;
  readonly testId = 'perf-test-text';
  
  createComponent(props?: Record<string, unknown>): React.ReactElement {
    return (
      <Text testID={this.testId} style={styles.default} {...props}>
        Sample Text
      </Text>
    );
  }
  
  getCustomScenarios(): IScenario[] {
    return [
      {
        name: 'long-text',
        description: 'Text with 1000 characters',
        run: () => this.measureLongText(1000),
      },
      {
        name: 'nested-text',
        description: 'Nested Text components',
        run: () => this.measureNestedText(),
      },
      {
        name: 'styled-text',
        description: 'Text with multiple styles',
        run: () => this.measureStyledText(),
      },
    ];
  }
  
  private async measureLongText(length: number): Promise<PerfMetrics> {
    const longString = 'A'.repeat(length);
    return measurePerf(
      <Text testID={this.testId}>{longString}</Text>,
      {
        name: `${this.componentName} long-${length}`,
        runs: 10,
      }
    );
  }
  
  private async measureNestedText(): Promise<PerfMetrics> {
    return measurePerf(
      <Text testID={this.testId} style={styles.default}>
        Outer text{' '}
        <Text style={styles.bold}>bold text{' '}
          <Text style={styles.italic}>italic text</Text>
        </Text>
      </Text>,
      {
        name: `${this.componentName} nested`,
        runs: 10,
      }
    );
  }
  
  private async measureStyledText(): Promise<PerfMetrics> {
    return measurePerf(
      <Text testID={this.testId} style={[styles.default, styles.styled]}>
        Styled Text
      </Text>,
      {
        name: `${this.componentName} styled`,
        runs: 10,
      }
    );
  }
}

// ─── TEST SUITE ───

const textPerfTest = new TextPerfTest();

describe('Text Performance', () => {
  test('mount time', async () => {
    const perf = await textPerfTest.measureMount();
    expect(perf).toMatchPerfSnapshot();
  });
  
  test('unmount time', async () => {
    const perf = await textPerfTest.measureUnmount();
    expect(perf).toMatchPerfSnapshot();
  });
  
  test('rerender time', async () => {
    const perf = await textPerfTest.measureRerender();
    expect(perf).toMatchPerfSnapshot();
  });
  
  describe('Text-Specific Scenarios', () => {
    test('long-text', async () => {
      const scenario = textPerfTest.getCustomScenarios()[0];
      const perf = await scenario.run();
      expect(perf).toMatchPerfSnapshot();
    });
    
    test('nested-text', async () => {
      const scenario = textPerfTest.getCustomScenarios()[1];
      const perf = await scenario.run();
      expect(perf).toMatchPerfSnapshot();
    });
    
    test('styled-text', async () => {
      const scenario = textPerfTest.getCustomScenarios()[2];
      const perf = await scenario.run();
      expect(perf).toMatchPerfSnapshot();
    });
  });
});

const styles = StyleSheet.create({
  default: {
    fontSize: 14,
  },
  bold: {
    fontWeight: 'bold',
  },
  italic: {
    fontStyle: 'italic',
  },
  styled: {
    fontSize: 18,
    fontWeight: 'bold',
    color: 'blue',
    textDecorationLine: 'underline',
  },
});
```

### Step 2.5: Add Package Scripts

**File: `package.json` (perf-test-app or e2e-test-app-fabric)**

```json
{
  "scripts": {
    "perf": "jest --config jest.perf.config.js",
    "perf:update": "jest --config jest.perf.config.js -u",
    "perf:core": "jest --config jest.perf.config.js --testMatch='**/__perf__/core/**'",
    "perf:extended": "jest --config jest.perf.config.js --testMatch='**/__perf__/extended/**'",
    "perf:ci": "jest --config jest.perf.config.js --ci --forceExit"
  }
}
```

---

## Phase 3: CI/CD Integration

### Step 3.1: Create GitHub Workflow

**File: `.github/workflows/perf-tests.yml`**

```yaml
name: Performance Tests

on:
  pull_request:
    types: [opened, synchronize, reopened]
    paths:
      - 'vnext/**'
      - 'packages/**'
      - '!**/*.md'
      - '!docs/**'

  # Allow manual trigger
  workflow_dispatch:

jobs:
  check-change-files:
    runs-on: ubuntu-latest
    outputs:
      has_changes: ${{ steps.check.outputs.has_changes }}
    steps:
      - uses: actions/checkout@v4
      - id: check
        run: |
          if [ -d "change" ] && [ "$(ls -A change)" ]; then
            echo "has_changes=true" >> $GITHUB_OUTPUT
          else
            echo "has_changes=false" >> $GITHUB_OUTPUT
          fi

  perf-tests:
    needs: check-change-files
    if: needs.check-change-files.outputs.has_changes == 'true'
    runs-on: windows-latest
    timeout-minutes: 60
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Full history for baseline comparison
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'yarn'
      
      - name: Install dependencies
        run: yarn install --frozen-lockfile
      
      - name: Build packages
        run: yarn build
      
      - name: Run Performance Tests
        id: perf
        run: |
          yarn workspace perf-test-app perf:ci 2>&1 | tee perf-output.txt
          echo "exit_code=$?" >> $GITHUB_OUTPUT
        continue-on-error: true
      
      - name: Parse Results
        id: parse
        run: |
          node scripts/perf/parse-results.js perf-output.txt > perf-summary.md
          echo "summary<<EOF" >> $GITHUB_OUTPUT
          cat perf-summary.md >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT
      
      - name: Comment on PR
        uses: actions/github-script@v7
        with:
          script: |
            const summary = `${{ steps.parse.outputs.summary }}`;
            const exitCode = '${{ steps.perf.outputs.exit_code }}';
            
            const body = `## ⚡ Performance Test Results
            
            ${exitCode === '0' ? '✅ All tests passed!' : '❌ Performance regressions detected!'}
            
            ${summary}
            
            <details>
            <summary>💡 How to fix</summary>
            
            If these changes are intentional, update baselines:
            \`\`\`bash
            yarn workspace perf-test-app perf:update
            \`\`\`
            
            Then commit the updated \`.perf.snap\` files.
            </details>
            `;
            
            // Find existing comment
            const { data: comments } = await github.rest.issues.listComments({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
            });
            
            const botComment = comments.find(c => 
              c.user.type === 'Bot' && 
              c.body.includes('Performance Test Results')
            );
            
            if (botComment) {
              await github.rest.issues.updateComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                comment_id: botComment.id,
                body,
              });
            } else {
              await github.rest.issues.createComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                issue_number: context.issue.number,
                body,
              });
            }
      
      - name: Fail on Regression
        if: steps.perf.outputs.exit_code != '0'
        run: |
          echo "Performance regressions detected!"
          exit 1
      
      - name: Upload Results
        uses: actions/upload-artifact@v4
        with:
          name: perf-results
          path: |
            perf-output.txt
            .perf-results/
          retention-days: 30
```

### Step 3.2: Create Results Parser

**File: `scripts/perf/parse-results.js`**

```javascript
#!/usr/bin/env node
/**
 * Parse Jest perf test output and generate markdown summary
 */

const fs = require('fs');

const input = fs.readFileSync(process.argv[2], 'utf-8');
const lines = input.split('\n');

const results = {
  passed: [],
  failed: [],
  skipped: [],
};

// Parse test results
for (const line of lines) {
  if (line.includes('✅')) {
    results.passed.push(line.trim());
  } else if (line.includes('❌')) {
    results.failed.push(line.trim());
  }
}

// Generate markdown
let markdown = '';

if (results.failed.length > 0) {
  markdown += '### ❌ Regressions\n\n';
  markdown += '| Test | Details |\n';
  markdown += '|------|--------|\n';
  for (const fail of results.failed) {
    markdown += `| ${fail} |\n`;
  }
  markdown += '\n';
}

if (results.passed.length > 0) {
  markdown += '### ✅ Passed\n\n';
  markdown += `${results.passed.length} tests passed\n\n`;
  
  markdown += '<details>\n<summary>Show details</summary>\n\n';
  for (const pass of results.passed) {
    markdown += `- ${pass}\n`;
  }
  markdown += '\n</details>\n';
}

console.log(markdown);
```

---

## Phase 4: Codegen & Extensibility

### Step 4.1: Create Component Registry

**File: `codegen/registry.ts`**

```typescript
/**
 * Registry of components for codegen
 */

export interface ComponentDefinition {
  name: string;
  category: 'core' | 'extended';
  testId: string;
  importPath: string;
  templateType: 'basic' | 'list' | 'input' | 'scrollable';
  customScenarios: string[];
  defaultThreshold: {
    maxDurationIncrease: number;
    maxRenderCount: number;
  };
}

export const COMPONENT_REGISTRY: ComponentDefinition[] = [
  // Core components
  {
    name: 'View',
    category: 'core',
    testId: 'perf-test-view',
    importPath: 'react-native',
    templateType: 'basic',
    customScenarios: ['nested', 'shadow', 'border-radius'],
    defaultThreshold: { maxDurationIncrease: 10, maxRenderCount: 2 },
  },
  {
    name: 'Text',
    category: 'core',
    testId: 'perf-test-text',
    importPath: 'react-native',
    templateType: 'basic',
    customScenarios: ['long-text', 'nested-text', 'styled-text'],
    defaultThreshold: { maxDurationIncrease: 10, maxRenderCount: 2 },
  },
  {
    name: 'TextInput',
    category: 'core',
    testId: 'perf-test-textinput',
    importPath: 'react-native',
    templateType: 'input',
    customScenarios: ['typing', 'focus-blur', 'multiline'],
    defaultThreshold: { maxDurationIncrease: 10, maxRenderCount: 3 },
  },
  {
    name: 'Image',
    category: 'core',
    testId: 'perf-test-image',
    importPath: 'react-native',
    templateType: 'basic',
    customScenarios: ['local-image', 'resize-modes'],
    defaultThreshold: { maxDurationIncrease: 15, maxRenderCount: 2 },
  },
  {
    name: 'ScrollView',
    category: 'core',
    testId: 'perf-test-scrollview',
    importPath: 'react-native',
    templateType: 'scrollable',
    customScenarios: ['scroll', 'many-children'],
    defaultThreshold: { maxDurationIncrease: 10, maxRenderCount: 2 },
  },
  {
    name: 'TouchableOpacity',
    category: 'core',
    testId: 'perf-test-touchable',
    importPath: 'react-native',
    templateType: 'basic',
    customScenarios: ['press', 'active-opacity'],
    defaultThreshold: { maxDurationIncrease: 10, maxRenderCount: 2 },
  },
  
  // Extended components
  {
    name: 'FlatList',
    category: 'extended',
    testId: 'perf-test-flatlist',
    importPath: 'react-native',
    templateType: 'list',
    customScenarios: ['list-100', 'list-1000', 'scroll'],
    defaultThreshold: { maxDurationIncrease: 15, maxRenderCount: 5 },
  },
  {
    name: 'SectionList',
    category: 'extended',
    testId: 'perf-test-sectionlist',
    importPath: 'react-native',
    templateType: 'list',
    customScenarios: ['sections-10', 'sections-50'],
    defaultThreshold: { maxDurationIncrease: 15, maxRenderCount: 5 },
  },
  {
    name: 'RefreshControl',
    category: 'extended',
    testId: 'perf-test-refreshcontrol',
    importPath: 'react-native',
    templateType: 'basic',
    customScenarios: ['refresh-animation'],
    defaultThreshold: { maxDurationIncrease: 10, maxRenderCount: 3 },
  },
];

export function getComponent(name: string): ComponentDefinition | undefined {
  return COMPONENT_REGISTRY.find(c => c.name === name);
}

export function getComponentsByCategory(category: string): ComponentDefinition[] {
  return COMPONENT_REGISTRY.filter(c => c.category === category);
}
```

### Step 4.2: Create Codegen Script

**File: `codegen/generate-perf-test.ts`**

```typescript
#!/usr/bin/env ts-node
/**
 * Generate performance test file for a component
 * 
 * Usage: yarn generate:perf-test --name RefreshControl
 */

import * as fs from 'fs';
import * as path from 'path';
import { getComponent, COMPONENT_REGISTRY } from './registry';

const TEMPLATES_DIR = path.join(__dirname, 'templates');
const OUTPUT_DIR = path.join(__dirname, '..', 'test', '__perf__');

function main() {
  const args = process.argv.slice(2);
  const nameIndex = args.indexOf('--name');
  
  if (nameIndex === -1 || !args[nameIndex + 1]) {
    console.log('Usage: yarn generate:perf-test --name <ComponentName>');
    console.log('\nAvailable components:');
    COMPONENT_REGISTRY.forEach(c => {
      console.log(`  - ${c.name} (${c.category})`);
    });
    process.exit(1);
  }
  
  const componentName = args[nameIndex + 1];
  const definition = getComponent(componentName);
  
  if (!definition) {
    console.error(`❌ Component '${componentName}' not found in registry.`);
    console.log('\nTo add a new component, first add it to codegen/registry.ts');
    process.exit(1);
  }
  
  // Load template
  const templatePath = path.join(TEMPLATES_DIR, `${definition.templateType}.template.tsx`);
  if (!fs.existsSync(templatePath)) {
    console.error(`❌ Template not found: ${templatePath}`);
    process.exit(1);
  }
  
  const template = fs.readFileSync(templatePath, 'utf-8');
  
  // Process template
  const output = template
    .replace(/\{\{COMPONENT_NAME\}\}/g, definition.name)
    .replace(/\{\{CATEGORY\}\}/g, definition.category)
    .replace(/\{\{TEST_ID\}\}/g, definition.testId)
    .replace(/\{\{IMPORT_PATH\}\}/g, definition.importPath)
    .replace(/\{\{DATE\}\}/g, new Date().toISOString())
    .replace(/\{\{MAX_DURATION_INCREASE\}\}/g, String(definition.defaultThreshold.maxDurationIncrease))
    .replace(/\{\{MAX_RENDER_COUNT\}\}/g, String(definition.defaultThreshold.maxRenderCount));
  
  // Write output
  const outputPath = path.join(
    OUTPUT_DIR,
    definition.category,
    `${definition.name}.perf-test.tsx`
  );
  
  fs.mkdirSync(path.dirname(outputPath), { recursive: true });
  fs.writeFileSync(outputPath, output);
  
  console.log(`✅ Generated: ${outputPath}`);
  console.log(`\n📋 Next steps:`);
  console.log(`   1. Review and customize the generated test`);
  console.log(`   2. Add component-specific scenarios`);
  console.log(`   3. Run: yarn perf --testMatch="**/${definition.name}.perf-test.tsx"`);
  console.log(`   4. Commit the test file and .perf.snap baseline`);
}

main();
```

### Step 4.3: Create Basic Template

**File: `codegen/templates/basic.template.tsx`**

```typescript
/**
 * Performance tests for {{COMPONENT_NAME}} component
 * 
 * Auto-generated on {{DATE}}
 * Category: {{CATEGORY}}
 * 
 * @format
 */

import * as React from 'react';
import { {{COMPONENT_NAME}}, StyleSheet } from '{{IMPORT_PATH}}';
import { 
  ComponentPerfTestBase, 
  IScenario,
  measurePerf,
  PerfMetrics 
} from '@react-native-windows/perf-testing';

class {{COMPONENT_NAME}}PerfTest extends ComponentPerfTestBase {
  readonly componentName = '{{COMPONENT_NAME}}';
  readonly category = '{{CATEGORY}}' as const;
  readonly testId = '{{TEST_ID}}';
  
  // Default threshold: {{MAX_DURATION_INCREASE}}% regression allowed
  get defaultThreshold() {
    return {
      maxDurationIncrease: {{MAX_DURATION_INCREASE}},
      maxRenderCount: {{MAX_RENDER_COUNT}},
    };
  }
  
  createComponent(props?: Record<string, unknown>): React.ReactElement {
    return (
      <{{COMPONENT_NAME}} 
        testID={this.testId} 
        style={styles.default} 
        {...props} 
      />
    );
  }
  
  getCustomScenarios(): IScenario[] {
    return [
      // TODO: Add {{COMPONENT_NAME}}-specific scenarios here
      // Example:
      // {
      //   name: 'custom-scenario',
      //   description: 'Description of the scenario',
      //   run: () => this.measureCustomScenario(),
      // },
    ];
  }
  
  // Add custom measurement methods here
  // private async measureCustomScenario(): Promise<PerfMetrics> {
  //   return measurePerf(
  //     <{{COMPONENT_NAME}} ... />,
  //     { name: `${this.componentName} custom`, runs: 10 }
  //   );
  // }
}

// ─── TEST SUITE ───

const perfTest = new {{COMPONENT_NAME}}PerfTest();

describe('{{COMPONENT_NAME}} Performance', () => {
  test('mount time', async () => {
    const perf = await perfTest.measureMount();
    expect(perf).toMatchPerfSnapshot();
  });
  
  test('unmount time', async () => {
    const perf = await perfTest.measureUnmount();
    expect(perf).toMatchPerfSnapshot();
  });
  
  test('rerender time', async () => {
    const perf = await perfTest.measureRerender();
    expect(perf).toMatchPerfSnapshot();
  });
  
  // Custom scenarios
  describe('{{COMPONENT_NAME}}-Specific Scenarios', () => {
    const scenarios = perfTest.getCustomScenarios();
    
    for (const scenario of scenarios) {
      test(scenario.name, async () => {
        const perf = await scenario.run();
        expect(perf).toMatchPerfSnapshot();
      });
    }
  });
});

const styles = StyleSheet.create({
  default: {
    // Default styles for {{COMPONENT_NAME}}
  },
});
```

---

## API Reference

### Core API

| Function | Description |
|----------|-------------|
| `measurePerf(component, options)` | Core measurement function |
| `ComponentPerfTestBase` | Abstract base class for tests |
| `toMatchPerfSnapshot(threshold?)` | Jest matcher for perf snapshots |

### Types

| Type | Description |
|------|-------------|
| `PerfMetrics` | Measurement results |
| `PerfThreshold` | Pass/fail thresholds |
| `IComponentPerfTest` | Component test interface |
| `IScenario` | Custom scenario interface |

### Commands

| Command | Description |
|---------|-------------|
| `yarn perf` | Run all perf tests |
| `yarn perf:update` | Update perf snapshots |
| `yarn perf:core` | Run only core component tests |
| `yarn perf:extended` | Run only extended component tests |
| `yarn generate:perf-test --name X` | Generate test for component X |

---

## Usage Examples

### Running Perf Tests

```bash
# Run all perf tests
yarn workspace perf-test-app perf

# Update baselines (after intentional changes)
yarn workspace perf-test-app perf:update

# Run specific component
yarn workspace perf-test-app perf --testMatch="**/View.perf-test.tsx"

# Run in CI mode
yarn workspace perf-test-app perf:ci
```

### Adding a New Component Test

```bash
# 1. Add to registry (if not already there)
# Edit: codegen/registry.ts

# 2. Generate test file
yarn generate:perf-test --name RefreshControl

# 3. Customize the test
# Edit: test/__perf__/extended/RefreshControl.perf-test.tsx

# 4. Run to create baseline
yarn perf --testMatch="**/RefreshControl.perf-test.tsx"

# 5. Commit both files
git add test/__perf__/extended/RefreshControl.perf-test.tsx
git add test/__perf_snapshots__/extended/RefreshControl.perf-test.tsx.perf.snap
```

### Interpreting Results

```
✅ "View mount" within threshold (12.5ms, -5% faster)
   → Component is performing within acceptable range
   
❌ Performance regression detected in "Text mount":
   • Duration regression: +15.2% (baseline: 8.3ms → current: 9.5ms, threshold: 10%)
   → Component is slower than baseline, investigate the change
```

---

## Open Questions

1. **Baseline storage**: Git-committed vs. external storage (S3/Azure Blob)?
   - **Recommendation**: Git-committed for simplicity, matches E2E snapshot pattern

2. **CI frequency**: Every PR vs. nightly?
   - **Recommendation**: Every PR with change files

3. **Threshold granularity**: Global vs. per-component?
   - **Recommendation**: Per-component with global default (10%)

4. **Test isolation**: Separate package vs. inside e2e-test-app-fabric?
   - **Recommendation**: Start inside e2e-test-app-fabric, extract if needed

5. **Native timing**: Should we integrate `react-native-performance` for native marks?
   - **Recommendation**: Nice to have, not required for MVP

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-22 | RNW Team | Initial draft |

---

## References

- [Reassure - React Performance Testing](https://github.com/callstack/reassure)
- [react-native-performance](https://github.com/oblador/react-native-performance)
- [Jest Snapshot Testing](https://jestjs.io/docs/snapshot-testing)
- [React Profiler API](https://react.dev/reference/react/Profiler)
