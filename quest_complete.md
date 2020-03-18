### Syntax
```cpp - C++
quest_complete(quest_id, page)
[
	ShowPage(talker, page);
	RemoveMemo(talker, quest_id);
	SoundEffect(talker, "ItemSound.quest_finish");
	SetOneTimeQuestFlag(talker, quest_id, 1);
]
```

### Examples
* Macro Use
```cpp - C++
MACRO<quest_complete>(@test_of_warspirit, "ancestor_martankus_q0233_03.htm")
```

* No Macro 
```cpp - C++
ShowPage(talker, "ancestor_martankus_q0233_03.htm");
RemoveMemo(talker, @test_of_warspirit);
SoundEffect(talker, "ItemSound.quest_finish");
SetOneTimeQuestFlag(talker, @test_of_warspirit, 1);
```