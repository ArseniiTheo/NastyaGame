# Minijogos do nível 2 (depois de falar com o Арсений)

Complementa o GUIA.md. Onde houver diferenças nos minijogos, vale este ficheiro. Ecrãs de referência (390×844) em `ui/`; são guias de posição, não fundos.

## Fluxo
1. Conversa `g01` → `g02` → `g03`. A seguir abre o painel dos três minijogos. Tarefa: `Испытания: 0/3`.
2. Escolher o próximo desafio desbloqueado no painel; também é possível chegar aos pontos `1`, `2`, `3` do mapa L2 e tocar em E. Ordem fixa: só o próximo ponto brilha.
3. Ao entrar: fala do Арсений (`g04`, `g05`, `g06`), 3-2-1, jogo.
4. Falha: `g_fail`, recomeça só a tentativa. Vitória: «Пройдено!», contador +1, gravar.
5. Depois do 3.º: `g07`, `g08`, abre a saída `X`.

## Regras comuns
- Esconder joystick, E e ★. Ficam só os botões do minijogo e a pausa.
- Zona dos botões: 194 px de baixo, mais `env(safe-area-inset-bottom)`.
- Usar `pointerdown`/`pointerup`/`pointercancel`; um dedo que saia do botão conta como largar.
- A pausa (ou a página em segundo plano) congela o tempo e solta os botões.
- Teclado: ← → ou A D; Espaço na resistência.
- O tempo usa `deltaTime` (máximo 0,05 s por frame).

## 1. Равновесие (equilíbrio)
Instrução: «Жми влево и вправо. Держи метку в центре.»
- Marcador `x` de -1 a 1, começa em 0. Zona verde: |x| ≤ 0,25.
- Vento: aceleração aleatória ±0,6/s², muda a cada 1,2–2 s.
- Cada toque soma ∓0,35 à velocidade. Por frame: `v += vento*dt; v *= 0.98; x += v*dt`.
- Nas pontas: `x` fica em ±1 e `v = 0`.
- O tempo só conta dentro da zona verde e não volta a zero. Meta: 30 s.
- Após 20 s acumulados fora: vento a metade.
- A Настя inclina `x * 12°`.

## 2. Выносливость (resistência)
Instrução: «Держи кнопку. Отпусти в красной зоне.»
- Nível `n` de 0 a 1. A segurar: `n += 0.35*dt` e o tempo conta. Solto: `n -= 0.6*dt`.
- Zona vermelha: `n ≥ 0,90`. É o sinal para largar, numa janela curta antes de escorregar.
- Se `n = 1`: escorrega, `g_fail`, bloqueio de 1,5 s, `n = 0`. Os segundos ficam.
- Meta: 24 s acumulados. Barra vertical à direita; a linha dourada marca `n`.

## 3. Координация (coordenação)
Instrução: «Запомни и повтори.»
- 3 rondas: `E D E` repetido três vezes (9 passos); depois 12 e 15 passos aleatórios.
- «Смотри…»: cada seta acende 0,45 s, pausa 0,15 s; botões bloqueados.
- «Повтори!»: a seta certa fica dourada. Erro: repete a mesma ronda com a mesma sequência.
- Após 3 erros na ronda: mostrar mais devagar (0,7 s).
- A Настя espelha o sprite conforme o lado; o cão salta a cada acerto.

## Imagens
| Uso | Ficheiro em `assets/sprites/` |
|---|---|
| Fundo (escurecido a 60%) | `assets/backgrounds/2_Ginasio_abandonado.png` |
| Equilíbrio | `nastya_frente`, `arseniy_anim_1`, `cao_5`; trave desenhada no canvas |
| Resistência | `nastya_barra`, `arseniy_anim_3`, `cao_dormir` |
| Coordenação | `nastya_anim_2` (cortar 12 px do topo), `arseniy_anim_5`, `cao_3` |
| Conclusão | `arseniy_anim_4`, `nastya_sentada`, `cao_1`, `retrato_nastya` |
| Falha | `nastya_deitada` |

Barras, setas, botões e painéis são desenhados em código. Sprites com `imageSmoothingEnabled = false`.

## Textos novos (não estão no GUIA)
| RU | PT |
|---|---|
| Равновесие / Выносливость / Координация | Equilíbrio / Resistência / Coordenação |
| Жми влево и вправо. Держи метку в центре. | Toca esquerda e direita. Mantém o marcador no centro. |
| Держи кнопку. Отпусти в красной зоне. | Segura o botão. Larga na zona vermelha. |
| Запомни и повтори. | Memoriza e repete. |
| Держи | Segura |
| Смотри… / Повтори! | Observa… / Repete! |
| Раунд 1 из 3 | Ronda 1 de 3 |
| Пройдено! | Superado! |

## Gravação
Guardar em `localStorage` (com `try/catch`) quais minijogos foram concluídos. Ao continuar, não repetir os feitos.

## Testes
- Os três concluem-se só com toque em 360×640, 390×844 e 430×932.
- Pausar e voltar não soma tempo nem deixa botões presos.
- Falhar não apaga minijogos nem segundos acumulados.

## Pedido para o Codex
«Lê PROMPT.md, GUIA.md, UI.md e MINIJOGOS.md. Implementa os três minijogos em js/minigames.js, segue os ecrãs de ui/ e testa em 390×844.»


