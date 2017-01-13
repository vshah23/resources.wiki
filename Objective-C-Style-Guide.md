WellPledge Objective-C Style Guide
=====
Based heavily on Vokal's Objective-C style guide, found [here](https://engineering.vokal.io/iOS/Objective-C.md.html).

##When In Doubt
If something isn't explicitly covered here you should generally refer to the [NYTimes Objective-C Style Guide](https://github.com/NYTimes/objective-c-style-guide). If you can't find a definitive answer there check with your colleagues and codify the answer here.

##AppDelegate Usage
Avoid using the `AppDelegate` class for anything except `AppDelegate`-related activities (launching the app, closing the app, and responding to `UIApplicationDelegate` messages). Utility methods and global variables should *not* be in the `AppDelegate`. Put utility methods in their own classes or categories. Global variables should be extern variables or singletons or *anything* but in the `AppDelegate`.

##Categories
Categories are a fun way to glom methods onto existing classes. To avoid naming collisions always prefix your category methods with a lowercase three letter prefix. You should use the same prefix used throughout your project. For example:
```objective-c
- (UIFont *)rdc_boldFontOfSize:(CGFloat)pointSize
```

Note: This is optional when the category is on a completely internal class since you have control over method names. (If a category method has the same selector as a method in the class, it may not be clear which implementation is called.)
	
##Global Variables
Rather than in the `AppDelegate`, global variables should be defined in a Constants.h/.m class using `FOUNDATION_EXPORT`.

Example `Constants.h`:
```objective-c
FOUNDATION_EXPORT NSString *const XXXBaseURL;
```

Example `Constants.m`:
```objective-c
NSString *const XXXBaseURL = @"http://someapp-staging.herokuapp.com/api/";
```
	
* `FOUNDATION_EXPORT` is used in lieu of `extern` because `FOUNDATION_EXPORT` will compile to a language specific designation, (`extern` in C and `extern "C"` in C++) making it more compatible and safer to use.

* If you're putting `static` in a header (.h) file, you're probably doing it wrong.

When declaring structs or struct types, the opening curly brace should be on the first line of the declaration. The name of the struct should be singular, and each field should be written using camelCase:

```objc

// In the Constants.h file
FOUNDATION_EXPORT const struct XXXCoreDataName {
    __unsafe_unretained NSString *modelName;
    __unsafe_unretained NSString *sqliteFileName;
} XXXCoreDataName;

// In the Constants.m file
const struct XXXCoreDataName XXXCoreDataName = {
    .modelName = @"ExampleAppName",
    .sqliteFileName = @"ExampleAppName.sqlite",
};
```

When implementing private structs while using Objective-Clean, use the `##OBJCLEAN_SKIP##/##OBJCLEAN_ENDSKIP#` macros to silence the compiler:

```objc
static const struct {
    __unsafe_unretained NSString *token;
    __unsafe_unretained NSString *bundleID;
    __unsafe_unretained NSString *certificateType;
    __unsafe_unretained NSString *tokenIdentifier;
//##OBJCLEAN_SKIP## //Otherwise whines about line below method closing brace.
} VOKPushJSONKey = {
//##OBJCLEAN_ENDSKIP##
    .token = @"token",
    .bundleID = @"bundle_identifier",
    .certificateType = @"certificate_type",
    .tokenIdentifier = @"id",
};
```

##Internationalization

