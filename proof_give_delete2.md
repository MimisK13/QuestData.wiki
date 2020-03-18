### Syntax
```cpp - C++
proof_give_delete2(giveitem, deleteitem)
[
	if(OwnItemCount(talker, deleteitem) >= 1)
	{ 
		DeleteItem1(talker, deleteitem, OwnItemCount(talker, deleteitem));
		GiveItem1(talker, giveitem, 1);
	}
]
```

### Examples
* Macro Use
```cpp - C++
MACRO<proof_give_delete2>(@old_order, @malrukian_wine);
```

* No Macro 
```cpp - C++
DeleteItem1(talker, @malrukian_wine, 1);
GiveItem1(talker, @old_order, 1);
```