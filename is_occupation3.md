### Syntax
```cpp - C++
is_occupation3(occupation1, occupation2, occupation3)
[
	( talker.occupation == occupation1 || talker.occupation == occupation2 || talker.occupation == occupation3 )
]
```

### Examples
* Macro Use
```cpp - C++
MACRO<is_occupation3>(@wizard, @elven_wizard, @dark_wizard)
```

* No Macro 
```cpp - C++
( talker.occupation == @wizard || talker.occupation == @elven_wizard || talker.occupation == @dark_wizard )
```