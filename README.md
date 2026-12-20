# NavigationGestureKit

Add full-width swipe-back gestures to a navigation stack or a `WKWebView`.

## Installation

Use Swift 6.1 or later and target iOS 17 or later. In Xcode, add
[NavigationGestureKit](https://github.com/lynns-lab/NavigationGestureKit)
as a Swift package dependency and link the `NavigationGestureKit` product.

The handlers reuse the targets of UIKit's gesture recognizers through
undocumented keys. Check gesture behavior on the OS versions your app supports.

## Usage

### SwiftUI

Apply the modifier inside your navigation stack.

```swift
import SwiftUI
import NavigationGestureKit

struct ContentView: View {
    var body: some View {
        NavigationStack {
            Text("Hello, world!")
                .navigationTitle("Home")
                .navigationBackSwipeHandler()
        }
    }
}
```

### UIKit

Keep the handler alive and configure it once the view controller belongs to
a navigation controller.

```swift
import UIKit
import NavigationGestureKit

class RootViewController: UIViewController {
    private let backSwipe = NavigationBackSwipeHandler()

    override func viewDidLoad() {
        super.viewDidLoad()
        backSwipe.configure(for: self)
    }
}
```

### WebKit

Enable back and forward navigation before installing the gesture. The web
view retains the handler.

```swift
import WebKit
import NavigationGestureKit

@MainActor
func enableBackSwipe(in webView: WKWebView) {
    webView.allowsBackForwardNavigationGestures = true
    webView.addFullWidthBackSwipeGesture()
}
```

## Apps Using

<p float="left">
    <a href="https://apps.apple.com/jp/app/tweetpd/id1671411031"><img src="https://i.imgur.com/AC6eGdx.png" width="65" height="65"></a>
</p>

## License

[MIT](LICENSE)
