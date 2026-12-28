# Verification: Full-Screen Hidden Menu Bar Clock Hit Test Guard (#677)

## Scope
Verified that `SystemMenuBarClock.isInMenuBar` and `SystemMenuBarClock.isNearClockStrip` delegate bar-height computation to `ScreenGeometry.menuBarHeight(defaultThickness:isMenuBarAutoHidden:)` with `ScreenGeometry.isSystemMenuBarAutoHidden()`. When a full-screen window hides the menu bar (`visibleFrame.maxY == frame.maxY` with `isMenuBarAutoHidden == false`), the bar height is `0`, so clicks in the top strip of a full-screen app (such as Chrome's "+" tab-strip button) return `false`, do not query `AXExtrasMenuBar`, and do not replay synthetic `CGEvent` clicks. Normal visible menu bars and auto-hidden non-full-screen menu bars continue to match.

## Build and Unit Tests (Both Schemes)
Command:
```sh
bash scripts/test.sh --unit-only
```
Exit: 0
Output:
```text
selection: --unit-only: HiddenBarTests (no app host)   (parallel testing: YES, schemes: both, parallel)
scheme                    build_s   test_s  total_s  passed  failed  result
Hidden Bar                   22.6     19.3     41.9     667       0  ok
Hidden Bar App Store         25.9     18.1     44.0     675       0  ok
wall clock                                     44.4
```
Verdict: GREEN

## Targeted Regression Tests
Command:
```sh
xcodebuild test -project "Hidden Bar.xcodeproj" -scheme "Hidden Bar" -configuration Debug-Direct -testLanguage en -testRegion US CODE_SIGNING_ALLOWED=NO COMPILER_INDEX_STORE_ENABLE=NO -only-testing:HiddenBarTests/ClockClickReplayTests
```
Exit: 0
Output:
```text
Test suite 'ClockClickReplayTests' started
Test case 'ClockClickReplayTests.testFullScreenHiddenMenuBarRejectsClockHitTest()' passed
** TEST SUCCEEDED **
```
Verdict: GREEN

## Negative Control
Mutation: replaced `screen.menuBarHeight(defaultThickness: defaultThickness, isMenuBarAutoHidden: isMenuBarAutoHidden)` in `SystemMenuBarClock.isInMenuBar` with `screen.menuBarHeightFloor(defaultThickness: defaultThickness)` (restoring the pre-fix unconditional `NSStatusBar.system.thickness` fallback), then ran `ClockClickReplayTests/testFullScreenHiddenMenuBarRejectsClockHitTest` as a negative control.

Command:
```sh
xcodebuild test -project "Hidden Bar.xcodeproj" -scheme "Hidden Bar" -configuration Debug-Direct -testLanguage en -testRegion US CODE_SIGNING_ALLOWED=NO COMPILER_INDEX_STORE_ENABLE=NO -only-testing:HiddenBarTests/ClockClickReplayTests/testFullScreenHiddenMenuBarRejectsClockHitTest
```
Exit: 65
Output:
```text
Test case 'ClockClickReplayTests.testFullScreenHiddenMenuBarRejectsClockHitTest()' failed
** TEST FAILED **
```
Verdict: RED

## Restored
Reverted the negative control mutation and re-ran `ClockClickReplayTests` and `scripts/test.sh --unit-only` (Exit: 0, Verdict: GREEN).
