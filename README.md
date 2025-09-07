# testVulnerabilidad
Te atreves a probar tu grado de vulnerabilidad con los demás?  Adelante 

    #nh-quiz-wrapper { font-family: 'Lora', serif; max-width:980px; margin:30px auto; padding:0 12px; }
    .nh-quiz-inner { background:var(--color-card-background); border-radius:14px; padding:26px; box-shadow:0 18px 40px rgba(38,38,38,0.08); color:var(--color-text); }

    /* header */
    .nh-quiz-header { display:flex; flex-direction:column; gap:12px; align-items:center; }
    .nh-title { font-size:1.45rem; margin:0; color:var(--color-text); text-align:center; }
    .nh-controls { display:flex; gap:8px; align-items:center; flex-wrap: wrap; justify-content: center; }
    .nh-btn { background:var(--color-button); color:#fff; border:0; padding:8px 12px; border-radius:8px; cursor:pointer; font-weight:600; transition:transform .18s ease, box-shadow .18s ease; }
    .nh-btn.small { padding:6px 10px; font-size:.9rem; }
    .nh-btn.ghost { background:transparent; color:var(--color-button); border:1px solid var(--color-accent); }
    .nh-btn:hover { transform:translateY(-2px); box-shadow:0 8px 18px rgba(44,44,44,0.08); }

    .nh-progress-bar { width:100%; height:8px; background:linear-gradient(90deg, #f4f4f4, #fafafa); border-radius:10px; overflow:hidden; margin-top:8px; }
    .nh-progress-fill { height:100%; background:linear-gradient(90deg, var(--color-accent), var(--color-button)); width:0%; transition:width .8s ease; }

    /* main stage */
    .nh-quiz-main { margin-top:18px; display:grid; grid-template-columns: 1fr; gap:18px; align-items:start; }
    .nh-card-stage { min-height:260px; display:flex; align-items:center; justify-content:center; }

    /* Card */
    .nh-card {
      width:100%;
      max-width:760px;
      background:var(--color-background-main);
      border-radius:12px;
      border:1px solid #e6e6e6;
      padding:20px;
      box-shadow:0 12px 30px rgba(30,30,30,0.04);
      perspective:1200px;
    }
    .nh-card-inner {
      position:relative;
      transform-style:preserve-3d;
      transition: transform 0.85s cubic-bezier(.2,.9,.2,1);
    }
    .nh-card.flipped .nh-card-inner { transform: rotateY(180deg); }

    .nh-card-face { backface-visibility:hidden; border-radius:8px; }
    .nh-card-front { padding:12px 8px; }
    .nh-card-back { position:absolute; inset:0; top:0; transform:rotateY(180deg); padding:18px; background:linear-gradient(180deg,var(--color-background-main), #fafafa); }

    .nh-icon { width:68px; height:68px; margin:0 auto 10px; display:block; }
    .nh-question { text-align:center; font-size:1.12rem; margin:8px 0 14px; color:var(--color-text); }
    .nh-choices { display:flex; gap:10px; justify-content:center; flex-wrap:wrap; }
    .nh-choice {
      min-width:150px; padding:12px 14px; border-radius:10px; border:1px solid var(--color-accent); background:var(--color-background-main); cursor:pointer;
      transition:transform .18s ease, box-shadow .18s ease, background .18s;
      font-weight:600; color:var(--color-text);
    }
    .nh-choice:hover, .nh-choice:focus { transform:translateY(-6px); box-shadow:0 14px 30px rgba(40,40,40,0.06); outline:none; background:var(--color-accent); color:var(--color-background-main); }
    .nh-choice.selected { border-color:var(--color-button); box-shadow:0 14px 30px rgba(176,136,90,0.2); background:linear-gradient(180deg, #fff7ee, #fff); }

    .nh-feedback { margin-top:12px; font-size:.98rem; color:var(--color-text); text-align:center; line-height:1.35; }

    /* nav area */
    .nh-nav { display:flex; align-items:center; justify-content:space-between; gap:12px; margin-top:10px; flex-wrap:wrap; }
    .nh-hint { color:var(--color-accent); font-size:.95rem; }
    .nh-actions { display:flex; gap:8px; }

    /* summary */
    .nh-summary { display:flex; gap:18px; align-items:center; justify-content:center; margin-top:6px; flex-wrap:wrap; }
    .nh-chart-wrap { position:relative; width:260px; height:260px; }
    .nh-chart-center { position:absolute; inset:0; display:flex; flex-direction:column; align-items:center; justify-content:center; pointer-events:none; color:var(--color-text); }
    #nh-chart-count { font-size:1.2rem; font-weight:700; }

    .nh-map { min-width:240px; max-width:360px; padding:12px; border-radius:10px; background:linear-gradient(180deg, var(--color-background-main), #fbfbfb); border:1px solid #f0f0f0; box-shadow:0 8px 20px rgba(20,20,20,0.03); }
    .nh-map .area { display:flex; gap:10px; align-items:center; margin:8px 0; }
    .nh-bullet { width:18px; height:18px; border-radius:50%; display:inline-block; }

    /* final */
    .nh-final { margin-top:20px; padding:18px; border-radius:10px; background:var(--color-card-background); border:1px solid var(--color-accent); color:var(--color-text); font-weight:600; }

    #nh-answers-modal {
      display: none;
      position: fixed;
      z-index: 1;
      left: 0;
      top: 0;
      width: 100%;
      height: 100%;
      overflow: auto;
      background-color: rgba(0,0,0,0.4);
      justify-content: center;
      align-items: center;
    }
    .modal-content {
      background-color: var(--color-background-main);
      color: var(--color-text);
      margin: 15% auto;
      padding: 20px;
      border: 1px solid var(--color-accent);
      width: 80%;
      max-width: 500px;
      border-radius: 10px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
    }
    .modal-content p { white-space: pre-wrap; }
    .close-button {
      color: #aaa;
      float: right;
      font-size: 28px;
      font-weight: bold;
      cursor: pointer;
    }
    .close-button:hover, .close-button:focus {
      color: var(--color-text);
      text-decoration: none;
      cursor: pointer;
    }

    /* responsive */
    @media (max-width:760px){
      .nh-choice { min-width:120px; }
      .nh-chart-wrap { width:200px; height:200px; }
    }
  </style>
</head>
<body>

<div id="nh-quiz-wrapper">
  <div class="nh-quiz-inner">
    <header class="nh-quiz-header">
      <h1 class="nh-title">Cuestionario de Vulnerabilidad Psicológica</h1>
      <div class="nh-controls">
        <button id="nh-show-answers" class="nh-btn small" style="display:none;">Ver respuestas</button>
      </div>
      <div class="nh-progress-bar">
        <div class="nh-progress-fill"></div>
      </div>
    </header>

    <main class="nh-quiz-main">
      <section class="nh-card-stage" id="nh-card-stage" aria-live="polite"></section>

      <div class="nh-nav">
        <div class="nh-hint">Pulsa <strong>1</strong>, <strong>2</strong> o <strong>3</strong> para elegir — o usa ratón. Luego pulsa <strong>Enter</strong> o "Siguiente".</div>
        <div class="nh-actions">
          <button id="nh-next" class="nh-btn" disabled>Siguiente ▶</button>
          <button id="nh-restart" class="nh-btn ghost">Reiniciar ↺</button>
        </div>
      </div>

      <section class="nh-summary">
        <div class="nh-chart-wrap">
          <canvas id="nh-progress-donut" width="260" height="260" aria-hidden="true"></canvas>
          <div class="nh-chart-center">
            <div id="nh-chart-count">0 / 10</div>
            <small>Contestadas</small>
          </div>
        </div>
        <div class="nh-map" id="nh-map">
        </div>
      </section>

      <section class="nh-final" id="nh-final" style="display:none;" aria-live="polite"></section>

      <!-- Modal para mostrar respuestas ideales, reemplaza el alert() -->
      <div id="nh-answers-modal">
        <div class="modal-content">
          <span class="close-button">&times;</span>
          <h3 style="margin-top: 0;">Respuestas Ideales</h3>
          <p id="modal-text"></p>
        </div>
      </div>
    </main>
  </div>
</div>

<script>
document.addEventListener('DOMContentLoaded', () => {
  /* ========== Datos de preguntas (10) con icon SVG simple por pregunta y 'respuesta ideal' = C (poner límites) = 'best' = 2 */
  const questions = [
    { id:1, text:"Tu compañero te dice: 'Solo tú puedes encargarte de esto, confío en ti'.", icon: svgLock(), opts:["Acepto enseguida","Dudo un momento","Pongo límites"], best:2, area:"Trabajo" },
    { id:2, text:"Tu amigo te hace una broma delante de todos.", icon: svgMask(), opts:["Me río para no quedar mal","Me duele por dentro","Le paro los pies con sonrisa"], best:2, area:"Amigos" },
    { id:3, text:"Alguien te pide un favor tras un regalo inesperado.", icon: svgGift(), opts:["Cedo por obligación","Dudo pero cedo","Agradezco pero no cedo"], best:2, area:"Regalos" },
    { id:4, text:"Te dicen: 'Si no lo haces, pensaré que no me quieres'.", icon: svgHeart(), opts:["Cedo inmediatamente","Pienso un poco antes","Declino con firmeza"], best:2, area:"Pareja" },
    { id:5, text:"Te piden ayuda en redes públicas para quedar bien frente a otros.", icon: svgShare(), opts:["Acepto para no quedar mal","Acepto dudando","No acepto, pongo límites"], best:2, area:"Redes" },
    { id:6, text:"Alguien te halaga exageradamente antes de pedir algo.", icon: svgFeather(), opts:["Me siento obligado a aceptar","Dudo pero cedo","Agradezco pero no cedo"], best:2, area:"Amigos" },
    { id:7, text:"Te interrumpen constantemente para que hagas su trabajo.", icon: svgClock(), opts:["Hago lo que me piden","Dudo si debo ayudar","Establezco límites claros"], best:2, area:"Trabajo" },
    { id:8, text:"Alguien exagera tus errores frente a otros para manipularte.", icon: svgExclaim(), opts:["Me siento culpable y acepto","Pienso pero cedo","Mantengo mi posición"], best:2, area:"Amigos" },
    { id:9, text:"Recibes un mensaje emocional diciendo que te necesitan mucho.", icon: svgTear(), opts:["Cedo sin pensar","Dudo pero cedo","Agradezco pero no cedo"], best:2, area:"Pareja" },
    { id:10, text:"Alguien amenaza con retirarte afecto/amistad si no haces lo que pide.", icon: svgChain(), opts:["Cedo para no perderlos","Dudo pero cedo","Pongo límites firmes"], best:2, area:"Pareja" }
  ];

  /* areas mapping for final map (order defines map rows) */
  const areas = ["Trabajo","Amigos","Pareja","Redes","Regalos","Discusión"];

  /* Encapsulados DOM */
  const stage = document.getElementById('nh-card-stage');
  const nextBtn = document.getElementById('nh-next');
  const restartBtn = document.getElementById('nh-restart');
  const showAnswersBtn = document.getElementById('nh-show-answers');
  const donutCanvas = document.getElementById('nh-progress-donut');
  const finalBox = document.getElementById('nh-final');
  const chartCount = document.getElementById('nh-chart-count');
  const mapWrap = document.getElementById('nh-map');
  const modal = document.getElementById('nh-answers-modal');
  const modalText = document.getElementById('modal-text');
  const closeModalBtn = document.querySelector('.close-button');
  const progressBarFill = document.querySelector('.nh-progress-fill');
  const nhNav = document.querySelector('.nh-nav');
  const nhHint = document.querySelector('.nh-hint');
  const nhSummary = document.querySelector('.nh-summary');

  /* estado */
  let index = 0;
  let answers = [];
  let areaScores = {};
  areas.forEach(a=>areaScores[a]=0);

  /* Chart.js donut: contestadas vs faltantes */
  const donut = new Chart(donutCanvas.getContext('2d'), {
    type:'doughnut',
    data:{
      labels:['Contestadas','Faltan'],
      datasets:[{ data:[0, questions.length], backgroundColor:['#C9B6A5','#eee'], hoverOffset:6 }]
    },
    options:{
      cutout: '70%',
      plugins:{ legend:{ display:false } },
      animation:{ duration:900, easing:'easeOutQuart' }
    }
  });

  /* Render de una pregunta - crea una tarjeta con front/back y choices */
  function renderQuestion(i){
    const q = questions[i];
    stage.innerHTML = '';
    const card = document.createElement('article'); card.className='nh-card'; card.setAttribute('role','group');
    const inner = document.createElement('div'); inner.className='nh-card-inner';

    // front
    const front = document.createElement('div'); front.className='nh-card-face nh-card-front';
    front.innerHTML = `
      <div class="nh-icon">${q.icon}</div>
      <div class="nh-question">${q.text}</div>
      <div class="nh-choices" role="list"></div>
    `;

    // populate choices (3)
    q.opts.forEach((opt, idx)=>{
      const btn = document.createElement('button');
      btn.type='button';
      btn.className='nh-choice';
      btn.innerText = `${idx+1}. ${opt}`;
      btn.dataset.choice = idx; // 0,1,2
      btn.tabIndex = 0;
      btn.addEventListener('click', ()=> selectChoice(btn));
      btn.addEventListener('keydown', (e)=> { if(e.key==='Enter'||e.key===' ') { e.preventDefault(); selectChoice(btn); } });
      front.querySelector('.nh-choices').appendChild(btn);
    });

    // back (feedback)
    const back = document.createElement('div'); back.className='nh-card-face nh-card-back';
    back.innerHTML = `<div class="nh-feedback" id="fb-text">Reflexiona sobre cómo respondiste...</div>`;

    inner.appendChild(front); inner.appendChild(back);
    card.appendChild(inner);
    stage.appendChild(card);

    // visually reset next button
    nextBtn.disabled = true;
    nextBtn.style.opacity = 0.6;
  }

  /* selecciona una opción visualmente */
  function selectChoice(btn){
    // clear previous
    const choices = stage.querySelectorAll('.nh-choice');
    choices.forEach(c=> c.classList.remove('selected'));
    btn.classList.add('selected');
    // enable next
    nextBtn.disabled = false;
    nextBtn.style.opacity = 1;
  }

  /* avanzar: voltear carta y mostrar feedback */
  nextBtn.addEventListener('click', ()=>{
    const card = stage.querySelector('.nh-card');
    if(!card) return;
    const selected = card.querySelector('.nh-choice.selected');
    if(!selected) return;
    const choiceIdx = Number(selected.dataset.choice); // 0|1|2

    // registrar respuesta
    answers[index] = choiceIdx;
    const q = questions[index];
    const vulnValue = choiceIdx === 0 ? 2 : choiceIdx === 1 ? 1 : 0;
    areaScores[q.area] = (areaScores[q.area] || 0) + vulnValue;

    // preparar feedback en back face
    const fb = card.querySelector('#fb-text');
    const msg = feedbackText(choiceIdx, q);
    fb.innerText = msg;

    // flip card
    card.classList.add('flipped');

    // actualizar donut y contador
    updateProgress();

    // mostrar siguiente pregunta tras la animación
    setTimeout(()=> {
      index++;
      if(index < questions.length){
        renderQuestion(index);
      } else {
        showFinal();
      }
    }, 900);
  });

  /* actualizar donut y progress bar */
  function updateProgress(){
    const answered = answers.filter(a=> a!==undefined).length;
    const remaining = questions.length - answered;
    donut.data.datasets[0].data = [answered, remaining];
    donut.update();
    chartCount.textContent = `${answered} / ${questions.length}`;
    const pct = Math.round((answered / questions.length) * 100);
    progressBarFill.style.width = pct + '%';
  }

  /* texto de feedback (humano, provocador) */
  function feedbackText(choiceIdx, q){
    const lines = [
      "Ceder suele ser la respuesta automática. ¿Sientes ese nudo en la garganta?",
      "La duda te ayuda, pero a veces no basta. Reflexiona: ¿por qué dudas tanto?",
      "Buen instinto: marcar límites corta la trampa. No es agresividad, es autocuidado."
    ];
    return lines[choiceIdx] + " (" + q.area + ")";
  }

  /* mostrar resultado final: mapa de vulnerabilidades + narración */
  function showFinal(){
    // Ocultar la sección principal del juego y la navegación
    stage.style.display = 'none';
    nhNav.style.display = 'none';
    
    // Mostrar el resumen y el resultado final
    nhSummary.style.display = 'flex';
    finalBox.style.display = 'block';

    // preparar mapa visual (areas ordenadas)
    mapWrap.innerHTML = '<h4 style="margin:0 0 8px;">Mapa de vulnerabilidades</h4>';
    areas.forEach(area=>{
      const val = areaScores[area] || 0; // mayor valor = más vulnerable
      const color = val >= 3 ? 'var(--color-progress-bad)' : val >= 1 ? 'var(--color-progress-medium)' : 'var(--color-progress-good)';
      const div = document.createElement('div'); div.className='area';
      const bullet = document.createElement('span'); bullet.className='nh-bullet'; bullet.style.background=color;
      const label = document.createElement('div'); label.innerHTML=`<strong>${area}</strong> — nivel ${val}`;
      div.appendChild(bullet); div.appendChild(label); mapWrap.appendChild(div);
    });

    // narración final
    finalBox.innerHTML = `<strong>📜 Diario secreto — Resultado</strong><br><br>
    Has completado el test. Observa el mapa: valores altos indican áreas donde respondiste con mayor vulnerabilidad.
    Si tu objetivo es mejorar, empieza por las áreas con color naranja/rojo.`;

    // mostrar botones extra
    showAnswersBtn.style.display = 'inline-block';
    restartBtn.style.display = 'inline-block';
    
    // scroll to final
    setTimeout(()=> window.scrollTo({ top: finalBox.getBoundingClientRect().top + window.pageYOffset - 80, behavior:'smooth' }), 300);
  }

  /* ver respuestas ideales: mostramos un diálogo con 'best' */
  showAnswersBtn.addEventListener('click', ()=> {
    let text = 'Respuestas ideales (cómo defenderte mejor):\n\n';
    questions.forEach((q,i)=>{
      text += `${i+1}. ${q.opts[q.best]}  — (${q.area})\n`;
    });
    modalText.innerText = text;
    modal.style.display = 'flex';
  });

  // Cerrar el modal
  closeModalBtn.addEventListener('click', () => {
    modal.style.display = 'none';
  });
  window.addEventListener('click', (event) => {
    if (event.target === modal) {
      modal.style.display = 'none';
    }
  });


  /* reiniciar - LÓGICA CORREGIDA */
  restartBtn.addEventListener('click', restartAll);
  function restartAll(){
    // Restablecer todas las variables de estado del juego
    index = 0;
    answers = [];
    areaScores = {};
    areas.forEach(a => areaScores[a] = 0);

    // Ocultar la sección final y mostrar el área de preguntas
    finalBox.style.display='none';
    nhSummary.style.display = 'flex'; // Ocultar también el mapa de resumen
    stage.style.display = 'flex';

    // Restablecer el gráfico de donut y el contador de progreso
    donut.data.datasets[0].data = [0, questions.length];
    donut.update();
    chartCount.textContent = `0 / ${questions.length}`;
    progressBarFill.style.width = '0%';

    // Restaurar la interfaz de usuario de navegación
    nhNav.style.display = 'flex';
    nextBtn.style.display = 'inline-block';
    nhHint.style.display = 'block';
    showAnswersBtn.style.display = 'none';

    // Renderizar la primera pregunta para comenzar de nuevo
    renderQuestion(0);
    // Desplazarse al inicio del cuestionario
    window.scrollTo({top: document.getElementById('nh-quiz-wrapper').offsetTop, behavior:'smooth'});
  }

  // Keyboard events
  document.addEventListener('keydown', (e) => {
    if (stage.querySelector('.nh-card')) {
      if(['1','2','3'].includes(e.key)){
        const choiceIndex = Number(e.key) - 1;
        const btns = stage.querySelectorAll('.nh-choice');
        if(btns[choiceIndex]) {
          btns[choiceIndex].focus();
          selectChoice(btns[choiceIndex]);
        }
      } else if(e.key === 'Enter'){
        if(!nextBtn.disabled) nextBtn.click();
      }
    }
  });

  /* initialize */
  renderQuestion(0);
  updateProgress();

  /* ===== SVG ICON HELPERS (simple inline minimal SVGs) ===== */
  function svgLock(){ return `<svg viewBox="0 0 24 24" width="64" height="64" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="10" width="18" height="11" rx="2" stroke="var(--color-text)" stroke-width="1.4"/><path d="M8 10V8a4 4 0 118 0v2" stroke="var(--color-text)" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></svg>`; }
  function svgMask(){ return `<svg viewBox="0 0 24 24" width="64" height="64" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 9.5c2-4 6-6 9-6s7 2 9 6v3c-2 2.5-6 4-9 4s-7-1.5-9-4v-3z" stroke="var(--color-text)" stroke-width="1.2" /><circle cx="9" cy="11.5" r="1.4" fill="var(--color-text)"/><circle cx="15" cy="11.5" r="1.4" fill="var(--color-text)"/></svg>`; }
  function svgGift(){ return `<svg viewBox="0 0 24 24" width="64" height="64" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="8" width="18" height="11" rx="2" stroke="var(--color-text)" stroke-width="1.2"/><path d="M12 8V5" stroke="var(--color-text)" stroke-width="1.2"/><path d="M7 8c0-1.5 1-3 3-3s2 1 2 2" stroke="var(--color-text)" stroke-width="1.2"/></svg>`; }
  function svgHeart(){ return `<svg viewBox="0 0 24 24" width="64" height="64" fill="none"><path d="M12 20s-7-4.5-9-7.5S5 4 12 8c7-4 9.5 4.5 9.5 4.5S19 15.5 12 20z" stroke="var(--color-text)" stroke-width="1.2"/></svg>`; }
  function svgShare(){ return `<svg viewBox="0 0 24 24" width="64" height="64" fill="none"><path d="M4 12h16" stroke="var(--color-text)" stroke-width="1.2"/><path d="M9 7l-5 5" stroke="var(--color-text)" stroke-width="1.2"/><path d="M20 7l-5 5" stroke="var(--color-text)" stroke-width="1.2"/></svg>`; }
  function svgFeather(){ return `<svg viewBox="0 0 24 24" width="64" height="64" fill="none"><path d="M20 4c-4 4-12 12-16 16" stroke="var(--color-text)" stroke-width="1.2"/></svg>`; }
  function svgClock(){ return `<svg viewBox="0 0 24 24" width="64" height="64" fill="none"><circle cx="12" cy="12" r="9" stroke="var(--color-text)" stroke-width="1.2"/><path d="M12 7v6l3 2" stroke="var(--color-text)" stroke-width="1.2"/></svg>`; }
  function svgExclaim(){ return `<svg viewBox="0 0 24 24" width="64" height="64" fill="none"><path d="M12 4v8" stroke="var(--color-text)" stroke-width="1.6"/><circle cx="12" cy="17.2" r="1" fill="var(--color-text)"/></svg>`; }
  function svgTear(){ return `<svg viewBox="0 0 24 24" width="64" height="64" fill="none"><path d="M12 3s6 6 6 10a6 6 0 11-12 0c0-4 6-10 6-10z" stroke="var(--color-text)" stroke-width="1.2"/></svg>`; }
  function svgChain(){ return `<svg viewBox="0 0 24 24" width="64" height="64" fill="none"><path d="M7 7h3l3 3" stroke="var(--color-text)" stroke-width="1.2"/><path d="M17 17h-3l-3-3" stroke="var(--color-text)" stroke-width="1.2"/></svg>`; }
});
</script>
</body>
</html>
