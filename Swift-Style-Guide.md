WellPledge Swift Coding Standards
=====
Based heavily on Vokal's coding standards, found [here](https://engineering.vokal.io/iOS/Swift.md.html).
##Using Swift
* These standards apply to Swift 2.0 and later. 
* Favor readability and clarity above fewer keystrokes.

##Table of Contents
- [When In Doubt](#when-in-doubt)
- [Native Swift Types](#native-swift-types)
- [Class Prefixes](#class-prefixes)
- [Optionals](#optionals)
- [Operator Overloading + Custom Operators](#operator-overloading--custom-operators)
- [Error Handling](#error-handling)
- [Usage of self](#usage-of-self)
- [Let vs. Var](#let-vs-var)
- [Access Control](#access-control)
- [Spacing](#spacing)
- [Closures](#closures)
- [Protocols](#protocols)
- [Arrays and Dictionaries](#arrays-and-dictionaries)
- [Constants](#constants)
- [Function Parameters](#function-parameters)
- [Semicolons](#semicolons)
- [Declaring Variables](#declaring-variables)
- [Typealiases](#typealiases)
- [Flow Control](#flow-control)
- [Switch Statements](#switch-statements)
- [Use Implicit Getters](#use-implicit-getters)
- [Loops](#loops)
- [Default Initializers](#default-initializers)
- [Tuples](#tuples)

##When In Doubt
If questions aren't addressed here refer to the style guides of [Github](https://github.com/github/swift-style-guide), [raywenderlich.com](https://github.com/raywenderlich/swift-style-guide), and [Apple](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/index.html#//apple_ref/doc/uid/TP40014097-CH3-ID0). If there are inconsistencies, our own standards take precedence.

## Native Swift Types
* **Use Swift types whenever possible** (`Array`, `Dictionary`, `Set`, `String`, etc.) as opposed to the `NS*` types from Objective-C.
* Many Objective-C types can be automatically converted to Swift types and vice versa.  See [Working With Cocoa Data Types](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/BuildingCocoaApps/WorkingWithCocoaDataTypes.html#//apple_ref/doc/uid/TP40014216-CH6-ID61) for more details.

    **Incorrect**
    ```swift
    let pageLabelText = NSString(format: "%@/%@", currentPage, pageCount)
    ```

    **Correct**
    ```swift
    let pageLabelText = "\(currentPage)/\(pageCount)"
    let alsoPageLabelText = currentPage + "/" + pageCount
    ```

### Swift Collection Types
* Avoid making `NSArray`, `NSDictionary`, and `NSSet` properties and variables whenever necessary.
* If you need to use a specific method only found on a Foundation collection, cast your Swift type in order to use that method.  

    **Incorrect**
    ```swift
    var arrayOfJSONObjects: NSArray = NSArray()
    ...
    let names: AnyObject? = arrayOfJSONObjects.valueForKeyPath("name")
    ```

    **Correct**
    ```swift
    var arrayOfJSONObjects = [[String: AnyObject]]()
    ...
    let names: AnyObject? = (arrayOfJSONObjects as NSArray).valueForKeyPath("name")
    ```

* Consider if there is a Swiftier way to do what you're trying to do:

   **Swiftier Correct**
    ```swift
    var arrayOfJSONObjects = [[String: AnyObject]]()
    ...
    let names: [String] = arrayOfJSONObjects.flatMap { object in
        return object["name"] as? String
    }
    ```

## Class Prefixes
* Swift types are automatically namespaced by the module that contains them and you should not add a class prefix. If two names from different modules collide you can disambiguate by prefixing the type name with the module name.

```swift
// SomeModule.swift
public class UsefulClass {
    public class func helloWorld() {
        print("helloWorld from SomeModule")
    }
}

// MyApp.Swift
class UsefulClass {
    class func helloWorld() {
        print("helloWorld from MyApp")
    }   
}

import SomeModule

let appClass = UsefulClass.helloWorld()
let moduleClass = SomeModule.UsefulClass.helloWorld()
```
Source: [RW - Swift Style Guide](https://github.com/raywenderlich/swift-style-guide/blob/master/README.markdown#class-prefixes)

* Prefixes are still necessary on extension methods of classes not in the current module
```swift
extension UIColor {
    static func use_primaryColor() -> UIColor {
        return UIColor(
            red: 100.0 / 255.0,
            green: 100.0 / 255.0,
            blue: 100.0 / 255.0,
            alpha: 1.0
        )
    }
}
```
Note: Unlike Obj-C, the Swift compiler will complain about duplicate method names.

##Optionals

### Force Unwrapping
* **Avoid force unwrapping optionals** by using `!` or `as!` as this will cause your app to crash if the value you are trying to use is `nil`. Safely unwrap the optional first by using things like `guard let`, `if let`, `guard let as?`, `if let as?`, and optional chaining. A rare reason to force-unwrap would be if you have a value you expect to never be `nil` and you want your app to crash if the value actually is `nil` due to some implementation mistake. An example of this would be an `@IBOutlet` that accidentally gets disconnected. However, this should be considered an edge-case and it would be worth rethinking if your own code could be refactored to not use force-unwrapping.

    **Incorrect unwrap**
    ```swift
    // NSURL init(string:) is a failable initializer and will crash at runtime with a force unwrap if initialization fails!
    let url = NSURL(string: "http://www.example.com/")!

    UIApplication.sharedApplication().openURL(url)
    ```

    **Correct unwrap**
    ```swift
    guard let url = NSURL(string: "http://www.example.com/") else {
        return
    }

    UIApplication.sharedApplication().openURL(url)
    ```

    **Incorrect downcast**
    ```swift
    // segue.destinationViewController is declared to be of type UIViewController, so forcing a downcast to type
    // DetailViewController here will crash if the type is not DetailViewController at runtime!
    let detailViewController = segue.destinationViewController as! DetailViewController
    detailViewController.person = person
    ```

    **Correct downcast**
    ```swift
    guard let detailViewController = segue.destinationViewController as? DetailViewController else {
        return
    }

    detailViewController.person = person
    ```

    **Incorrect optional chaining**
    ```swift
    // delegate is an optional so force unwrapping here will crash if delegate is actually nil at runtime!
    delegate!.didSelectItem(item)
    ```

    **Correct optional chaining**
    ```swift
    delegate?.didSelectItem(item)
    ```

### `if let` Pyramid of Doom
* Use multiple optional binding in an `if let` statement where possible to avoid the [pyramid of doom](https://en.wikipedia.org/wiki/Pyramid_of_doom_(programming)):

    **Incorrect**
    ```swift
    if let id = jsonObject[Constants.id] as? Int {
        if let firstName = jsonObject[Constants.firstName] as? String {
            if let lastName = jsonObject[Constants.lastName] as? String {
                if let initials = jsonObject[Constants.initials] as? String {
                    // Deep nesting
                    let user = User(id: id, firstName: name, lastName: lastName, initials: initials)
                    // ...
                }
            }
        }
    }
    ```

    **Correct**
    ```swift
    if let 
        id = jsonObject[Constants.Id] as? Int,
        firstName = jsonObject[Constants.firstName] as? String,
        lastName = jsonObject[Constants.lastName] as? String,
        initials = jsonObject[Constants.initials] as? String {
            // Flat
            let user = User(id: id, name: name, initials: initials)
            // ...
    }
    ```
* If there are multiple unwrapped variables created, put each on its own line for readability (as in the example above).

### `guard let` vs. `if let`
* Use `guard let` over `if let` where possible. This improves readability by [focusing on the happy-path](http://natashatherobot.com/swift-guard-better-than-if/) and can also reduce nesting by keeping your code flatter:

    **Incorrect**
    ```swift
    func openURLWithString(urlString: String) {
        if let url = NSURL(string: urlString) {
            // Nested
            UIApplication.sharedApplication().openURL(url)
        }
    }
    ```

    **Correct**
    ```swift
    func openURLWithString(urlString: String) {
        guard let url = NSURL(string: urlString) else {
            return
        }
        // Flat
        UIApplication.sharedApplication().openURL(url)
    }
    ```

* Since `guard let` needs to exit the current scope upon failure, `if let` is better suited for situations where you still need to move forward after failing to unwrap an optional:

    ```swift
    if let anImage = UIImage(named: ImageNames.background) {
        imageView.image = anImage
    }

    // Do more configuration
    // ...
    ```

### Unwrapping Multiple Optionals

* When using `guard`, `if`, or `while` to unwrap multiple optionals, each constant and/or variable should be broken up onto its own line, and followed by a `,` except for the last line, which should be followed by `else {` for `guard`, or `{` for `if` and `while`.

    **Incorrect**
    ```swift
    if let constantOne = valueOne,
        let constantTwo = valueTwo,
        let constantThree = valueThree {
            // Code
    }

    guard let constantOne = valueOne,
        constantTwo = valueTwo,
        constantThree = valueThree 
        else {
            return
    }

    if let
        constantOne = valueOne,
        constantTwo = valueTwo,
        constantThree = valueThree 
        {
            // Code
    }

    guard let constantOne = valueOne, constantTwo = valueTwo, constantThree = valueThree else {
        return
    }

    if let constantOne = valueOne, let constantTwo = valueTwo, let constantThree = valueThree {
        // Code
    }
    ```

    **Correct**
    ```swift
    guard let
        constantOne = valueOne,
        constantTwo = valueTwo,
        constantThree = valueThree else {
            return
    }

    if let
        constantOne = valueOne,
        constantTwo = valueTwo,
        constantThree = valueThree {
            // Code
    }
    ```

* When unwrapping multiple optionals with a mix of `let`s and `var`s, avoid mixing the two. Group them together by making a line-break after `guard`, `if`, or `while`, specify `let` or `var` on its own line, and list the constants and variables on their own lines.

    ***Incorrect***
    ```swift
    guard let
        constantOne = valueOne,
        var variableOne = valueTwo,
        let constantTwo = valueThree else {
            return
    }

    if let constantOne = valueOne,
        var variableOne = valueTwo,
        variableTwo = valueThree,
        variableThree = valueFour,
        let constantTwo = valueFive {
            // Code
    }
    ```
    ***Correct***
    ```swift
    guard 
        let
        constantOne = valueOne,
        constantTwo = valueTwo,
        constantThree = valueThree,
        var
        variableOne = valueFour,
        variableTwo = valueFive,
        variableThree = valueSix else {
            return
    }

    if
        let
        constantOne = valueOne,
        constantTwo = valueTwo,
        constantThree = valueThree,
        var
        variableOne = valueFour,
        variableTwo = valueFive,
        variableThree = valueSix {
            // Code
    }
    ```


## Operator Overloading + Custom Operators
* The use of operator overloading and custom operators is **strongly discouraged** as this can hurt readability and potentially create a significant amount of confusion for other developers on a shared project. There are cases that it would be necessary (ex. overloading `==` to conform to `Equatable`). When writing a custom operator or overloading an existing one, the operator function should call another **explicitly named** function that performs that actual work. For more guidance on best practices on this matter, view the guidelines at the bottom of this [NSHipster article](http://nshipster.com/swift-operators/#guidelines-for-swift-operators).

## Error Handling

### Forced-try Expression
* **Avoid using the forced-try expression** `try!` as a way to ignore errors from throwing methods as this will crash your app if the error actually gets thrown. Safely handle errors using a `do` statement along with `try` and `catch`. A rare reason to use the forced-try expression is similar to force unwrapping optionals; you actually want the app to crash (ideally during debugging before the app ships) to indicate an implementation error. An example of this would be loading a bundle resource that should always be there unless you forgot to include it or rename it.

    **Incorrect**
    ```swift
    // This will crash at runtime if there is an error parsing the JSON data!
    let json = try! NSJSONSerialization.JSONObjectWithData(data, options: .AllowFragments)
    print(json)
    ```

    **Correct**
    ```swift
    do {
        let json = try NSJSONSerialization.JSONObjectWithData(data, options: .AllowFragments)
        print(json)
    } catch {
        print(error)
    }
    ```

## Usage of `self`
* Avoid the usage of `self` whenever possible. If `self` is required (like in the case of closures), be on the lookout for retain cycles.

## Let vs. Var
* Whenever possible use `let` instead of `var`.
* Properties of an object or struct that shouldn't change over its lifetime should be declared `let`.  
* If the value of the property isn't known until creation, it can still be declared `let`: [assigning constant properties during initialization](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/Initialization.html#//apple_ref/doc/uid/TP40014097-CH18-ID212).

## Access Control
* Prefer `private` properties and methods whenever possible to encapsulate and limit access to internal object state.

## Spacing
* Curly braces should open on the same line as the statement and close on a new line.
* `else` statements should be on the same line as the closing brace of the previous `if` block.
* When specifying the type of an identifier, always put the colon immediately after the identifier, followed by a space and then the type name.

    **Incorrect**
    ```swift
    class SomeClass : SomeSuperClass 
    {
        private let someString:String

        func someFunction(someParam :Int) 
        {
            if someParam > 10 { ... } 

            else {
                ...
            } } }
    ```

    **Correct**
    ```swift
    class SomeClass: SomeSuperClass {
        private let someString: String

        func someFunction(someParam: Int) {
            if someParam > 10 {
                ...
            } else {
                ...
            }
        }
    }
    ```

## Closures

### Shorthand Argument Syntax

* Only use shorthand argument syntax for simple one-line closure implementations:
```swift
let doubled = [2, 3, 4].map { $0 * 2 } // [4, 6, 8]
```

* For all other cases, explicitly define the argument(s):
```swift
let names = ["George Washington", "Martha Washington", "Abe Lincoln"]
let emails = names.map { fullname in
    let dottedName = fullname.stringByReplacingOccurrencesOfString(" ", withString: ".")
    return dottedName.lowercaseString + "@whitehouse.gov"
}
```
* NOTE: Whether the argument list to a closure is directly after the opening `{` or on the next line is up to individual preference. However, it should be consistent throughout a project. In the code standards, we're leaving it on the same line to conserve space.

### Trailing Closure Syntax

* Use trailing closure syntax when the only or last argument to a function or method is a closure.

    ```swift
    //a function that has a completion closure/block
    func registerUser(user: User, completion: (Result) -> Void)
    ```

    **Correct**
    ```swift
    UserAPI.registerUser(user) { result in
        if result.success {
            ...
        }
    }
    ```

    **Incorrect**
    ```swift
    UserAPI.registerUser(user, completion:{ result in
        if result.success {
            ...
        }
    })

    ```

* Omit the empty parens `()` when the only argument is a closure.

    **Correct**
    ```swift
    let doubled = [2, 3, 4].map { $0 * 2 }
    ```

    **Incorrect**
    ```swift
    let doubled = [2, 3, 4].map() { $0 * 2 }
    ```

### Capture lists

* Use capture lists to [resolve strong reference cycles in closures](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/AutomaticReferenceCounting.html#//apple_ref/doc/uid/TP40014097-CH20-ID57):

    ```swift
    UserAPI.registerUser(user) { [weak self] result in
        if result.success {
            self?.doSomethingWithResult(result)
        }
    }
    ```

### Simplify Xcode's Autocompletion Suggestions
* Xcode will try to be helpful when autocompleting closures for you by giving you the *full* type signature of the closure (input type(s) and return type). Simplify that information so that it's easier to read.  
* Remove return types of `Void` and parentheses around single input parameters.  This is especialy relevant if the closure takes no input and returns no output.

    **What Xcode Autocompletion Suggests**
    ```swift
    UIView.animateWithDuration(0.5) { () -> Void in
        ...
    }

    UIView.animateWithDuration(0.5, animations: { () -> Void in
            ...   
        }) { (complete) -> Void in
            ...
    }
    ```

    **Simplified With Type Inference**
    ```swift
    UIView.animateWithDuration(0.5) {
        //no need to specify type information for a no input, no output closure
    }

    //note the formatting of this example is further changed from the suggestion for better readability
    UIView.animateWithDuration(0.5,
        animations: {
            ...    
        },
        completion: { complete in
            //the return type is inferred to be `Void` and `complete` does not need parens
        }
    )
    ```

## Protocols

### Protocol Conformance
* When adding protocol conformance to a type, use a separate extension for the protocol methods. This keeps the related methods grouped together with the protocol and can simplify instructions to add a protocol to a type with its associated methods.
* Use a `// MARK: - SomeDelegate` comment to keep things well organized.

    **Incorrect**
    ```swift
    class MyViewcontroller: UIViewController, UITableViewDataSource, UIScrollViewDelegate {
      // All methods
    }
    ```

    **Correct**
    ```swift
    class MyViewcontroller: UIViewController {
      ...
    }

    // MARK: - UITableViewDataSource

    extension MyViewcontroller: UITableViewDataSource {
      // Table view data source methods
    }

    // MARK: - UIScrollViewDelegate

    extension MyViewcontroller: UIScrollViewDelegate {
      // Scroll view delegate methods
    }
    ```

### Delegate Protocols
* Delegate protocols should be limited to classes only by adding `class` to the protocol's inheritance list (as discussed in [Class-Only Protocols](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/Protocols.html#//apple_ref/doc/uid/TP40014097-CH25-ID281))
* If your protocol should have [optional methods](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/Protocols.html#//apple_ref/doc/uid/TP40014097-CH25-ID284), it must be declared with the `@objc` attribute.
* Protocol definitions should be declared near the class that uses the delegate, not the class that implements the delegate methods.
* If more than one class uses the same protocol, it should be declared in its own file.
* Delegate variables should be `weak` optional `var`s to avoid retain cycles.

    ```swift
    //SomeTableCell.swift

    protocol SomeTableCellDelegate: class {
        func cellButtonWasTapped(cell: SomeTableCell)
    }

    class SomeTableCell: UITableViewCell {
        weak var delegate: SomeTableCellDelegate?
        // ...
    }
    ```

    ```swift
    //SomeTableViewController.swift

    class SomeTableViewController: UITableViewController {
        // ...
    }

    // MARK: - SomeTableCellDelegate

    extension SomeTableViewController: SomeTableCellDelegate {
        func cellButtonWasTapped(cell: SomeTableCell) {
            // Implementation of cellbuttonwasTapped method
        }
    }
    ```

## Arrays and Dictionaries
###Type Shorthand Syntax
* Use square bracket shorthand type syntax for Array and Dictionary as recommended by Apple in [Array Type Shorthand Syntax](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/CollectionTypes.html#//apple_ref/doc/uid/TP40014097-CH8-ID107): 

    **Incorrect**
    ```swift
    let users: Array<String>
    let usersByName: Dictionary<String, User>
    ```

    **Correct**
    ```swift
    let users: [String]
    let usersByName: [String: User]
    ```

### Trailing Comma
* For array and dictionary literals, unless the literal is very short, it should be split into multiple lines, with the opening symbols on their own line, each item or key-value pair on its own line, and the closing symbol on its own line.  The last item or key-value pair should have a trailing comma to facilitate future insertion/editing.  Xcode will handle alignment sanely.

    **Correct**        
    ```swift
    let anArray = [
        object1,
        object2,
        object3,
    ]

    let aDictionary = [
        "key1": value1,
        "key2": value2,
    ]
    ```

    **Incorrect**        
    ```swift
    let anArray = [
        object1,
        object2,
        object3 //no trailing comma
    ]

    let aDictionary = ["key1": value1, "key2": value2] //how can you even read that?!
    ```

## Constants
* Define constants for unchanging pieces of data in the code. Some examples are `CGFloat` constants for cell heights, string constants for cell identifiers, key names (for KVC and dictionaries), or segue identifiers.
* Where possible, keep constants private to the file they are related to.
* File-level constants should be declared with `private let`.
* File-level constants should be capital camel-cased to indicate that they are named constants instead of properties.
* Prefer declaring constants outside the scope of a class to give them static storage.
* If the constant will be used outside of one file, `private` should be omitted.
* If the constant will be used outside of the module, it should be declared `public` (mostly useful for Pods or shared libraries).
* If the constant is declared within a class or struct, it should be declared `static` to avoid declaring one constant per instance.

    ```swift
    //SomeTableCell.swift

    //not declared private since it is used in another file
    let SomeTableCellIdentifier = "SomeTableCell"

    class SomeTableCell: UITableViewCell {
        ...
    }
    ```
    
    ```swift
    //ATableViewController.swift

    //declared private since it isn't used outside this file
    private let RowHeight: CGFloat = 150.0

    class ATableViewController: UITableViewController {

        ...

        private func configureTableView() {
            tableView.rowHeight = RowHeight
        }

        func tableView(tableView: UITableView, cellForRowAtIndexPath indexPath: NSIndexPath) -> UITableViewCell {
            return tableView.dequeueReusableCellWithIdentifier(SomeTableCellIdentifier, forIndexPath: indexPath)
        }
    }
    ```

### Constants Files

* When creating a shared constants file (ex. *Constants.swift*), use `struct`s to group related constants together. The name of the `struct` should be singular, and each field should be written using camelCase.
* Be wary of large constants files as they can become unmanageable over time. Refactor related parts of the main constants file into separate files for that situation.

    ```swift
    struct SegueIdentifier {
        static let onboarding = "OnboardingSegue"
        static let login = "LoginSegue"
        static let logout = "LogoutSegue"
    }

    struct StoryboardIdentifier {
        static let main = "Main"
        static let onboarding = "Onboarding"
        static let settings = "Settings"
    }

    print(SegueIdentifier.login) // "LoginSegue"
    ```

* Where appropriate, constants can also be grouped using an `enum` with a `rawValue` type that is relevant to the type you need to work with. An `enum` with a `rawValue` of type `String` will [implicitly assign](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/Enumerations.html#//apple_ref/doc/uid/TP40014097-CH12-ID149) its `rawValue` from the name of the case if nothing is already explicitly defined for the `rawValue`. This can be useful when all the names of the cases match with the value of the constant. Be aware that if you use an `enum` for constants, you need to explicitly use `rawValue` every time you need to access the value of the constant:

    ```swift
    enum HTTPMethods: String {
        case GET
        case PUT
        case POST
        case PATCH
        case DELETE

        // Explicitly defined rawValue
        case OptionsMethod = "OPTIONS"
        // ...
    }

    print(HTTPMethods.OptionsMethod.rawValue) // "OPTIONS"
    print(HTTPMethods.POST.rawValue) // "POST"

    guard let url = NSURL(string: "http://www.example.com") else {
        return
    }

    let mutableURLRequest = NSMutableURLRequest(URL: url)
    mutableURLRequest.HTTPMethod = HTTPMethods.POST.rawValue
    print(mutableURLRequest.HTTPMethod) // "POST"
    ```

## Function Parameters
* Name functions with parameters so that it is clear what the first parameter is.
    * If that is not possible, provide an explicit label for the first parameter.
* Avoid using the underscore character to prevent explicit external parameter names.

    **Incorrect**
    ```swift
    class Person {
        init(_ firstName: String, _ lastName: String) { 
            // No external parameter names when called: Person("Some", "Guy")
        }

        func set(name: String) { 
            // It's not clear what the parameter is: set("Mr Bill")
        }

        func setSomething(firstName: String, lastName: String) {
            // The method name has nothing to do with the parameters: setSomething("John", lastName: "Smith")
        }
    }
    ```

    **Correct**
    ```swift
    class Person {
        init(firstName: String, lastName: String) { 
            // Called as Person(firstName: "...", lastName: "...")
        }

        func setName(name: String) { 
            // Called as setName("...")
        }

        func setName(first firstName: String, last lastName: String) { 
            // Called as setName(first: "...", last: "...")
        }
    }
    ```

##Semicolons
* Forget them. They're dead to us.
* Don't you dare put multiple statements on one line.

##Declaring Variables
* When declaring variables you should be verbose, but not too verbose.
* Avoid repeating type information. Once should be enough.
* Make the name descriptive.

    **Incorrect**
    ```swift
    var someDictionary: Dictionary = [String: String]() //Dictionary is redundant
    var somePoint: CGPoint = CGPoint(x:100, y: 200) //CGPoint is repeated
    var b = Bool(false) //b is not a descriptive name
    ```

    **Correct**
    ```swift
    var someArray = [String]()
    var someArray: [String] = []
    var someDictionary = [String: Int]()
    var someDictionary: [String : Int] = [:]
    var countOfCats: UInt32 = 12
    var isMadeOfCheese = false
    var somePoint = CGPoint(x:100, y: 200)
    ```

##Typealiases
* Create `typealias`es to give semantic meaning to commonly used datatypes and closures.
* `typealias` is equivalent to `typedef` in C and should be used for making names for types.

    ```swift
    typealias IndexRange = Range<Int>

    typealias JSONObject = [String: AnyObject]

    typealias APICompletion = (jsonResult: [JSONObject]?, error: NSError?) -> Void

    typealias BasicBlock = () -> Void
    ```

##Flow Control
* For single conditional statements, do not use parentheses.
* Generally parentheses should go around compound conditional statements for clarity or to make the order of operations explicit.

## Switch Statements
* `break` is not needed between `case` statements (they don't fall through by default)
* Use multiple values on a single `case` where it is appropriate:
    ```swift
    var someCharacter: Character

    ...

    switch someCharacter {
    case "a", "e", "i", "o", "u":
        print("\(someCharacter) is a vowel")
    ...
    }
    ```
* When pattern matching over an enum case with an associated value, use `case .CASENAME(let ...)` rather than `case let ...` syntax for value binding.

    **Incorrect**
    ```swift
    enum AnEnum {
        case Foo
        case Bar(String)
        case Baz
    }

    let anEnumInstanceWithAssociatedValue = AnEnum.Bar("hello")

    switch anEnumInstanceWithAssociatedValue {
        case .Foo: print("Foo")
        // Incorrect
        case let .Bar(barValue): print(barValue) // "hello"
        case .Baz: print("Baz")
    }
    ```

    **Correct**
    ```swift
    enum AnEnum {
        case Foo
        case Bar(String)
        case Baz
    }

    let anEnumInstanceWithAssociatedValue = AnEnum.Bar("hello")

    switch anEnumInstanceWithAssociatedValue {
        case .Foo: print("Foo")
        // Correct
        case .Bar(let barValue): print(barValue) // "hello"
        case .Baz: print("Baz")
    }
    ```

## Use Implicit Getters
* When possible, omit the `get` keyword on read-only, computed properties and read-only subscripts as recommended by Apple under [Read-Only Computed Properties](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/Properties.html#//apple_ref/doc/uid/TP40014097-CH14-ID259):

    **Incorrect** 
    ```swift
    var someProperty: Int {
        get {
            return 4 * someOtherProperty
        }
    }

    subscript(index: Int) -> T {
        get {
            return object[index]
        }
    }
    ```

    **Correct**
    ```swift
    var someProperty: Int {
        return 4 * someOtherProperty
    }

    subscript(index: Int) -> T {
        return object[index]
    }
    ```

## Loops
* Prefer using a `for ... in` loop instead of a traditional `for` loop (avoiding semicolons):

    ```swift
    for index in 0..<count {
        ...
    }
    ```
* Use the `enumerate()` function if you need to loop over a Sequence and use the index:

    **Correct**
    ```swift
    for (index, element) in someArray.enumerate() {
        ...
    }
    ```
    **Incorrect**
    ```swift
    for i = 0; i < someArray.count; i++ {
        let element = someArray[i]
        ...
    }
    ```
* Use `map` when transforming Arrays (`flatMap` for Arrays of Optionals or Arrays of Arrays):
    ```swift
    let array = [1, 2, 3, 4, 5]
    let stringArray = array.map { item in 
        return "item \(item)"
    }

    let optionalArray: [Int?] = [1, nil, 3, 4, nil]
    let nonOptionalArray = optArray.flatMap { nonNilValue in
        return nonNilValue * 2
    }

    let arrayOfArrays = [array, nonOptionalArray]
    let anotherStringArray = arrayOfArrays.flatmap { item in
        return "thing \(item)"
    }
    ```
* If you are not performing a transform, or if there are side effects *do not* use `map`/`flatmap`, use a `for in` loop instead ([tips](http://www.mokacoding.com/blog/when-to-use-map-flatmap-for/)).

* If you have an Array of Arrays and want to loop over all contents, consider a `for in` loop using `flatten()` instead of nested loops:
    ```swift
    let arraysOfNames = [["Moe", "Larry", "Curly"], ["Groucho", "Chico", "Harpo", "Zeppo"]]
    ```
    **Recommended**
    ```swift
    for name in arraysOfNames.flatten() {
        print("\(name) is an old-timey comedian")
    }
    ```
    **Discouraged**
    ```swift
    for names in arraysOfNames {
        for name in names {
            print("\(name) is an old-timey comedian")
        }
    }
    ```
* Avoid the use of `forEach` except for simple one line closures, similar to `makeObjectsPerformSelector:` in Objective-C.


## Default Initializers
* Use [default initializers](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/Initialization.html#//apple_ref/doc/uid/TP40014097-CH18-ID213) where possible.

##Tuples
* The word is pronounced like "tuh-ple"
* Rhymes with "couple" and "supple"
* Name the members of your tuples when creating or decomposing tuples

    ```swift
    let foo = (something: "cats", somethingElse: 909_099)
    let (something, somethingElse) = foo
    ```
