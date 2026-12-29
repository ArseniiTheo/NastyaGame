# PRIORIDADE PRINCIPAL — TELEMÓVEL PRIMEIRO

Desenhar e testar primeiro para telemóvel; o computador é a adaptação. Esta secção prevalece sobre o resto do documento.

- Orientação vertical (retrato), jogável com os polegares. Em ecrã horizontal, centrar o jogo sem cortar nada.
- Ecrã de referência 390×844; testar também 360×640 e 430×932.
- Ocupar o ecrã todo com `100dvh`, `viewport-fit=cover` e margens `env(safe-area-inset-*)`.
- Joystick virtual em baixo à esquerda; botões de ação e interação em baixo à direita, com pelo menos 56 px. Suportar dois dedos em simultâneo (Pointer Events).
- Minijogos jogáveis só com toque; nenhuma ação pode depender do teclado ou de passar o rato.
- Bloquear scroll, zoom e seleção de texto durante o jogo (`touch-action: none`).
- Texto dos diálogos com pelo menos 16 px; avançar com um toque.
- Canvas nítido com devicePixelRatio e escala pixel art.
- Som só começa depois do primeiro toque (iOS e Android).
- Pausar quando a página fica em segundo plano e guardar o progresso.
- Poucas partículas e carregamento leve, para correr fluido em telemóveis modestos.
- Entregar também por link web (alojamento estático): abrir um ficheiro HTML recebido por mensagem nem sempre funciona no telemóvel, sobretudo no iPhone.
- Testar em Safari (iOS) e Chrome (Android).

---

# PROMPT — Desenvolver o jogo «Настя: Последний подтяг»

## 1. Objetivo do projeto

Atua como um estúdio profissional de desenvolvimento de videojogos indie, acumulando as funções de Game Designer, Pixel Artist, Narrative Designer, Software Engineer e QA Tester.

Cria um videojogo completo, funcional e personalizado para o aniversário de 21 anos da Настя.

O jogo deve parecer um pequeno videojogo indie comercial, com identidade visual própria, história envolvente, humor absurdo, animações e mecânicas interativas.

Não cries apenas um documento de design. Implementa efetivamente o jogo.

## 2. Conceito

**Nome:** Настя: Последний подтяг

**Subtítulo:** Один подтяг. Одна легенда.

**Género:** Dark Fantasy, Pixel Art, Adventure, Puzzle e Comedy.

**Idioma:** Russo.

**Plataforma:** Navegador de computador e telemóvel.

**Duração:** 10–20 minutos.

**Estética:** Sombria, gótica, misteriosa, com humor negro leve e absurdo.

A protagonista, Настя, acaba de completar 21 anos. Contudo, existe um segredo terrível que ameaça a sua existência: ainda não conseguiu dominar um único pull-up.

Uma antiga profecia anuncia que, no seu 21.º aniversário, terá de realizar um levantamento completo na barra para quebrar a maldição.

O seu fiel bulldog francês acompanha-a nesta aventura.

O misterioso treinador Арсений, responsável por lhe ensinar a fazer pull-ups, aparece ao longo da história como mentor.

## 3. Personagens

### Настя — Protagonista

Referência visual: `assets/sprites/nastya_*.png` e `assets/sprites/retrato_nastya.png`.

Características:

- Mulher adulta de 21 anos.
- Cabelo comprido, preto e liso.
- Estética gótica.
- Maquilhagem escura nos olhos.
- Batom escuro.
- Roupa preta.
- Colar com picos.
- Expressão confiante e ligeiramente sarcástica.

Transforma-a numa personagem original em pixel art, mantendo os seus traços visuais reconhecíveis.

Criar sprites de:

- Frente.
- Costas.
- Perfil esquerdo.
- Perfil direito.
- Caminhar.
- Correr.
- Saltar.
- Cair.
- Sentar.
- Ficar surpreendida.
- Ficar irritada.
- Segurar na barra.
- Tentar fazer um pull-up.
- Falhar o pull-up.
- Conseguir fazer o pull-up.
- Celebrar.

### Арсений — O treinador lendário

Referência visual: `assets/sprites/arseniy_*.png` e `assets/sprites/retrato_arseniy.png`.

Características:

- Cabelo castanho curto.
- Roupa preta.
- Blazer escuro.
- Aparência de jovem adulto.
- Personalidade de treinador que insiste que tudo é possível.

Criar sprites de quatro direções, caminhada, gestos, diálogos e expressões.

O seu papel é aparecer nos momentos mais inesperados para dizer que Настя consegue fazer mais uma repetição.

### O cão — Guardião da barra

