Force unwrapping is not suggested but if you decide to use it is highly recommended to leave a comment in why you decide to do it or even better you can create custom operators like this...

``` Swift
infix operator !! // !! operator

func !!<T>(wrapped: T?, failureText: @autoclosure () -> String) -> T {
    if let x = wrapped { return x }`
    fatalError(failureText())`
}

let s = "foo"`
let i = Int(s) !! "Expecting integer, got \(s)"
``` 

Still choosing to crash even on release builds can be a bold move, often we might prefer to assert during debug and test builds, but in production we may provide a default value - perhaps zero or an empty array. Enter the interrobang operator, !?. We define this operator to assert on failed unwraps and also substitute a default value when the assertion doesn't trigger in release mode...

``` Swift
infix operator !?

func !?<T: ExpressibleByIntegerLiteral>(wrapped: T?, failureText: @autoclosure () -> String) -> T {
    assert(wrapped != nil, failureText())
    return wrapped ?? 0
}

/// Now the following will assert while debugging but print 0 in release:
let a = "20"
let b = Int(a) !? "Expecting integer, got \(a)"
``` 
Overloading for other literal convertible protocols enables a broad coverage of types that can be defaulted, you can use the same logic for array and strings for example by changing the protocol conformance of the generic type for _ExpressibleByArrayLiteral_ or _ExpressibleByStringLiteral_ and also changing the return value for something like [] or "".

Preferred: Avoid force unwrapping in production code.

**Implicitly Unwrapped Optionals**

You will often see variable marked as ! such as UIView! however this are still optionals that are automatically force unwrapped when you use them, we know that force unwrapping a value is dangerous so why Implicitly unwrapped optional are even an option? the sole reason is to make interoperability with Objective-C and C easier this is mostly because you are calling Objective-C code that hasn't been audited for nullability.

_**Preferred: Because Implicit Unwrapped Optionals can be nil they should be treated still as optionals, you can still use most of the unwrap techniques like optional-chaining, nil-coalescing, if let, map. **_

``` Swift
var s: String! = "Hello"
s?.isEmpty // Optional(false)
if let s = s { print(s) }
s = nil
s ?? "Goodbye" // Goodbye
``` 
**Protocol Conformance**

Preferred: In particular, when adding protocol conformance to a model, prefer adding a separate extension for the protocol methods. This keeps the related methods grouped together with the protocol and can simplify instructions to add a protocol to a class with its associated methods.

``` Swift
class MyViewController: UIViewController {
  // class stuff here
}

// MARK: - UITableViewDataSource
extension MyViewController: UITableViewDataSource {
  // table view data source methods
}

// MARK: - UIScrollViewDelegate
extension MyViewController: UIScrollViewDelegate {
  // scroll view delegate methods
}
``` 
**Performance and Efficiency**

## Minimal Imports

_**Preferred: Keep imports minimal. For example, don't import UIKit when importing Foundation will suffice.**_

## Improving Build time

///Reference https://developer.apple.com/videos/play/wwdc2018/408/

### Type Inference

Use Explicit types for complex properties

Preferred:

``` Swift
struct ContrivedExample {
 var bigNumber: Double = [4, 3, 2].reduce(1) { /// declaring the type in a property is also good practice
    soFar, next in
    pow(next, soFar)
  }
}
``` 
### Limiting your Objective-C/Swift Interface

Use private when possible

Preferred:

``` Swift
class MainViewController: UIViewController {
  @IBOutlet private var statusField: UITextField!
}

@objc private func keyboardWillShow(_: Notification) {
  // Important keyboard setup code here
}
``` 








