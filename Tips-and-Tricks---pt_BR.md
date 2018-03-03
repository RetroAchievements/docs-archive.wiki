**link para texto em inglês:** https://github.com/RetroAchievements/docs/wiki/Tips-and-Tricks
***


## Naming Convention Tips
(nomes e sugestões)

- **Sem símbolos**: Não use caracteres acentuados / especiais como o "é" no Pokémon, pois eles atualmente quebram algumas coisas (como alimentação). Eles também não estão visíveis na pesquisa sem o caracter especial.

- **Sem Emojis**: Não utilize os códigos Universal Emoji da UTF-8 em seus nomes de achievements ou configure nomes, pois a exibição desses códigos é totalmente dependente da plataforma (i. E .: Mac OSX, Windows, Linux, iOS, Android e navegador).

- **Lembre-se do seu Inglês**: evite erros de gramática. Como o RetroAchievements é uma comunidade internacional, usar o English for Code Notes é uma boa prática, pois outro desenvolvedor pode usar suas anotações no futuro. Se o inglês não for o seu primeiro idioma, a execução de seus títulos, nomes e notas de código através de um corretor ortográfico ajudará. É um passo extra para aqueles que têm dificuldade com a língua inglesa, mas a quantidade de cuidados e atenção reflete suas qualidades positivas como desenvolvedor.

## ROM Selection Tips
(Dicas de seleção de ROM)

- **Seleção de região**: Escolha as ROM de lançamento do `` NTSC USA`` se disponíveis, porque 60 FPS é uma experiência de jogo mais suave. Os lançamentos `` PAL European`` são executados em 50 FPS, e devem ser evitados na maioria dos casos. Os lançamentos do "NTSC Japan`" também são executados em 60 FPS, mas é apenas a melhor opção se o jogo fosse uma versão exclusiva do Japão. Caso precise recorrer a um jogo de lançamento, `` PAL European`` deve ser um caso de último recurso (apenas exclusivo para a Europa) e normalmente é um número muito seleto de jogos * únicos * da biblioteca do console inteiro.

- **Sem Mods**: Não use uma ROM com uma tela de inicialização modificada / personalizada, como Mode7 e RisingSun, porque ela suja (messes) a RAM.

- **Sem treinadores**: Não use uma ROM que inclua um recurso cheat integrado. Estes são mais frequentemente referidos como "formadores de ROM" pós-mercado, não são oficiais e, de qualquer forma, não são suportados pelo Retro Achievements.

## Memory Digging Tips
(Dicas de escavação de memória)

- Você pode inserir valores no visor de memória (memory viewer) para ver se ele afeta o jogo.

- Se você encontrar um endereço (address), procure também a mesma região que o rodeia e você pode encontrar muitos outros endereços úteis.

- Mesmo que algo esteja visivelmente decrescente no jogo, como a saúde, o valor não está necessariamente diminuindo. É possível que ele esteja aumentando, então, como é incomum para você saber com certeza, você deve apenas filtrar `! =` E `==`.

- Se você absolutamente não consegue reduzir os resultados de um filtro, você pode tentar adivinhar alguns valores ou pelo menos como o valor está atuando (`>` ou `<`). Por exemplo, nenhuma saúde geralmente é `0`, o estágio 1 geralmente é o valor `0`, o estágio 2 geralmente é o valor `1`, dependendo do tipo de jogo. Outro exemplo, talvez cada segmento de saúde tenha 4 fatias de torta - Você deve procurar quando "4" vai para "3" quando você perde uma fatia...

### Dicas por nível de habilidade

#### Level 1 - Fácil

Comece com a visualização de 8 bits no Visualizador de Memória. Olhar para grandes partes de memória irá complicar as coisas, mas isso facilitará o trabalho de um desenvolvedor experiente. Se você está apenas começando e desconhece termos como ** endianess ** e ** bit ordering ** (ou quando o cansaço bate), é melhor fazer suas observações na visão de 8 bits. É mais fácil!

#### Level 2 - Médio

Big data (vista de 16 ou 32 bits): lembre-se de que ao adicionar um endereço de 16 bits o endereço à direita vem primeiro.

Exemplo: `AB CD WX YZ` em 8 bits torna-se` CDAB YZWX` em 16 bits.

Isso é chamado de "grande pedido de bytes endian". Você pode ignorar com segurança o geek-speak apenas lembrando que as coisas estão armazenadas **backwards** na vista de 16 bits e acima.

Lembre-se de que se você estiver vendo memória em pedaços maiores, quando você destaca um valor, esse valor agora representa um "pedaço" de memória de 16 ou 32 bits e não o endereço de memória de 8 bits que você está procurando. Você precisará soltar para baixo para a visão de 8 bits e destacar a peça interessante se você encontrar algo de 8 bits que parece interessante.

#### Level 3 - Avançado

Adicionando suporte para o libretro Little Endian Cores: N64-specific, na maioria das vezes, ao adicionar suporte para um núcleo libretro LE ao seu conjunto, os conceitos de intermediário se aplicam, com o pedido de bytes alterado ligeiramente. O que é visto legível em mudanças de 16 bits drasticamente no interior do LE core.

Example:  AB CD WX YZ first takes A's bits, flips them around like looking at them in a mirror, B's bits, flips them around, C's bits... etc, all the way to Z, and then becomes WXYZ ABCD with the bytes from your last step.

