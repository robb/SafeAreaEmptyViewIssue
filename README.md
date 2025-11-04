# SafeAreaEmptyViewIssue

`safeAreaInset(edge: .bottom) { EmptyView() }` expands the safe area when it should do nothing.

```swift
HStack {
  GeometryReader { geometry in
    Text(geometry.safeAreaInsets.bottom, format: .number.precision(.fractionLength(2)))
  }
  .safeAreaInset(edge: .bottom) {
    // This does not extend the safe area
    if false {
      EmptyView()
    }
  }

  GeometryReader { geometry in
    Text(geometry.safeAreaInsets.bottom, format: .number.precision(.fractionLength(2)))
  }
  .safeAreaInset(edge: .bottom) {
    // This expands the safe area to the maximum size
    EmptyView()
  }
}
```

![](img/ContentView.png)

FB20916185 (safeAreaInset with EmptyView should not affect safe area)
