<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>RICK AND MORTY // MULTIVERSE PORTAL QUIZ</title>
  <style>
    :root {
      --bg-void: #070b14;
      --bg-panel: #0e1628;
      --bg-panel-alt: #142038;
      --portal-green: #39ff14;
      --portal-lime: #a6ff00;
      --rick-blue: #00e5ff;
      --morty-yellow: #ffe600;
      --alert-pink: #ff2a85;
      --text-main: #f0f6fc;
      --text-muted: #9eb3c8;
      --border-dim: rgba(57, 255, 20, 0.28);
      --font-display: 'Impact', 'Arial Black', 'Trebuchet MS', sans-serif;
      --font-mono: 'Courier New', Courier, monospace;
      --font-sans: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      font-size: 18px;
    }

    body {
      background-color: var(--bg-void);
      background-image:
        radial-gradient(circle at 18% 20%, rgba(57, 255, 20, 0.12) 0%, transparent 42%),
        radial-gradient(circle at 82% 78%, rgba(0, 229, 255, 0.12) 0%, transparent 45%),
        radial-gradient(2px 2px at 15% 30%, #ffffff 50%, transparent 100%),
        radial-gradient(2px 2px at 72% 18%, #a6ff00 50%, transparent 100%),
        radial-gradient(1.5px 1.5px at 42% 85%, #00e5ff 50%, transparent 100%),
        radial-gradient(2px 2px at 88% 52%, #ffffff 50%, transparent 100%),
        radial-gradient(1.5px 1.5px at 28% 68%, #ffffff 50%, transparent 100%);
      color: var(--text-main);
      font-family: var(--font-sans);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 1.5rem;
      overflow-x: hidden;
    }

    .container {
      width: 100%;
      max-width: 960px;
      background: var(--bg-panel);
      border: 2px solid var(--portal-green);
      border-radius: 18px;
      box-shadow: 0 0 35px rgba(57, 255, 20, 0.2), inset 0 0 25px rgba(0, 229, 255, 0.08);
      padding: 2rem;
      position: relative;
    }

    /* Cabeçalho da Portal Gun */
    .top-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 0.75rem;
      border-bottom: 2px solid var(--border-dim);
      padding-bottom: 1rem;
      margin-bottom: 1.5rem;
      font-family: var(--font-mono);
      font-size: 0.9rem;
      color: var(--rick-blue);
    }

    .badge-dimension {
      background: rgba(57, 255, 20, 0.14);
      border: 1px solid var(--portal-green);
      color: var(--portal-green);
      padding: 0.3rem 0.75rem;
      border-radius: 999px;
      font-weight: bold;
      letter-spacing: 1px;
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      font-weight: bold;
      color: var(--portal-lime);
    }

    .status-dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: var(--portal-green);
      box-shadow: 0 0 10px var(--portal-green);
      animation: pulse 1.3s infinite;
    }

    @keyframes pulse {
      0%, 100% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.3); opacity: 0.5; }
    }

    /* Títulos */
    .hero-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1.5rem;
      margin-bottom: 1.5rem;
    }

    .eyebrow {
      font-family: var(--font-mono);
      color: var(--morty-yellow);
      font-size: 0.95rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-bottom: 0.35rem;
    }

    h1 {
      font-family: var(--font-display);
      font-size: clamp(2.3rem, 5vw, 3.6rem);
      line-height: 1.05;
      letter-spacing: 2px;
      color: var(--rick-blue);
      text-shadow:
        -2px -2px 0 var(--portal-green),
        2px 2px 0 #052e16,
        0 0 22px rgba(57, 255, 20, 0.55);
      text-transform: uppercase;
    }

    .portal-vortex {
      width: 96px;
      height: 96px;
      min-width: 96px;
      border-radius: 50%;
      background: conic-gradient(
        from 0deg,
        #064e3b,
        #39ff14,
        #a6ff00,
        #16a34a,
        #39ff14,
        #064e3b
      );
      box-shadow: 0 0 25px var(--portal-green), inset 0 0 18px #022c22;
      animation: spinPortal 7s linear infinite;
      border: 3px solid var(--portal-lime);
      position: relative;
    }

    .portal-vortex::after {
      content: "";
      position: absolute;
      inset: 18px;
      border-radius: 50%;
      background: radial-gradient(circle, #ecfccb 0%, #39ff14 55%, transparent 100%);
    }

    @keyframes spinPortal {
      to { transform: rotate(360deg); }
    }

    .intro-desc {
      font-size: 1.15rem;
      line-height: 1.6;
      color: var(--text-main);
      margin-bottom: 1.75rem;
    }

    /* Seletor de Dificuldade */
    .difficulty-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1rem;
      margin-bottom: 1.75rem;
    }

    .diff-card {
      background: var(--bg-panel-alt);
      border: 2px solid var(--border-dim);
      border-radius: 12px;
      padding: 1.15rem;
      cursor: pointer;
      transition: all 0.2s ease;
      text-align: left;
    }

    .diff-card:hover, .diff-card.active {
      border-color: var(--portal-green);
      background: rgba(57, 255, 20, 0.12);
      transform: translateY(-2px);
      box-shadow: 0 0 16px rgba(57, 255, 20, 0.25);
    }

    .diff-title {
      font-size: 1.15rem;
      font-weight: 800;
      color: var(--portal-lime);
      margin-bottom: 0.3rem;
      display: block;
    }

    .diff-sub {
      font-size: 0.92rem;
      color: var(--text-muted);
      line-height: 1.4;
    }

    /* Botões principais */
    .btn-primary {
      width: 100%;
      padding: 1.15rem 1.5rem;
      font-size: 1.25rem;
      font-weight: 900;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      color: #041308;
      background: linear-gradient(90deg, var(--portal-green), var(--portal-lime));
      border: none;
      border-radius: 12px;
      cursor: pointer;
      box-shadow: 0 0 22px rgba(57, 255, 20, 0.45);
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }

    .btn-primary:hover {
      transform: scale(1.015);
      box-shadow: 0 0 32px rgba(57, 255, 20, 0.75);
    }

    /* Telemetria durante o Quiz */
    .hud-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 0.9rem;
      margin-bottom: 1.25rem;
    }

    .hud-box {
      background: var(--bg-panel-alt);
      border: 1px solid var(--border-dim);
      border-radius: 10px;
      padding: 0.85rem 1rem;
    }

    .hud-label {
      font-family: var(--font-mono);
      font-size: 0.82rem;
      color: var(--text-muted);
      text-transform: uppercase;
      display: block;
      margin-bottom: 0.25rem;
    }

    .hud-value {
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--portal-green);
    }

    .hud-value.yellow { color: var(--morty-yellow); }
    .hud-value.blue { color: var(--rick-blue); }

    /* Barra de Fluido de Portal */
    .timer-wrapper {
      margin-bottom: 1.5rem;
    }

    .timer-header {
      display: flex;
      justify-content: space-between;
      font-family: var(--font-mono);
      font-size: 0.92rem;
      color: var(--portal-lime);
      margin-bottom: 0.4rem;
    }

    .timer-track {
      width: 100%;
      height: 14px;
      background: #060a12;
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid var(--border-dim);
    }

    .timer-fill {
      height: 100%;
      width: 100%;
      background: linear-gradient(90deg, var(--portal-green), var(--rick-blue));
      transition: width 0.1s linear, background 0.3s ease;
    }

    /* Gadgets do Rick (Ajudas) */
    .gadgets-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 0.85rem;
      margin-bottom: 1.5rem;
    }

    .btn-gadget {
      flex: 1;
      min-width: 240px;
      background: rgba(0, 229, 255, 0.12);
      border: 2px solid var(--rick-blue);
      color: var(--text-main);
      padding: 0.85rem 1rem;
      border-radius: 10px;
      cursor: pointer;
      text-align: left;
      transition: all 0.2s ease;
    }

    .btn-gadget:hover:not(:disabled) {
      background: rgba(0, 229, 255, 0.24);
      box-shadow: 0 0 15px rgba(0, 229, 255, 0.35);
    }

    .btn-gadget:disabled {
      opacity: 0.4;
      cursor: not-allowed;
      border-color: #475569;
    }

    .gadget-name {
      display: block;
      font-weight: 800;
      font-size: 1rem;
      color: var(--rick-blue);
    }

    .gadget-desc {
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    /* Cartão da Pergunta */
    .question-card {
      background: var(--bg-panel-alt);
      border-left: 5px solid var(--portal-green);
      border-radius: 12px;
      padding: 1.5rem;
      margin-bottom: 1.4rem;
    }

    .q-meta {
      font-family: var(--font-mono);
      font-size: 0.9rem;
      color: var(--morty-yellow);
      margin-bottom: 0.5rem;
    }

    .q-text {
      font-size: clamp(1.32rem, 2.5vw, 1.65rem);
      font-weight: 700;
      line-height: 1.45;
      color: var(--text-main);
    }

    /* Alternativas */
    .options-grid {
      display: grid;
      gap: 0.9rem;
      margin-bottom: 1.25rem;
    }

    .option-btn {
      display: flex;
      align-items: center;
      gap: 1rem;
      width: 100%;
      background: #101b30;
      border: 2px solid rgba(0, 229, 255, 0.3);
      border-radius: 12px;
      padding: 1.05rem 1.25rem;
      color: var(--text-main);
      font-size: 1.15rem;
      font-weight: 600;
      text-align: left;
      cursor: pointer;
      transition: all 0.18s ease;
    }

    .option-btn:hover:not(:disabled) {
      border-color: var(--portal-green);
      background: rgba(57, 255, 20, 0.12);
      transform: translateX(4px);
    }

    .opt-code {
      font-family: var(--font-mono);
      font-size: 0.92rem;
      font-weight: bold;
      color: var(--rick-blue);
      background: rgba(0, 229, 255, 0.12);
      border: 1px solid var(--rick-blue);
      padding: 0.25rem 0.55rem;
      border-radius: 6px;
      min-width: 58px;
      text-align: center;
    }

    .option-btn.correct {
      border-color: var(--portal-green);
      background: rgba(57, 255, 20, 0.24);
      box-shadow: 0 0 18px rgba(57, 255, 20, 0.35);
    }

    .option-btn.wrong {
      border-color: var(--alert-pink);
      background: rgba(255, 42, 133, 0.22);
    }

    .option-btn.eliminated {
      opacity: 0.28;
      text-decoration: line-through;
      pointer-events: none;
    }

    /* Explicação / Nota do Rick */
    .feedback-box {
      background: rgba(255, 230, 0, 0.1);
      border: 1px solid var(--morty-yellow);
      border-radius: 12px;
      padding: 1.2rem;
      margin-bottom: 1.25rem;
      font-size: 1.05rem;
      line-height: 1.55;
      display: none;
    }

    .feedback-title {
      font-weight: 800;
      color: var(--morty-yellow);
      margin-bottom: 0.35rem;
      display: block;
    }

    /* Tela Final */
    .result-score {
      font-family: var(--font-display);
      font-size: clamp(2.8rem, 6vw, 4.2rem);
      color: var(--portal-green);
      text-shadow: 0 0 20px rgba(57, 255, 20, 0.5);
      margin: 0.5rem 0;
    }

    .rank-card {
      background: var(--bg-panel-alt);
      border: 2px solid var(--rick-blue);
      border-radius: 14px;
      padding: 1.5rem;
      margin: 1.5rem 0;
    }

    .rank-title {
      font-size: 1.55rem;
      font-weight: 900;
      color: var(--rick-blue);
      margin-bottom: 0.5rem;
    }

    .hidden {
      display: none !important;
    }

    @media (max-width: 640px) {
      .container { padding: 1.25rem; }
      .hero-header { flex-direction: column-reverse; text-align: center; }
      .portal-vortex { width: 76px; height: 76px; min-width: 76px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- Barra Superior -->
    <div class="top-bar">
      <span class="badge-dimension" id="dim-indicator">ORIGEM: DIMENSÃO C-137</span>
      <span>PORTAL GUN OS // CURVA FINITA CENTRAL</span>
      <span class="status-pill"><span class="status-dot"></span><span id="sys-status">PORTAL ESTÁVEL</span></span>
    </div>

    <!-- TELA INICIAL -->
    <section id="screen-start">
      <div class="hero-header">
        <div>
          <div class="eyebrow">CIDADELA DOS RICKS // TESTE INTERDIMENSIONAL</div>
          <h1>MULTIVERSE PORTAL QUIZ</h1>
        </div>
        <div class="portal-vortex" aria-hidden="true"></div>
      </div>

      <p class="intro-desc">
        Calibre sua Arma de Portais antes que a Federação Galáctica ou o Rick Prime rastreiem sua assinatura quântica. Prove que você conhece as dimensões, invenções e traumas da família Smith.
      </p>

      <div class="difficulty-grid" id="difficulty-selector">
        <div class="diff-card active" data-time="25" data-mult="1" data-label="MORTY INICIANTE">
          <span class="diff-title">MORTY (25s)</span>
          <span class="diff-sub">Tempo tranquilo para não entrar em pânico. Multiplicador 1x.</span>
        </div>
        <div class="diff-card" data-time="16" data-mult="1.5" data-label="CIENTISTA DA CIDADELA">
          <span class="diff-title">CIENTISTA (16s)</span>
          <span class="diff-sub">Ritmo acelerado da Curva Finita Central. Multiplicador 1.5x.</span>
        </div>
        <div class="diff-card" data-time="10" data-mult="2.5" data-label="RICK MAIS RICK DE TODOS">
          <span class="diff-title">RICK C-137 (10s)</span>
          <span class="diff-sub">Fluido de portal quase vazio. Recompensa máxima de 2.5x.</span>
        </div>
      </div>

      <button class="btn-primary" id="btn-start">ABRIR PORTAL E INICIAR</button>
    </section>

    <!-- TELA DO QUIZ -->
    <section id="screen-quiz" class="hidden">
      <div class="hud-grid">
        <div class="hud-box">
          <span class="hud-label">SALTO DIMENSIONAL</span>
          <span class="hud-value blue" id="hud-progress">1 / 12</span>
        </div>
        <div class="hud-box">
          <span class="hud-label">FLUIDO DE PORTAL</span>
          <span class="hud-value" id="hud-fluid">100%</span>
        </div>
        <div class="hud-box">
          <span class="hud-label">SEQUÊNCIA (COMBO)</span>
          <span class="hud-value yellow" id="hud-streak">0x</span>
        </div>
        <div class="hud-box">
          <span class="hud-label">SCHMECKLES</span>
          <span class="hud-value" id="hud-score">0 SHM</span>
        </div>
      </div>

      <div class="timer-wrapper">
        <div class="timer-header">
          <span>ESTABILIDADE DO PORTAL VERDE</span>
          <span id="timer-seconds">25.0s</span>
        </div>
        <div class="timer-track">
          <div class="timer-fill" id="timer-fill"></div>
        </div>
      </div>

      <!-- Gadgets Interdimensionais -->
      <div class="gadgets-bar">
        <button class="btn-gadget" id="gadget-meeseeks">
          <span class="gadget-name">CAIXA DE MEESEEKS (-25% FLUIDO)</span>
          <span class="gadget-desc">"Olha pra mim!" — Elimina duas respostas erradas.</span>
        </button>
        <button class="btn-gadget" id="gadget-crystal">
          <span class="gadget-name">CRISTAL DA MORTE (-25% FLUIDO)</span>
          <span class="gadget-desc">Prevê a linha do tempo e congela o relógio da pergunta.</span>
        </button>
      </div>

      <div class="question-card">
        <div class="q-meta" id="q-category">ARQUIVO // MULTIVERSO</div>
        <div class="q-text" id="q-text">Carregando coordenadas interdimensionais...</div>
      </div>

      <div class="options-grid" id="options-container"></div>

      <div class="feedback-box" id="feedback-box">
        <span class="feedback-title" id="feedback-title">NOTA DO RICK:</span>
        <span id="feedback-text"></span>
      </div>

      <button class="btn-primary hidden" id="btn-next">PRÓXIMA DIMENSÃO &rarr;</button>
    </section>

    <!-- TELA FINAL -->
    <section id="screen-result" class="hidden">
      <div class="eyebrow">RELATÓRIO DA ARMA DE PORTAIS</div>
      <h1>EXPEDIÇÃO CONCLUÍDA</h1>
      <div class="result-score" id="final-score">0 SCHMECKLES</div>
      <p class="intro-desc" id="final-stats">Você acertou 0 de 12 saltos dimensionais.</p>

      <div class="rank-card">
        <div class="rank-title" id="rank-title">CLASSIFICAÇÃO: JERRY DA DIMENSÃO DO PARMESÃO</div>
        <p id="rank-desc" style="line-height: 1.55; color: var(--text-main);"></p>
      </div>

      <button class="btn-primary" id="btn-restart">RECARREGAR FLUIDO E JOGAR NOVAMENTE</button>
    </section>
  </div>

  <script>
    const QUESTIONS = [
      {
        category: "HISTÓRIA DO MULTIVERSO",
        dim: "DIMENSÃO PRIME",
        question: "Qual é o verdadeiro propósito da Curva Finita Central construída pelos Ricks?",
        options: [
          "Isolar todos os universos onde Rick Sanchez é o ser mais inteligente que existe",
          "Impedir que a Federação Galáctica descubra a fórmula do fluido de portal",
          "Bloquear a entrada de criaturas cronenberg nas dimensões habitáveis",
          "Manter a Cidadela oculta dos sensores do Conselho dos Ricks"
        ],
        answer: 0,
        note: "Rick Evil revelou que a Curva Finita Central funciona como um muro que separa os universos onde Rick é o homem mais inteligente de todo o restante do multiverso."
      },
      {
        category: "BIO-ENGENHARIA",
        dim: "ESGOTOS DE SEATTLE",
        question: "Por que Rick se transformou em um picles na terceira temporada?",
        options: [
          "Para escapar da sessão de terapia familiar com a Dra. Wong",
          "Porque confundiu o soro de camuflagem com salmoura alienígena",
          "Para se infiltrar na base secreta da agência Jaguar sem ativar scanners",
          "Como aposta com o Homem-Pássaro após uma festa intergaláctica"
        ],
        answer: 0,
        note: "Rick montou uma seringa suspensa no teto para devolver seu DNA normal logo depois que a família saísse para a terapia com a Dra. Wong, mas Beth levou a seringa."
      },
      {
        category: "INVENTOS & CRIATURAS",
        dim: "TERRA C-137",
        question: "O que acontece quando um Sr. Meeseeks permanece vivo por tempo demais sem cumprir sua tarefa?",
        options: [
          "Existir torna-se uma tortura física e mental e ele enlouquece",
          "Ele se funde com outros Meeseeks formando um gigante azul",
          "Ele perde a capacidade de falar e volta para dentro da caixa",
          "Ele assume a identidade da pessoa que apertou o botão"
        ],
        answer: 0,
        note: "Diferente dos humanos, os Meeseeks não nasceram para viver por muito tempo; falhar em tirar duas tacadas do golfe de Jerry quase causou um massacre."
      },
      {
        category: "CIDADELA DOS RICKS",
        dim: "CIDADELA // SETOR 7G",
        question: "Como Evil Morty conseguiu controlar o Rick que servia de fachada na 1ª temporada?",
        options: [
          "Através de um transmissor escondido sob seu tapa-olho",
          "Usando um parasita de memórias falsas implantado no córtex",
          "Hackeando a arma de portais diretamente da Cidadela",
          "Substituindo o cérebro dele por uma IA da Federação"
        ],
        answer: 0,
        note: "Ao final do episódio 'Close Rick-counters of the Rick Kind', Morty retira o tapa-olho e esmaga os fios que controlavam o falso Rick vilão."
      },
      {
        category: "INIMIGOS CÓSMICOS",
        dim: "ESTAÇÃO DE MONITORAMENTO",
        question: "Qual é o nome do grupo de super-heróis paródia dos Vingadores que Rick despreza profundamente?",
        options: [
          "Os Vindicadores (The Vindicators)",
          "Os Guardiões da Curva Central",
          "A Liga do Cronenberg",
          "Os Defensores de Gazorpazorp"
        ],
        answer: 0,
        note: "Bêbado, Rick construiu uma armadilha estilo 'Jogos Mortais' para os Vindicadores que acabou matando quase toda a equipe antes mesmo da batalha."
      },
      {
        category: "CULTURA INTERDIMENSIONAL",
        dim: "TV A CABO INTERDIMENSIONAL",
        question: "Qual item de restaurante fast-food de 1998 Rick afirma ser seu único objetivo de vida na estreia da 3ª temporada?",
        options: [
          "O molho Szechuan promocional do filme Mulan",
          "O hambúrguer quadridimensional de Plutão",
          "O refrigerante de cristais Kalaxianos",
          "As batatas fritas da Dimensão C-500A"
        ],
        answer: 0,
        note: "O discurso frenético de Rick sobre o molho Szechuan virou um dos momentos mais icônicos da série e até fez o molho voltar na vida real."
      },
      {
        category: "ALIADOS & RIVAIS",
        dim: "OCEANO PACÍFICO",
        question: "Qual é o poder especial do nêmesis aquático de Rick, o Sr. Nimbus?",
        options: [
          "Ele controla a polícia",
          "Ele respira fluido de portal puro",
          "Ele apaga memórias com um estalar de dedos",
          "Ele viaja no tempo usando conchas marinhas"
        ],
        answer: 0,
        note: "Apesar de parecer uma paródia do Namor, a habilidade mais temida do Sr. Nimbus em terra firme é simplesmente controlar qualquer policial por perto."
      },
      {
        category: "LINHA DO TEMPO",
        dim: "DIMENSÃO DO PARMESÃO",
        question: "Por que a família Smith precisou abandonar sua casa mais recente e mudar para a 'Dimensão do Parmesão'?",
        options: [
          "O Sr. Frundles mordeu a Terra e transformou o planeta inteiro em cópias dele",
          "Jerry libertou acidentalmente o vírus Cronenberg 2.0",
          "Os esquilos descobriram que Morty entendia o idioma deles",
          "Rick explodiu o núcleo da Lua durante um experimento"
        ],
        answer: 0,
        note: "Nessa nova realidade, tudo é idêntico à vida anterior deles, exceto pelo fato de que todos pronunciam 'parmesão' de um jeito estranho ('par-me-zi-an')."
      },
      {
        category: "CANNON & ORIGEM",
        dim: "MEMÓRIA CRIOGÊNICA",
        question: "Quem foi o responsável por assassinar Diane e a jovem Beth da dimensão original de Rick C-137?",
        options: [
          "Rick Prime",
          "O Conselho dos Ricks",
          "Tammy Gueterman e a Federação Galáctica",
          "O General Nathan"
        ],
        answer: 0,
        note: "Quando Rick C-137 recusou a tecnologia de portais para ficar com sua família, Rick Prime lançou uma bomba pelo portal que matou Diane e Beth."
      },
      {
        category: "OBJETOS BIZARROS",
        dim: "GARAGEM DE RICK",
        question: "Para que serve o pequeno robô construído por Rick na mesa do café da manhã?",
        options: [
          "Passar a manteiga",
          "Calibrar o microverso da bateria do carro",
          "Limpar os frascos de fluido de portal",
          "Traduzir o idioma dos Gromflomites"
        ],
        answer: 0,
        note: "Ao perguntar 'Qual é o meu propósito?' e ouvir 'Você passa manteiga', o pequeno robô entra imediatamente em crise existencial."
      },
      {
        category: "TECNOLOGIA DE RICK",
        dim: "MICROVERSO // BATERIA",
        question: "Como funciona a bateria da nave espacial de Rick?",
        options: [
          "Contém um universo em miniatura cujos habitantes geram energia pisando em caixas",
          "É alimentada por sementes Mega-Árvore destiladas",
          "Absorve radiação de buracos negros da Dimensão 35-C",
          "Usa cristais de tempo roubados dos Testículos da 4ª Dimensão"
        ],
        answer: 0,
        note: "O cientista Zeep Xanflorp dentro do microverso criou seu próprio 'miniverso', que por sua vez tinha um 'teenyverso' dentro dele."
      },
      {
        category: "PERSONAGENS SECUNDÁRIOS",
        dim: "CASA DOS SMITH",
        question: "Como Rick e a família identificaram quais pessoas na casa eram parasitas alienígenas que implantam memórias?",
        options: [
          "Os parasitas só conseguem criar memórias boas e agradáveis",
          "Eles não possuem reflexo nos espelhos da casa",
          "Eles sangram líquido verde brilhante ao serem cortados",
          "Eles não conseguem pronunciar o nome 'Morty'"
        ],
        answer: 0,
        note: "Graças a essa regra, Beth acabou atirando no Sr. Poopybutthole porque só tinha lembranças boas com ele — mas ele era real!"
      }
    ];

    const DIM_CODES = ["C-137", "J19ζ7", "35-C", "C-500A", "D-99", "K-83"];

    let state = {
      questions: [],
      index: 0,
      score: 0,
      correctCount: 0,
      streak: 0,
      fluid: 100,
      baseTime: 25,
      multiplier: 1,
      timeLeft: 25,
      timerId: null,
      frozen: false,
      answered: false,
      usedMeeseeks: false,
      usedCrystal: false
    };

    const el = {
      screenStart: document.getElementById("screen-start"),
      screenQuiz: document.getElementById("screen-quiz"),
      screenResult: document.getElementById("screen-result"),
      dimIndicator: document.getElementById("dim-indicator"),
      sysStatus: document.getElementById("sys-status"),
      hudProgress: document.getElementById("hud-progress"),
      hudFluid: document.getElementById("hud-fluid"),
      hudStreak: document.getElementById("hud-streak"),
      hudScore: document.getElementById("hud-score"),
      timerSeconds: document.getElementById("timer-seconds"),
      timerFill: document.getElementById("timer-fill"),
      qCategory: document.getElementById("q-category"),
      qText: document.getElementById("q-text"),
      optionsContainer: document.getElementById("options-container"),
      feedbackBox: document.getElementById("feedback-box"),
      feedbackTitle: document.getElementById("feedback-title"),
      feedbackText: document.getElementById("feedback-text"),
      btnNext: document.getElementById("btn-next"),
      gadgetMeeseeks: document.getElementById("gadget-meeseeks"),
      gadgetCrystal: document.getElementById("gadget-crystal")
    };

    // Seleção de dificuldade
    document.querySelectorAll(".diff-card").forEach(card => {
      card.addEventListener("click", () => {
        document.querySelectorAll(".diff-card").forEach(c => c.classList.remove("active"));
        card.classList.add("active");
        state.baseTime = Number(card.dataset.time);
        state.multiplier = Number(card.dataset.mult);
      });
    });

    function shuffle(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function startQuiz() {
      state.questions = shuffle(QUESTIONS);
      state.index = 0;
      state.score = 0;
      state.correctCount = 0;
      state.streak = 0;
      state.fluid = 100;

      el.screenStart.classList.add("hidden");
      el.screenResult.classList.add("hidden");
      el.screenQuiz.classList.remove("hidden");

      loadQuestion();
    }

    function updateHud() {
      el.hudProgress.textContent = `${state.index + 1} / ${state.questions.length}`;
      el.hudFluid.textContent = `${state.fluid}%`;
      el.hudStreak.textContent = `${state.streak}x`;
      el.hudScore.textContent = `${Math.round(state.score)} SHM`;

      el.gadgetMeeseeks.disabled = state.answered || state.usedMeeseeks || state.fluid < 25;
      el.gadgetCrystal.disabled = state.answered || state.usedCrystal || state.frozen || state.fluid < 25;
    }

    function loadQuestion() {
      clearInterval(state.timerId);
      const q = state.questions[state.index];

      state.answered = false;
      state.frozen = false;
      state.usedMeeseeks = false;
      state.usedCrystal = false;
      state.timeLeft = state.baseTime;

      el.dimIndicator.textContent = `DESTINO: ${q.dim}`;
      el.sysStatus.textContent = "PORTAL ABERTO";
      el.qCategory.textContent = `ARQUIVO // ${q.category}`;
      el.qText.textContent = q.question;
      el.feedbackBox.style.display = "none";
      el.btnNext.classList.add("hidden");

      const indexedOptions = q.options.map((text, idx) => ({
        text,
        isCorrect: idx === q.answer,
        code: DIM_CODES[idx % DIM_CODES.length]
      }));
      const shuffledOptions = shuffle(indexedOptions);

      el.optionsContainer.innerHTML = "";
      shuffledOptions.forEach((opt, i) => {
        const btn = document.createElement("button");
        btn.className = "option-btn";
        btn.dataset.correct = opt.isCorrect ? "1" : "0";
        btn.innerHTML = `<span class="opt-code">${DIM_CODES[i]}</span><span>${opt.text}</span>`;
        btn.addEventListener("click", () => handleAnswer(btn, opt.isCorrect));
        el.optionsContainer.appendChild(btn);
      });

      updateHud();
      startTimer();
    }

    function startTimer() {
      const step = 0.1;
      el.timerFill.style.background = "linear-gradient(90deg, var(--portal-green), var(--rick-blue))";

      state.timerId = setInterval(() => {
        if (state.frozen || state.answered) return;

        state.timeLeft = Math.max(0, state.timeLeft - step);
        const pct = (state.timeLeft / state.baseTime) * 100;

        el.timerSeconds.textContent = `${state.timeLeft.toFixed(1)}s`;
        el.timerFill.style.width = `${pct}%`;

        if (pct < 30) {
          el.timerFill.style.background = "var(--alert-pink)";
          el.sysStatus.textContent = "PORTAL COLAPSANDO!";
        }

        if (state.timeLeft <= 0) {
          clearInterval(state.timerId);
          handleTimeout();
        }
      }, 100);
    }

    function handleTimeout() {
      state.answered = true;
      state.streak = 0;
      el.sysStatus.textContent = "PORTAL FECHADO";

      document.querySelectorAll(".option-btn").forEach(btn => {
        btn.disabled = true;
        if (btn.dataset.correct === "1") btn.classList.add("correct");
      });

      showFeedback("TEMPO ESGOTADO! O portal fechou na sua cara, Morty!", state.questions[state.index].note);
      updateHud();
    }

    function handleAnswer(selectedBtn, isCorrect) {
      if (state.answered) return;
      state.answered = true;
      clearInterval(state.timerId);

      document.querySelectorAll(".option-btn").forEach(btn => {
        btn.disabled = true;
        if (btn.dataset.correct === "1") {
          btn.classList.add("correct");
        }
      });

      if (isCorrect) {
        selectedBtn.classList.add("correct");
        state.correctCount++;
        state.streak++;
        const timeBonus = Math.round((state.timeLeft / state.baseTime) * 100);
        const streakBonus = state.streak * 25;
        const earned = (100 + timeBonus + streakBonus) * state.multiplier;
        state.score += earned;
        el.sysStatus.textContent = "SALTO BEM-SUCEDIDO";
        showFeedback(`WUBBA LUBBA DUB DUB! +${Math.round(earned)} Schmeckles`, state.questions[state.index].note);
      } else {
        selectedBtn.classList.add("wrong");
        state.streak = 0;
        el.sysStatus.textContent = "PARADOXO DETECTADO";
        showFeedback("ERROU FEIO! Você acabou de criar um paradoxo temporal.", state.questions[state.index].note);
      }

      updateHud();
    }

    function showFeedback(title, note) {
      el.feedbackTitle.textContent = title;
      el.feedbackText.textContent = note;
      el.feedbackBox.style.display = "block";
      el.btnNext.classList.remove("hidden");
    }

    // Gadget 1: Caixa de Meeseeks
    el.gadgetMeeseeks.addEventListener("click", () => {
      if (state.answered || state.usedMeeseeks || state.fluid < 25) return;
      state.fluid -= 25;
      state.usedMeeseeks = true;

      const wrongBtns = Array.from(document.querySelectorAll(".option-btn"))
        .filter(b => b.dataset.correct === "0" && !b.classList.contains("eliminated"));

      shuffle(wrongBtns).slice(0, 2).forEach(b => {
        b.classList.add("eliminated");
        b.disabled = true;
      });

      el.sysStatus.textContent = "SR. MEESEEKS INVOCADO!";
      updateHud();
    });

    // Gadget 2: Cristal da Morte
    el.gadgetCrystal.addEventListener("click", () => {
      if (state.answered || state.usedCrystal || state.frozen || state.fluid < 25) return;
      state.fluid -= 25;
      state.usedCrystal = true;
      state.frozen = true;

      el.timerFill.style.background = "var(--morty-yellow)";
      el.timerSeconds.textContent = "CONGELADO";
      el.sysStatus.textContent = "CRISTAL DA MORTE ATIVO";
      updateHud();
    });

    el.btnNext.addEventListener("click", () => {
      state.index++;
      if (state.index < state.questions.length) {
        loadQuestion();
      } else {
        showResults();
      }
    });

    function showResults() {
      clearInterval(state.timerId);
      el.screenQuiz.classList.add("hidden");
      el.screenResult.classList.remove("hidden");
      el.dimIndicator.textContent = "ORIGEM: DIMENSÃO C-137";
      el.sysStatus.textContent = "MISSÃO FINALIZADA";

      const total = state.questions.length;
      const pct = Math.round((state.correctCount / total) * 100);
      const finalScore = Math.round(state.score);

      document.getElementById("final-score").textContent = `${finalScore} SCHMECKLES`;
      document.getElementById("final-stats").textContent =
        `Você acertou ${state.correctCount} de ${total} perguntas (${pct}%) e terminou com ${state.fluid}% de fluido de portal.`;

      let rankTitle = "";
      let rankDesc = "";

      if (pct >= 90) {
        rankTitle = "PATENTE: RICK SANCHEZ (C-137)";
        rankDesc = "Você é o ser mais inteligente da Curva Finita Central. A Cidadela inteira teme a sua arma de portais.";
      } else if (pct >= 70) {
        rankTitle = "PATENTE: EVIL MORTY";
        rankDesc = "Frio, calculista e pronto para romper a Curva Finita Central. Você sabe exatamente como o multiverso funciona.";
      } else if (pct >= 45) {
        rankTitle = "PATENTE: SUMMER SMITH";
        rankDesc = "Você sobreviveu a várias aventuras interdimensionais sem perder a compostura, mas ainda precisa calibrar melhor o portal.";
      } else {
        rankTitle = "PATENTE: JERRY SMITH";
        rankDesc = "Você ficou preso na creche dos Jerrys enquanto o resto da família salvava o universo. Tente novamente!";
      }

      document.getElementById("rank-title").textContent = rankTitle;
      document.getElementById("rank-desc").textContent = rankDesc;
    }

    document.getElementById("btn-start").addEventListener("click", startQuiz);
    document.getElementById("btn-restart").addEventListener("click", startQuiz);
  </script>
</body>
</html>
