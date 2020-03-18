### Syntax
```cpp - C++
is_occupation2(occupation1, occupation2)
[
	( talker.occupation == occupation1 || talker.occupation == occupation2 )
]
```

### Examples
* Macro Use
```cpp - C++
MACRO<is_occupation2>(@cleric, @shillien_oracle)
```

* No Macro 
```cpp - C++
( talker.occupation == @cleric || talker.occupation == @shillien_oracle )
```