## What is TDD?

Test Driven Development (TDD) is a software development methodology in witch _tests_ drive the development of the application. It requieres automated tests to be written before the code they are supposed to validate. It was inspired by Kent Beck in the late 1990s as part of Extreme Programming.

![TDD](https://github.com/galicia-mobi-galiciamobile/galicia-ios/assets/132523106/3689700f-0fc8-4b78-9344-783e3957a904)

## Why use TDD?

1. We get to think of error and edge cases.
2. We save on annoying debugging effort
3. Promotes a culture of technical quality.

## How does it work?

TDD relies on the repetition of a concise development cycle:

1. Write a failing test for the intended new functionality.
2. Make the test pass by implementing the functionality
3. Refactor the code to increase its quality.

![TDD drawio](https://github.com/galicia-mobi-galiciamobile/galicia-ios/assets/132523106/d05ed3ab-5794-40de-805a-e198136ce966)

## Best way to learn

1. TDD Tutorial
2. From TDD Experienced people
3. With coding KATAs for the theory
4. In your codebase for the reality

## Evaluating TDD

1. Find a TDD KATA that you like
2. Repeat it for 30 minutes per day for 2 weeks
3. Better use of RED GREEN REFACTOR Every Time

## TDD is an Efficient Approach

1. Reduces bugs in production
2. Provides faster feedback on design change
3. Supports change
4. Increases confidence

## Workshop

We start with a very simple problem: create a stack of integers. As we walk through this problem, note that the tests will answer any questions you have about the behavior of the stack. This is an example of the documentation value of tests. Note also that we appear to cheat by making the tests pass by plugging in absolute values. This is a common strategy in TDD and has a very important function. I’ll describe that as we proceed.

```swift
import XCTest

final class StackTest: XCTestCase {

    func MyStack() throws {
    }
}
```

It’s good practice to always start with a test that does nothing, and make sure that test passes. Doing so helps ensure that the execution environment is all working.

Next, we face the problem of what to test. There’s no code yet, so what is there to test?

The answer to that question is simple. Assume we already know the code we want to write: class stack. But we can’t write it because we don’t have a test that fails due to its absence. So, following the first law, we write the test that forces us to write the code that we already know we want to write.

Rule 1: Write the test that forces you to write the code you already know you want to write.

This is the first of many rules to come. These “rules” are more like heuristics. They are bits of advice that I’ll be throwing out, from time to time, as we progress through the examples.

Rule 1 isn’t rocket science. If you can write a line of code, then you can write a test that tests that line of code, and you can write it first. Therefore,

```swift
import XCTest

final class StackTest: XCTestCase {

    func test_createStack() throws {
        let stack = Stack()
    }
}

```

Then, we write the _minimum posible_ code to make the test pass.

```swift
import XCTest

class MyStack {

}

final class StackTest: XCTestCase {

    func test_createStack() throws {
        let myStack = MyStack()
    }
}

```

This is important. We should not go ahead and implement the full feature, we just make the first test pass.

Here we see another rule: red → green → refactor. Never miss an opportunity to clean things up.

Rule 2: Make it fail. Make it pass. Clean it up.

```swift
import XCTest

class Stack {

}

final class StackTest: XCTestCase {

    func test_createStack() throws {
        let stack = stack()
    }
}

```
You may have noticed that our test does not actually assert any behavior. It compiles and passes but asserts nothing at all about the newly created stack.

```swift
import XCTest

class Stack {

}

final class StackTest: XCTestCase {

    func test_createStack() throws {
        let stack = stack()
        XCTAssertTrue(stack.isEmpty())
    }
}

```
We compiles but fails. The failure is intentional: isEmpty is specifically coded to return false because the first law says that the test must fail—but why does the first law demand this? Because now we can see that our test fails when it ought to fail. We have tested our test. Or rather, we have tested one half of it. 

```swift
import XCTest

class Stack {
   func isEmpty() -> Bool {
      return false
   }
}

final class StackTest: XCTestCase {

    func test_createStack() throws {
       let stack = Stack()
       XCTAssertTrue(stack.isEmpty())
    }
}

```

We can test the other half by changing isEmpty to return true.

```swift
import XCTest

class Stack {
   func isEmpty() -> Bool {
      return true
   }
}

final class StackTest: XCTestCase {

    func test_createStack() throws {
       let stack = Stack()
       XCTAssertTrue(stack.isEmpty())
    }
}
```

The test passes. Now I need to refactor a little bit. When programmers first see that false and then that true, they often laugh because it looks so foolish. It looks like cheating. But it’s not cheating, and it’s not at all foolish. It has taken mere seconds to ensure that the test both passes and fails as it should.

```swift
import XCTest

class Stack {
   func isEmpty() -> Bool {
      return true
   }
}

final class StackTest: XCTestCase {

    func test_newStack_isEmpty() throws {
       let stack = Stack()
       XCTAssertTrue(stack.isEmpty())
    }
}
```

What’s the next test? Well, we know we need to write the push function. So, by Rule 1, we write the test that forces us to write the push function.

```swift
import XCTest

class Stack {
   func isEmpty() -> Bool {
      return true
   }
}

final class StackTest: XCTestCase {

    func test_newStack_isEmpty() throws {
       let stack = Stack()
       XCTAssertTrue(stack.isEmpty())
    }

    func test_push() throws {
      let stack = Stack()
      stack.push(0)       
    }
}
```

Now I see that we are duplicating code when we create a stack, but we can refactor when we pass the test. So we need to wait.
My test fail because I don't have a push function, no problem we can created.

```swift
import XCTest

class Stack {
   func isEmpty() -> Bool {
      return true
   }
   
   func push(element: Int) {
   }
}

final class StackTest: XCTestCase {

    func test_newStack_isEmpty() throws {
       let stack = Stack()
       XCTAssertTrue(stack.isEmpty())
    }

    func test_push() throws {
      let stack = Stack()
      stack.push(0)       
    }
}
```

Now I we need to assert if the stack is not empty

```swift
import XCTest

class Stack {
   func isEmpty() -> Bool {
      return true
   }
   
   func push(element: Int) {
   }
}

final class StackTest: XCTestCase {

    func test_newStack_isEmpty() throws {
       let stack = Stack()
       XCTAssertTrue(stack.isEmpty())
    }

    func test_push() throws {
      let stack = Stack()
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }
}
```

We need to make the second test pass, we can just return false on isEmpty function, but the first test will fail, so we need to figurate a solution right, but we need to to go slow, just the minimum code to pass the test.

```swift
import XCTest

class Stack {
   private var isEmpty = true

   func isEmpty() -> Bool {
      return isEmpty
   }
   
   func push(element: Int) {
      isEmpty = false
   }
}

final class StackTest: XCTestCase {

    func test_newStack_isEmpty() throws {
       let stack = Stack()
       XCTAssertTrue(stack.isEmpty())
    }

    func test_push() throws {
      let stack = Stack()
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }
}
```

Awesome! This passes. Now, by Rule 2, we need to clean this up. The duplication of the stack creation bothers me, so let’s extract the stack into a field of the class and initialize it.

```swift
import XCTest

class Stack {
   private var isEmpty = true

   func isEmpty() -> Bool {
      return isEmpty
   }
   
   func push(element: Int) {
      isEmpty = false
   }
}

final class StackTest: XCTestCase {

    private var stack: Stack!
    
    override func setUp() {
       stack = Stack()
    }
     
    func test_newStack_isEmpty() throws {
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterOnePush_IsNotEmpty() throws {
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }
}
```
Ok, next test case. Let add a pop function.

```swift
import XCTest

class Stack {
   private var isEmpty = true

   func isEmpty() -> Bool {
      return isEmpty
   }
   
   func push(element: Int) {
      isEmpty = false
   }
}

final class StackTest: XCTestCase {

    private var stack: Stack!
    
    override func setUp() {
       stack = Stack()
    }
     
    func test_newStack_isEmpty() throws {
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterOnePush_IsNotEmpty() throws {
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }

    func emptyStackIsPopped() throws {
      stack.pop()
    } 
}
```

The second law kicks in because pop doesn’t compile, so

```swift
import XCTest

class Stack {
   private var isEmpty = true

   func isEmpty() -> Bool {
      return isEmpty
   }
   
   func push(element: Int) {
      isEmpty = false
   }

   func pop() -> Int {
     return -1
   }
}

final class StackTest: XCTestCase {

    private var stack: Stack!
    
    override func setUp() {
       stack = Stack()
    }
     
    func test_newStack_isEmpty() throws {
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterOnePush_IsNotEmpty() throws {
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }

    func emptyStackIsPopped() throws {
      stack.pop()
    } 
}
```

Okay, back to the first law. If we push once and pop once, the stack should be empty again

```swift
import XCTest

class Stack {
   private var isEmpty = true

   func isEmpty() -> Bool {
      return isEmpty
   }
   
   func push(element: Int) {
      isEmpty = false
   }
   
   func pop() -> Int {
     return -1
   }
}

final class StackTest: XCTestCase {

    private var stack: Stack!
    
    override func setUp() {
       stack = Stack()
    }
     
    func test_newStack_isEmpty() throws {
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterOnePush_IsNotEmpty() throws {
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }

    func test_emptyStackIsPopped() throws {
      stack.pop()
    }

    func test_afterOnePushAndOnePop_WillBeEmpty() throws {
       stack.push(1)
       stack.pop()
       XCTAssertTrue(stack.isEmpty())
    } 
}
```

This fails because pop is currently returning -1. We make it pass by returning 1

```swift
import XCTest

enum StackError: Error {
    case isEmpty
}

class Stack {
   private var isEmpty = true

   func isEmpty() -> Bool {
      return isEmpty
   }
   
   func push(element: Int) {
      isEmpty = false
   }
   
   func pop() -> Int {
     if isEmpty
     	throw StackError.isEmpty
     	
     return -1
   }
}

final class StackTest: XCTestCase {

    private var stack: Stack!
    
    override func setUp() {
       stack = Stack()
    }
     
    func test_newStack_isEmpty() throws {
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterOnePush_IsNotEmpty() throws {
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }

    func test_emptyStackIsPopped() throws {
      XCTAssertThrowsError(try stack.pop())
    }

    func test_afterOnePushAndOnePop_WillBeEmpty() throws {
       stack.push(1)
       stack.pop()
       XCTAssertTrue(stack.isEmpty())
    } 
}
``` 

We need to pass the test.

```swift
import XCTest

enum StackError: Error {
    case isEmpty
}

class Stack {
   private var isEmpty = true

   func isEmpty() -> Bool {
      return isEmpty
   }
   
   func push(element: Int) {
      isEmpty = false
   }
   
   func pop() throws -> Int {
     if isEmpty
     	throw StackError.isEmpty

     isEmpty = true
     return 1
   }
}

final class StackTest: XCTestCase {

    private var stack: Stack!
    
    override func setUp() {
       stack = Stack()
    }
     
    func test_newStack_isEmpty() throws {
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterOnePush_IsNotEmpty() throws {
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }

    func test_emptyStackIsPopped() throws {
      XCTAssertThrowsError(try stack.pop())
    }

    func test_afterOnePushAndOnePop_WillBeEmpty() throws {
       stack.push(1)
       stack.pop()
       XCTAssertTrue(stack.isEmpty())
    } 
}
``` 
This passes. 

At this point, you are probably pretty frustrated. You might even be shouting at these pages, demanding that I stop messing around and just write the damned stack. But actually, I’ve been following Rule 3.

Rule 3: Don’t go for the gold.

When you first start TDD, the temptation is overwhelming to tackle the hard or interesting things first. Someone writing a stack would be tempted to test first-in-last-out (FILO) behavior first. This is called “going for the gold.” By now, you have noticed that I have purposely avoided testing anything stack-like. I’ve been focusing on all the ancillary stuff around the outside of the stack, things like emptiness and size.

Why haven’t I been going for the gold? Why does Rule 3 exist? Because when you go for the gold too early, you tend to miss all the details around the outside. Also, as you will soon see, you tend to miss the simplifying opportunities that those ancillary details provide.

Anyway, the first law has just kicked in. We need to write a failing test. And the most obvious test to write is FILO behavior.

```swift
import XCTest

enum StackError: Error {
    case isEmpty
}

class Stack {
   private var isEmpty = true

   func isEmpty() -> Bool {
      return isEmpty
   }
   
   func push(element: Int) {
      isEmpty = false
   }
   
   func pop() throws -> Int {
     if isEmpty
     	throw StackError.isEmpty

     isEmpty = true
     return -1
   }
}

final class StackTest: XCTestCase {

    private var stack: Stack!
    
    override func setUp() {
       stack = Stack()
    }
     
    func test_newStack_isEmpty() throws {
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterOnePush_IsNotEmpty() throws {
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }

    func test_emptyStackIsPopped() throws {
      XCTAssertThrowsError(try stack.pop())
    }

    func test_afterOnePushAndOnePop_WillBeEmpty() throws {
       stack.push(1)
       stack.pop()
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterTwoPopOnePush_WillBeNotEmpty() throws {
       stack.push(1)
       stack.push(2)
       stack.pop()
       XCTAssertFalse(stack.isEmpty())
    } 
}
``` 

The test fail so I guess I can just use two boolean's, this violate a rule. The rule is that you are not allowed to make that the production code more specific than the tests. The test and the production code move in opposite directions every new test you add make the tests more constrained, more specific, everything to the production code makes the production more general. That is the rule of test-driven development, so you must drive the two in the opposite direction. If I use two boolean's I would be making the production code more specific. We can use a simple counter.

```swift
import XCTest

enum StackError: Error {
    case isEmpty
}

class Stack {
   private var size = 0

   func isEmpty() -> Bool {
      return size == 0
   }
   
   func push(element: Int) {
      size++
   }
   
   func pop() throws -> Int {
     if isEmpty
     	throw StackError.isEmpty

     size--
     return -1
   }
}

final class StackTest: XCTestCase {

    private var stack: Stack!
    
    override func setUp() {
       stack = Stack()
    }
     
    func test_newStack_isEmpty() throws {
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterOnePush_IsNotEmpty() throws {
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }

    func test_emptyStackIsPopped() throws {
      XCTAssertThrowsError(try stack.pop())
    }

    func test_afterOnePushAndOnePop_WillBeEmpty() throws {
       stack.push(1)
       stack.pop()
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterTwoPopOnePush_WillBeNotEmpty() throws {
       stack.push(1)
       stack.push(2)
       stack.pop()
       XCTAssertFalse(stack.isEmpty())
    } 
}
``` 
...   

```swift
import XCTest

enum StackError: Error {
    case isEmpty
}

class Stack {
   private var size = 0

   func isEmpty() -> Bool {
      return size == 0
   }
   
   func push(element: Int) {
      size++
   }
   
   func pop() throws -> Int {
     if isEmpty
     	throw StackError.isEmpty

     size--
     return 1
   }
}

final class StackTest: XCTestCase {

    private var stack: Stack!
    
    override func setUp() {
       stack = Stack()
    }
     
    func test_newStack_isEmpty() throws {
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterOnePush_IsNotEmpty() throws {
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }

    func test_emptyStackIsPopped() throws {
      XCTAssertThrowsError(try stack.pop())
    }

    func test_afterOnePushAndOnePop_WillBeEmpty() throws {
       stack.push(1)
       stack.pop()
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterTwoPopOnePush_WillBeNotEmpty() throws {
       stack.push(1)
       stack.push(2)
       stack.pop()
       XCTAssertFalse(stack.isEmpty())
    }

    func test_afterPushingX_WillPopX() throws {
       stack.push(1)
       XCTAssertEquals(1, stack.pop())
       stack.push(2)
       XCTAssertEquals(2, stack.pop())
    }  
}
```
Lets change our solution to pass the test

```swift
import XCTest

enum StackError: Error {
    case isEmpty
}

class Stack {
   private var size = 0
   private var element = -1

   func isEmpty() -> Bool {
      return size == 0
   }
   
   func push(element: Int) {
      self.element = element
      size++
   }
   
   func pop() throws -> Int {
     if isEmpty
     	throw StackError.isEmpty

     size--
     return element
   }
}

final class StackTest: XCTestCase {

    private var stack: Stack!
    
    override func setUp() {
       stack = Stack()
    }
     
    func test_newStack_isEmpty() throws {
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterOnePush_IsNotEmpty() throws {
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }

    func test_emptyStackIsPopped() throws {
      XCTAssertThrowsError(try stack.pop())
    }

    func test_afterOnePushAndOnePop_WillBeEmpty() throws {
       stack.push(1)
       stack.pop()
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterTwoPopOnePush_WillBeNotEmpty() throws {
       stack.push(1)
       stack.push(2)
       stack.pop()
       XCTAssertFalse(stack.isEmpty())
    }

    func test_afterPushingX_WillPopX() throws {
       stack.push(1)
       XCTAssertEquals(1, stack.pop())
       stack.push(2)
       XCTAssertEquals(2, stack.pop())
    }  
}
``` 

I guess we need to jump to the gold, lets push twice and pop twice.

```swift
import XCTest

enum StackError: Error {
    case isEmpty
}

class Stack {
   private var size = 0
   private var element = -1

   func isEmpty() -> Bool {
      return size == 0
   }
   
   func push(element: Int) {
   	  self.element = element
      size++
   }
   
   func pop() throws -> Int {
     if isEmpty
     	throw StackError.isEmpty

     size--
     return element
   }
}

final class StackTest: XCTestCase {

    private var stack: Stack!
    
    override func setUp() {
       stack = Stack()
    }
     
    func test_newStack_isEmpty() throws {
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterOnePush_IsNotEmpty() throws {
      stack.push(0)  
      XCTAssertFalse(stack.isEmpty())     
    }

    func test_emptyStackIsPopped() throws {
      XCTAssertThrowsError(try stack.pop())
    }

    func test_afterOnePushAndOnePop_WillBeEmpty() throws {
       stack.push(1)
       stack.pop()
       XCTAssertTrue(stack.isEmpty())
    }

    func test_afterTwoPopOnePush_WillBeNotEmpty() throws {
       stack.push(1)
       stack.push(2)
       stack.pop()
       XCTAssertFalse(stack.isEmpty())
    }

    func test_afterPushingX_WillPopX() throws {
       stack.push(1)
       XCTAssertEquals(1, stack.pop())
       stack.push(2)
       XCTAssertEquals(2, stack.pop())
    }

    func test_afterPushingX_AndY_WillPopY_AndX() throws {
       stack.push(1)
       stack.push(2)
       XCTAssertEquals(2, stack.pop())
       XCTAssertEquals(1, stack.pop())
    }  
}
``` 

Now lets pass the test.

```swift
import XCTest

enum StackError: Error {
    case isEmpty
}

class Stack {
    private var elements = [Int]()
    
    func isEmpty() -> Bool {
        return elements.isEmpty
    }
    
    func push(_ element: Int) {
        self.elements.append(element)
    }
    
    func pop() throws -> Int {
        if self.isEmpty() {
            throw StackError.isEmpty
        }
        
        if let element = elements.last {
            self.elements.removeLast()
            return element
        }
        return -1
    }
}

final class StackTest: XCTestCase {
    
    private var stack: Stack!
    
    override func setUp() {
        stack = Stack()
    }
    
    func test_newStack_isEmpty() throws {
        XCTAssertTrue(stack.isEmpty())
    }
    
    func test_afterOnePush_IsNotEmpty() throws {
        stack.push(0)
        XCTAssertFalse(stack.isEmpty())
    }
    
    func test_emptyStackIsPopped() throws {
        XCTAssertThrowsError(try stack.pop())
    }
    
    func test_afterOnePushAndOnePop_WillBeEmpty() throws {
        stack.push(1)
        let value = try stack.pop()
        XCTAssertTrue(stack.isEmpty())
    }
    
    func test_afterTwoPopOnePush_WillBeNotEmpty() throws {
        stack.push(1)
        stack.push(2)
        XCTAssertNoThrow(try stack.pop())
        XCTAssertFalse(stack.isEmpty())
    }
    
    func test_afterPushingX_WillPopX() throws {
        stack.push(1)
        XCTAssertEqual(1, try stack.pop())
        stack.push(2)
        XCTAssertEqual(2, try stack.pop())
    }
    
    func test_afterPushingXandY_WillPopXAndY() throws {
        stack.push(1)
        stack.push(2)
        XCTAssertEqual(2, try stack.pop())
        XCTAssertEqual(1, try stack.pop())
    }
}
```

Now the tests pass, and we’re done.

## Reference

[Test Driven Development Tutorial](https://courses.cd.training/courses/tdd-tutorial)

[Cyber Dojo a place to practice programming](https://cyber-dojo.org/creator/home)

[Extreme programming explained: Embrace change second edition](https://github.com/gmoral/Books/blob/master/Extreme-programming-explained-embrace-change-2.pdf)

[Katas](https://codingdojo.org/kata/)
