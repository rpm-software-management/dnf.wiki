### What's different in Python 3
* [some imports location changed](http://python3porting.com/stdlib.html)
* map, zip and filter return iterator instead of list
* if you don't need result of map, change it to for loop
* str/unicode is different
```python
s1 = u"foo" # isinstance(s1, unicode) in py2 and isinstance(s1, str) in py3
s2 = b"\xff" # isinstance(s2, str) in py2 and isinstance(s2, bytes) in py3
s3 = "bar" # isinstance(s3, str) in py2 and py3
```
* bytes in doesn't support regular expressions, you need to convert it to unicode string
* dict methods iter(items|keys|values) don't exist in Python 3, make your dict class a subclass of PycompDict or use items, keys or values methods.
* for integer division use `//` otherwise you will get float number

### Syntax that works from 2.6
prepend `from __future__ import absolute_import` to your file and use absolute imports
```python
it.next() -> next(it)
except SomeError, e -> except SomeError as e
raise Exception, 'err msg' -> raise Exception('err msg')
0700 -> 0o700 # numbers in oct base
print "s" -> from __future__ import print_function ... print("s")
```

### type checking and others
```python
100L -> from dnf.pycomp import long ... long(100)
type(o) in types.StringTypes -> from dnf.pycomp import basestring ... isinstance(o, basestring)
type(o) is types.StringType -> from dnf.pycomp import is_py2str_py3bytes ... is_py2str_py3bytes(o)
type(o) is unicode -> from dnf.pycomp import unicode ... isinstance(o, unicode)
range(i) -> list(range(i))
xrange(i) -> from dnf.pycomp import xrange ... xrange(i)
```

Please follow this guide and test your code with `nosetests-3.3 tests`