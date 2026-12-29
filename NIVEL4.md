# Nível 4 — Последняя перекладина

Complementa o GUIA.md (mapa L4). Ecrãs de referência em `ui/nivel4_*.png` (390×844).

## Fluxo
1. A Настя entra, anda até `B` e toca em E. O cão senta-se e fica calado.
2. Falas `b01` → `b02` → `b03`.
3. Passa para o grande plano da barra. Esconder joystick, E e ★; fica o botão «Тяни!».
4. 3-2-1, jogo, câmara lenta, `e01`, depois a festa (`e02` em diante).

## Mecânica de ritmo
- Um marcador vai e vem na barra (0 a 1), em velocidade constante. Ida e volta: 1,6 s.
- Zona dourada ao centro, largura 0,18.
- Acerto: +1 segmento (de 5), a Настя sobe um frame. Ida e volta encurta 0,05 s.
- Falha: não perde segmentos; mostra `b_f1`, `b_f2`, `b_f3` à vez, 1,2 s, sem parar o jogo.
- 3 falhas: zona 0,26. 6 falhas: zona 0,34 e velocidade inicial.
- Um toque por passagem: toques repetidos não contam.
- Teclado: Espaço. Decidir o acerto no `pointerdown`.

## Animação
- `assets/sprites/nastya_pullup_0.png` a `_5.png` (144×299). O número é o total de acertos.
- Entre frames, 0,12 s de tremor de esforço.

## Câmara lenta (5.º acerto)
- 0,0 s: música para, clarão branco 0,15 s.
- 0,15–2,5 s: tempo a 25%, zoom 1,0 → 1,15, frame 5, partículas douradas (máx. 80).
- 2,5 s: `e01`, fanfarra, Арсений com o polegar para cima (`arseniy_anim_4`), o cão salta.
- 4,5 s: um toque avança para a festa.

## Música (Web Audio, original)
- Antes: nota grave contínua (ré, 73 Hz) e vento baixo.
- Jogo: tambor a cada 0,8 s (acompanha o marcador no centro); cada acerto junta uma voz.
- Vitória: acorde de ré maior ascendente.
- O marcador e o tambor usam o mesmo relógio (`audioContext.currentTime`). Jogável sem som.

## Testes
- Termina só com toque, mesmo falhando muito.
- Pausar não desalinha o marcador e o tambor.
- A vitoria dura nesta partida: o botao Continuar abre a festa. Recomecar inicia a barra do zero.

## Pedido para o Codex
«Lê PROMPT.md, GUIA.md, UI.md e NIVEL4.md. Implementa o nível 4 em js/final.js, segue os ecrãs de ui/ e testa em 390×844.»
