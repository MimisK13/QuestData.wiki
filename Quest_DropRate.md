### Syntax
```cpp - C++
Quest_DropRate(rate)
[
    Rand( FloatToInt(rate/1) )
]
```

### Examples
* Macro Use
```cpp - C++
if(OwnItemCount(c1, @timak_orc_skull) < 10 && MACRO<Quest_DropRate>(100) <= 70)
```

* No Macro 
```cpp - C++
if (OwnItemCount(c1, @timak_orc_skull) < 10 && Rand(100) <= 70)
```