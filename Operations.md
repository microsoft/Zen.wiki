## Contents

1. [[Creating A Function|Operations#creating-a-function]]
2. [[Boolean Operations|Operations#boolean-operations]]
3. [[Integer Operations|Operations#integer-operations]]
4. [[Equality|Operations#equality]]
5. [[Option Operations|Operations#option-operations]]
6. [[List Operations|Operations#list-operations]]

## Creating A Function

Zen offers two types of basic types for reasoning about functionality: ``ZenFunction`` and ``ZenConstraint``. The type ``ZenConstraint<T>`` is equivalent to ``ZenFunction<T, bool>`` but with several additional helper functions. An example of a ``ZenConstraint`` is shown below:

```csharp
ZenConstraint<int, int> zc = new ZenConstraint<int, int>((x, y) => x + 3 > y);
var (x, y) = zc.Find().Value;

Assert.IsTrue(x + 3 > y);
```

The same example using a ``ZenFunction`` is shown below:

```csharp
ZenFunction<int, int, bool> zf = new ZenFunction<int, int, bool>((x, y) => x + 3 > y);
var (x, y) = zf.Find((x, y, b) => b).Value;

Assert.IsTrue(x + 3 > y);
```

The main difference is that ``ZenFunction`` requires a callback function to the ``Find`` function since the output type need not be ``bool``.

## Boolean Operations

**Logical Conjunction**
```csharp
Zen<bool> And(Zen<bool> x, Zen<bool> y)
```

**Logical Disjunction**
```csharp
Zen<bool> Or(Zen<bool> x, Zen<bool> y)
```

**Logical Negation**
```csharp
Zen<bool> Not(Zen<bool> x)
```

## Integer Operations

Zen works with the integral types `byte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, and `BigInteger`. It also supports arbitrary bit-sized integers `Int1`, `UInt1`, `Int2`, `UInt2`, ... (see [Getting Started](getting-started)).

Zen overloads the integer operators: `+`, `-`, `*`, `\`, `~`, `|`, `&`, `<`, `<=`, `>`, `>=`, `==` for each of these types. However using `|` or `&` will not work with the `BigInteger` type since it has no fixed binary representation.

```csharp
var zf = new ZenFunction<int, int, bool>((x, y) => x + y > 10);
```

## Equality

Zen overloads the `==` operator for all supported types `Zen<T>`. It uses structural equality by recursively comparing the equality of all fields for objects, all values for lists, and so on.

```csharp
// compares two lists for equality
var zf = new ZenFunction<IList<int>, IList<int>, bool>((l1, l2) => l1 == l2);
```

## Option Operations

By default, all values in Zen are assumed to be non-nullable and the solver will not consider null to be a valid value. If you want to represent a potentially nullable value, you can use the `Option<T>` type. An option is simply a struct with two fields: a flag saying if the option has a value, and the underlying value. The operations defined on options are shown below:

**``Null``**: Create a null value for a given option type
```csharp
Zen<Option<T>> Null<T>()
```

**Creating a non-null value**
The `Some<T>` function creates a non-null value for an option type.

```csharp
Zen<Option<T>> Some<T>(Zen<T> expr)
```

**Create an option from a flag and value**
The `TupleToOption<T>` function creates an option from a flag and value. The flag is true if the option should be non-null.

```csharp
Zen<Option<T>> TupleToOption<T>(Zen<bool> flag, Zen<T> value)
```

**Check if an option has a value**
The `HasValue<T>` function checks if an option has a value.

```csharp
Zen<bool> HasValue<T>(this Zen<Option<T>> expr)
```

**Get the value out of an option.**
The `Value<T>` function gets the value out of an option. This value may be arbitrary if the option is null.

```csharp
Zen<T> Value<T>(this Zen<Option<T>> expr)
```

**Get the value out of an option or return a default if none.**
The `ValueOrDefault<T>` function gets the value out of an option. If the option is null, then it returns the default that is passed to the function.

```csharp
Zen<T> ValueOrDefault<T>(this Zen<Option<T>> expr, Zen<T> deflt)
```

**Map a function over the value inside of an option.**
The `Select<T1, T2>` function takes a callback function that maps the value in an option to a new value of a potentially different type. If the option is null, then the result is null. Otherwise, a new option is created with the new value.

```csharp
Zen<Option<T2>> Select<T1, T2>(this Zen<Option<T1>> expr, Func<Zen<T1>, Zen<T2>> function)
```

**Filter the value in an option**
The `Where<T>` function takes an option and a callback function that filters the value in an option. If the option is null, then the result is null. Otherwise, if the value is filtered then the result will be null. If the value is not filtered, then the original option is returned.

```csharp
Zen<Option<T>> Where<T>(this Zen<Option<T>> expr, Func<Zen<T>, Zen<bool>> function)
```

## List Operations

Zen models lists but bounds their length to ensure that search remains decidable at all times. The default maximum list size is `5` but can be changed in calls to all `ZenFunction` methods such as `Find`. To use a list in Zen, you should use the `IList<T>` interface type rather than a concrete type. As an example consider the following code:

```csharp
var zf = new ZenConstraint<IList<int>>(l => ...).Find();
```

When calling `Find` for this constraint, Zen will simply translate the input list `l` into an expression like the following:

```csharp
Zen<ushort> length = Arbitrary<ushort>();
Zen<IList<int>> list0 = EmptyList<int>();
Zen<IList<int>> list1 = List(Arbitrary<int>());
Zen<IList<int>> list2 = List(Arbitrary<int>(), Arbitrary<int>());
Zen<IList<int>> list3 = List(Arbitrary<int>(), Arbitrary<int>(), Arbitrary<int>());
...

Zen<IList<int>> list = If(length == 0, list0, If(length == 1, list1, ...));
```

This models the possibility for a list to be any size less than or equal to the maximum size. The primary way to write functions over Zen lists is through recursion. This is done using the `Case` function. For example, consider the following code that is used to implement a list append operation:

```csharp
public static Zen<IList<T>> Append<T>(this Zen<IList<T>> x, Zen<IList<T>> y)
{
    return x.Case(
        empty: y,
        cons: (hd, tl) => tl.Append(y).AddFront(hd));
}
```

The function takes two lists `x` and `y` and appends `y` to the end of `x`. To do this, it calls the `Case` function on `x`. This splits the list into two possibilities in the style of functional programming languages. The first case is when `x` is empty. In this case, we simply return `y`. The second case is when `x` has a first element `hd`, which is proceeded by another list of remaining elements `tl`. In this case, the function recursively appends `y` to `tl` and then adds `hd` to the front of the result and returns this list.

This recursive style of processing lists can be used to create new list-processing functions. However, the library also already has many such helper functions already implemented (listed below) using the `Case` mechanism.

**Get the empty list**
```csharp
Zen<IList<T>> EmptyList<T>()
```

**Add an element to the back of a list.**
```csharp
Zen<IList<T>> AddBack<T>(this Zen<IList<T>> listExpr, Zen<T> valueExpr)
```

**Add an element to the front of a list.**
```csharp
Zen<IList<T>> AddFront<T>(this Zen<IList<T>> listExpr, Zen<T> valueExpr)
```

**Count the number of copies of a value in a list.**
```csharp
Zen<ushort> Duplicates<T>(this Zen<IList<T>> listExpr, Zen<T> valueExpr)
```

**Remove the first occurrence of a value from a list.**
```csharp
Zen<IList<T>> RemoveFirst<T>(this Zen<IList<T>> listExpr, Zen<T> valueExpr)
```

**Remove the first occurrence of a value from a list.**
```csharp
Zen<IList<T>> RemoveAll<T>(this Zen<IList<T>> listExpr, Zen<T> valueExpr)
```

**Map a function over a list.**
```csharp
Zen<IList<T2>> Select<T1, T2>(this Zen<IList<T1>> listExpr, Func<Zen<T1>, Zen<T2>> function)
```

**Filter elements from a list.**
```csharp
Zen<IList<T>> Where<T>(this Zen<IList<T>> listExpr, Func<Zen<T>, Zen<bool>> predicate)
```

**Find an element in the list that satisfies a predicate.**
```csharp
Zen<Option<T>> Find<T>(this Zen<IList<T>> listExpr, Func<Zen<T>, Zen<bool>> predicate)
```

**Get the length of the list.**
```csharp
Zen<ushort> Length<T>(this Zen<IList<T>> listExpr)
```

**Check if a list contains an element.**
```csharp
Zen<bool> Contains<T>(this Zen<IList<T>> listExpr, Zen<T> element)
```

**Append a second list to the end of a first list.**
```csharp
Zen<IList<T>> Append<T>(this Zen<IList<T>> expr1, Zen<IList<T>> expr2)
```

**Check if a list is empty.**
```csharp
Zen<bool> IsEmpty<T>(this Zen<IList<T>> expr)
```

**Create a list with a single value.**
```csharp
Zen<IList<T>> Singleton<T>(this Zen<T> element)
```

**Create a list with any number of elements.**
```csharp
Zen<IList<T>> List<T>(params Zen<T>[] elements)
```

**Reverse a list.**
```csharp
Zen<IList<T>> Reverse<T>(this Zen<IList<T>> expr)
```

**Reduce a function over a list, accummulating some value.**
```csharp
Zen<T2> Fold<T1, T2>(this Zen<IList<T1>> expr, Zen<T2> acc, Func<Zen<T1>, Zen<T2>, Zen<T2>> function)
```

**Check if any value in the list satisfies a predicate.**
```csharp
Zen<bool> Any<T>(this Zen<IList<T>> expr, Func<Zen<T>, Zen<bool>> predicate)
```

**Check if all values in the list satisfies a predicate.**
```csharp
Zen<bool> All<T>(this Zen<IList<T>> expr, Func<Zen<T>, Zen<bool>> predicate)
```

**Take some number of elements from a list.**
```csharp
Zen<IList<T>> Take<T>(this Zen<IList<T>> expr, Zen<ushort> numElements)
```

**Take elements from a list while a predicate is true.**
```csharp
Zen<IList<T>> TakeWhile<T>(this Zen<IList<T>> expr, Func<Zen<T>, Zen<bool>> predicate)
```

**Drop some number of elements from a list.**
```csharp
Zen<IList<T>> Drop<T>(this Zen<IList<T>> expr, Zen<ushort> numElements)
```

**Drop elements from a list while a predicate is true.**
```csharp
Zen<IList<T>> DropWhile<T>(this Zen<IList<T>> expr, Func<Zen<T>, Zen<bool>> predicate)
```

**Split a list at a given index.**
```csharp
Zen<Tuple<IList<T>, IList<T>>> SplitAt<T>(this Zen<IList<T>> expr, Zen<ushort> index)
```

**Get the element at a given list index.**
```csharp
Zen<Option<T>> At<T>(this Zen<IList<T>> listExpr, Zen<ushort> index)
```

**Get index of the first occurrence of a value in a list.**
```csharp
Zen<Option<ushort>> IndexOf<T>(this Zen<IList<T>> listExpr, Zen<T> value)
```

**Check if a list is sorted.**
```csharp
Zen<bool> IsSorted<T>(this Zen<IList<T>> expr)
```

**Sort a list.**
```csharp
Zen<IList<T>> Sort<T>(this Zen<IList<T>> expr)
```

**Insert an element into a sorted list in sorted order.**
```csharp
Zen<IList<T>> Insert<T>(Zen<T> element, Zen<IList<T>> expr)
```