# janob-base-scan examples

Worked examples for janob-base-scan: each one shows a small input with a base scan problem and the exact report it produces.

## Example 1

```
$ janob-base-scan sample1.txt
janob-base-scan: page 1: warn (base scan)
```

Exit status: 1.

## Example 2

```
$ janob-base-scan sample2.txt
janob-base-scan: page 2: fix (base scan)
```

Exit status: 1.

## Example 3

```
$ janob-base-scan sample3.txt
janob-base-scan: page 3: ok (base scan)
```

Exit status: 0.

