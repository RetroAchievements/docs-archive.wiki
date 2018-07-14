# Recursos de lógica para achievements

Link para o texto em inglês: [Achievement Logic Features](Achievement-Logic-Features)


Existem várias ferramentas e opções disponíveis para o desenvolvedor, saber como utilizá-las adequadamente melhorará a qualidade de seus sets. Essas ferramentas/opções podem ser usadas no Achievement Editor:

![achievement_editor](https://user-images.githubusercontent.com/8508804/33130013-0eb07d96-cf79-11e7-8f73-6d737dfe5e16.png)

Para ajuda sobre esses, o nosso servidor do [Discord](https://discordapp.com/invite/TdfC3r7) estará sempre aberto para ajudar.

## Valores Delta

Um valor `Delta` é o valor do *frame* anterior.

Exemplos de como ele pode ser usado:

* Detectar se o nível foi aumentado: `level > delta level`. Significa que "o nível atual é maior que o nível do frame anterior".
* Detectar danos: `health < delta health`. Significa que "a saúde atual é menor do que a saúde do frame anterior". Ou você pode apenas tornar o valor do frame anterior um requisito. `delta health = 1` significa que "o valor do frame anterior para a saúde deve ser 1".
Você pode ver como isso funciona no [Exemplos Reais](Real-Examples-pt_BR)

## Hit Counts

No Achievement Editor, o campo do lado direito é Hit Count.

Zero é o valor padrão. Isso significa que a condição deve ser verdadeira quando a conquista aparecer.

Se você definir manualmente uma contagem (hit), por exemplo 1, significa que a condição deve ser verdadeira por pelo menos 1 frame e, uma vez que a contagem de *hits* seja atendida, ela não precisa ser atendida novamente em outro momento.

**ATENÇÃO**: se uma condição tiver uma contagem de hits e atingir o número necessário, esta condição não é mais testada. Ela é verdadeira e permanece verdadeira, **A MENOS** que você tenha um `Reset If`, o qual discutiremos abaixo.

Você pode ver como isso funciona no [Exemplos Reais](Real-Examples-pt_BR)

## Special Flags

No Achievement Editor, é o campo intitulado como **Special?**.

Essas flags condicionais só funcionam se você definir uma contagem de hits para uma condição.

### `PauseIf`

Isso pausará a atividade para todas as condições no mesmo grupo.

**Nota**: tenha em mente que isso **não** irá pausar as condições em outros grupos.

O `PauseIf` é usado para pausar a contagem de hits em uma situação específica (como pausar o jogo). É usado quando você deseja manter a contagem de hits previamente conquistada, mas não deseja reiniciá-la quando alguém simplesmente faz uma pausa no jogo, por exemplo.

### `ResetIf`

Isso irá zerar a contagem de hits para todas condições em que você definiu uma contagem de hits. Ele é muito mais comum de usar do que `PauseIf`

**Nota**: Ao contrário do `PauseIf`, le irá zerar as condições em **todos os grupos**

Você pode ver como isso funciona no [Real Examples](Real-Examples-pt_BR)





### `Add Source`

Quando uma condição tem a flag `Add Source` o valor daquele endereço de memória é adicionado ao valor do endereço na condição logo abaixo, e a comparação é feita na condição abaixo daquela com o `Add Source`. Isso pode soar um pouco confuso, mas o exemplo a seguir vai esclarecer como funciona:

![Add Source Example](https://user-images.githubusercontent.com/8508804/42702176-169aaf44-869f-11e8-979c-487a040e0145.png)

Neste exemplo o valor em `0x8010` será adicionado ao valor em `0x8020` e a comparação é se esta soma é maior ou igual a zero.

Se o valor em `0x8010` é `1` e o valor em `0x8020` é `2`, a comparação será `1 + 2 > 0`, ou `3 > 0`.

**Nota**: todos os campos de comparação na condição com a flag `Add Source` são ignorados.

Tentando resumir esta explicação com uma imagem:

![Add Source Explained](https://user-images.githubusercontent.com/8508804/42702180-1712bca0-869f-11e8-9949-11021fa891bb.png)

**Nota**: você pode usar `Add Source` para somar mais endereços, como no exempo abaixo:

![addsource1](https://user-images.githubusercontent.com/8508804/42702178-16c6d97a-869f-11e8-9c0d-84ef42ec4867.png)


### `Sub Source`

Funciona muito semelhante ao `Add Source`, porém o `Sub Source` faz o valor naquele endereço de memória ser negativo.

**Nota 1**: `Sub Source` **NÃO** é um flag de subtração. Ele apenas torna o valor negativo.
 
**Nota 2**: A linha final (sem `Add Source` ou `Sub Source`) ainda é **adicionada** para a comparação final.

Usando aquele [exemplo de uso de `Add Source` example](#add-source), se nós o substituíssemos por `Sub Source` e com os mesmos valores (`valor(0x8010) = 1` e `valor(0x8020) = 2`), a comparação seria `-1 + 2 > 0`, or `1 > 0`.


### `Add Hits`

Adiciona o hitcount da condição atual à próxima condição. O hitcount total será usado quando 

Adds the hit count for the current condition to the next achievement condition. The total hit count will be used when determining if the target hit count for the next non-`Add Hits` condition is met. If the next non-`Add Hits` condition does not have a hit target, the `Add Hits` condition has no effect on the achievement.

All fields are supported on an `Add Hits` condition. If the condition is met, the hit count for the condition is incremented (and will stop incrementing if a target hit count is specified). 

The `Add Hits` condition does not have to be true for the achievement to trigger. The next non-`Add Hits` condition does, which is affected by the `Add Hits` condition.

#### Combining Special Flags

*Coming in 0.73*

`ResetIf` and `PauseIf` can be applied to a condition following any number of `Add Hits`, `Add Source`, or `Sub Source` conditions. 

Going back to the [`Add Source` example](#add-source) above, if `ResetIf` were applied to condition 2, the achievement would reset because `1 + 2 > 0`.






## Groups

Os achievements podem ter grupos adicionados a eles que podem atuar como requisitos alternativos para desbloquear um achievement. Estes são chamados de  **Alt Groups**.

Uma coisa extremamente importante a notar: para uma conquista desbloquear, deve ter o **Core group E pelo menos um Alt group ser verdadeiro**. Se não houver nenhum grupo Alt presente, apenas as condições do Core group's precisam ser verdadeiras.

**Dica**: devido ao grupo Core sempre precisar ser verdadeiro, normalmente você colocaria lá condições que sejam à todos os requisitos alternativos. No entanto, um truque que você pode usar para basicamente para ignorar a necessidade de um grupo Core é dar-lhe uma condição que é sempre verdadeira, como:

`Mem 0x0001 = Mem 0x0001`

Como o grupo Core agora é sempre verdadeiro, agora você pode se concentrar em diferenciar os grupos Alt.
