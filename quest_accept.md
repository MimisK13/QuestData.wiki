### Syntax
```cpp - C++
quest_accept(item, page)
[
	SetMemo(talker, quest_id);
	SoundEffect(talker, "ItemSound.quest_accept");
	if(OwnItemCount(talker, item) == 0)
	{
	    GiveItem1(talker, item, 1);		
	}
	ShowPage(talker, page);
]
```

### Examples
* Macro Use
```cpp - C++
MACRO<quest_accept>(@ring_of_testimony1, "parman_q0221_04.htm");
```

* No Macro 
```cpp - C++
SetMemo(talker, quest_id);
SoundEffect(talker, "ItemSound.quest_accept");
if (OwnItemCount(talker, @ring_of_testimony1) == 0)
{
    GiveItem1(talker, @ring_of_testimony1, 1);
}

ShowPage(talker, "parman_q0221_04.htm");
```