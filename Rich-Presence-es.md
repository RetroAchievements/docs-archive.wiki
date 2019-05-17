## Introducción

Rich Presence **(RP)** es un breve resumen de lo que están haciendo los jugadores activos en su partida. Para tener RP en un juego necesitas un Script de Rich Presence **(RPS)** que este es creador por desarrolladores. El Script checa la memoria del juego y ya sea como esta fue programada reporta los valores de ciertas direcciones con definiciones asignadas por el desarrollador así como en que stage se encuentra el jugador, cuantas vidas tienes, si el juego esta en pausa, que modo de juego se encuentra jugando, lo que a logrado el jugador, etc. Esta informacion es reportada de vuelta al sitio. **Cada juego publicado debería de tener mínimo un RPS básico.**

**Ejemplo de RP en acción:**

![Example of RP in action](https://i.imgur.com/E5097sz.png)  


Para ver la RP en tiempo real haz clic en el menu de RetroAchievements en tu emulador y después en Rich Presence Monitor. Una pequeña ventana debería de mostrar tu RP actual. (Bueno para realizar pruebas)

![Rich Presence Monitor](https://i.imgur.com/XkCZoLG.png)

La mejor manera de entender Rich Presence es observar varios ejemplos de juegos, mira las direcciones que fueron utilizadas a mira como el texto es mostrado en el monitor y en el sitio.

### Como funciona?

Cada vez que un juego es lanzado, guarda los logros del juego en un archivo de 'ruta' donde el ROM detalla todos los logros y valores en memoria (y tablas clasificatorias) que puede llegar a rastrear. También va a solicitar un Script de  Rich Presence para el ROM que se encuentre actualmente cargado. El emulador va a reportar al sitio web cada 120 segundos. Similarmente, cada 120 segundos o parecido, la caja de 'active players' en la pagina de inicio se va a refrescar, detallando la ultima actividad conocida por todos los jugadores activos. Si no hay un Script de rich presence entregado, el texto sera 'earning achievements' Si se esta jugando un juego con logros, 'playing [game]' si se juega un juego sin logros, o 'developing achievements' si la ventaba de memoria esta abierta y es visible. 

El RPS de cada juego puede ser encontrado en la sección de desarrollo en cada pagina de juego: 

![Dev click](https://i.imgur.com/sqxOjyL.png)

![RP shown](https://i.imgur.com/e7qoaNx.png)
 
## Ejemplo (Super Mario Bros.)

```
Format:Digit
FormatType=VALUE

Lookup:Mode
0=[Demo] 
2=[World Complete] 

Lookup:Paused
0x81=▌▌ 
0x80=▌▌ 
1=▌▌ 

Lookup:Star
5=🌟 
4=🌟 
3=🌟 
2=🌟 
1=🌟 

Lookup:Powerup
0=Small
1=Super
2=Fire

Lookup:Swimming
1= swimming

Lookup:Status
0= [Loading]
1= taking a vine warp
2= entering a warp pipe
3= entering a warp pipe
4= 🚩
5= [Stage Complete]
6= [Game Over]
7= [Entering Area]
9= growing
0xA= shrinking
0xB= 💀
0xC= powering up

Lookup:Quest
0x0=1st
0x1=2nd

Display:
@Mode(0xh770)@Paused(0xh776)@Star(0xM79f_0xN79f_0xo79f_0xP79f_0xQ79f_0xR79f)@Powerup(0xh0756) Mario in @Digit(0xh75f_v1)-@Digit(0xh75c_v1)@Swimming(0xh704)@Status(0xhe), 🚶:@Digit(0xh75a_v1), @Quest(0xh7fc) Quest
```
El RSP se compone de objetos de Lookup, objectos de Formato y un objeto de Display. 

## Lookups 

Los Lookups se definen de la siguiente manera: 
```
Lookup:NombreDelLockup
Valor1=Texto cuando este valor este activo
Valor2=Texto cuando este otro valor
...
``` 
Le damos un valor al Lookup, consistiendo de una serie de direcciones de memoria y modificador. Encontraras mas sobre esto mas adelante. 

## Formato 

Las Tablas de Formato se definen de la siguiente manera:
```
Format:Score
FormatType=VALOR
```

Empezamos con `Formato:`, y después con el nombre del tipo de formato. En la siguiente linea, escribe `FormatType=`, y entonces uno de los siguientes valores: `VALUE`, `SCORE` (o `POINTS`), `TIME` (o `FRAMES`), `SECS`, `MILLISECS`, o `OTHER`. 

- `VALUE`: valor genérico, no se agregan ceros. 
- `SCORE`/`POINTS`: "000130 puntos" 
- `TIME`/`FRAMES`: este valor describe el numero de frames consecuentes, y se va a mostrar como 00:00.00 
- `SECS`: value describes the number of seconds elapsed, and will be turned into 00:00 
- `MILLISECS`: value describes the number of hundredths of a second elapsed, and will be turned into 00:00.00 

## Display

Display will be a string that gets shown in the 'Active Players' box on the front page. It refers to the previously defined Lookup and Format objects using a single '@'. It then specifies a name for the lookup or format (case sensitive!), and immediately after, in brackets, a series of memory values specifying what to send to that lookup or format object.

`@Powerup(0xh756)` 

This means use the Lookup or Format that's called `Powerup`, and give it whatever value is in 0xh756. 

### Example Lookup Breakdown

- `@Mode(0xh770)` - Lookup for the address that shows if the game is in demo mode or a world has been completed.  
- `@Paused(0xh776)` - Lookup for the address that shows if the game is paused (3 values are used, two of them are for pausing and unpausing).  
- `@Star(0xM79f_0xN79f_0xo79f_0xP79f_0xQ79f_0xR79f)` - Lookup for the address of if Mario has Star invincibility. More on this later.  
- `@Powerup(0xh756)` - Lookup for the address that show if Mairo is Small, big or has fire power.  
- `Mario in` - Static text to string lookup and format objects together.  
- `@Digit(0xh75f_v1)` - `Digit` is a format object defined as a value. The address 0xh75f is the World minus 1 (because it it 0 based, as in it starts counting at 0). `_v1` Means + value 1. `_v+1` is also correct.  
- `-` - More static text to split World and Level. as in the hypen in World 1-1.  
- `@Digit(0xh75c_v1)` - Another use of the `Digit` format object. This time It's looking up the stage. World 1-X.  
- `@Swimming(0xh704)` - Lookup for the address that shows if the player is swimming.  
- `@Status(0xhe)` - Lookup for the address that shows Mario's status, such as going through pipes.  
- `, 🚶:` - More static text. 🚶 is a symbol for lives.  
- `@Digit(0xh75a_v1)` - Third use of the `Digit` format object. This time it's checking the player lives address.  
- `, ` - Static text.  
- `@Quest(0xh7fc)` A lookup to see if the player is in normal or on the 2nd quest, hardmode.  
- ` Quest` - Static Text.  

### Address size

To specify what size of address you are are checking there are various characters used. (capitalization is ignored)

- A 16bit address is default and has no character designation. At 0x10 the address is two bytes - 16 bits.
- An 8bit address's character is `h` (or `H`). At 0xh10 the address is one byte - 8 bits. `xxxx xxxx`  
- An upper4 address's character is `u` (or `U`). At 0xu10 the address is one nibble - 4 bits. `xxxx 0000`  
- A lower4 address's character is `l` (or `L`). At 0xl10 the address is one nibble - 4 bits. `0000 xxxx`  
- A bit0 address's character is `m` (or `M`). At 0xm10 the address is one bit, the lowest bit: `0000 000x`  
- A bit1 address's character is `n` (or `N`). At 0xn10 the address is one bit, the second bit: `0000 00x0`  
- A bit2 address's character is `o` (or `O`). At 0xo10 the address is one bit, the third bit: `0000 0x00`  
- A bit3 address's character is `p` (or `P`). At 0xp10 the address is one bit, the fourth bit: `0000 x000`  
- A bit4 address's character is `q` (or `Q`). At 0xq10 the address is one bit, the fifth bit: `000x 0000`  
- A bit5 address's character is `r` (or `R`). At 0xr10 the address is one bit, the sixth bit: `00x0 0000`  
- A bit6 address's character is `s` (or `S`). At 0xs10 the address is one bit, the seventh bit: `0x00 0000`  
- A bit7 address's character is `t` (or `T`). At 0xt10 the address is one bit, the top bit: `x000 0000`  
- A 32bit address's character is `x` (or `X`). At 0xx10 the address is four bytes and 32 bits.

Summarizing on a table:

location/size | prefix (the letters can be in lower case) | example
:------------:|:-----------------------------------------:|:---------:
bit0          | `0xM`  | `0xM01234`
bit1          | `0xN`  | `0xN01234`
bit2          | `0xO`  | `0xO01234`
bit3          | `0xP`  | `0xP01234`
bit4          | `0xQ`  | `0xQ01234`
bit5          | `0xR`  | `0xR01234`
bit6          | `0xS`  | `0xS01234`
bit7          | `0xT`  | `0xT01234`
Lower4        | `0xL`  | `0xL01234`
Upper4        | `0xU`  | `0xU01234`
8bit          | `0xH`  | `0xH01234`
16bit         | `0x`   | `0x01234`
32bit         | `0xX`  | `0xX01234`

### Conditional Display Strings

```
Display:
?0x 000085=0?Title Screen
?0xT00007c=1?Custom Map in @Landscape(0xH00016c)
Playing Battle @Battle(0x 00007c*0.2) in @Landscape(0xH00016c)
```

The existing `Display:` marker is still used to indicate the start of the display block. If the next line starts with a question mark, it is considered to be a conditional display string. The portion of the line between the two question marks is the conditional clause. If the conditional clause evaluates true, then the remaining portion of the line is used as the display string. If it does not evaluate true, then processing proceeds to the next line. If it starts with a question mark, the same process repeats. If it does not start with a question mark, the entire line is used as the default display string.

**NOTE**: A default display string is required in case none of the conditional display strings match. If you only have conditional display strings, the script will appear to do nothing.

Looking at this example, if the 16-bit value at $0085 is 0, the display string is `Title Screen`. If not, the next line is examined. If the 7th bit of $007C is 1, the display string is `Custom Map in @Landscape(0xH00016c)`. If not, the final line does not have a conditional clause and is used.

Display strings associated with a conditional clause support all of the same syntax as the default display string. In this example, you can see the `@Landscape` lookup is used in both the conditional display string and the default display string. The lookup itself only has to be defined once.

The conditional phrase supports all of the previously mentioned address accessors as well as AND (_) and OR (S) logic. Note that OR clauses still require a 'core' group, [just like achievements](Achievement-Logic-Features#groups).

* `?0xH1234=32_0xH2345=0?and example`

    if the 8-bit value at $1234 is 32 _and_ the 8-bit value at $2345 is 0, display `and example`

* `?0xH1234=32S0xH2345=1S0xH2345=2?or example`

    if the 8-bit value at $1234 is 32 _and_ the 8-bit value at $2345 is 1 _or_ 2, display `or example`

* `?0xH1234=32_0xH5678=33S0xH2345=1S0xH2345=2?and/or example`

    if the 8-bit value at $1234 is 32 _and_ the 8-bit value at $5678 is 33 _and_ the 8-bit value at $2345 is 1 _or_ 2, display `and/or example`


## Binary Coded Decimal (BCD)

BCD is when the values are store in an address from as 0-9 (one digit) or 0-99 (two digits). Keep in mind that most often values are stored in hexidecimal, but sometime games will store them in this way and here's the best way to handle these addresses in your display.

BCD decoding treats each hex character as a decimal digit. If the memory inspector shows 86 (in hex), the result of BCD decoding the value would be 86 (in decimal).

For value objects you can use the BCD prefix, as in `b0xh1234`. This also works with [leaderboard values](Leaderboards#value-interpreter).
Note that you still need to specify the size of the BCD memory address. `b0x1234` reads a 16-bit value. `b0xh1234` reads an 8-bit value and `b0xX1234` reads a 32-bit value.
_NOTE_: Support for 16-bit and 32-bit BCD decoding is a feature of the 0.075 toolkit.

This is most commonly used for score and time, but often other types of display values.

## Limits

- 16,000 character limit for script  
- 100 character limit for what is displayed  
- Unicode characters are allowed

## Syntax Details

- Lookup keys are decimal by default and hex if you place the prefix of `0x`. This mean `1` == `0x1`, `2` == `0x2`, `9` == `0x9`, `10` == `0xa`, `100` == `0x64`, etc.  
- Lookup/Format names are case specific and must exactly match the usage in the Display string: `@test(0x1234)` will not find "Format:Test"
- Lookup/Format cannot contain spaces before or after the lookup name. `@test(0x1234)` will not find "Format:test   " or "Format:   test"
- If your Lookup/Format cannot be found, nothing will be displayed. `This is a @test(0x1234).` will result in `This is a .` if `test` cannot be found.
- Comments can be added anywhere in the script. A double slash (`//`) indicates the remaining portion of the line should be ignored when processing the script. Note: comments still apply toward the script size limit.


## Tips and Tricks

- Lookup names can be as short as a single character if you need to squeeze in a few extra characters.
- Leading zeros can be removed from addresses (`0xh0001` can be shortened to `0xh1`).
- Turning all your values from hex into decimal will take up less characters.
- Unicode characters don't always "take up less space" they often take up to four system characters.
- If a lookup doesn't contain a mapping for a value, it will result in a blank (no space) value. You can change this behavior by adding a single line to the lookup mapping '*' to the desired fallback value.
- Each `Lookup` or `Format` named mapping can be referenced multiple times with the same or different addresses. You can define a single `Format:Number FormatType=VALUE` instead of defining individual ones for Lives, Score, Level, etc.
- Putting spaces in your lookups sometimes before or after can allow you to hide certain lookups when they are not needed, like how `@Pause`, `@Star`, `@Swimming`, and @Mode do. 


### Value Properties

When using lookup and format objects `@object()` it's possible to combine and perform calculations. This can be used to correctly display a score, in game time, etc. or make more advanced lookups.

**Example**
`@Score(0x28*10_0x29*1000_0x26*100000) points` 

This means use the Lookup or Format `Score`, and give it the sum of:  
- 0x28 times 10, ADD  
- 0x29 times 1000, ADD  
- 0x26 times 100000  

- `_` adds the addresses together.  
- Or you can add a static value `0x28_v10`. This adds 10 to your total, as in whatever the value of `0x28` + 10 will be displayed. You can also subtract `0x28_v-10.`  
- If you'd like to subtract an address you need to multiply the address by -1. `0x29*-1`. `0x29` is now negative.  
- If you'd like to perform division you'll need to multiply by a decimal.  `0x26*.5`. `0x26` will output 1/2 of the value at `0x26`.  
- And you can string everything together: `0x28*10_0x29*-1_0x26*.625_v-10`.
- You can also add addresses together to give you lookups based on the sums of various addresses. This is used in the example in @Star. It's looking up sum the 6 lowest bits of the address 0xh79f. The way this address works is that so long as there is a value there Mario is invincible star mario and it counts down from hex value 0x23 (35 decimal) to 0. 23 in binary is 0010 0011 meaning the max sum of these bits could 5 during 0001 1111 when the count down reaches hex value 0x1f (31 decimal).

## Unicode Standard Symbols
You can without doubt use these symbols in rich presence.

▌▌=Paused  
🔁=Continues  
⏰=In Game Time/Game Clock  
🔑=Keys  
💣=Bombs  
❤️ or ❤=In a game with hearts (e.g. Zelda)   
💰=Money  
🚩=Level/Stage   

While making Rich Presence devs need to be careful that they are communicating clearly. If you are using non-standard symbols they will make sense to you but could be entirely confusing to others. **When using non-standard symbols, check them with someone else** or a few people to see if the symbols you use make sense. If they don't, use better symbols, use text or use symbols alongside of text.

For custom unicode/emoji [ShapeCatcher](http://shapecatcher.com/) is an excellent resource, you can draw what you're looking for and an AI will find similar matches. Just be careful to not use unicode that *too obscure*, as they don't all display on all systems.

Take note of community display preference:
![image](https://user-images.githubusercontent.com/32706333/56547116-a65a7c80-6539-11e9-951c-83b4f9930b3e.png)

## Developing Rich Presence

The toolkit does not currently have an integrated Rich Presence editor, but you can test local changes before putting them on the server. Once you've started a game and the current Rich Presence has been downloaded from the server, you can find it in `RACache\Data\XXX-Rich.txt` where XXX is the game ID. 

The Rich Presence Monitor (openable from the RetroAchievments menu) reads this file and shows the current value every second while the window is open.

If you make changes to the `XXX-Rich.txt` file, and reselect the menu option, it will read the new changes and allow you to immediate test them without applying the changes to the server. Continue to make changes and reselect the menu option until the script is behaving as you expect, then copy the contents to the server page to make it available to everyone else.

**NOTE**: The `XXX-Rich.txt` file is overwritten with the current server data each time the game is opened. As long as you still have the file open in an editor, you can always save your changes over the updated file after reopening the game.