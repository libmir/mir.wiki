While `dub test` is a great mean to spot errors, sometimes you want to focus more closely.
Here are some advises.

`Tdmd` as alias
----------------

It is very handy to use `rdmd` for test execution. (`-g` adds symbolic debug info).

```
alias tdmd='rdmd -unittest --main -g'
```

Run tests in a single file
--------------------------

Now we can use our new `tdmd` alias to conveniently execute tests.

```
tdmd -Isource source/mir/random/tinflex/internal/calc.d
```

and even specify custom versions, e.g. to enable logging:

```
tdmd -version=Tinflex_logging -Isource source/mir/random/tinflex/internal/calc.d
```