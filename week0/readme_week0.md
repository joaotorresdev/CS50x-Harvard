# CS50x — Semana 0: Scratch (`Caça na Estrada`)

Este repositório registra o meu primeiro passo prático no **CS50x (Harvard)**, referente à **Semana 0 (Scratch)**.

Mais do que apenas entregar uma atividade, o objetivo aqui foi tirar os conceitos da aula do papel e transformar lógica de programação em algo interativo, funcional e divertido — entendendo na prática como um computador "pensa" e executa instruções passo a passo.

---

## O que eu aprendi na Semana 0

Na aula introdutória do CS50x, o foco não é decorar sintaxe, mas desenvolver **pensamento computacional**:

* **Entradas e Saídas (Inputs & Outputs):** Como o programa recebe ações do usuário (como apertar as setas do teclado) e devolve uma resposta visual na tela.
* **Representação de Informação:** Como dados simples (pontos, vidas, velocidade e posição) são armazenados e atualizados em tempo real.
* **Algoritmos e Controle de Fluxo:** Uso de **laços de repetição** (`sempre`) e **condicionais** (`se ... então`) para criar regras claras de movimentação, colisão e fim de jogo.
* **Abstração:** Como agrupar blocos repetitivos dentro de um **bloco personalizado com parâmetros** para deixar o projeto mais limpo, legível e fácil de manter.

---

## Sobre o Projeto: *Caça na Estrada*

Desenvolvi um jogo arcade 2D no **Scratch** chamado **Caça na Estrada**. Nele, o jogador controla um carro na pista, precisa coletar notas musicais para acumular pontos e desviar dos obstáculos que surgem em velocidades cada vez maiores.

### Como a lógica foi estruturada

Para manter o código organizado (seguindo as boas práticas recomendadas no curso), dividi o projeto em atores e scripts com responsabilidades bem definidas:

1. **Atores (Sprites):**
   * `Jogador`: Controlado pelas setas esquerda e direita, com limites de borda na pista e verificação de fim de jogo quando as vidas chegam a zero.
   * `NotaMusical`: Item coletável que aumenta a pontuação e acelera gradualmente o ritmo da partida.
   * `Obstaculo`: Elemento de desafio que desce pela estrada e reduz uma vida caso ocorra colisão.
2. **Variáveis Globais:**
   * `pontos`: Controla a pontuação do jogador.
   * `vidas`: Inicia em `3` e determina quando a partida termina.
   * `velocidade`: Começa em `5` e aumenta progressivamente conforme o jogador coleta notas.
3. **Abstração com Bloco Personalizado:**
   * Criei o bloco `reposicionar_item (vel_atual)` recebendo a velocidade como parâmetro de entrada, evitando repetição de blocos toda vez que uma nota é coletada ou chega ao final da tela.

---

## Checklist dos Requisitos do CS50x

* [x] Pelo menos 2 atores (*sprites*), sendo pelo menos 1 diferente do gato padrão (`Jogador`, `NotaMusical` e `Obstaculo`).
* [x] Pelo menos 3 scripts no total.
* [x] Uso de condicionais (`se`), laços de repetição (`sempre`) e variáveis (`pontos`, `vidas`, `velocidade`).
* [x] Uso de bloco personalizado criado com entrada/parâmetro (`reposicionar_item (vel_atual)`).

---

## Como testar o projeto

1. Baixe o arquivo `.sb3` disponível neste repositório.
2. Acesse [scratch.mit.edu](https://scratch.mit.edu) e clique em **Criar**.
3. No menu superior, vá em **Arquivo > Carregar do seu computador** e selecione o arquivo `.sb3`.
4. Clique na **bandeira verde** e use as setas `←` e `→` para jogar.

---

## Próximos passos

Concluir a Semana 0 me deu segurança para entender lógica, estado e abstração antes mesmo de escrever código textual. Nos próximos módulos do CS50x, vou levar essa mesma base de raciocínio para **C**, **Python**, **SQL** e desenvolvimento web.