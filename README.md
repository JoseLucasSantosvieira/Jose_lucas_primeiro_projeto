# Bem vindos ao meu perfil

Meu nome é José Lucas.
.Estou estudando na 3°série do EM.
.estou me desenvolvendo na linguagem javascript,Python e C++
.utilizo essse espaço para organização dos projetos e estudos desenvolvidos.

### Entre em contato comigo
00001122484483sp@al.educacao.sp.gov.br
![](https://media.tenor.com/syqk8AK7JAsAAAAM/muito-feliz-palmeiras.gif)


<p xmlns:cc="http://creativecommons.org/ns#" >Este trabalho está licenciado sob <a href="https://creativecommons.org/licenses/by/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">CC BY 4.0<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1" alt=""></a></p>


 
projetinho abaixo -D
p5.sj

















p5.sj
Ping pong dos guri:

// variáveis da bolinha gurizinha
let xBolinha = 100;
let yBolinha = 200;
let diametro = 22;
let raio = diametro / 2;

// velocidade da bolinha gurizista
let velocidadeXBolinha = 9;
let velocidadeYBolinha = 9;

// variáveis da raquete guriazinha
let xRaquete = 5;
let yRaquete = 150;
let raqueteComprimento = 10;
let raqueteAltura = 90;

// variáveis do oponente guri
let xRaqueteOponente = 585;
let yRaqueteOponente = 150;

// configurações de dificuldade
let dificuldade = "Médio";
let velocidadeBot = 5.2;

// placar e controle de fim de jogo dos guri
let meusPontos = 0;
let pontosDoOponente = 0;
let jogoEncerrado = false;

function setup() {
  createCanvas(600, 400);
}

function draw() {
  background(0);
  
  if (!jogoEncerrado) {
    mostraBolinha();
    movimentaBolinha();
    verificaColisaoBorda();
    mostraRaquete(xRaquete, yRaquete);
    mostraRaquete(xRaqueteOponente, yRaqueteOponente);
    movimentaMinhaRaquete();
    verificaColisaoRaquete(xRaquete, yRaquete);
    verificaColisaoRaquete(xRaqueteOponente, yRaqueteOponente);
    movimentaRaqueteOponente();
    mostraDificuldade();
    marcaPonto();
    bolinhaNaoFicaPresa();
  }
  
  incluiPlacar();
  verificaFimDeJogo();
}

function mostraBolinha() {
  circle(xBolinha, yBolinha, diametro);
}

function movimentaBolinha() {
  xBolinha += velocidadeXBolinha;
  yBolinha += velocidadeYBolinha;
}

function verificaColisaoBorda() {
  if (xBolinha + raio > width || xBolinha - raio < 0) {
    velocidadeXBolinha *= -1;
  }
  if (yBolinha + raio > height || yBolinha - raio < 0) {
    velocidadeYBolinha *= -1;
  }
}

function mostraRaquete(x, y) {
  rect(x, y, raqueteComprimento, raqueteAltura);
}

function movimentaMinhaRaquete() {
  if (keyIsDown(UP_ARROW)) {
    yRaquete -= 10;
  }
  if (keyIsDown(DOWN_ARROW)) {
    yRaquete += 10;
  }
  yRaquete = constrain(yRaquete, 0, height - raqueteAltura);
}

//função de verificação da colisão dos guris
function verificaColisaoRaquete(x, y) {
  if (
    xBolinha - raio < x + raqueteComprimento &&
    xBolinha + raio > x &&
    yBolinha + raio > y &&
    yBolinha - raio < y + raqueteAltura
  ) {
    velocidadeXBolinha *= -1;
  }
}

function movimentaRaqueteOponente() {
  let centroRaquete = yRaqueteOponente + raqueteAltura / 2;
  // Só se mexe se a bolinha estiver vindo na direção dele
  if (velocidadeXBolinha > 0) {
    if (centroRaquete < yBolinha - 15) {
      yRaqueteOponente += velocidadeBot;
    } else if (centroRaquete > yBolinha + 15) {
      yRaqueteOponente -= velocidadeBot;
    }
  }
  yRaqueteOponente = constrain(yRaqueteOponente, 0, height - raqueteAltura);
}

function keyPressed() {
  if (key === '1') {
    dificuldade = "Fácil";
    velocidadeBot = 3.5;
  }
  if (key === '2') {
    dificuldade = "Médio";
    velocidadeBot = 5.2;
  }
  if (key === '3') {
    dificuldade = "Difícil";
    velocidadeBot = 7.5;
  }
  // Reinicia o jogo se tiver acabado
  if ((key === 'r' || key === 'R') && jogoEncerrado) {
    reiniciaJogo();
  }
}

function mostraDificuldade() {
  textSize(14);
  textAlign(CENTER);
  fill(180);
  text("Nível: " + dificuldade + " (Aperte 1, 2 ou 3)", width / 2, 22);
}

function incluiPlacar() {
  textSize(23);
  textAlign(CENTER);
  fill(255);
  text(meusPontos, 150, 26);
  text(pontosDoOponente, 450, 26);
}

function marcaPonto() {
  if (xBolinha > 589) {
    meusPontos += 1;
  }
  if (xBolinha < 11) {
    pontosDoOponente += 1;
  }
}

function bolinhaNaoFicaPresa() {
  if (xBolinha - raio < 0) {
    xBolinha = 23;
  }
  if (xBolinha + raio > width) {
    xBolinha = width - 23;
  }
}

function verificaFimDeJogo() {
  if (meusPontos >= 10 || pontosDoOponente >= 10) {
    jogoEncerrado = true;
    
    textAlign(CENTER);
    fill(255);
    textSize(32);
    
    if (meusPontos >= 10) {
      text("Você venceu, parabéns guri!", width / 2, height / 2 - 15);
    } else {
      text("O oponente venceu, a derrota é dura guri.", width / 2, height / 2 - 15);
    }
    
    textSize(16);
    fill(180);
    text("Aperte R para jogar novamente", width / 2, height / 2 + 25);
  }
}

function reiniciaJogo() {
  meusPontos = 0;
  pontosDoOponente = 0;
  xBolinha = 300;
  yBolinha = 200;
  jogoEncerrado = false;
}




