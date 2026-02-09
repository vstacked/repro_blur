# React Native Blur Issue Reproduction

This repository demonstrates a crash issue when using `@sbaiahmed1/react-native-blur` in a horizontal FlatList on Android.

## Related Issue

This repo was created to reproduce the bug reported in:
**[sbaiahmed1/react-native-blur#87](https://github.com/sbaiahmed1/react-native-blur/issues/87)**

## Bug Description

The app crashes with a `NullPointerException` when scrolling a horizontal FlatList containing BlurView components on Android. The crash occurs in the native blur library when attempting to call `canvas.restoreToCount()` on a null canvas object.

### Crash Log
```
java.lang.NullPointerException: Attempt to invoke virtual method 'void android.graphics.Canvas.restoreToCount(int)' on a null object reference
    at com.qmdeve.blurview.base.BaseBlurViewGroup.performBlurSync(BaseBlurViewGroup.java:384)
    at com.qmdeve.blurview.base.BaseBlurViewGroup$1.onPreDraw(BaseBlurViewGroup.java:410)
    at android.view.ViewTreeObserver.dispatchOnPreDraw(ViewTreeObserver.java:1229)
    ...
```

## Environment

- **React Native:** 0.77.3 (New Architecture enabled)
- **Library:** `@sbaiahmed1/react-native-blur`
- **Platform:** Android only (iOS works fine)
- **Tested on:** Real device - Android 14 (API 34)
- **Reproducibility:** 100% - crashes every time when scrolling

## Steps to Reproduce

1. Clone this repository:
```bash
   git clone https://github.com/vstacked/repro_blur.git
   cd repro_blur
```

2. Install dependencies:
```bash
   npm install
```

3. Run on Android:
```bash
   npx react-native run-android
```

4. **Trigger the crash:**
   - Simply scroll the horizontal FlatList back and forth
   - App will immediately crash (force close)

## Expected Behavior

The BlurView should render smoothly inside FlatList items without crashing during scroll, similar to how it works on iOS.

## Actual Behavior

The app crashes immediately when scrolling the horizontal FlatList containing BlurView components.

## License

MIT
