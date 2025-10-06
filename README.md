# Portifolio

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Portfólio do Kaua - Dragon Ball Z</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Russo+One&display=swap');
body {
  margin: 0;
  background: #fff9e6;
  font-family: 'Russo One', sans-serif;
  color: #222;
  text-align: center;
  padding: 40px 20px;
  position: relative;
  z-index: 0;
}
/* Fundo animado */
.background-animada {
  position: fixed;
  top: 0; left: 0;
  width: 100%; height: 100%;
  background: linear-gradient(270deg, #ff6f00, #ffca28, #ffd54f, #ff6f00);
  background-size: 800% 800%;
  animation: gradientMove 30s ease infinite;
  opacity: 0.15;
  z-index: -1;
  pointer-events: none;
  filter: blur(40px);
  mix-blend-mode: screen;
}
@keyframes gradientMove {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

header {
  background: linear-gradient(90deg, #ff6f00, #ffca28);
  color: #222;
  padding: 30px 0;
  border-radius: 0 0 30px 30px;
  box-shadow: 0 4px 12px rgba(255, 111, 0, 0.5);
}
header h1 {
  margin: 0;
  font-size: 3rem;
  letter-spacing: 3px;
  text-shadow: 2px 2px 4px #bf360c;
}

.frase {
  font-size: 2.5rem;
  color: #d84315;
  text-shadow: 2px 2px 0 #ffcc80;
  margin: 40px auto 60px;
}

/* Container principal ajustado para linha com espaço entre */
.portfolio-container {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: flex-start;
  max-width: 1100px;
  margin: auto;
  gap: 40px;
}

/* Cada imagem em coluna própria para separar */
.imagem-esquerda,
.imagem-direita {
  flex: 0 0 400px; /* ALTERAÇÃO: maior largura */
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 0;
}

.imagem-esquerda img,
.imagem-direita img {
  width: 400px; /* ALTERAÇÃO: maior largura */
  max-width: 100%;
  border-radius: 15px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.3);
  height: auto;
}

/* Main fica centralizado com largura fixa */
main {
  background: #fff3e0;
  border-radius: 20px;
  padding: 30px 20px;
  box-shadow: 0 4px 20px rgba(255, 111, 0, 0.3);
  flex: 0 0 500px;
  text-align: left;
  min-width: 280px;
  max-width: 600px;
}

section {
  margin-bottom: 30px;
}

h2 {
  color: #d84315;
  margin-bottom: 15px;
  font-size: 2rem;
  text-shadow: 1px 1px 0 #bf360c;
}

p {
  font-size: 1.3rem;
  line-height: 1.5;
}

ul {
  list-style: none;
  padding-left: 0;
  font-size: 1.2rem;
  color: #5d4037;
}

ul li {
  margin: 10px 0;
  position: relative;
  padding-left: 25px;
}

ul li::before {
  content: "🔥";
  position: absolute;
  left: 0;
  top: 0;
  font-size: 1.3rem;
  color: #ff6f00;
}

footer {
  margin-top: 20px;
  font-size: 1rem;
  color: #6d4c41;
  text-align: center;
}

button {
  background: linear-gradient(45deg, #ff5722, #ffca28);
  border: none;
  padding: 16px 35px; /* ALTERAÇÃO: botão maior */
  border-radius: 15px;
  font-weight: 700;
  font-size: 1.4rem; /* ALTERAÇÃO: texto maior */
  cursor: pointer;
  color: #222;
  box-shadow: 0 6px 15px rgba(255, 111, 0, 0.8); /* ALTERAÇÃO: sombra mais forte */
  transition: transform 0.2s ease;
  user-select: none;
}

button:hover,
button:focus {
  transform: scale(1.1);
  box-shadow: 0 8px 22px rgba(255, 111, 0, 1); /* ALTERAÇÃO: sombra mais forte */
  outline: none;
}

/* Responsivo: empilha verticalmente */
@media (max-width: 900px) {
  .portfolio-container {
    flex-direction: column;
    align-items: center;
  }

  .imagem-esquerda,
  .imagem-direita {
    margin-bottom: 20px;
    flex: none;
  }

  .imagem-esquerda img,
  .imagem-direita img {
    width: 300px; /* ALTERAÇÃO: tamanho responsivo maior */
  }

  main {
    width: 100%;
    max-width: 600px;
    margin-bottom: 30px;
    text-align: center;
  }
}

/* Estilo para o container do botão e do Instagram */
#acao {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  flex-wrap: wrap;
  margin-top: 20px;
}

#acao a img {
  width: 40px;
  height: 40px;
  cursor: pointer;
  transition: transform 0.2s ease;
}

#acao a img:hover,
#acao a img:focus {
  transform: scale(1.2);
  outline: none;
}

/* Esconde elementos para leitores de tela, usado para aria-live */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0,0,0,0);
  border: 0;
}
</style>
</head>
<body>
<!-- Fundo animado -->
<div class="background-animada" aria-hidden="true"></div>
<header>
  <h1>Kaua - Portfólio</h1>
</header>

<div class="frase" role="heading" aria-level="2">Mãe, eu faço programa</div>

<div class="portfolio-container">

  <div class="imagem-esquerda">
    <img src="https://c.tenor.com/tJ-HGvgfbzsAAAAC/goku.gif" alt="Goku animado" />
  </div>

  <main>
    <section id="sobre">
      <h2>Sobre mim</h2>
      <p>Olá! Eu me chamo <strong>Kaua</strong>, tenho <strong>15 anos</strong>. Sou fã de <strong>Dragon Ball</strong> e adoro <strong>consertar celulares</strong>.</p>
    </section>

    <section id="interesses">
      <h2>Meus interesses</h2>
      <ul>
        <li>Dragon Ball - energia de Super Saiyajin</li>
        <li>Consertar celulares - gosto de desafios técnicos</li>
        <li>Torcer para o Corinthians - fiel até o fim!</li>
      </ul>
    </section>

    <section id="acao" aria-label="Ações">
      <button id="btnKi" aria-describedby="msgKi">Liberar Ki</button>
      <a href="https://instagram.com/vini_wxz.__" target="_blank" rel="noopener noreferrer" title="Instagram - vini_wxz.__" aria-label="Instagram do Kaua">
        <img src="https://cdn-icons-png.flaticon.com/512/174/174855.png" alt="Ícone do Instagram" />
      </a>
    </section>
    <div id="msgKi" class="sr-only" aria-live="polite"></div>
  </main>

  <div class="imagem-direita">
    <img src="https://i.gifer.com/origin/23/232fc20aa972f2120aefa48047578c6b.gif" alt="Torcida do Corinthians animada" />
  </div>

</div>

<footer>
  <p>Tmj sempre e VAI CORINTHIANS⚡⚽</p>
</footer>

<script>
document.getElementById('btnKi').addEventListener('click', function() {
  alert('Kamehameha! Parabéns agora você é um Corinthiano! ⚡');
});
</script>

</body>
</html>
