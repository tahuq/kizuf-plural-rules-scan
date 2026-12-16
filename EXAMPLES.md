# kizuf-plural-rules-scan examples

Worked examples for kizuf-plural-rules-scan, each with an input and the exact report.

## Example 1

```
$ kizuf-plural-rules-scan sample1.txt
kizuf-plural-rules-scan: locale 1: warn (plural rules scan)
```

Exit status: 1.

## Example 2

```
$ kizuf-plural-rules-scan sample2.txt
kizuf-plural-rules-scan: locale 2: ok (plural rules scan)
```

Exit status: 0.

## Example 3

```
$ kizuf-plural-rules-scan sample3.txt
kizuf-plural-rules-scan: locale 3: fix (plural rules scan)
```

Exit status: 1.

