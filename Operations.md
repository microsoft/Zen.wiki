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

**``And``**: Logical conjunction of two boolean expressions
```csharp
Zen<bool> And(Zen<bool> x, Zen<bool> y)
```

**``Or``**: Logical disjunction of two boolean expressions
```csharp
Zen<bool> Or(Zen<bool> x, Zen<bool> y)
```

**``Not``**: Logical negation of a boolean expression
```csharp
Zen<bool> Not(Zen<bool> x)
```

## Integer Operations

Zen works with the integral types `byte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, and `System.Numerics.BigInteger`. 

Out of the box, Zen also provides the types `Int1`, `UInt1`, `Int2`, `UInt2`, `Int3`, `UInt3` ..., `Int64`, `UInt64` as well as the types `Int128`, `UInt128`, `Int256`, `UInt256`.

You can also create a custom fixed-width integer of a given length. For example, to create a 65-bit integer, just add the following code:

```csharp
    public class Int65 : IntN<Int65, Signed> 
    { 
        public override int Size { get { return 65; } } 
        public Int65(byte[] bytes) : base(bytes) { } 
        public Int65(long value) : base(value) { } 
    }
```
The library should take care of the rest. Or equivalently, for unsigned integer semantics.

```csharp
    public class UInt65 : IntN<UInt65, Unsigned> 
    { 
        public override int Size { get { return 65; } } 
        public UInt65(byte[] bytes) : base(bytes) { } 
        public UInt65(long value) : base(value) { } 
    }
