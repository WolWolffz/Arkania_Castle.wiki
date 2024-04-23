# Mecânicas de uma Partida

Aqui tratamos sobre as mecânicas a partir do momento que o jogador entrou em uma partida.
Dentro da partida o jogador terá para interagir: A mão, baralho, níveis, salas, caminhos, magicas, efeitos, habilidades, inimigos e tropas.

## Mapa/Fase

A fase consiste em um conjunto de salas em diferentes níveis, interligadas por caminhos. o objetivo é chegar ao topo. o jogador consegue ver toda a fase ao scrollar a tela.

## Mão

A mão do jogador é fixa na parte inferior da tela. a mão mostra as cartas que o jogador tem disponível para jogar. além disso, mostra a economia da partida (quantidade de mana disponível)

Como base, a mão do jogador consistirá de 4 (quatro) cartas quaisquer que serão sorteadas de seu baralho. As cartas jogadas vão para um "cemitério" quando utilizadas. Depois de utilizar todas as cartas, o "Cemitério" vai para o baralho novamente. Todo começo de turno, a mão do jogador é preenchida até o limite com cartas do baralho.

## Baralho 

O baralho do jogador é de onde as cartas virão pra a mão do jogador. Ele é montado antes da partida com uma quantidade máxima padrão de 30 cartas, em quaisquer combinação entre criaturas, mágicas e artefatos.

Não é possível para o jogador ver o baralho enquanto joga (para não saber a ordem em que as cartas virão).

## Mana

O jogador precisa gastar mana para invocar suas cartas. A quantidade de mana inicial é 4. A mana é preenchida até o limite todo começo de turno do jogador. O limite de mana pode ser modificado para aumentar com habilidades ou cartas. Podem existir cartas que utilizem mais que 4 de mana para serem invocadas, o que pode abrir possibilidades para certas estratégias ou mecânicas poderosas.

# Jogabilidade

no começo da partida, o jogador verá o nível e sacará 4 cartas do baralho sortido para sua mão. A jogabilidade é separada em etapas:

### Turno do Jogador

Em seu turno, o jogador poderá, em qualquer ordem e quantidade, jogar qualquer quantidade de cartas e mover qualquer quantidade de aliados dentro de salas que ainda não se moveram.

Para mover os aliados, o jogador deve selecionar uma sala de origem contendo aliados e, em seguida, uma sala de destino que tenha um caminho disponível interligando ambas. Dessa forma, todas as tropas na sala de origem irão passar pelo caminho até a sala de destino. Quando se movimentam, também haverão prioridades com relação a quais tropas passam para a sala e em qual quantidade, a depender da disponibilidade.

Caso a quantidade de criaturas da sala de origem exceda a capacidade da sala de origem, o jogo priorizará as criaturas na ordem: maior vida atual > maior ataque > maior vida total > menor custo > sorteio aleatório.

### Turno de Combate

Após finalizar o turno do jogador, todas as criaturas que estiverem nas mesmas salas (ou não, a depender de efeitos e habilidades) irão se combater. A ordem de ação no combate é: atacar tropas com maior vida > atacar artefatos.

A mecânica de combate pode se dirigir da seguinte forma:

1. O jogo olhará a lista de criaturas dentro das salas

2. Dado um combate, o jogo olhará qual lado tem mais criaturas (tropas ou inimigos)

3. Começando pelo lado que tiver mais criaturas, o jogo ordenará a lista por valor de ataque em ordem decrescente

4. Se não houver maior quantidade, tropas aliadas tem prioridade

5. O lado defensor será ordenado em uma lista por valor de vida atual em ordem decrescente

6. Antes de atacar, o jogo olhará para a sua e outras salas em busca de condições especiais (criaturas que dão defesa, que atacam em outros níveis, etc)

7. Tendo essas listas, o primeiro da lista de ataque atacará o primeiro da lista de defesa. Ou seja, o mais forte atacará quem tem mais vida.

8. Ao se atacarem, ambos subtrairão seus danos de suas vidas.

9. O atacante será removido da lista de combate e, se morrer, da lista da sala em que está (kill).

10. O defensor será removido da lista da sala se tiver morrido. Se não, ele permanece.

11. A lista de defensores será reordenada pela ordem decrescente de vida novamente.

12. Agora, quem está no topo da lista de atacante atacará o primeiro da lista de defensores.

13. Isso se repete até toda a lista de atacantes se esgotar ou toda a lista de defensores morrer.

### Turno dos Inimigos

Na vez dos inimigos, novos inimigos surgirão das origens e descerão as salas por algum caminho. Efeitos especiais e artefatos que estejam relacionados ao inimigo também ativarão nesse turno.

Depois do turno dos inimigos, voltará para o turno do jogador

### Fases de Boss

Fases de boss podem ter mecânicas diferentes a depender do boss. Contudo, para vencer uma fase, ao invés de apenas ser necessário subir uma tropa qualquer através da última sala, é necessário subir tropas suficientes para que uma barra de vida do boss seja diminuída até 0. Mais precisamente, cada tropa que subir para a sala final irá desferir seu dano na vida do boss.