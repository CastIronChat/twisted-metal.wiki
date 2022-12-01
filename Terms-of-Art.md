Manually maintained (including alphabetization).

## To Be Clarified

Add terms here which are confusing and require explanation.  Tag the person who said them here, in Discord, or in real-life.  They're **IT** until they answer your question about what they meant.  Use [MarkDown notation for Task Lists](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#task-lists) so we can see when things are finished!

- [x] CRUD @not-mike-smith

## Programming and Object-Oriented Programming

### Abstract

Lacking a concrete implementation.

### Abstract class

A class which cannot be made concrete.  Attempting to [construct](#constructor) an abstract class will result in an error.  Abstract classes must be sub-classed to be constructed.  Abstract classes primarily exist for when a [method](#method) or [property](#property) needs to be left [abstract](#abstract) for mutually exclusive sub-classes to define.

### Anti-pattern

A common pattern which should be avoided.  [Running list of examples available here](Anti-patterns).

<details><summary>E.g. comparing Boolean variables to true:</summary>

```python
# anti-pattern
if isGas == True:
    pass

# instead write
if isGas:
 pass
```
</details>

### Attribute

Single piece of data on a class.  In other languages they are often called [fields](#field).

<details><summary>Code example</summary>

```python
class Foo:
    def __init__(self):
        self.bar = "I'm an attribute!"
```
</details>

### Business logic

Also called domain logic;  Describes the part of the code which is encoding real-world rules or objects modeled in the software<sup>[\[wikipedia\]](https://en.wikipedia.org/wiki/Business_logic)</sup>.

### Constructor

AKA "ctor".  Method describing the creation of a class object.  Typically includes required dependencies and [initializes](#initialize) class [fields](#field).  In Python, the constructor is the `__init__(self, ...)` method

### CRUD

Acronym for Create, Read, Update, Delete<sup>[\[wikipedia\]](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete)</sup>.  These are the basic operations for data storage.  Often"CRUD app" is used to describe and application which primarily handles these four operation without significant [Business Logic](#business-logic).

### Dependency injection

A [design pattern](#design-pattern) where dependencies of a class are 'injected' in the constructor.  Concrete implementations are often registered with a configuration object so that classes can be written with just the interface of dependencies, and the configuration object handles construction of the concrete implementation of the dependency and injecting it into the constructor of the dependent object.  Dependency injection is a form of [Inversion of Control](#IoC), and the one most often used, so the terms of sometimes used interchangeably, but they are distinct concepts.

### Design pattern

Named, reusable template for implementing a solution for a specific type of problem.  Canonically described in book _Design Patterns: Elements of Reusable Object-Oriented Software_.  Design pattern is best characterized by [example, list of which is on wikipedia](https://en.wikipedia.org/wiki/Software_design_pattern#Classification_and_list).

### DRY

Don't repeat yourself, i.e. optimize for code-reuse.  Typically used to describe [refactoring](#refactor) code which looks copy/pasted to a reusable function/class

### Edge case

A situation which is not on the [happy path](#happy-path) because it involves invalid data, or an invalid state, or malformed input, etc.  Ideally edge cases are checked for with guard code and handled gracefully (see [documentation on `try` blocks](https://docs.python.org/3/tutorial/errors.html#handling-exceptions)), or have descriptive error messages.

### Field

Single piece of data on a class.  In Python they are called [Attributes](#attribute).

<details><summary>Code example</summary>

```python
class Foo:
    def __init__(self):
        self.field = "I'm an attribute, dammit!"
```
</details>

Distinct from a [property](#property) in that there is no getter/setter methods [wrapping](#wrapper) the data.  Fields cannot be [virtual](#virtual) and so cannot be [overridden](#override).

<details><summary>Forbidden knowledge</summary>

In staticly-typed languages (e.g. C++, C#, Java, etc.) fields are stored on the stack within the object frame; properties are methods, which might be memoized but live on the heap instead of the stack.

</details>

### Function

A named collection of instructions which may take 0 or more [parameters](#parameter) as arguments and returns 0 or 1 values, and can be invoked (i.e. called) by using it's name and passing it the corresponding arguments.

### Function purity

A Pure function is one which always returns the same value for the same inputs, and has no side-effects: none of the function [parameters](#parameter) are mutated, no class fields/properties are changed if the function is a [method](#method), and no changes to the system occur (e.g. changes to a database, configuration, etc.).

<details><summary>"Ok... and?"</summary>

Pure functions are easier to test because the lack of side-effects reduces the number of [edge cases](#edge-case).  Any [composition](#functional-composition) of Pure functions is guaranteed to also be Pure.  There is no way to declare a function as pure, nor a linter rule or test for functional purity.  Non-[static](#static) methods can be pure, but it can be easy to miss a mutation of an objects field.  Static-methods and raw functions (i.e. functions outside a class context) can be impure if they call an impure method, mutate an argument, or change a static variable.
</details>

### Functional composition

Primarily useful in Functional Programming (FP), which is a different paradigm from [Object-oriented Programming](#OOP), but @not-mike-smith is liable to talk about this so 🤷.  Composing two functions is to take the output of one function and make it an input to the other.  

<details><summary>In Python code this looks like</summary>

```python
def halve(number):
    return number / 2

def double(number):
    return number * 2

# composition
def halve_the_double(number):
    return halve(double(number))
```
</details>

### Happy path

Expected behavior with valid data and function inputs.  Differentiated from [edge cases](#edge-case), which often lead to raising errors or exceptions.

### Idempotent

Of a [function](#function) or [routine](#routine), given the same inputs, will have the same result (i.e. output from the function **and** effect on the system) regardless of how many times it is re-run.  Idempotency is sometimes called at-least-once-consistency.  N.B. A [composition](#functional-composition) of idempotent functions **is not necessarily idempotent**.  All [Pure](#functional-purity) functions are idempotent; not all idempotent functions are Pure.

### Immutable

Of data (e.g. class [fields](#field)), cannot be changed.  Once it is set, it cannot be updated.  This is extremely difficult to do in Python classes, so not a pattern we will likely use, however strings in Python are immutable.  Tuples are also immutable, but the contents of a tuple might not be, so while the object being referenced in a tuple cannot be swapped for another reference, the object can be mutated.  Immutability is key to some programming paradigms like writing [Pure](#function-purity) functions.

### Initialize

Setting the value of a variable for the first time.  In Python there is no distinction between declaring a variable and initializing it<sup>[\[citation needed\]](https://github.com/CastIronChat/twisted-metal/wiki/Works-Cited#not-mike-smith)</sup>.  However in other languages, it is distinct, and variables which are declared but not initialized can cause hard-to-find bugs.  Some languages also allow variables to only be set once, so initalizing a variable is permanent.

### Interface

Definition of the contract for a class, but contains no implementation.  Includes the [properties](#property) and [methods](#method) including the entire [method signature](#signature).  Python uses [Protocol](https://peps.python.org/pep-0544/), or [abstract](#abstract-class) base classes can be used instead.  Common convention is that interfaces are named in the same way as classes, but with "I" prepended, e.g. "IFoo" for the interface of a "Foo" class.

### IoC

Inversion of Control.  'Inversion' here refers to being the opposite of procedural programming b/c IoC uses generic functions to call specific ones, rather than calling into generic, re-usable libraries.  IoC is distinct from [dependency injection](#dependency-injection), but is sometimes used interchangeably with it<sup>[wikipedia](https://en.wikipedia.org/wiki/Inversion_of_control)</sup>.

### Method

A [function](#function) on a class, invoked (i.e. called) by referencing an instance of the classes and the name of the method and passing arguments (except for a [static](#static) method which can also be referenced by name via the class instead of an instance of the class).

### Mutable

Can be changed (i.e. mutated) after [initialization](#initialize).  Opposite of [immutable](#immutable).

### OOP

Object-oriented programming

> Object-oriented programming is a programming paradigm built on the concept of objects that contain both data and code to modify the data. Object-oriented programming mimics a lot of the real-world attributes of objects<sup>[deepsource](https://deepsource.io/glossary/object-oriented-programming/)</sup>.

### Overload

Having the same name for multiple different functions.  The functions are differentiated by the [signature](#signature), and the correct implementation is chosen by the programming language based on the number (and in staticly-typed languages, the type) of parameters.  It is an [anti-pattern](#anti-pattern) bordering on mortal sin to have overloads of a function behave drastically different; ideally all overrides should share a common implementation with defaults for missing parameters following the [Principle of Least Surprise](#principle-of-least-surprise).

### Override

Replace the behavior of a virtual method or property in a super-class with new behavior in a sub-class.

### Parameter

Argument passed to a function.

### Pass-by-value

Describes a parameter which is passed to a function as its value, not as the object itself.  Parameters passed by value cannot be mutated, but can be re-assigned within the function (though this is an [anti-pattern](#anti-pattern) which some languages disallow); reassigning the value in the function **will not change the value of a variable passed into the method**.  Python treats [immutable](#immutable) objects (e.g. Boolean, floats, string, tuples etc.) as pass-by-value.

<details><summary>Code example</summary>

```python
def add4(number: float):
    number = number + 4 # this is an anti-pattern
    return number

x = 5
y = add4(x)
# y is 9
# x is still 5
```
</details>

### Pass-by-reference

Describes a parameter which is passed to a function via a reference to the instance.  Parameters passed by reference can be mutated inside the method, and that mutation will persist after the method is complete.  Mutable objects (instances of classes, lists, dicts, etc.) are always passed by reference in Python

<details><summary>Code example</summary>

```python
def namesBond(obj):
    obj.name = "James Bond"

x = Agent()
namesBond(x)
# x.name is "James Bond" now
```
</details>

<details><summary>Forbidden knowledge</summary>

Python does neither pass-by-value nor pass-by-reference, but a secret third thing: [pass-by-assignment](https://docs.python.org/3/faq/programming.html#how-do-i-write-a-function-with-output-parameters-call-by-reference).  In practice, it is indistinguishable from: mutable objects are passed by-reference and immutable objects are passed by-value
</details>

### Polymorphism

When multiple instances of the same base type (i.e. super-class) or interface (i.e. [Protocol](https://peps.python.org/pep-0544/)) have different behavior.  Polymorphism can be achieved via inheritance or composition.

### Property

Single piece of data exposed on a class, exposed via getter and/or a setter method.  Distinct from [fields](#field) in that it can be made [virtual](#virtual), and so it is possible to [override](#override) the getter or setter.  Properties can be read/write, read-only, or write-only depending on which whether the getter and/or setter are implemented.

N.B. Python will let you add a getter or setter for a property in a sub-class which is not present in a super-class which contains the same property, but this is an [anti-pattern](#anti-pattern): [do not do this](Anti-patterns#changing-the-read-only-nature-of-a-property-in-a-sub-class); other languages disallow this.

### Refactor

Rewriting existing code with the goal of maintaining current behavior but improving its quality.  Code "quality" here could refer to it's structure/organization, performance, readability, alignment with [design patterns](#design-pattern), etc.

### Routine

Arbitrarily large collection of functions describing a conceptually bounded chunk of functionality.  A function which does not return a value is sometimes called a sub-routine.

### Signature

Of a [function](#function) or [method](#method): definition of the name, return value type, and parameter types.

### SOLID

Acronym for 5 principles of [OOP](#OOP) design.  Well [summarized on wikipedia](https://en.wikipedia.org/wiki/SOLID).

Summarized by @not-mike-smith:
- **S**ingle-responsibility Principle: classes should do exactly one thing
- **O**pen-closed Principle: classes should be open to extension but closed to modification
- **L**iskov Substitution Principle: references to super-classes or interfaces should work regardless of the sub-class or implementation used
- **I**nterface Segregation Principle: many small interfaces are better than one large one
- **D**epndency Inversion Principle: depend on contracts (i.e. interfaces) rather than concrete implementations (i.e. use [dependency injection](#dependency-injection))

### Static

Data or behavior on a class which does not have access to instance of a class.  Static data and methods are in a static context, and static fields only have a single instance.  Static, [mutable](#mutable) data are dangerous, typically it is an [anti-pattern](#anti-pattern) to change static data.

### Virtual

Subject to being [overridden](#override) in a subclass.  All [methods](#method) and [property methods](#property) are virtual in Python; other languages require declaring a method as virtual before it can be overridden.  [Fields](#field) cannot be virtual.

### Wrapper

Class or function which exists to alias or rename another class or function, and does not provide additional functionality.  A "thin" wrapper is one which does not even include much logic for mapping values.

<details><summary>Code example</summary>

```python
class Foo:
    def __init__(self):
        self.bar = "Cheers!"
        self.closing_time = "21:30"


class FooWrapper:
    def __init__(self):
        self._foo = Foo()
        self.bar_name = self._foo.bar

    @property
    def isOpen(self, now):
        return now.isAfter(self._foo.closing_time)


class ThinFooWrapper:
    def __init__(self):
        self._foo = Foo()
        self.bar = self._foo.bar
        self.closing_time = self._foo.closing_time
```
</details>


***


## AGILE, Scrum, and work process terms

### Bug

Type of work task, a fix to deviation from specified behavior.  Ideally, it should include steps to reproduce the issue and description of how it deviates from specifications.  N.B. Unspecified behavior is a priori not a bug, but rather a failure of the specs.  Product owners _love_ to debate whether something is a bug 😉 <sup>[\[source\]](https://github.com/CastIronChat/twisted-metal/wiki/Works-Cited#not-mike-smith)</sup>

### Pointed work

Work which is tracked via a [Story](#story) ticket which nominally has [story points](#story-points) added to it.  An idiom for work which adds a new feature as opposed to fixing a [bug](#bug), paying down [technical debt](#technical-debt), or investigating a spike<sup>[\[source\]](https://github.com/CastIronChat/twisted-metal/wiki/Works-Cited#not-mike-smith)</sup>.

### Spike

Type of work task, distinct from a [bug](#bug) or [story](#story), which is more investigative in nature, and may not result in a code change.  Often the output of a spike is some combination of new specifications on new or existing stories, documentation, and/or updated tests<sup>[\[source\]](https://github.com/CastIronChat/twisted-metal/wiki/Works-Cited#not-mike-smith)</sup>.

### Story

Type of work task, describing a new feature.  Ideally should include Specifications (perhaps in [Gherkin format](https://marcellodelbono.it/given-when-then/)), and Acceptance Criteria<sup>[\[source\]](https://github.com/CastIronChat/twisted-metal/wiki/Works-Cited#not-mike-smith)</sup>.

### Story points

Rough estimate of the complexity to get a Story to Done (including testing, documenting, etc.).  Points are arbitrary, used **only** for estimating the commitment for sprints.  Therefore not used in kanban<sup>[\[source\]](https://github.com/CastIronChat/twisted-metal/wiki/Works-Cited#not-mike-smith)</sup>.

### Technical debt

N.B. Flame wars have been waged over this term, this entry was written by @not-mike-smith, who defies any would-be flame warriors to [come at me with this energy](https://www.youtube.com/shorts/VFh8WubLzYY).

"...extra development work that arises when code that is easy to implement in the short run is used instead of applying the best overall solution"<sup>[Techopedia](https://www.techopedia.com/definition/27913/technical-debt)</sup>

A further description of the metaphor by the coiner of the term is [available here](https://wiki.c2.com/?WardExplainsDebtMetaphor).

### User story

See [story](#story).  Often written in the template "As a \<user type\> I want \<feature description\> so that \<benefit\>"<sup>[Mike Cohn](https://www.mountaingoatsoftware.com/blog/advantages-of-the-as-a-user-i-want-user-story-template)</sup>.


***


## Laws, Principles, and Rules

### Andy and Billy's Law

> new software will always consume any increase in computing power that new hardware can provide<sup>[wikipedia](https://en.wikipedia.org/wiki/Andy_and_Bill%27s_law)</sup>

### Brook's Law

> Adding manpower to a late software project makes it later.<sup>[wikipedia](https://en.wikipedia.org/wiki/Brooks%27s_law)</sup>

According to Fred Brooks, author of Mythical Man Month, this is a gross over-simplification of the conclusions of his work, but captures the zeitgeist of it.

### Chesterson's Fence

Paraphrased: reforms should not be made until the reasoning behind the existing state of affairs is understood

> There exists in such a case a certain institution or law; let us say, for the sake of simplicity, a fence or gate erected across a road. The more modern type of reformer goes gaily up to it and says, 'I don't see the use of this; let us clear it away.' To which the more intelligent type of reformer will do well to answer: 'If you don't see the use of it, I certainly won't let you clear it away. Go away and think. Then, when you can come back and tell me that you do see the use of it, I may allow you to destroy it.<sup>[wikipedia](https://en.wikipedia.org/wiki/G._K._Chesterton#Chesterton's_fence)</sup>

### Claasen's Law

> Usefulness = log(Technology)<sup>[wikipedia](https://en.wikipedia.org/wiki/Claasen%27s_law)

### Conway's Law

> Any organization that designs a system (defined broadly) will produce a design whose structure is a copy of the organization's communication structure.<sup>[wikipedia](https://en.wikipedia.org/wiki/Conway%27s_law)</sup>

### De Morgan's Laws

- not (A or B) = (not A) and (not B)
- not (A and B) = (not A) or (not B)

Useful for updating Boolean logic.

### Deutsch Limit

> The problem with visual programming is that you can’t have more than 50 visual primitives on the screen at the same time.<sup>[wikipedia](https://en.wikipedia.org/wiki/Deutsch_limit)</sup>

Expresses the limit of how complex any useful flow-chart can be

### Gall's Law

> A complex system that works is invariably found to have evolved from a simple system that worked. A complex system designed from scratch never works and cannot be patched up to make it work. You have to start over with a working simple system.<sup>[wikipedia](https://en.wikipedia.org/wiki/John_Gall_(author)#Gall's_law)</sup>

### Goodhart's Law

> Any observed statistical regularity will tend to collapse once pressure is placed upon it for control purposes<sup>[wikipedia](https://en.wikipedia.org/wiki/Goodhart%27s_law)</sup>

Paraphrased: any measure which becomes a target ceases to be a good measure.  Related to the [cobra effect](https://en.wikipedia.org/wiki/Perverse_incentive#The_original_cobra_effect).

### Hanlon's Razor

> never attribute to malice that which is adequately explained by stupidity.<sup>[wikipedia](https://en.wikipedia.org/wiki/Hanlon%27s_razor)</sup>

### Principle of Least Surprise

> a component of a system should behave in a way that most users will expect it to behave <sup>[wikipedia](https://en.wikipedia.org/wiki/Principle_of_least_astonishment)</sup>

