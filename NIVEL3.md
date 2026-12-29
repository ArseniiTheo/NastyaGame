# Nível 3 — Испытание Арсения

Complementa o GUIA.md (mapa L3). Ecrãs de referência em `ui/nivel3_*.png` (390×844).

## Regras comuns
- Joystick, E e ★ ficam visíveis (ao contrário do nível 2). Em diálogos ficam esbatidos.
- Ordem: garrafas > pesos > barra > cao. O progresso existe apenas na partida atual; recomecar volta ao inicio.
- Coordenadas (coluna, linha) a contar de 0, blocos de 16 px.

## 1. Бутылки: 0/5
- `t01` ao começar. Garrafas nos cinco `1` do mapa; apanham-se ao passar por cima.
- Aviso «Бутылка найдена! 1/5» durante 2 s. Sem limite de tempo.
- A 5/5 o contador fica dourado e começa a fase 2.

## 2. Избегай гирь
- `t02`. Três pesos nas linhas 8, 10 e 12, entre as colunas 1 e 10, a fazer vaivém.
- Velocidades: 40, 55 e 48 px lógicos/s (linhas 12, 10, 8), com direções alternadas.
- Linhas 9 e 11 são seguras. Colisão só nos pés (10×6 px) contra o peso (12×8 px).
- Toque: ecrã treme 0,2 s, `g_fail`, volta a (6, 14). Após 3 toques, pesos 25% mais lentos.
- Passar a abertura da linha 6 conclui a fase. Os pesos param.

## 3. Найди перекладину
- `t03`. Tres barras iguais nas posicoes `F`, `B`, `F`; a verdadeira e sorteada no inicio da fase e fica fixa ate a escolha.
- E junto a uma barra testa-a.
- 1.ª falsa: `t04`, a barra dobra-se. 2.ª falsa: `n01`, a barra estica. A falsa testada fica marcada.
- Verdadeira: brilho dourado, segue para a fase 4.

## 4. Освободи скамью
- O cão corre para o banco, em (5, 3), e adormece. E perto dele: `t05` e escolhas.
- `t06a` pedir com educação: `t07a`, o cão vira-se de costas; `n02`. Essa escolha fica esbatida.
- `t06b` oferecer bolacha: `t07b`, o cão salta, come e volta a seguir a Настя.
- Depois: `n03`, abre a saída `X`.

## Falas novas (juntar ao js/dialogs.js)
| ID | Quem | RU | PT |
|---|---|---|---|
| n01 | Настя | А эта растягивается. Как мои оправдания. | Esta estica. Como as minhas desculpas. |
| n02 | Арсений | Вежливость — тоже упражнение. Но он не тренируется. | Ser educado também é exercício. Mas ele não treina. |
| n03 | Арсений | Скамья свободна. Теперь отговорки закончились. | O banco está livre. Acabaram as desculpas. |

## Imagens
- Fundo: `assets/backgrounds/3_Prova_sem_barras.png` (o original tem barras pintadas, que denunciam a verdadeira).
- Sprites: `nastya_frente`, `nastya_costas`, `nastya_perfil_a`, `arseniy_anim_1`, `cao_1`, `cao_2`, `cao_dormir`, `retrato_nastya`, `retrato_arseniy`.
- Garrafas, pesos, barras e banco: desenhados no canvas. O banco e as barras têm colisão.

## Testes
- Cada fase conclui-se durante uma partida; recomecar inicia o nivel do principio.
- As escolhas nunca bloqueiam o jogo.
- A barra verdadeira não muda depois de fechar e continuar.

## Pedido para o Codex
«Lê PROMPT.md, GUIA.md, UI.md e NIVEL3.md. Implementa o nível 3, segue os ecrãs de ui/ e testa em 390×844.»

## Visibilidade
- O banco fica por trás do painel da tarefa: quando o cão ou a Настя estiverem debaixo do painel, desenhá-lo a 35% de opacidade.
- A Настя confunde-se com o chão escuro: dar aos sprites um contorno claro de 1 px lógico.
