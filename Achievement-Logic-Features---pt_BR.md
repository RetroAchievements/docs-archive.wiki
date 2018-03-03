# Achievement Logic Features 

***

# Características da lógica para achievements

Link para o texto em inglês:https://github.com/RetroAchievements/docs/wiki/Achievement-Logic-Features


Existem várias ferramentas e opções disponíveis para um desenvolvedor. Saber como utilizá-los adequadamente melhorará a qualidade de seus conjuntos (sets). Essas ferramentas / opções podem ser usadas no Achievement Editor:

![](https://user-images.githubusercontent.com/8508804/33130013-0eb07d96-cf79-11e7-8f73-6d737dfe5e16.png)

Para obter mais ajuda sobre estes, nosso servidor [Discord](https://discordapp.com/invite/TdfC3r7) está sempre aberto para assistência.

# Delta Values
(valores delta)

Um valor `Delta` é o valor do quadro anterior.

Exemplos de como ele pode ser usado:

* Detectar se o nível foi aumentado: `nível> nível delta`. Significa que "o nível atual é maior que o nível do quadro anterior".
* Detectar danos: `health <delta health`. Significa que "a saúde atual é menor do que a saúde do quadro anterior". Ou você pode apenas tornar o valor do quadro anterior um requisito. `health delta = 1` significa que "o valor do quadro anterior para a saúde deve ser 1 quando a conquista aparecer".
Você pode ver como isso funciona no [Real Examples](https://github.com/RetroAchievements/docs/wiki/Real-Examples)

# Hit Counts
(contagem de hits)

No Achievement editor, o campo do lado direito é Hit Count.

Zero é o valor padrão. Isso significa que a condição deve ser verdadeira quando a conquista aparecer.

Se você definir uma contagem (hit) de bate-papo manual, como 1, significa que a condição deve ser verdadeira para pelo menos 1 quadro e, uma vez que a contagem de batidas (hits) seja atendida, não precisa ser atendida novamente em qualquer outro momento.

**ATENÇÃO**: se uma condição tiver uma contagem de batidas e atingir o número necessário, esta condição não é mais testada. É verdade e permanece verdadeiro, **A MENOS** que você tenha um `Reset If`, o qual discutiremos abaixo.

Você pode ver como isso funciona no [Real Examples](https://github.com/RetroAchievements/docs/wiki/Real-Examples)

# Special Flags

No Achievement editor, é o campo intitulado como **especial**?

Essas condições de flags só funcionam se você definir uma contagem de hits manual para uma condição.

`PauseIf`
Isso pausará a atividade para todas as condições no mesmo grupo.

**Nota**: tenha em mente que isso **não** irá pausar as condições em outros grupos.

O `PauseIf` é usado para pausar a contagem de hits em uma situação específica (como pausar o jogo). É usado quando você deseja manter a contagem de hits previamente conquistada, mas não deseja reiniciá-la quando alguém simplesmente faz uma pausa no jogo, por exemplo.

`ResetIf`
Isso irá redefinir a contagem de hits para as condições em que você definiu uma contagem de hits manual. É muito mais comum usar do que `PauseIf`

**Nota**: Ao contrário do `PauseIf`, isso irá redefinir as condições em **todos os grupos**

Você pode ver como isso funciona no [Real Examples](https://github.com/RetroAchievements/docs/wiki/Real-Examples)

# N64 Special Flags

Ao desenvolver para o  **N64**, existem "operações de flags aritméticas" ("arithmetic flag operations") adicionais que podem ser usadas. Esses flags são atualmente exclusivos do N64. Por favor, note que qualquer condição com flags aritméticos sempre é considerada verdadeira, independentemente dos valores de comparação.

`Add Source`
Adicionará o valor da fonte no campo denominado `Memory` à próxima condição de realização. O valor total será usado na próxima condição de conquista.

`Sub Source`
Funciona de forma semelhante ao Add Source, mas subtrai o valor de origem.

`Add Hits`
Adicionará a contagem de hits atual à próxima condição. O valor de sucesso total será usado na próxima condição de achievement.

![](https://camo.githubusercontent.com/61485b9cecac30508fd3f3a788dbee448667ff1a/68747470733a2f2f692e696d6775722e636f6d2f37724d6b534e742e706e67)

Neste exemplo, as condições # 1 e # 2 terão seus valores (`5` e `3`, respectivamente) adicionados até atingir a condição # 3. Nesse ponto, o valor contido no campo `Memory` será `5 + 3 + 20`, e o valor novo será `28`. A condição # 3 será verdadeira e será lida como: `28> 20`

# Groups
(grupos)

As realizações podem ter grupos adicionados a eles que podem atuar como requisitos alternativos para desbloquear um achievement. Estes são chamados de  __Alt Groups__.

Uma coisa extremamente importante a notar: para uma conquista desbloquear, deve ter o **Core group E pelo menos um Alt group ser verdade**. Se não houver nenhum grupo Alt presente, apenas as condições do Core group's devem ser verdadeiras.

**Dica**: porque o grupo Core sempre precisa estar ativo, normalmente você colocaria condições lá que sejam comuns entre todos os requisitos alternativos. No entanto, um truque que você pode usar basicamente para ignorar a necessidade de um grupo Core é dar-lhe uma condição que é sempre verdade, como:

`Mem 0x0001 = Mem 0x0001`

Como o grupo Core agora é sempre verdadeiro, e agora você pode se concentrar em diferenciar os grupos Alt.
