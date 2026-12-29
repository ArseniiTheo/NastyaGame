# Guia da interface (telemóvel primeiro)

Exemplos em `ui/`, desenhados para um ecrã de 390×844. Servem de referência de posição; não são para colar como fundo.

## Posições

| Elemento | Onde | Medidas (px) |
|---|---|---|
| Tarefa e contador | canto superior esquerdo | 250×60, a 12 da borda e 44 do topo |
| Pausa | canto superior direito | 48×48 |
| Aviso de item | ao centro, no terço de cima | 280×62 |
| Caixa de diálogo | por cima dos controlos | largura toda menos 10 de cada lado, altura 136 |
| Retrato | esquerda da caixa | altura 104 |
| Escolhas | por cima do diálogo | botões de 300×50, 10 entre eles |
| Joystick | canto inferior esquerdo | diâmetro 140 |
| Botão E (interagir) | em baixo, à direita | diâmetro 76 |
| Botão ★ (ação) | canto inferior direito, mais acima | diâmetro 80 |

Somar as margens `env(safe-area-inset-*)`. Noutros tamanhos, ancorar aos cantos em vez de usar posições fixas.

## Comportamento

- **Tarefa:** título «ЗАДАНИЕ», ícone e contador `Кристаллы: 0/3`. Atualiza logo ao apanhar.
- **Aviso:** «Кристалл найден! Собрано 1/3», entra a deslizar, fica 2 segundos e desaparece.
- **3/3:** o contador fica dourado e a tarefa muda para «Реши загадку».
- **Diálogo:** o jogo pausa e os controlos ficam esbatidos. Texto letra a letra; um toque completa, outro avança. `▼` indica que há mais.
- **Escolhas:** só avançam ao tocar num botão.
- **E:** fica aceso apenas perto de algo com que se possa interagir.
- **Teclado:** WASD ou setas, E, Espaço, ESC.

## Tarefas por nível

| Nível | Texto na tarefa |
|---|---|
| Prólogo | Найди выход |
| 1 | Кристаллы: 0/3, depois Реши загадку |
| 2 | Испытания: 0/3 |
| 3 | Бутылки: 0/5, Избегай гирь, Найди перекладину, Освободи скамью |
| 4 | Один подтяг: 0/1 |
