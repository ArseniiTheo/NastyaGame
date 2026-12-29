# GUIA — Lugares, conversas e integração

Complementa o PROMPT.md. A prioridade continua a ser o telemóvel. O texto do jogo é em russo; a coluna PT é só para revisão e não aparece no jogo.

## 1. Grelha dos mapas

Resolução lógica 192×320, blocos de 16 px (12 colunas × 20 linhas), ampliada até caber no ecrã. Os botões táteis não podem tapar objetos.

Legenda: `#` parede/obstáculo · `.` chão · `S` início · `X` saída · `C` cão · `A` Арсений · `1 2 3` itens ou pontos de minijogo · `E` enigma · `B` barra · `F` barra falsa · `W` peso deslizante

## 2. Lugares

### L0 — Quarto sombrio (prólogo)
Cama, relógio à meia-noite, janela com lua, velas. Objetivo: abrir a porta.
Interações: `1` relógio, `2` cama, `3` espelho. A porta abre depois de ver o relógio.
```map L0
############
#####X######
#..........#
#.1......3.#
#..........#
#...####...#
#..........#
#....C.....#
#..........#
#..........#
###......###
###......###
#..........#
#.22.......#
#.##..S....#
#.##.......#
#..........#
#..........#
#..........#
############
```

### L1 — Лес потерянных повторений
Árvores negras, nevoeiro, partículas roxas. Recolher `1 2 3`, resolver `E`, chegar a `X`.
Enigma: três pedras com os números 3, 1 e 2; tocar pela ordem 1, 2, 3 (como repetições). Erro reinicia as pedras.
Acontecimentos inesperados: ao recolher cada fragmento, mostrar uma fala cómica e uma animação curta: o bulldog espirra e espalha folhas; uma pinha pisca para a Настя; o cão encontra uma migalha e trata-a como troféu. Estes eventos não alteram o contador nem bloqueiam a rota.
```map L1
############
#####X######
#####E######
#..........#
#.3..##....#
#....##....#
###......###
#......##..#
#.##...##2.#
#.##.......#
#......##..#
#..###.....#
#..........#
#.1...##...#
##....##..##
#..........#
#...##.....#
#....C.....#
#....S.....#
############
```

### L2 — Заброшенный спортзал
Espelhos partidos, máquinas enferrujadas, néon roxo. Falar com `A`; fazer os minijogos `1 2 3`; sair por `X`.
```map L2
############
#####X######
#..........#
#....A.....#
#..........#
#.##....##.#
#.##.1..##.#
#..........#
#..........#
#.##....##.#
#.##..2.##.#
#..........#
#..........#
#.##....##.#
#.##.3..##.#
#..........#
#..........#
#....C.....#
#....S.....#
############
```

### L3 — Испытание Арсения
Ginásio inundado de luz vermelha. Fases por ordem: apanhar 5 garrafas (`1`), atravessar os pesos `W`, escolher a barra verdadeira `B` entre as falsas `F`, tirar o cão `C` de cima do banco.
```map L3
############
#####X######
#..........#
#....C.....#
#..........#
#.F...B..F.#
#..........#
######..####
#..W.......#
#..........#
#.......W..#
#..........#
#..W.......#
######..####
#.1......1.#
#....1.....#
#.1......1.#
#..........#
#....S..A..#
############
```

### L4 — Последняя перекладина
Sala enorme, escura, um foco de luz sobre `B`, velas e vitrais. Sem obstáculos.
```map L4
############
#..........#
#..........#
#..........#
#..........#
#..........#
#....B.....#
#..........#
#..C....A..#
#..........#
#..........#
#..........#
#..........#
#..........#
#..........#
#..........#
#..........#
#..........#
#....S.....#
############
```

### L5 — Festa gótica
O mesmo cenário de L4 com balões pretos e roxos, bolo, velas e confettis. Usar `cena_final_grupo.png`.

## 3. Conversas

Retratos: `retrato_nastya`, `retrato_arseniy`; para o cão usar `cao_1`. Um toque completa a linha; outro avança.

