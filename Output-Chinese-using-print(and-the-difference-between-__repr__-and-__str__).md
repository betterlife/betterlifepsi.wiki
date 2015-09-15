* Output Chinese using print

```
# Output '\xe4\xb8\x89' 三
print "%r %s" % ('三', "三")
```

* Output Chinese in a list
```
print ", ".join(["asdf", "中文"])
```

* Difference between __repr__ and __str__

  * __repr__ is used to output the internal data and __str__ is used to output human readable format.


* References
  * http://stackoverflow.com/questions/17560620/print-a-list-that-contains-chinese-characters-in-python
  * https://www.python.org/dev/peps/pep-3140/
  * http://code.activestate.com/lists/python-ideas/20009/