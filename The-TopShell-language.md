TopShell is a purely functional, reactive environment for performing some of tasks you might do in a shell.

**Example:**

* Read a list of IP addresses from a local file.
* SSH into all of them, in parallel, to discover their local hostname.
* Append the resulting `ip hostname` lines to `/etc/hosts`.

```haskell
ipsText <- File.readText "ips.txt"

ips = String.lines ipsText 
    |> List.filter (x -> x != "")

hostTask = host ->
    Ssh.do {user: "root", host: host} (
        result <- Process.shell {command: "hostname"},
        Task.of {name: String.trim result.out, host: host}
    )
    
hosts <- Task.parallel (List.map hostTask ips)

lines = hosts |> List.map h -> h.host + " " + h.name

_ <- File.appendText "/etc/hosts" (
    "\n\n" + String.join "\n" lines + "\n\n"
)
```

# Literals

```haskell
"foo"           // String
42              // Int
7.3             // Float
[1, 2]          // List Int
{x: 7, y: 15}   // {x: Int, y: 15}
Some 42         // eg. [None, Some Int]
x -> x          // a -> a
```

Note: Comments start with `//` and last to the end of the line. 

# Lambda functions

Lambda functions are on the form `x -> e` where `x` is an arbitrary variable name (`[a-z][a-z0-9]*`) and `e` is an arbitrary expression.

Functions in TopShell are usually curried. For example, a function that adds two numbers may be written `x -> y -> x + y`. Let's call it `add`. To call it, you simply put the arguments after the function, eg. `add 1 2` evaluates to `3`. If the arguments are not simple literals, parenthesis can be used around each, eg. `add (2 * 3) (4 * 5)` evaluates to `26`.

A shorthand for functions like `x -> y -> x + y` is `(+)`, where `+` is any binary operator.

# Let and bind

# Lists

Lists can be constructed with a list literal, eg. `[1, 2, 3]` is a list of three elements 1, 2 and 3. Lists may be manipulated with the functions in the `List` module.

List supports spread syntax, eg. `[...xs, y, ...zs]` is a list of all of the elements of `xs`, followed by `y`, followed by all of the elements of `zs`. So `[...[1, 2], 3, ...[4, 5, 6]]` evaluates to `[1, 2, 3, 4, 5, 6]`.

Elements in lists may be conditional, eg. `[x | c, y]` omits the `x` element if `c` is false.


# Records and fields

Records in TopShell are anonymous, ie. you don't have to declare them. 

```haskell
point = {x: 5, y: 7}
magnitude 
```

# Sum types and pattern matching

Like records, sum types are also anonymous in TopShell. 
A value like `Some 42` can be used both where `[None, Some Int]` and eg. `[Some Int, All]` is expected.

```haskell
fallback = default -> {
    | None -> default
    | Some x -> x
}

fallback (Some 42)    // 42
fallback None         // 0
```

The `{| ... -> ... }` syntax creates a lambda function that pattern matches on its argument. Each `|` begins a new pattern, followed by `->` and then the corresponding expression, which may use captured variables from the pattern.

In the above, the inferred type for is `fallback: a -> [None, Some a] -> a`. On the other hand, `Some 42` has type `a | Some : Int -> a`, which says that `Some` must be a constructor that takes an `Int` as a parameter. `[None, Some Int]` happens to be a type that satisfies this constraint. 

Note: Pattern matching is currently very limited.

# The top level



# Importing modules

