### Syntax
```cpp - C++
quest_accept_noitem(page)
[
	SetMemo(talker, quest_id);
	SoundEffect(talker, "ItemSound.quest_accept");
	ShowPage(talker, page);
]
```

### Examples
* Macro Use
```cpp - C++
MACRO<quest_accept_noitem>("seer_somak_q0233_05.htm")
```

* No Macro 
```cpp - C++
SetMemo(talker, quest_id);
SoundEffect(talker, "ItemSound.quest_accept");
ShowPage(talker, "seer_somak_q0233_05.htm");
```