# Estado de Presença

**link para texto em inglês:** [Rich Presence_english](https://github.com/RetroAchievements/docs/wiki/Rich-Presence)

## Introdução

O Estado de Presença __(EP)__, ou __(RE)__ pelas siglas em inglês, é uma breve visão geral do que os jogadores ativos estão fazendo atualmente em seu jogo. Para ter RP em um jogo, você precisa de um __Script (roteiro) do Estado de Presença (SEP) ou, Rich Presence Script (RPS)__, pelas siglas em inglês, criado pelos Desenvolvedores. O Script verifica a memória do jogo do jogador e como programado relata os valores de certos endereços com definições atribuídas pelo Desenvolvedor, como em qual estágio o jogador está, quantas vidas eles têm, se o jogo está em pausa, que modo de jogo eles estão jogando, o que o jogador realizou, etc. Esta informação é reportada de volta ao site. __Todo jogo publicado precisa de pelo menos um (SEP)(RPS) básico.__

__Exemplo de EP em ação:__

![](https://camo.githubusercontent.com/cc1e8cea190f192a5b3beb2e5a700f068615a342/68747470733a2f2f692e696d6775722e636f6d2f4535303937737a2e706e67)

Para ver o EP ao vivo em um jogo, clique no menu RetroAchievements no seu emulador e clique em __Rich Presence Monitor.__ Uma pequena janela mostrará seu EP ativo. (Bom para depuração)

![](https://camo.githubusercontent.com/1415c78f7c231279dc6f2ea74f21973195359e96/68747470733a2f2f692e696d6775722e636f6d2f586b435a6f4c472e706e67)

A melhor maneira de entender o Estado de Presença é olhar para vários exemplos no jogo, olhar para os endereços usados e ver como o texto é exibido no Rich Presence Monitor e no site.

## Como funciona?

Toda vez que um jogo é iniciado, ele busca os achievements em um arquivo 'patch' para a ROM, que detalha todos ss achievements e endereços de memória (e leaderboards) que podem ser observados. Ele também solicitará um Rich Presence Script para a ROM atualmente carregada. O emulador informará o site a cada 120 segundos. Da mesma forma, a cada 120 segundos mais ou menos, a caixa de 'jogadores ativos' no frontpage será atualizada, detalhando a última atividade conhecida de todos os jogadores ativos. Se não houver um script do estado de presença, o texto estará "ganhando achievements" se estiver jogando um jogo com achievements, "jogando [jogo]" se estiver jogando sem achievements ou "desenvolvendo achievements" se a caixa de diálogo de memória estiver aberta e visível.

O SEP ou RPS pelas siglas em inglês, para cada jogo pode ser encontrado na seção de desenvolvimento na página de cada jogo:

![](https://camo.githubusercontent.com/cc05291f1f0da98ef8fd429fbdd6f201735c3edb/68747470733a2f2f692e696d6775722e636f6d2f7371784f6a794c2e706e67)

![](https://camo.githubusercontent.com/5b5837925fd7507fd47f1e25ff000e68d568d980/68747470733a2f2f692e696d6775722e636f6d2f6537716f614e782e706e67)

## Exemplo (Super Mario Bros.)

```Format:Digit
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
@Mode(0xh770)@Paused(0xh776)@Star(0xM79f_0xN79f_0xo79f_0xP79f_0xQ79f_0xR79f)@Powerup(0xh0756) Mario in @Digit(0xh75f_v1)-@Digit(0xh75c_v1)@Swimming(0xh704)@Status(0xhe), 🚶:@Digit(0xh75a_v1), @Quest(0xh7fc) Quest```

