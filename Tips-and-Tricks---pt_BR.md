**link para texto em inglês:** https://github.com/RetroAchievements/docs/wiki/Tips-and-Tricks
***


## Naming Convention Tips
(nomes e sugestões)

- **Sem símbolos**: Não use caracteres acentuados / especiais como o "é" no Pokémon, pois eles atualmente quebram algumas coisas (como alimentação). Eles também não estão visíveis na pesquisa sem o caracter especial.

- **Sem Emojis**: Não utilize os códigos Universal Emoji da UTF-8 em seus nomes de achievements ou configure nomes, pois a exibição desses códigos é totalmente dependente da plataforma (i. E .: Mac OSX, Windows, Linux, iOS, Android e navegador).

- **Lembre-se do seu Inglês**: evite erros de gramática. Como o RetroAchievements é uma comunidade internacional, usar o English for Code Notes é uma boa prática, pois outro desenvolvedor pode usar suas anotações no futuro. Se o inglês não for o seu primeiro idioma, a execução de seus títulos, nomes e notas de código através de um corretor ortográfico ajudará. É um passo extra para aqueles que têm dificuldade com a língua inglesa, mas a quantidade de cuidados e atenção reflete suas qualidades positivas como desenvolvedor.

## ROM Selection Tips
(Dicas de seleção de ROM)

- **Seleção de região**: Escolha as ROM de lançamento do `` NTSC USA`` se disponíveis, porque 60 FPS é uma experiência de jogo mais suave. Os lançamentos `` PAL European`` são executados em 50 FPS, e devem ser evitados na maioria dos casos. Os lançamentos do "NTSC Japan`" também são executados em 60 FPS, mas é apenas a melhor opção se o jogo fosse uma versão exclusiva do Japão. Caso precise recorrer a um jogo de lançamento, `` PAL European`` deve ser um caso de último recurso (apenas exclusivo para a Europa) e normalmente é um número muito seleto de jogos *únicos* da biblioteca do console inteiro.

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

Exemplo: AB CD WX YZ primeiro leva os bits de A, os flui como se estivesse olhando para eles em um espelho, B bits, virou-os, C's bits ... etc, até Z, e então se torna WXYZ ABCD com os bytes do seu último passo.

