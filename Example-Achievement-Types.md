## Finish Level

| Special? | Type | Size | Memory   | Cmp | Type  | Size | Mem/Val  | Hits | Comments
|----------|------|------|----------|-----|-------|------|----------|------|---------
|          |      |      | 0x_LEVEL | =   | Value |      | 0x000000 | (1)  | value 0 means level 1
|          |      |      | 0x_LEVEL | =   | Value |      | 0x000001 |      | value 1 means level 2
|          |      |      | 0x_LEVEL | >   | Delta |      | 0x_LEVEL |      | level increased
| PauseIf  |      |      | 0x_LEVEL | >   | Value |      | 0x000001 |      | level > 2
| ResetIf  |      |      | 0x_LEVEL | <=  | Value |      | 0x000000 |      | game Start


## Finish Level in Time

| Special? | Type | Size | Memory   | Cmp | Type  | Size | Mem/Val  | Hits | Comments
|----------|------|------|----------|-----|-------|------|----------|------|---------
|          |      |      | 0x_LEVEL | =   | Value |      | 0x000001 | (1)  |
|          |      |      | 0x_LEVEL | =   | Value |      | 0x000002 |
|          |      |      | 0x_LEVEL | >   | Delta |      | 0x_LEVEL |
|          |      |      | 0x__TIME | >=  | Value |      | 0x000060 |      | Time decreasing
| PauseIf  |      |      | 0x_LEVEL | >   | Value |      | 0x000002 |      | Different Level
| ResetIf  |      |      | 0x_LEVEL | <=  | Value |      | 0x000000 |      | Game Start


## Finish Level without Dying

| Special? | Type | Size | Memory   | Cmp | Type  | Size | Mem/Val  | Hits | Comments
|----------|------|------|----------|-----|-------|------|----------|------|---------
|          |      |      | 0x_TITLE | =   | Value |      | 0x000000 |  (1)
|          |      |      | 0x_LEVEL | =   | Value |      | 0x000001 |  (1)
|          |      |      | 0x_LEVEL | =   | Value |      | 0x000002
|          |      |      | 0x_LEVEL | >   | Delta |      | 0x_LEVEL
| PauseIf  |      |      | 0x_LEVEL | >   | Value |      | 0x000002 |      | Different Level
| ResetIf  |      |      | 0x__LIFE | <   | Value |      | 0x000003 |      | Life decreased
| ResetIf  |      |      | 0x_LEVEL | <=  | Value |      | 0x000000 |      | Game Start



## Finish Level with Item


| Special? | Type | Size | Memory   | Cmp | Type  | Size | Mem/Val  | Hits | Comments
|----------|------|------|----------|-----|-------|------|----------|------|---------
|          |      |      | 0x_LEVEL | =   | Value |      | 0x000001    (1)
|          |      |      | 0x_LEVEL | =   | Value |      | 0x000002
|          |      |      | 0x_LEVEL | >   | Delta |      | 0x_LEVEL
|          |      |      | 0x__ITEM | =   | Value |      | 0x000001    (1)
| PauseIf  |      |      | 0x_LEVEL | >   | Value |      | 0x000002        ; Different Level
| ResetIf  |      |      | 0x__LIFE | <   | Value |      | 0x000003        ; Life decreased
| ResetIf  |      |      | 0x_LEVEL | <=  | Value |      | 0x000000        ; Game Start



## Finish Level without using Weapon


| Special? | Type | Size | Memory   | Cmp | Type  | Size | Mem/Val  | Hits | Comments
|----------|------|------|----------|-----|-------|------|----------|------|---------
|          |      |      | 0x_LEVEL | =   | Value |      | 0x000001 |  (1)
|          |      |      | 0x_LEVEL | =   | Value |      | 0x000002
|          |      |      | 0x_LEVEL | >   | Delta |      | 0x_LEVEL
|          |      |      | 0xHEALTH | =   | Value |      | 0x000000 |  (1) | Variable on dying
| PauseIf  |      |      | 0x_LEVEL | >   | Value |      | 0x000002 |      | Different Level
| ResetIf  |      |      | 0xWEAPON | =   | Value |      | 0x000010 |      | Weapon used
| ResetIf  |      |      | 0x_LEVEL | <=  | Value |      | 0x000000 |      | Game Start
| PauseIf  |      |      | 0x000010 | !=  | Value |      | 0x000020 |      | PauseIf until Status
| ResetIf  |      |      | 0x000030 | =   | Value |      | 0x000040 |      | ResetIfon Status
| PauseIf  |      |      | 0x000010 | !=  | Delta |      | 0x000020 |      | PauseIf until Event
| ResetIf  |      |      | 0x000030 | !=  | Value |      | 0x000040 |      | ResetIfof Event/    


## Template

If you want to add a template on this page, edit it on the wiki, use this table template:

```
| Special? | Type | Size | Memory   | Cmp | Type  | Size | Mem/Val  | Hits | Comments
|----------|------|------|----------|-----|-------|------|----------|------|---------
|          |      |      |          |     |       |      |          |      |
```