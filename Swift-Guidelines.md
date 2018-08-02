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