Always use `NSLocalizedString` for user-facing strings. Even if your project is never localized the advantages of `NSLocalizedString` outweigh the few extra keystrokes required. NSHipster [provides more background information](http://nshipster.com/nslocalizedstring/).

##Naming Guidelines

* Names should be descriptive and it is best to avoid abbreviations and acronyms. You should be able to read the code out loud, over the phone.

* If an abbreviation or acronym is used, it should be in the form of an accepted name that is generally well-known. (See Apple Documentation)

* Avoid temp variables. Be as descriptive as possible even if the variable does something very simple. If you have to use a non-descriptive variable name, then provide comments that explain what that specific block of code is doing. Especially avoid generic variable names like 'tmp', 'data', 'obj', 'res', etc.

##Interface Builder practices

* Provide objects with *Xcode Specific Labels* to help yourself find them in the future
	- Xcode Specific Labels should be descriptive ("Background ImageView" or "Login Button")

* To speed testing and improve accessibility always provide an accessibility label for objects
	- Very briefly describes the element. For example: Add, Delete, Favorites, or Volume.
	- Does not include the type of the control or view. The type information is included automatically.
	- Begins with a capitalized word. This helps VoiceOver read the label with the appropriate inflection.
	- Does not end with a period. The label is not a sentence and therefore should not end with a period.

##File Names
* Views

        XXXYourViewNameViewController.h

* Sub Views

        XXXYourSubViewNameView.h

* Objects

        XXXYourObject.h

* Custom Table View Cells

        XXXYourCellNameCell.h

##Variables
* Variable names should be written in [camelCase](https://en.wikipedia.org/wiki/CamelCase), with the first word in lower case:
	```objective-c
	NSInteger numberOfThings;
	```

* File-level static variables (not local ones) are the only exception. They should start with a capital letter:
	```objective-c
	static dispatch_queue_t SharedSerialWriteQueue;
	```

* If a variable's scope exceeds a single class it should be treated like a global variable and prefixed with the project's three letter prefix.

* Names should be formed from the 26 upper and lower case English letters (A...Z, a...z) and the 10 digits (0...9). Avoid use of international characters because they may not read well or be understood everywhere.

#### Variable Qualifiers
When it comes to the variable qualifiers [introduced with ARC](https://developer.apple.com/library/ios/releasenotes/objectivec/rn-transitioningtoarc/Introduction/Introduction.html#//apple_ref/doc/uid/TP40011226-CH1-SW4), the qualifier (`__strong`, `__weak`, `__unsafe_unretained`, `__autoreleasing`, `__block`) should be placed between the asterisks and the variable name, e.g., `NSString *__weak text`.

##Blocks
* [How Do I Declare A Block in Objective-C?](http://fuckingblocksyntax.com/)

* Whenever you create a method that takes a block parameter, `typedef` the block for readability and maintainability.

* When `typedef`ing blocks, the type name should include `Block`, `Completion`, or something similar to denote that the type is a block type.

* Be aware of [how blocks capture strong references to objects used in the block](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/WorkingwithBlocks/WorkingwithBlocks.html#//apple_ref/doc/uid/TP40011210-CH8-SW3), [potentially creating retain cycles](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/WorkingwithBlocks/WorkingwithBlocks.html#//apple_ref/doc/uid/TP40011210-CH8-SW16), know how to prevent such retain cycles using weak references, and [how to create temporary strong references from such weak references](http://dhoerl.wordpress.com/2013/04/23/i-finally-figured-out-weakself-and-strongself/).

##Header Styling
* As of Xcode 4.3 Apple [encourages the use of Class Extensions](http://www.friday.com/bbum/2009/09/11/class-extensions-explained/) to more effectively implement private methods and clean up header files.

* Always implement `IBOutlet`s and `IBAction`s in your implementation file.

* If you need access to `IBOutlet`s in a subclass make a `readonly` public property in the header file.

* If you have to use a nondescriptive variable name, keep a very limited scope.

* Designated initialization methods should use [NS_DESIGNATED_INITIALIZER](https://developer.apple.com/library/ios/releasenotes/ObjectiveC/ModernizationObjC/AdoptingModernObjective-C/AdoptingModernObjective-C.html#//apple_ref/doc/uid/TP40014150-CH1-SW8) because [it works better with the future](http://timekl.com/blog/2014/12/09/objective-cs-designated-secret/)

* Know the [difference](http://stackoverflow.com/questions/588866/whats-the-difference-between-the-atomic-and-nonatomic-attributes/589392#589392) between `nonatomic` and `atomic` properties. [Big Nerd Ranch](http://www.informit.com/blogs/blog.aspx?uk=Ask-Big-Nerd-Ranch-Atomic-Properties) found a performance hit in atomic properties because they lock, retain, and autorelease the objects being set. Use the modifier that fits your need.

* Property spacing:
    * Incorrect

		```objective-c
		@property(nonatomic,weak)IBOutlet UITableView *tableView;
		```

    * Correct

		```objective-c
		@property (nonatomic, weak) IBOutlet UITableView *tableView;
		```

* If you have 3 or more arguments break and align at the colons.
    * Incorrect

		```objective-c
		- (void)setUserWithName:(NSString *)name height:(NSNumber *)height weight:(NSNumber *)weight age:(NSNumber *)age;
		```

    * Correct

		```objective-c
		- (void)setUserWithName:(NSString *)name
		                 height:(NSNumber *)height
		                 weight:(NSNumber *)weight
		                    age:(NSNumber *)age;
		```

* In a method name, there should be a space after the `-` or `+` and a space between the variable type and the `*`
    * Incorrect

		```objective-c
		-(NSString*)stringForDate:(NSDate*)date;
		```

    * Correct

		```objective-c
		- (NSString *)stringForDate:(NSDate *)date;
		```

* Create vertical groups to separate IBAction methods and IBOutlet variables (grouped logically)
    * Incorrect

		```objective-c
		@property (weak) IBOutlet UITableView *tableView;
		@property NSArray *tableArray;
		@property (weak) IBOutlet UITableViewCell *tableViewCell;
		
		- (NSString *)stringForDate:(NSDate *)date;
		- (IBAction)pressedDateButton:(id)sender;
		- (NSDate *)dateForString:(NSString *)string;
		```

    * Correct

		```objective-c
		@property (weak) IBOutlet UITableView *tableView;
		@property (weak) IBOutlet UITableViewCell *tableViewCell;
		
		@property NSArray *tableArray;
		
		- (IBAction)pressedDateButton:(id)sender;
		
		- (NSString *)stringForDate:(NSDate *)date;
		- (NSDate *)dateForString:(NSString *)string;
		```

* Break lines after each logical group.

* Provide documentation of public methods, properties, classes, functions and constants.
    * Example for methods

    ```objective-c
    /**
     *  A concise description of the functionality.
     *
     *  @param title     Describe what value should be passed in.
     *  @param message   Left-align param documentation.
     *  @param number    If there is a default value, explain.
     *
     *  @return Describe the return value of the method. 
     */
    - (UILabel *)exampleMethodWithTitle:(NSString *)title
                                message:(NSString *)message
                                 number:(NSNumber *)number;
    ```
    * Block `typedef`s and exported functions should be documented in a similar fashion.

    * Example for others
        * Multi-line

        ```objective-c
        /**
         *  Describe this property. Why is it public?
         *  Are there default values? What about nil?
         */
        @property (nonatomic, strong) NSArray *exampleArray;
        ```
        * Single-line

        ```objective-c
        /// Describe this constant.
        FOUNDATION_EXPORT NSInteger const VOKCoffeeConsumptionMultiplier;
        ```

    * For documentation generation, check out [VVDocumenter](https://github.com/onevcat/VVDocumenter-Xcode).

##Implementation Styling
* `#import` order (alphabetical within each section, blank line between sections)
	* The class's own header
	* Frameworks
	* Libraries/Cocoapods
	* Project Files: Categories
	* Project Files: Controllers
	* Project Files: View Controllers
	* Project Files: Models
	* Project Files: View Objects
	* Project Files: Other

* `IBOutlet` properties should be set in the class extension unless explicitly public

* Group `IBAction` methods together under a `#pragma mark - IBActions`

* Instance variables should only be directly accessed in `init`, `dealloc`, and custom getters/setters. Use dot notation for properties everywhere else. Among other reasons this is because properties send KVO notifications automatically. [Use properties!](http://ashfurrow.com/blog/objc_msgsend-is-not-your-bottleneck/)

* Keep private methods and properties in your implementation file's class extension.
	* Example:

		```objective-c
		#import "FAKEViewController.h"
		
		@interface FAKEViewController ()
		
		@property (copy) NSString *someString;
		@property NSMutableDictionary *someDictionary;
		@property (weak) IBOutlet UILabel *fakeLabel;
		
		- (void)doSomethingWithString:(NSString *)anotherString;
		
		@end
		
		@implementation FAKEViewController
		
		- (IBAction)tappedFakeButton:(id)sender
		{
		    self.fakeLabel.text = self.someString;
		}
		
		- (void)doSomethingWithString:(NSString *)anotherString
		{
		    self.someDictionary[@"someKey"] = anotherString;
		}
		```

##Method Styling
* As of Xcode 4.4 there is no need to synthesize variables. Do not synthesize variables, let Xcode do it for you.

* Use `#pragma mark - [section]` to mark the beginning of each logical group throughout the code. Doing this will make searching through the code for a specific method much simpler.

* For setter methods, lead with the word set. Getter methods are the item being returned, with no prefix. For all other methods lead with a verb, not a noun or adjective.
    * Incorrect

		```objective-c
		- (id) getProfile;
		- (void) makeProfileSuccess: ...
		- (void) userTappedPhoto: ...
		```

    * Correct

		```objective-c
		- (id)profile;
		- (void)setProfileSuccess: ...
		- (void)tappedPhoto: ...
		```

* Method Declaration (Same break rules as the header for the method name. Break after the method name before the open bracket.)
	* One parameter:

		```objective-c
		- (void)setProfile:(NSDictionary *)profile
		{
		    ...
		}
		```

	* 3 or more parameters (aligned at the colons):

		```objective-c
		- (void)setUserProfile:(NSString *)userName
		                   age:(NSString *)userAge
		                height:(NSString *)userHeight
		                weight:(NSString *)userWeight
		{
		    ...
		}
		```

* Method Invocation
	* One parameters

		```objective-c
		[newProfile setProfile:profile];
		```

	* 3 or more parameters (aligned at the colons):

		```objective-c
		[newProfile setUserProfile:userName
		                       age:userAge
		                    height:userHeight];
		```

* Use dot syntax for accessing properties and only for accessing properties

* Use `self.property` instead of directly accessing member variable. This is more maintainable should you need to modify setters and getters in the future. The only exception to this rule is when writing initialization or custom accessor methods.

* Keep initialization logic at the top of the method when possible.

* Use vertical spacing to group similar logic in a method.

* Use Objective-C Literals instead of `[<CLASS NAME> initWith...]` whenever possible. See [Clang Objective-C Literals](http://clang.llvm.org/docs/ObjectiveCLiterals.html).
	* Example:

		```objective-c
		NSString *aString = @"Hello World";
		NSNumber *aNumber = @23;
		NSNumber *aBooleanNumber = @NO;
		NSArray *anArray = @[ object1, object2, object3, ];   // NOTE: Not nil terminated.
		NSDictionary *aDictionary = @{ @"key1": value1, @"key2": value2, };
		```

    For simple literals like `@23`, `@NO`, and `@YES`, "boxing" (using the `@()` construct) is unnecessary.
	* Okay:

		```objective-c
		NSNumber *aBooleanNumber = @(NO);
		```
	
	* Better:

		```objective-c
		NSNumber *aBooleanNumber = @NO;
		```

    For array and dictionary literals, unless the literal is very short, it should be split into multiple lines, with the opening symbols on their own line, each item or key-value pair on its own line, and the closing symbol on its own line.  The last item or key-value pair should have a trailing comma to facilitate future insertion/editing.  Xcode will handle alignment sanely.
	* Example:

		```objective-c
		NSArray *anArray = @[
		                     object1,
		                     object2,
		                     object3,
		                     ];
		
		NSDictionary *aDictionary = @{
		                              @"key1": value1,
		                              @"key2": value2,
		                              };
		```

##Code Styling
* Use Xcode's automatic indention.

* Try to observe a 120 character wrap margin, but prioritize readability over line length

* Break lines only after a punctuator:

		, . ; : { } ( [ = < > ? ! + - * / % ~ ^ | & == != <= >= += -= *= /= %= ^= |= &= << >> || &&

* For complex conditionals in `if` statements, linebreaks should be immediately before `||` and/or `&&`, so that new lines of the conditional start with the `||` or `&&`.  This makes it obvious that the new line must be a continuation of the previous line and not a separate statement.  (Insert parentheses around conditional parts as necessary to satisfy the break-only-after-a-punctuator requirement and make order of operations obvious.)
	* Example:

		```objective-c
		if (self.migrationFailureOptions == VOKMigrationFailureOptionNumberOne
		    || (self.migrationFailureOptions == VOKMigrationFailureOptionNumberTwo
		        && self.isPizzaGreat == YES)
		    || self.migrationFailureOptions == VOKMigrationFailureOptionNumberThree) {
		    CDLog(@"This if statement is complicated");
		    [...]
		}
		```

* Leave a space before conditional parenthesis and the opening brace:
	```objective-c
	if (condition) {
	    [self callSomeFunction];
	}
	```

* Braces should start on the same line:
	```objective-c
	if (condition) {
	    ...
	} else if (condition) {
	    ...
	}
	
	while (condition) {
	    ...
	}
	```

* Arithmetic and assignment operations should be properly spaced:
	```objective-c
	NSInteger total = count + 2;
	```

* Switch statements should be formatted as follows, with one line per case
	```objective-c
	switch (indexPath.section) {
	    case 0:
	        thing = [self objectAtIndex:];
	        break;
	    case 1:
	        [self callSomeFunction];
	        break;
	    default:
	        [self bananasForFree];
	}
	```

##NSNull, NULL, Nil, and nil

Checking if something is nothing can be complicated. Remember that `NSNull` objects are not `nil`. `NSNull` is a class implementing the singleton pattern; `[NSNull null]` returns a singleton instance of that class. It should only be used to represent `nil` objects in collections. Essentially:
```objective-c
NSNull *null = [NSNull null];  // An actual object, not a 0 pointer.
Class Nil = (Class)0;
id nil = (id)0;
void *NULL = (void *)0;
```

When comparing `NULL`, `Nil`, `nil`, and `NSNull` remember the following statements are all `YES`:
```objective-c
[NSNull null] isEqual:[NSNull null]
[NSNull null] == [NSNull null]
[NSNull null] != nil
[NSNull null] != Nil
[NSNull null] != NULL

nil == Nil == NULL
```