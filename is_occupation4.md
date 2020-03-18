### Syntax
```cpp - C++
is_occupation4(occupation1, occupation2, occupation3, occupation4)
[
	( talker.occupation == occupation1 || talker.occupation == occupation2 || talker.occupation == occupation3 || talker.occupation == occupation4 )
]
```

### Examples
* Macro Use
```cpp - C++
MACRO<is_occupation4>(@warrior, @orc_monk, @elven_knight, @palus_knight)
```

* No Macro 
```cpp - C++
( talker.occupation == @warrior || talker.occupation == @orc_monk || talker.occupation == @elven_knight || talker.occupation == @palus_knight )
```