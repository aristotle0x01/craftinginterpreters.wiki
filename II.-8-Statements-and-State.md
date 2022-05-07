## problem 3

```
var a = 1;
{
  var a = a + 2;
  print a;
}
print a;
```

### javascript
![](https://user-images.githubusercontent.com/2216435/167240683-5373e7c3-0e83-44cd-9514-5ace6ae79977.png)

### lox (without resolve)
```
var a = 1;
{
  var a = a + 2;
  print a; // output 3
}
print a; // output 1
```