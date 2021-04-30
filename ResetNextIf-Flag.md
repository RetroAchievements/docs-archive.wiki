The `ResetNextIf` Flag is a special version of the [[ResetIf Flag]] that only resets the [hit count](Hit-Counts) of the following condition.

`AddAddress`, `AddSource`, and `SubSource` are combining modifier conditions and are not considered as the following condition.

`AndNext` and `OrNext` are combining logical conditions and will have their hit counts reset, as well as whatever condition follows them.

All other condition flags, including `AddHits` and `SubHits`, will cause processing of the `ResetNextIf` behavior to stop.
