## Recursos de lógica para logros (achievements)

Link para o texto em inglês: https://github.com/RetroAchievements/docs/wiki/Achievement-Logic-Features


***

Existem várias ferramentas e opções disponíveis para um desenvolvedor. Saber como corretamente utilizá-los irá melhorar a qualidade de seus sets. Essas ferramentas/opções pode ser usadas no Achievement Editor:

![achievement_editor](https://user-images.githubusercontent.com/8508804/33130013-0eb07d96-cf79-11e7-8f73-6d737dfe5e16.png)

Para mais ajuda em relação a estes, nosso [Discord Server](https://discordapp.com/invite/TdfC3r7) está sempre aberto para assistência.

## Delta Values (Valores Delta)

Um valor `Delta` é o valor do frame anterior.

Exemplos de como ele pode ser usado:

- Detectar se o nível foi aumentado: `level > delta level`. Significa "o nível atual é maior do que o nível do frame anterior".
- Detectar danos: `health < delta health`. Significa "saúde atual é menor do que a saúde do quadro anterior". Ou você pode apenas fazer do frame anterior um requisito de valor. `health delta = 1` significa "valor do frame anterior para a saúde deve ser 1, quando o achievement aparece."

Você pode ver como ele funciona na [Real Examples page](Real-Examples).

## Hit Counts (Contagem de Golpes)

No Achievement Editor, o campo na extrema direita é o Hit Count (hits).

Zero é o padrão. Isso significa que esta condição deve ser feita quando a conquista (achievement) aparecer.

Se você definir uma contagem de hits como 1, significa que a condição deve ser feita para pelo menos 1 frame, uma vez que a contagem de hits seja feita, não precisa ser feita novamente em qualquer outro momento.

**ATENÇÃO**: se uma condição tiver uma contagem de hits e atingir o número necessário, esta condição não é mais testada. É verdade , **A MENOS** que você tenha um `Reset If`, o qual discutiremos abaixo.

Você pode ver como isso funciona no [Real Examples page](Real-Examples).

## Special Flags (Flags Especiais)

No Achievement Editor, há um campo intitulado como **Special?**

Essas condições de flags só funcionam se você definir uma contagem de hits (manualmente) para uma condição.

### `PauseIf`

Isso pausará a atividade para todas as condições no mesmo grupo.

**Nota**: Tenha em mente que isso **não irá** pausar as condições em outros grupos.

O `PauseIf` é usado para pausar a contagem de hits crescente durante uma situação específica (como pausar o jogo). É usado quando você deseja manter a contagem de hits previamente conquistada, mas não deseja reiniciá-la quando alguém simplesmente faz uma pausa no jogo, por exemplo.

### `ResetIf`

Isso irá redefinir a contagem de hits para as condições em que você definiu uma contagem de hits manual. É muito mais comum de usar do que o `PauseIf`.

**Nota**: Ao contrário do *PauseIf*, isso irá redefinir as condições em **todos os grupos**.

Você pode ver como isso funciona no [Real Examples page](Real-Examples).

### N64 Special Flags (N64 Flags Especiais)

Ao desenvolver para o N64, existem "arithmetic flag operations" adicionais que podem ser usadas. Esses flags são atualmente exclusivos do N64. Por favor, note que qualquer condição com sinalizadores aritméticos (arithmetic flag) sempre é considerada verdadeira, independentemente dos valores de comparação.

#### `Add Source`

Adicionará o valor da fonte ao campo denominado "Memory" para a próxima condição do achievement. O valor total será usado na próxima condição de conquista (achievement).

#### `Sub Source`

Funciona de forma semelhante ao *Add Source*, mas subtrai o valor de origem.

#### `Add Hits`

Adicionará a contagem de hits atual à próxima condição. O valor de sucesso total será usado na próxima condição do achievement.

![Add Source Example](https://i.imgur.com/7rMkSNt.png)

Neste exemplo, as condições # 1 e # 2 terão seus valores (`5` e `3` respectivamente) adicionados até atingir a condição #3. Nesse ponto, o valor contido no `Memory` será `5 + 3 + 20`, e um novo valor será `28`. A condição # 3 agora será *verdadeira* e será lida como: `28 > 20`

## Groups (Grupos)

Os achievements podem ter grupos adicionados a eles que podem atuar como requisitos alternativos para desbloquear uma conquista (achievement). Estes são chamados *Alt Groups*.

Uma coisa extremamente importante a observar: para um achievement ser desbloqueado, deve ter **Core group AND at least one Alt group be true (O grupo principal e, pelo menos um grupo Alt devem ser verdadeiros).** Se não houver nenhum grupo Alt presente, apenas as condições do grupo núcleo (Core group's) precisam ser verdadeiras.

**Dica:** Como o grupo Core sempre precisa estar ativo, normalmente você colocaria condições lá que são comuns entre todos os requisitos alternativos. No entanto, um truque que você pode usar basicamente para ignorar a necessidade de um grupo Core é dar-lhe uma condição que é sempre verdade, como:

`Mem 0x0001 = Mem 0x0001`

Como o grupo Core agora é sempre verdadeiro, agora você pode se concentrar em diferenciar os grupos Alt.
