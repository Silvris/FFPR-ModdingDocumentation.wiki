|Mnemonic | Description | I-Values | R-Values | S-Values |
|----|--------|--------|--------|--------|
|Nop|No Operation - does nothing (often used to define jump targets)| None | None | None |
|SyncAI|All following values will only occur once the monster's turn is allowed to take place. | Unknown (ATB rate?) | None | None |
|JumpBattleAI| Jump to the AI node at the given index | The index to jump to. | None | None |
|StartTable| Defines the start of the action table (of which the next value will be called when the monster acts) | Unknown (table id?) | None | None |
|EndTable| Defines the end of the action table | None | None | None |
|IsMyCondition| Jumps to the defined index if the monster's condition matches the stated value | Condition to match, Index to jump to | None | None | 
|IsModeSelecting| Jumps to the defined index if the monster's internal mode matches the stated value | Mode to check for, Index to jump to | None | None|
|Act| The monster will perform one of the specified actions | Array of ability ids defined in ability.csv | Percentage rate of chance to use each particular action, if not present then an equal percentage will be used | None|
|FinalAttackAct| The monster will perform the specified action right before it dies | The ability to use before dying | None (potentially unknown) | None |
|CounterActByAbility|Defines an action for the monster to take when becoming the target of another action|The action to counter, the action to perform | None | None|
|DamagedCounterAct|Defines an action to perform when the monster receives damage|The action to perform| None | Name of the message to display alongside the action |
|Exit| The end of the monsters battle ai | None | None | None |