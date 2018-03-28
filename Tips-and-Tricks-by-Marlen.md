If you want to print out nicely formatted info for debugging you can use:

* `<pre>obj.pretty</pre>` - in HTML
* `obj.pprint()` - in python
* `print(obj.pretty)` - in python
* `print(obj)` - in python

This works because I have overloaded the Base class in base_classes.py. Feel free to dig up any other code from there too.