Um bulldog francês, inspirado no estilo visual dos animais de Overcooked, mas com design original.

Características:

- Pequeno e robusto.
- Cabeça grande.
- Orelhas de morcego.
- Expressão cómica.
- Personalidade preguiçosa, mas leal.
- Coleira com medalha.

Criar animações de:

- Caminhar.
- Correr.
- Dormir.
- Comer.
- Sentar.
- Ladrar.
- Olhar com julgamento.
- Saltar.
- Acompanhar a protagonista.
- Tentar fazer um pull-up e falhar de forma cómica.

Não inventar um nome definitivo para o cão. Utilizar inicialmente «Бульдог».

## 4. Direção artística

Criar pixel art consistente, detalhada e profissional.

Referências estéticas gerais:

- Dark fantasy pixel art.
- Jogos indie de aventura.
- Castelos góticos.
- Florestas misteriosas.
- Ginásios abandonados.
- Iluminação roxa e vermelha.
- Velas, nevoeiro e partículas mágicas.

Paleta predominante:

- Preto.
- Roxo escuro.
- Cinzento.
- Vermelho vinho.
- Prateado.
- Dourado para recompensas.

Evitar gráficos genéricos, emojis como personagens, interfaces de aplicações empresariais e elementos visuais incoerentes.

Utilizar os sprites e referências fornecidos sempre que possível.

Se não existirem recursos gráficos suficientes, criar recursos originais programaticamente, mantendo a estética pixel art.

## 5. História e níveis

### Prólogo — Проклятие 21 года

Настя acorda num quarto sombrio.

Um relógio marca a meia-noite.

Uma mensagem aparece:

«Тебе исполнился 21 год. Но проклятие всё ещё не снято.»

O cão entra no quarto e começa a ladrar.

O jogador aprende os controlos básicos.

Objetivo: encontrar a saída.

### Nível 1 — Лес потерянных повторений

Uma floresta escura com caminhos, obstáculos e objetos misteriosos.

O jogador deve:

- Explorar a floresta.
- Recolher três fragmentos de motivação.
- Seguir o bulldog.
- Resolver um pequeno enigma.
- Encontrar a entrada do ginásio abandonado.

Incluir mensagens cómicas e acontecimentos inesperados.

### Nível 2 — Заброшенный спортзал

Um ginásio abandonado, iluminado por luzes roxas.

Aqui aparece Арсений.

Diálogo inicial:

Арсений: «Ну что, Настя, готова подтянуться?»

Настя: «Нет.»

Арсений: «Отлично. Начинаем тренировку.»

O jogador participa em três minijogos:

1. Equilíbrio.
2. Resistência.
3. Coordenação.

Cada minijogo deve ser simples, divertido e jogável por toque ou teclado.

### Nível 3 — Испытание Арсения

Арсений apresenta desafios cada vez mais absurdos.

Exemplos:

- Apanhar garrafas de água.
- Evitar pesos que deslizam pelo chão.
- Encontrar a barra correta entre várias barras falsas.
- Convencer o bulldog a sair de cima do equipamento.

Adicionar diálogos sarcásticos e escolhas com consequências cómicas.

### Nível 4 — Последняя перекладина

Uma sala monumental com uma única barra iluminada.

Música dramática.

O bulldog observa em silêncio.

Арсений diz:

«Настя. Всего один. Ты можешь.»

O jogador deve completar o desafio final através de uma mecânica de ritmo.

Aparece uma barra de energia.

O jogador deve tocar ou pressionar a tecla no momento certo para elevar a personagem.

Se falhar, apresentar frases cómicas e permitir tentar novamente sem penalizações frustrantes.

Quando conseguir, desencadear uma animação épica em câmara lenta.

## 6. Final

A personagem realiza finalmente um pull-up completo.

Explosão de partículas, iluminação dramática e música de vitória.

Aparece:

«ОДИН ПОДТЯГ. ЛЕГЕНДА СОЗДАНА.»

Depois, o cenário transforma-se numa festa de aniversário gótica.

Mostrar:

«Настя, с днём рождения! 21!»

O bulldog aparece com um bolo.

Арсений entrega um troféu com a inscrição:

«Мастер одного подтягивания».

Adicionar créditos finais e botão para voltar a jogar.

## 7. Mecânicas

Implementar:

- Movimento em quatro direções.
- Colisões.
- Interação com objetos.
- Sistema de diálogos.
- Inventário simples.
- Sistema de objetivos.
- Recolha de itens.
- Minijogos.
- Sistema de progresso.
- Checkpoints.
- Efeitos sonoros.
- Música ambiente original ou devidamente licenciada.
- Animações de transição.
- Menu principal.
- Pausa.
- Reiniciar jogo.
- Controlo de volume.

