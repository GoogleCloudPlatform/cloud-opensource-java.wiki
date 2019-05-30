# Code formatting

[google-java-format-diff.py](https://github.com/google/google-java-format/blob/master/scripts/google-java-format-diff.py) helps to identify any code formatting gap between current `HEAD` and `origin/master` in Git. To run formatting in-place (`-i`):

```
~/cloud-opensource-java$ git fetch; git diff -U0 origin/master...HEAD | google-java-format-diff.py -p1 --skip-sorting-imports -i
```
