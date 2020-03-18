### Syntax
```cpp - C++
proof_give_delete(giveitem, deleteitem)
[
	if(OwnItemCount(talker, deleteitem) >= 1)
	{ 
		DeleteItem1(talker, deleteitem, 1);
		GiveItem1(talker, giveitem, 1);
	}
]
```

### Examples
* Macro Use
```cpp - C++
MACRO<proof_give_delete>(@combined_map, @makels_map);
```

* No Macro 
```cpp - C++
DeleteItem1(talker, @makels_map, 1);
GiveItem1(talker, @combined_map, 1);
```