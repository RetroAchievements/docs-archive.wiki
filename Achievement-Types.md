Finish Level
--------------------------------------------------------------------------------
		0x_LEVEL =  Value 0x000001	(1)
		0x_LEVEL =  Value 0x000002
		0x_LEVEL >  Delta 0x_LEVEL
Pause	0x_LEVEL >  Value 0x000002		; Different Level
Reset	0x_LEVEL <= Value 0x000000		; Game Start


Finish Level in Time
--------------------------------------------------------------------------------
		0x_LEVEL =  Value 0x000001	(1)
		0x_LEVEL =  Value 0x000002
		0x_LEVEL >  Delta 0x_LEVEL
		0x__TIME >= Value 0x000060		; Time decreasing
Pause	0x_LEVEL >  Value 0x000002		; Different Level
Reset	0x_LEVEL <= Value 0x000000		; Game Start


Finish Level without Dying
--------------------------------------------------------------------------------
		0x_TITLE =  Value 0x000000	(1)
		0x_LEVEL =  Value 0x000001	(1)
		0x_LEVEL =  Value 0x000002
		0x_LEVEL >  Delta 0x_LEVEL
Pause	0x_LEVEL >  Value 0x000002		; Different Level
Reset	0x__LIFE <  Value 0x000003		; Life decreased
Reset	0x_LEVEL <= Value 0x000000		; Game Start


Finish Level with Item
--------------------------------------------------------------------------------
		0x_LEVEL =  Value 0x000001	(1)
		0x_LEVEL =  Value 0x000002
		0x_LEVEL >  Delta 0x_LEVEL
		0x__ITEM =  Value 0x000001	(1)
Pause	0x_LEVEL >  Value 0x000002		; Different Level
Reset	0x__LIFE <  Value 0x000003		; Life decreased
Reset	0x_LEVEL <= Value 0x000000		; Game Start


Finish Level without using Weapon
--------------------------------------------------------------------------------
		0x_LEVEL =  Value 0x000001	(1)
		0x_LEVEL =  Value 0x000002
		0x_LEVEL >  Delta 0x_LEVEL
		0xHEALTH =  Value 0x000000	(1)	; Variable on dying
Pause	0x_LEVEL >  Value 0x000002		; Different Level
Reset	0xWEAPON =  Value 0x000010		; Weapon used
Reset	0x_LEVEL <= Value 0x000000		; Game Start

Pause	0x000010 != Value 0x000020		; Pause until Status
Reset	0x000030 =	Value 0x000040		; Reset on Status

Pause	0x000010 !=	Delta 0x000020		; Pause until Event
Reset	0x000030 != Value 0x000040		; Reset of Event