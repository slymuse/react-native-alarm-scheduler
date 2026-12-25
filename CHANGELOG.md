# Changelog

## 0.1.7

### 🛠 Breaking changes

### 🎉 New features

- (coloredstone) Add `stopRingingAlarmAsync()` on iOS 26+: stop an alerting alarm without removing it from this package's store.
- (coloredstone) Add `getSystemAlarmsAsync()` on iOS 26+: alarms AlarmKit itself holds, not this package's store.
- Add a durable iOS native alarm handoff API for AlarmKit intent-driven app launch routing.
- Add iOS AlarmKit intent invocation debug counters to native alarm debug state.

### 🐛 Bug fixes

- Make iOS AlarmKit intent types module-visible and use computed foreground intent modes.
- (coloredstone) iOS: a one-time alarm with an explicit `timestamp` rings at that instant (`.fixed`) even after a time zone change.
- (coloredstone) iOS: a one-time alarm whose `timestamp` has already passed is rejected instead of being moved to the next matching `hour` and `minute`.
- (coloredstone) iOS: the `recordOnly` secondary intent stays running until JS clears its recorded action (up to 8 seconds), so iOS does not suspend a slowly launching app first.
- Force backup AlarmKit timer alerts to include an explicit stop button presentation.

### 💡 Others

- Enable `NSSupportsLiveActivities` from the config plugin for iOS AlarmKit intent support.

## 0.1.6

### 🛠 Breaking changes

### 🎉 New features

- Add iOS AlarmKit `ios.soundName` support for named custom alert sounds.
- Add config plugin `iosAlarmSounds` support for bundling custom iOS alarm sound files.
- Add deterministic iOS AlarmKit backup timer scheduling/canceling APIs for completion-gated native alarm flows.

### 🐛 Bug fixes

- Replace fresh iOS retry alarm UUIDs with a cancel-before-replace deterministic backup id for `rescheduleImmediate`.

### 💡 Others

## 0.1.5

### 🎉 New features

- Add iOS `alertActionMode: 'openMissionOnly'` to prefer AlarmKit's secondary-only alert presentation where supported.
- Expand `getNativeAlarmDebugStateAsync()` with AlarmKit alert/button configuration details.

## 0.1.4

### 🐛 Bug fixes

- Fix iOS `rescheduleImmediate` retry alarms by generating valid UUID retry alarm ids.
- Move iOS retry scheduling far enough ahead to target the next available minute.

## 0.1.3

### 🎉 New features

- Add `openApp` and `rescheduleImmediate` iOS stop intent behaviors.
- Add `completeNativeAlarmAsync()` and `clearBypassAsync()` for completion-gated native stop retry flows.

## 0.1.2

### 🎉 New features

- Add built-in iOS AlarmKit App Intents for native stop and secondary alarm actions.
- Add pending alarm action APIs and best-effort foreground action/state listeners.

## 0.1.1

### 🎉 New features

- Add iOS AlarmKit metadata, presentation options, and `getCurrentAlarmContextAsync()` for app-resolved alarm routing.

## 0.1.0

### 🎉 New features

- Add Android alarm scheduling, Android Clock intents, iOS AlarmKit bridge, TypeScript API, config plugin, and example app wiring.