```

Zen overloads the integer operators: `+`, `-`, `*`, `\`, `~`, `|`, `&`, `<`, `<=`, `>`, `>=`, `==` for each of these types with the single exception that the `|` and `&` operators will not work with the `BigInteger` type.

As a result of overloading these operators, you can write normal-looking arithmetic expressions over Zen values such as the following:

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

**`Null<T>`**: Create a null value for a given option type of value `T`
```csharp
Zen<Option<T>> Null<T>()
```

**`Some<T>`**: Create a non-null option value
```csharp
Zen<Option<T>> Some<T>(Zen<T> expr)
```

**`TupleToOption<T>`**: Create an option from a flag and value. The flag is true if the option should be non-null.
```csharp
Zen<Option<T>> TupleToOption<T>(Zen<bool> flag, Zen<T> value)
```

**`HasValue<T>`**: Check if an option has a value
```csharp
Zen<bool> HasValue<T>(this Zen<Option<T>> expr)
```

**`Value<T>`**: Get the value out of an option. The value may be arbitrary if the option is null.
```csharp
Zen<T> Value<T>(this Zen<Option<T>> expr)
```

**`ValueOrDefault<T>`**: Get the value out of an option or return a default if none.
```csharp
Zen<T> ValueOrDefault<T>(this Zen<Option<T>> expr, Zen<T> deflt)
```

**`Select<T1, T2>`**: Map a function over the value inside of an option.
```csharp
Zen<Option<T2>> Select<T1, T2>(this Zen<Option<T1>> expr, Func<Zen<T1>, Zen<T2>> function)
```

**`Where<T>`**: Filter the value in an option, possibly returning null.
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

**`EmptyList<T>`**: Get the empty list
```csharp
Zen<IList<T>> EmptyList<T>()
```

**`AddBack<T>`**: Add an element to the end of a list.
```csharp
Zen<IList<T>> AddBack<T>(this Zen<IList<T>> listExpr, Zen<T> valueExpr)
```

**`AddFront<T>`**: Add an element to the front of a list.
```csharp
Zen<IList<T>> AddFront<T>(this Zen<IList<T>> listExpr, Zen<T> valueExpr)
```

**`RemoveFirst<T>`**: Remove the first occurrence of a value from a list.
```csharp
Zen<IList<T>> RemoveFirst<T>(this Zen<IList<T>> listExpr, Zen<T> valueExpr)
```

**`RemoveAll<T>`**: Remove all the occurrences of a value from a list.
```csharp
Zen<IList<T>> RemoveAll<T>(this Zen<IList<T>> listExpr, Zen<T> valueExpr)
```

**`Duplicates<T>`**: Count the number of copies of a value in a list.
```csharp
Zen<ushort> Duplicates<T>(this Zen<IList<T>> listExpr, Zen<T> valueExpr)
```

**`Select<T1, T2>`:** Map a callback function over a list.
```csharp
Zen<IList<T2>> Select<T1, T2>(this Zen<IList<T1>> listExpr, Func<Zen<T1>, Zen<T2>> function)
```

**`Where<T>`**: Filter elements from a list with a function.
```csharp
Zen<IList<T>> Where<T>(this Zen<IList<T>> listExpr, Func<Zen<T>, Zen<bool>> predicate)
```

**`Find<T>`**: Find an element in the list that satisfies a predicate, or return null if there is no such value.
```csharp
Zen<Option<T>> Find<T>(this Zen<IList<T>> listExpr, Func<Zen<T>, Zen<bool>> predicate)
```

**`Length<T>`**: Get the length of the list.
```csharp
Zen<ushort> Length<T>(this Zen<IList<T>> listExpr)
```

**`Contains<T>`**: Check if a list contains an element.
```csharp
Zen<bool> Contains<T>(this Zen<IList<T>> listExpr, Zen<T> element)
```

**`Append<T>`**: Append a second list to the end of a first list.
```csharp
Zen<IList<T>> Append<T>(this Zen<IList<T>> expr1, Zen<IList<T>> expr2)
```

**`IsEmpty<T>`**: Check if a list is empty.
```csharp
Zen<bool> IsEmpty<T>(this Zen<IList<T>> expr)
```

**`Singleton<T>`**: Create a list with a single value.
```csharp
Zen<IList<T>> Singleton<T>(this Zen<T> element)
```

**`List<T>`**: Create a list with any number of elements.
```csharp
Zen<IList<T>> List<T>(params Zen<T>[] elements)
```

**`Reverse`**: Return a reversed list.
```csharp
Zen<IList<T>> Reverse<T>(this Zen<IList<T>> expr)
```

**`Fold<T1, T2>`**: Reduce a function over a list, accumulating some value.
```csharp
Zen<T2> Fold<T1, T2>(this Zen<IList<T1>> expr, Zen<T2> acc, Func<Zen<T1>, Zen<T2>, Zen<T2>> function)
```

**`Any<T>`**: Check if any value in the list satisfies a predicate.
```csharp
Zen<bool> Any<T>(this Zen<IList<T>> expr, Func<Zen<T>, Zen<bool>> predicate)
```

**`All<T>`**: Check if all values in the list satisfies a predicate.
```csharp
Zen<bool> All<T>(this Zen<IList<T>> expr, Func<Zen<T>, Zen<bool>> predicate)
```

**`Take<T>`**: Take some number of elements from a list.
```csharp
Zen<IList<T>> Take<T>(this Zen<IList<T>> expr, Zen<ushort> numElements)
```

**`TakeWhile<T>`**: Take elements from a list while a predicate is true.
```csharp
Zen<IList<T>> TakeWhile<T>(this Zen<IList<T>> expr, Func<Zen<T>, Zen<bool>> predicate)
```

**`Drop<T>`**: Drop some number of elements from a list.
```csharp
Zen<IList<T>> Drop<T>(this Zen<IList<T>> expr, Zen<ushort> numElements)
```

**Drop elements from a list while a predicate is true.**
```csharp
Zen<IList<T>> DropWhile<T>(this Zen<IList<T>> expr, Func<Zen<T>, Zen<bool>> predicate)
```

**`SplitAt<T>`**: Split a list at a given index.
```csharp
Zen<Tuple<IList<T>, IList<T>>> SplitAt<T>(this Zen<IList<T>> expr, Zen<ushort> index)
```

**`At<T>`**: Get the element at a given list index.
```csharp
Zen<Option<T>> At<T>(this Zen<IList<T>> listExpr, Zen<ushort> index)
```

**`IndexOf<T>`**: Get index of the first occurrence of a value in a list.
```csharp
Zen<Option<ushort>> IndexOf<T>(this Zen<IList<T>> listExpr, Zen<T> value)
```

**`IsSorted<T>`**: Check if a list is sorted. Only works for integral types.
```csharp
Zen<bool> IsSorted<T>(this Zen<IList<T>> expr)
```

**`Sort<T>`**: Sort a list. Only works for integral types.
```csharp
Zen<IList<T>> Sort<T>(this Zen<IList<T>> expr)
```

**`Insert<T>`**: Insert an element into a sorted list in sorted order. Only works for integral types.
```csharp
Zen<IList<T>> Insert<T>(Zen<T> element, Zen<IList<T>> expr)
```