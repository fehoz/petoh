# zujaq examples

Worked examples for zujaq: each one shows a small input with a auth sort problem and the exact report it produces.

## Example 1

```
$ zujaq sample1.txt
zujaq: request 1: ok (auth sort)
```

Exit status: 0.

## Example 2

```
$ zujaq sample2.txt
zujaq: request 2: warn (auth sort)
```

Exit status: 1.

## Example 3

```
$ zujaq sample3.txt
zujaq: request 3: fix (auth sort)
```

Exit status: 1.

