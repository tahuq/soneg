# wulop examples

Worked examples for wulop: each one shows a small input with a backoff audit problem and the exact report it produces.

## Example 1

```
$ wulop sample1.txt
wulop: expression 1: ok (backoff audit)
```

Exit status: 0.

## Example 2

```
$ wulop sample2.txt
wulop: expression 2: fix (backoff audit)
```

Exit status: 1.

## Example 3

```
$ wulop sample3.txt
wulop: expression 3: warn (backoff audit)
```

Exit status: 1.

