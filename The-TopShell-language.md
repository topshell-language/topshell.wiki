TopShell is a purely functional, reactive environment for performing some of tasks you might do in a shell.

**Example:**

* Read a list of IP addresses from a local file.
* SSSH into all of them (at the same time) to discover their local hostname.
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
