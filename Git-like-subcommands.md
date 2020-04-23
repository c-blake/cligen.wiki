Your CLI app can gain git-like subcommands by using the [`dispatchMulti`][1] macro.

Here's an example where the app has subcommands **sub1** and **sub2**.

- Assign a separate proc for each subcommand.
  -  Name the proc with the name you want to give to the subcommand (this is not necessary, but suggesting this for simplicity of this example).
- Pass the "subcommand proc" identifiers or symbols to the `dispatchMulti`.

```nim
import std/[strformat]

proc sub1(args: seq[string];   # variable number of "non switch type" string args
          foo: bool) =         # a mandatory bool switch
  echo &"args = {args}"
  echo &"foo = {foo}"

proc sub2(boolS = true; # an optional bool switch with a default value
          intS = 123) = # an optional int switch with a default value
  echo &"boolS = {boolS}"
  echo &"intS = {intS}"

when isMainModule:
  import cligen

  dispatchMulti(
    ["multi"],
    [sub1],
    [sub2]
  )
```

Let's name the above file `t.nim`. On Unix systems, on compiling it, you'll get an executable named **t**.

Here are some ways in which this CLI app will work with subcommands:

```
./t sub1 --foo
./t sub1 --foo:true  # same as above
./t sub1 -f:false

./t sub2
./t sub2 -b:false
./t sub2 -i:999 -b
```

[1]: http://c-blake.github.io/cligen/cligen.html#dispatchMulti.m%2Cvarargs%5Buntyped%5D