To add your LE support, you'll be writing a dummy core condition (Mem 0x000001 = Mem 0x000001), copying your original non-LE conditions with a `PauseIf` at the top into one Alt, copy the same conditions to the other. Both `PauseIf`s will contain a check looking at a memory address that never changes to see if its 16-bit value has had its byte ordering changed (Think of this as "`PauseIf` I'm not on an LE core" and "`PauseIf` I am" alt conditions).

One will run if the gamer is running on an LE core, one wont.  You'll then perform the math I described above on the values you're checking for in the "`PauseIf` I'm not on an LE core" Alt, and updating it.

Confusing? Yes. This is why most beginners and intermediate developers should not worry.


## Achievement Creation Tips

- **Never use / Avoid using only one condition as much as you can**. When using only one condition the achievement will most likely pop at the wrong time.  This is the **most common error by a developer** resulting in "Popped at the Wrong Time" reasoning attached to Bug Tickets received at RetroAchievements.org.  Write your achievements soundly.

- **PauseIf Demo Mode**:  If the game has a demo mode (AI plays the game after you wait a while on the title screen), make sure to find the address for it and add `mode != demo` or something similar in your achievements.

- **Resetting Happens**: Some emulators send some addresses in RAM a specific value when reset/reloaded. It's only for the first frame, but it can cause achievements to pop up, so you need to prepare for it. It's usually all one value like FF. You can see the value if you use Frame Advance / Next Frame while resetting the game.

- **Limitations**:  There's a 100 achievement cap, 400 point cap, and a character cap for single achievements (try not to put 50+ conditions in one achievement, that's more love than RetroAchievements can handle!).

- **Alt groups** (left side of editor) are used for "or" conditions. The core group is always there and must always be true with at least one alt group being completely true to get the achievement. The entire group is your "or" condition. More info on the [Achievement Logic Features page](Achievement-Logic-Features).

- **Avoid Achievement spam**. If a game has 100 levels, do not make an achievement for each level. Do every 25 or so.  It is generally looked down upon by RA's development team to code these "Filler" type Achievements.  If you intend to create a few progressive unlocks in this manner - the words: ("Easy", "Medium", "Hard") will help to put you in context.  Consider the time segment a casual player would unlock these progressive Achievements in.  If generally you could unlock all in a progressive set of Achievements of this nature in under half an hour as a casual player, that's filler design, and not recommended.

- **Be Creative and Fun**: Get as creative as possible with achievements. "Beat X without using/doing Y", "Beat X in 5 seconds", "3 heart run".  Be sure casual players can still get these with their best effort.  It isn't fun if its way too difficult for a casual player!  (See:  **Bonus Set Tips** below for the real challenges!). There is a whole page about [Achievement Design](Achievement-Design) that can give good advices on how to think about good achievements.

- **Glitchless, please!**: Do not make achievements requiring glitches.  Glitches, in most cases, corrupt and destabilize game memory and RAM.  They break the rest of the set to include. It is however, wise to code block walls stopping players from using them to get easy mastery. This is a topic of much debate on RA, since performing a game-breaking glitch sometimes requires a lot of player skill. Some glitches are possible on console-only, some on emulator-only.  For their inconsistency and instability in regards to memory, it is recommended that you blockwall them to protect the integrity of your set and its/your reputation.  (This is an exceptional issue in some GameBoy games, where playground talk in glitching your way to victory was prominent!)

- **We love Art**:  Pretty badges are rewarding badges! It should visually represent the achievement itself, or hint at the location in the game for secrets.  Matching to the game's art style works well.  Google Image searches for "Sprite Sheets" is an useful tip to include some game art. If you're a good graphics artist, updating badges is your time to shine! More info can be found at the [Badge and Icon Creation page](Badge-and-Icon-Creation).

- Uncheck "Show Decimal Values" in the Achievement Editor so you can enter the hex values you see in the Memory Viewer.  Its better than using a programmers calculator!

- **16-bit Secrets**: 16-bit requirements do not have to be used on an even number of RAM, they can be used in-between properly, even if 16-bit view doesn't show it right. Ex: 0 1 2 3 4 5, in 16-bit it's usually viewed as 10 32 54, but if you start the address at the 1 here in your requirement, "21" will be read by the achievement, even if 16-bit view in the memory viewer isn't showing it. It also works if it's the last address in the line(starting at F, going to 0).  Be aware that if you're coding for LE cores as well, you'll have to update this, too!  Always leave descriptive code notes for yourself or someone else.

- **Bit field Secrets**: Use single bits(0-7) for things that only change a single bit. In the Memory Viewer, when an address is selected, there will be "bits 0 1 2 3 4 5 6 7" above the addresses, and below those numbers will be either "0" or "1" like "0 0 0 0 0 0 0 0" if bit3 has a 1 under it, bit3=1 for that address. Single bit usage is very common for game events/unlocks/etc.. You'll want to use these in games where you can do things in different orders, dialogues, events, unlocks.. If you check for "8-bit x = 7" and someone did something different like skip something or get something extra, their 8-bit value will very likely be different because the single bits within are different and the achievement won't unlock, so in this case you check for specific bits inside the 8-bit address. Now if for example, item unlocks use all 8 bits of the 8-bit address, and you want to do "unlock all items," you can just do "8-bit x = 0xff" This may be confusing, but it's very important to understand.  Some games with limited memory space use bit fields a lot!  Its an important technique to learn.
