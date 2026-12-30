# basow examples

Worked examples for basow: each one shows a small input with a unicode scan problem and the exact report it produces.

## Example 1

```
$ basow sample1.txt
basow: string 1: ok (unicode scan)
```

Exit status: 0.

## Example 2

```
$ basow sample2.txt
basow: string 2: warn (unicode scan)
```

Exit status: 1.

## Example 3

```
$ basow sample3.txt
basow: string 3: fix (unicode scan)
```

Exit status: 1.

