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
```

The last two lines contain a record and a sum type value.

# Records and fields

Records in TopShell are anonymous, ie. you don't have to declare them. 

```haskell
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