## 8. Interface

Menu principal com:

- Играть
- Продолжить
- Настройки
- Авторы

O menu deve apresentar a protagonista, o bulldog e uma barra de pull-up misteriosa ao fundo.

Criar uma interface elegante, sombria e legível.

Incluir suporte para caracteres cirílicos.

## 9. Controlos

Computador:

- WASD ou setas: movimentação.
- E: interagir.
- Espaço: ação.
- ESC: pausa.

Telemóvel:

- Joystick virtual.
- Botão de interação.
- Botão de ação.
- Interface adaptável a diferentes resoluções.

## 10. Tecnologia

Utilizar:

- HTML5.
- CSS3.
- JavaScript.
- Canvas 2D.

Pode utilizar Phaser se isso melhorar significativamente o desenvolvimento, mas o jogo final deve funcionar offline.

Não depender de APIs externas, servidores, autenticação ou serviços pagos.

Organizar o código de forma modular e legível.

Estrutura sugerida:

- index.html
- css/
- js/
- assets/
- sprites/
- backgrounds/
- audio/
- README.md

Implementar também uma versão autónoma que possa ser aberta diretamente no navegador.

## 11. Qualidade

Não utilizar pseudocódigo.

Não deixar funcionalidades por implementar.

Não utilizar botões sem funcionalidade.

Não utilizar imagens externas que possam deixar de funcionar.

Não inventar que um recurso gráfico foi criado se não existir.

Garantir que todas as fases são concluíveis.

Testar:

- Movimento.
- Colisões.
- Diálogos.
- Transições.
- Minijogos.
- Guardar e continuar.
- Controlos táteis.
- Ecrãs pequenos.
- Ecrã final.

## 12. Entrega

Entrega o jogo completo e pronto a executar.

Inclui todos os ficheiros necessários, os recursos gráficos, as animações e instruções para iniciar o jogo.

O resultado deve ser um presente de aniversário pessoal, memorável, divertido e visualmente impressionante.

A prioridade é que Настя reconheça imediatamente a sua personagem, o seu cão e o Арсений, e que a piada do único pull-up seja o elemento central de toda a aventura.

Não pares na fase de planeamento. Desenvolve, implementa, testa e corrige o jogo até estar funcional.

---

# ANEXO — Recursos gráficos incluídos (ler antes de programar)

Este anexo prevalece sobre o texto acima no que diz respeito às imagens.

![Folha de personagens](assets/referencia/folha_personagens.jpg)

| Ficheiros em assets/sprites/ | Utilização |
|---|---|
| nastya_frente, nastya_costas | parada ou a andar para baixo e para cima |
| nastya_perfil_a, nastya_perfil_b | olham para a direita; espelhar para a esquerda |
| nastya_anim_1 a 3 | caminhar e correr |
| nastya_anim_4 | salto (inclui um poste) |
| nastya_barra | pendurada na barra (base do pull-up) |
| nastya_sentada | sentar e descansar |
| nastya_deitada | falhar o pull-up |
| arseniy_frente, costas, perfil_a, perfil_b | direções (perfis olham para a direita) |
| arseniy_anim_1 a 5 | parado, andar, apontar, polegar para cima, braços cruzados |
| cao_1 a cao_5, cao_dormir | cão a andar, correr e dormir |
| retrato_nastya, retrato_arseniy | caixas de diálogo |
| cena_final_grupo | ecrã final |

## Limitações dos recortes

- Recortes automáticos de um JPEG: podem ter restos de fundo escuro, sobretudo entre as pernas. Limpar antes de usar.
- Os tamanhos variam. Normalizar a escala, alinhar pelos pés e usar `imageSmoothingEnabled = false`.
- Faltam frames pedidos (cair, surpreendida, irritada, conseguir o pull-up, celebrar e várias ações do cão). Criá-los a partir destes, no mesmo estilo.

## Cão

O texto pede um bulldog francês, mas a folha mostra um cão castanho e branco com chapéu de chef e lenço vermelho, que não é um bulldog. Usar o cão da folha e manter o nome «Бульдог», salvo indicação em contrário.

## Frase extra da folha

Incluir no ecrã final: «1 pull-up — и ты счастлива!»

## Ordem de trabalho

1. Estrutura, canvas e controlos de teclado e toque.
2. Sprites, movimento e colisões.
3. Diálogos, inventário, objetivos e gravação em localStorage.
4. Prólogo e níveis 1 a 4, testando cada um.
5. Final, áudio com Web Audio, menu e definições.
6. Versão autónoma num único HTML com imagens em base64 e testes da secção 11.

