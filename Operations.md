## Contents

1. [[Creating A Function|Operations#creating-a-function]]
2. [[Boolean Operations|Operations#boolean-operations]]
3. [[Integer Operations|Operations#integer-operations]]
4. [[Equality|Operations#equality]]
5. [[Option Operations|Operations#option-operations]]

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

### Logical Conjunction
Takes the logical conjunction of two ``Zen<bool>`` expressions.

```csharp
Zen<bool> And(Zen<bool> x, Zen<bool> y)
```

An example of its use:
```csharp
var zf = new ZenFunction<bool, bool, bool>((x, y) => And(x, y));
```

### Logical Disjunction
Takes the logical disjunction of two ``Zen<bool>`` expressions.

```csharp
Zen<bool> Or(Zen<bool> x, Zen<bool> y)
```

An example of its use:
```csharp
var zf = new ZenFunction<bool, bool, bool>((x, y) => Or(x, y));
```

### Logical Negation
Takes the logical negation of a ``Zen<bool>`` expression.

```csharp
Zen<bool> Not(Zen<bool> x)
```

An example of its use:
```csharp
var zf = new ZenFunction<bool, bool>(x => Not(x));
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
var zf = new ZenFunction<IList<int>, IList<int>, bool>((l1, l2) => l1 == l2);
```

## Option Operations

By default, all values in Zen are assumed to be non-nullable and the solver will not consider null to be a valid value. If you want to represent a potentially nullable value, you can use the `Option<T>` type.

### Creating a null value
The `Null<T>` function creates a null value for an option type:

```csharp
Zen<Option<T>> Null<T>()
```

### Creating a non-null value
The `Some<T>` function creates a non-null value for an option type.

```csharp
Zen<Option<T>> Some<T>(Zen<T> expr)
```

### Create an option from a flag and value
The `TupleToOption<T>` function creates an option from a flag and value. The flag is true if the option should be non-null.

```csharp
Zen<Option<T>> TupleToOption<T>(Zen<bool> flag, Zen<T> value)
```

### Check if an option has a value
The `HasValue<T>` function checks if an option has a value.

```csharp
Zen<bool> HasValue<T>(this Zen<Option<T>> expr)
```

### Get the value out of an option.
The `Value<T>` function gets the value out of an option. This value may be arbitrary if the option is null.

```csharp
Zen<T> Value<T>(this Zen<Option<T>> expr)
```


