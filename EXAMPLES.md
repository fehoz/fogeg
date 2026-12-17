# fogeg examples

Worked examples for fogeg: each one shows a small input with a xxhash diff problem and the exact report it produces.

## Example 1

```
$ fogeg sample1.txt
fogeg: digest 1: warn (xxhash diff)
```

Exit status: 1.

## Example 2

```
$ fogeg sample2.txt
fogeg: digest 2: warn (xxhash diff)
```

Exit status: 1.

## Example 3

```
$ fogeg sample3.txt
fogeg: digest 3: fix (xxhash diff)
```

Exit status: 1.

