**Lessons:**
* _12-09-2022_ - [Lesson 01 - Introduction and Kotlin Characteristics](#lesson-01)
* _14-09-2022_ - [Lesson 02 - Encapsulation and Limit Mutability](#lesson-02)

---

## <a name="lesson-01">Lesson 01 - Introduction and Kotlin Characteristics</a>

* Characterizing Kotlin programming environment:
  * Statically typed
  * For JVM and for native and cross-platform
  * Multiparadigm: imperative, object-oriented and functional.
* Programming languages retrospective and comparison with Kotlin.
* Since _functional programming_ languages to _object oriented_, Lisp, Java, JavaScript, C#, Scala, etc
* Software and source code quality criteria: _Reliability_, _Testability_, _Readability_ and _Extensibility_.
* Lessons approach:
  * Git repository
  * Multi-module project (one module per lesson) with gradle wrapper (version 7.5.1)
  * Kotlin release 1.6....
  * IntelliJ 2022
  * Homework workouts
***
* [Homework 01](homework#homework-01--naifdate-12-9-2022)

## <a name="lesson-02">Lesson 02 - Encapsulation and Limit Mutability</a>

* Restricting and managing access to object’s state (i.e. instance _properties_ or _fields_).
* Hide properties inside the class (`private`)
* Provide methods/functions to access object’s state:
   *  e.g. `NaifDate` member functions `nextMonth()` and `addDays(inc)`
***
* Limit Mutability
* Kotlin _mutable properties_ (`var`) versus _immutable_ (`val`)
* Implement `Stack` interface based on auxiliary `class Node<T>(val item: T, val next: Node<T>?)` with the expected behavior:

<table>
<tr>
<td>

```kotlin
interface Stack<T> {
  fun push(item: T)
  fun peek(): T
  fun isEmpty(): Boolean
  fun pop(): T
}
```

</td>
<td>

```kotlin
fun main() {
  val stk = StackImpl<String>()
  stk.push("ISEL")
  stk.push("TDS")
  println(stk.peek()) // TDS
  while( !stk.isEmpty() ) println( stk.pop() ) // TDS ISEL
  stk.peek() // throws NoSuchElementException
}
```

</td>
</tr>
</table>

***
* [Encapsulation](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming))
* [Immutable object](https://en.wikipedia.org/wiki/Immutable_object)