| ID | Quem | RU | PT |
|---|---|---|---|
| p01 | Система | Тебе исполнился 21 год. Но проклятие всё ещё не снято. | Fizeste 21 anos, mas a maldição continua. |
| p02 | Настя | Полночь. Прекрасное время, чтобы ничего не делать. | Meia-noite. Ótima hora para não fazer nada. |
| p03 | Бульдог | Гав! Гав! | Au! Au! |
| p04 | Настя | Если это про пророчество, я сплю. | Se é sobre a profecia, estou a dormir. |
| p05 | Система | Найди выход. Начни с часов. | Encontra a saída. Começa pelo relógio. |
| p06 | Настя | Кровать зовёт меня. Она единственная меня понимает. | A cama chama por mim. |
| p07 | Настя | Выгляжу отлично. Подтягиваться не обязательно. | Estou ótima. Elevações são dispensáveis. |
| f01 | Система | Лес потерянных повторений. Собери три осколка мотивации. | Recolhe três fragmentos de motivação. |
| f02 | Настя | Осколки мотивации? У меня и целой не было. | Nunca tive motivação inteira. |
| f03 | Система | Найден осколок: «Начну с понедельника». | Fragmento: começo na segunda. |
| f04 | Система | Найден осколок: «Ещё пять минут». | Fragmento: mais cinco minutos. |
| f05 | Система | Найден осколок: «Ладно, один раз». | Fragmento: está bem, só uma vez. |
| f06 | Система | Камни ждут. Считай повторения по порядку. | Conta as repetições por ordem. |
| f07 | Настя | Неправильно. Камни смотрят с осуждением. | Errado. As pedras julgam-me. |
| f08 | Настя | Открылось. Я гений. Без единого подтяга. | Abriu. Sou um génio. |
| g01 | Арсений | Ну что, Настя, готова подтянуться? | Pronta para uma elevação? |
| g02 | Настя | Нет. | Não. |
| g03 | Арсений | Отлично. Начинаем тренировку. | Ótimo. Começa o treino. |
| g04 | Арсений | Первое испытание: равновесие. | Equilíbrio. |
| g05 | Арсений | Второе: выносливость. Держись! | Resistência. |
| g06 | Арсений | Третье: координация. Левая, правая, левая. | Coordenação. |
| g07 | Арсений | Видишь? Всё возможно. | Vês? Tudo é possível. |
| g08 | Настя | Возможно всё. Даже уйти домой. | Até ir para casa. |
| g_fail | Арсений | Почти! Ещё разок. | Quase! Outra vez. |
| t01 | Арсений | Вода — это половина подтяга. Поймай пять бутылок. | Água é meia elevação. |
| t02 | Арсений | Теперь не дай гирям себя переехать. | Foge dos pesos. |
| t03 | Арсений | Одна перекладина настоящая. Остальные — маркетинг. | Só uma barra é verdadeira. |
| t04 | Настя | Эта сделана из картона. | Esta é de cartão. |
| t05 | Настя | Слезай. Это не лежанка. | Sai daí. Não é uma cama. |
| t06a | Настя | [Выбор] Вежливо попросить. | Pedir com educação. |
| t06b | Настя | [Выбор] Предложить печенье. | Oferecer uma bolacha. |
| t07a | Бульдог | ... | Ignora. |
| t07b | Бульдог | Гав! | Sai logo. |
| b01 | Арсений | Настя. Всего один. Ты можешь. | Só uma. Consegues. |
| b02 | Настя | А если нет? | E se não? |
| b03 | Арсений | Тогда попробуем ещё раз. Я подожду. | Tentamos outra vez. Eu espero. |
| b_f1 | Настя | Гравитация сегодня в ударе. | A gravidade está inspirada. |
| b_f2 | Настя | Это была разминка. | Foi aquecimento. |
| b_f3 | Арсений | Уже лучше! На целый сантиметр! | Melhor! Um centímetro! |
| e01 | Система | ОДИН ПОДТЯГ. ЛЕГЕНДА СОЗДАНА. | Uma elevação. Nasceu uma lenda. |
| e02 | Система | Настя, с днём рождения! 21! | Parabéns! |
| e03 | Арсений | Держи. «Мастер одного подтягивания». | O troféu. |
| e04 | Настя | Второй делать не буду. | Não faço a segunda. |
| e05 | Арсений | Посмотрим в следующем году. | Veremos para o ano. |
| e06 | Система | 1 pull-up — и ты счастлива! | Frase da folha. |

## 4. Minijogos (só toque)

- **Equilíbrio:** tocar à esquerda ou direita para manter o marcador no centro durante 10 s.
- **Resistência:** manter o dedo no botão e largar quando a barra entrar na zona vermelha; acumular 8 s.
- **Coordenação:** repetir sequências esquerda/direita de 3, 4 e 5 toques.
- **Barra final:** um marcador oscila; tocar na zona dourada 5 vezes. Depois de 3 falhas, alargar a zona.

Falhar nunca apaga o progresso.

## 5. Integração passo a passo

Depois de cada passo, testar num ecrã de 390×844 e só então avançar. Enviar ao Codex um passo de cada vez:

1. «Lê PROMPT.md e GUIA.md. Cria a estrutura, o canvas 192×320 escalado, o joystick e os botões táteis.»
2. «Carrega os sprites de assets/sprites, anima a Настя e faz o cão segui-la.»
3. «Converte os mapas do GUIA.md em js/maps.js, com colisões e transições.»
4. «Coloca as conversas em js/dialogs.js, usando os mesmos ID, com retratos e escolhas.»
5. Implementa objetivos e inventario sem guardar progresso entre partidas; faz o prologo e o nivel 1.
6. «Implementa o nível 2 e os três minijogos.»
7. «Implementa o nível 3.»
8. «Implementa o nível 4, o final, a festa e os créditos.»
9. «Acrescenta menu, pausa, volume, música e efeitos com Web Audio.»
10. «Testa o jogo do início ao fim em telemóvel, corrige, e gera a versão num único HTML.»