Para adicionar o suporte LE, você estará escrevendo uma condição do núcleo falso (Mem 0x000001 = Mem 0x000001), copiando suas condições originais não-LE com um 'PauseIf` na parte superior em uma Alt, copie as mesmas condições para a outra. Ambos os 'PauseIf`s conterão um cheque olhando para um endereço de memória que nunca muda para ver se o seu valor de 16 bits teve o seu pedido de bytes alterado (Pense nisso como " `PauseIf` não estou no núcleo LE" e "`PauseIf` eu sou" nas condições alt).

Um funcionará se o jogador estiver executando em um núcleo LE, o outro não. Em seguida, você executará a matemática que descrevi acima nos valores que você está procurando no "`PauseIf`, não estou no LE core" Alt, e atualizando-o.

Confuso? Sim. É por isso que a maioria dos iniciantes e desenvolvedores intermediários não deve se preocupar.


## Achievement Creation Tips
(Dicas de criação de achievements)

- **Nunca use / Evite usar apenas uma condição, tanto quanto você puder**. Ao usar apenas uma condição, o achievement provavelmente irá aparecer na hora errada. Este é o ** erro mais comum por um desenvolvedor **, resultando em "Popped at the Wrong Time", fundamentado em Bug Tickets recebidos em RetroAchievements.org. Escreva suas realizações com profundidade.

- **PauseIf Demo Mode**:  Se o jogo tiver um modo de demonstração (AI joga o jogo depois de esperar um pouco na tela de título), assegure-se de encontrar o endereço para ele e adicione `mode! = Demo` ou algo semelhante em suas realizações.

- **Reiniciar Acontece**: Alguns emuladores enviam alguns endereços na RAM um valor específico quando reiniciados / recarregados. É apenas para o primeiro quadro, mas pode fazer com que os achievements apareçam, então você precisa se preparar para isso. Geralmente, é um valor como o FF. Você pode ver o valor se você usar Frame Advance / Next Frame ao reiniciar o jogo.

- **Limitações**:  Há um limite de 100 achievements, um teto de 400 pontos e uma capa de personagem para conquistas únicas (tente não colocar mais de 50 condições em uma conquista, é muito amor para que o RetroAchievements possa lidar!).

- **Alt groups** (lado esquerdo do editor) são usados para "ou" condições. O grupo central está sempre lá e deve sempre ser verdade com pelo menos um grupo alt sendo completamente verdadeiro para obter um achievement. O grupo inteiro é sua/ ou sera sua condição. Mais informações sobre a página  [Achievement Logic Features page](Achievement-Logic-Features).

- **Evite o spam de achievement**. Se um jogo tiver 100 níveis, não faça um achievement para cada nível. Faça a cada 25 ou mais. Geralmente, é avaliado pela equipe de desenvolvimento da RA para codificar esses achievements do tipo "Filler". Se você pretende criar alguns desbloqueios progressivos desta maneira - as palavras: ("Fácil", "Médio", "Difícil") ajudarão a colocá-lo em contexto. Considere o segmento de tempo que um jogador casual desbloquearia esses achievements progressivos. Se, em geral, você poderia desbloquear tudo em um conjunto progressivo de achievements desta natureza em menos de meia hora como jogador casual, design de preenchimento e não recomendado.

- **Seja criativo e divertido**: Seja tão criativo quanto possível com achievements. "Beat X sem usar / fazer Y", "Beat X em 5 segundos", "3 heart run". Certifique-se de que os jogadores ocasionais ainda podem obter estes com seu melhor esforço. Não é divertido se for muito difícil para um jogador casual! (Veja: **Dicas de bônus** abaixo para os desafios reais!). Há uma página inteira sobre [Achievement Design](Achievement-Design) que pode dar bons conselhos sobre como pensar sobre bons achievements.

- **Glitchless, please!**: Não faça achievements que exijam falhas. As falhas, na maioria dos casos, corrompem e desestabilizam a memória do jogo e a RAM. Eles quebram o resto do conjunto para incluir. No entanto, é aconselhável codificar as paredes do bloco impedindo os jogadores de usá-los para obter um domínio fácil. Este é um tema de muito debate no RA, uma vez que o achievement dá uma falha de quebra do jogo às vezes requer muita habilidade de jogador. Algumas falhas são possíveis apenas no console, algumas apenas em emulador. Por sua inconsistência e instabilidade em relação à memória, é recomendável bloqueá-los para proteger a integridade do seu conjunto e sua reputação. (Este é um problema excepcional em alguns jogos do GameBoy, onde o playground falou em seu caminho para a vitória foi prominente!)

- **Nós amamos arte**: Emblemas bonitos são emblemas gratificantes! Ele deve representar visualmente a realização em si, ou sugerir o local no jogo para os segredos. Corresponder ao estilo de arte do jogo funciona bem. O Google Image busca "Sprite Sheets" é uma dica útil para incluir alguma arte do jogo. Se você é um bom artista gráfico, atualizar emblemas é o seu tempo para brilhar! Mais informações podem ser encontradas na [Badge and Icon Creation page](Badge-and-Icon-Creation).

- Desmarque "Show Decimal Values" no Achievement Editor para que você possa inserir os valores hexadecimais que você vê no Visualizador de memória. É melhor do que usar a calculadora de um programador!

- **16-bit segredos**: Os requisitos de 16 bits não precisam ser usados em um número par de RAM, eles podem ser usados adequadamente, mesmo que a visualização de 16 bits não o mostre corretamente. Ex: 0 1 2 3 4 5, em 16 bits geralmente é visto como 10 32 54, mas se você começar o endereço no 1 aqui em sua exigência, "21" será lido pela conquista, mesmo que seja de 16 bits A visualização no visor de memória não está mostrando isso. Também funciona se é o último endereço na linha (começando em F, indo para 0). Esteja ciente de que, se você estiver codificando por núcleos LE, você também precisará atualizar isso! Sempre deixe notas de código descritivo para si ou para outra pessoa.

- **Bit field segredos**: Use bits simples (0-7) para coisas que apenas alteram um único bit. No Memory Viewer, quando um endereço é selecionado, haverá "bits 0 1 2 3 4 5 6 7" acima dos endereços, e abaixo desses números serão "0" ou "1" como "0 0 0 0 0 0 0 0 "se bit3 tiver um 1 abaixo dele, bit3 = 1 para esse endereço. O uso de um único bit é muito comum para eventos / desbloqueios de jogos / etc. Você vai querer usar estes em jogos onde você pode fazer coisas em diferentes ordens, diálogos, eventos, desbloqueios .. Se você verificar "8 bits x = 7 "e alguém fez algo diferente, como saltar algo ou obter algo extra, seu valor de 8 bits provavelmente será diferente porque os únicos bits dentro são diferentes e a conquista não será desbloqueada, então neste caso você verifique se há bits específicos dentro o endereço de 8 bits. Agora, se, por exemplo, os desbloqueios de itens usam todos os 8 bits do endereço de 8 bits e você quer fazer "desbloquear todos os itens", você pode apenas fazer "8 bits x = 0xff" Isso pode ser confuso, mas é muito importante para entender. Alguns jogos com espaço de memória limitado usam muito os campos de bits! É uma técnica importante para aprender.