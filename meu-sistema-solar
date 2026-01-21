<!DOCTYPE html>
<html lang="pt-pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cosmos Pro | Explorador do Sistema Solar</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Roboto:wght@300;400&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }
        body { background: #000; color: white; font-family: 'Roboto', sans-serif; overflow-x: hidden; }
        
        /* Fundo em Canvas */
        canvas { position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: -1; }

        header {
            padding: 15px 5%; display: flex; justify-content: space-between; align-items: center;
            background: rgba(0,0,0,0.9); position: fixed; width: 100%; z-index: 1000; border-bottom: 1px solid #00d4ff;
        }

        .section { padding: 100px 5% 60px; text-align: center; }
        h2 { font-family: 'Orbitron'; color: #00d4ff; margin-bottom: 40px; letter-spacing: 3px; }

        /* Grid de Planetas */
        .container {
            display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px; max-width: 1200px; margin: 0 auto;
        }
        .card {
            background: rgba(255, 255, 255, 0.03); backdrop-filter: blur(8px);
            border: 1px solid rgba(255, 255, 255, 0.1); border-radius: 15px;
            padding: 25px; text-align: center; transition: 0.3s;
        }
        .card:hover { transform: translateY(-10px); border-color: #00d4ff; box-shadow: 0 0 20px rgba(0,212,255,0.2); }
        .planet-img { width: 140px; height: 140px; object-fit: contain; margin-bottom: 15px; }
        
        /* Tags */
        .tag { padding: 3px 10px; border-radius: 10px; font-size: 0.7rem; font-weight: bold; display: inline-block; margin-bottom: 10px; }
        .t-terr { background: #e67e22; } .t-gas { background: #f1c40f; color: #000; }
        .t-ice { background: #3498db; } .t-dwarf { background: #9b59b6; }

        /* NASA & Ferramentas */
        #nasa-pod { max-width: 800px; margin: 0 auto; background: rgba(255,255,255,0.05); padding: 20px; border-radius: 20px; border: 1px solid #00d4ff; }
        #nasa-image { width: 100%; border-radius: 10px; margin-top: 15px; display: none; }
        .tool-box { background: rgba(0,0,0,0.8); padding: 30px; border-radius: 20px; max-width: 600px; margin: 0 auto; border: 1px solid #00d4ff; }
        input { padding: 10px; border-radius: 5px; border: none; font-size: 1.2rem; width: 120px; text-align: center; margin: 10px; }
        .opt-btn { width: 100%; padding: 12px; margin: 5px 0; background: none; border: 1px solid #00d4ff; color: white; border-radius: 8px; cursor: pointer; }
        .opt-btn:hover { background: rgba(0,212,255,0.2); }
    </style>
</head>
<body>

    <canvas id="starfield"></canvas>

    <header>
        <h1 style="font-family: 'Orbitron'; color: #00d4ff; font-size: 1.2rem;">COSMOS PRO</h1>
        <nav>
            <a href="#planetas" style="color:white; text-decoration:none; margin-left:15px;">PLANETAS</a>
            <a href="#quiz" style="color:white; text-decoration:none; margin-left:15px;">QUIZ</a>
        </nav>
    </header>

    <section class="section">
        <h2>Foto do Dia (NASA)</h2>
        <div id="nasa-pod">
            <h3 id="nasa-title">A carregar...</h3>
            <img id="nasa-image" src="" alt="NASA APOD">
            <p id="nasa-desc" style="margin-top:15px; font-size:0.8rem; text-align:justify;"></p>
        </div>
    </section>

    <section class="section" id="planetas">
        <h2>Os 8 Planetas Principais</h2>
        <div class="container">
            <div class="card"><span class="tag t-terr">TERRESTRE</span><img src="https://upload.wikimedia.org/wikipedia/commons/4/4b/Mercury_in_true_color.jpg" class="planet-img" style="border-radius:50%"><h3>MERCÚRIO</h3></div>
            <div class="card"><span class="tag t-terr">TERRESTRE</span><img src="https://upload.wikimedia.org/wikipedia/commons/e/e5/Venus-real_color.jpg" class="planet-img" style="border-radius:50%"><h3>VÊNUS</h3></div>
            <div class="card"><span class="tag t-terr">TERRESTRE</span><img src="https://upload.wikimedia.org/wikipedia/commons/2/22/Earth_Western_Hemisphere_transparent_background.png" class="planet-img"><h3>TERRA</h3></div>
            <div class="card"><span class="tag t-terr">TERRESTRE</span><img src="https://upload.wikimedia.org/wikipedia/commons/4/47/Mars_PNG.png" class="planet-img"><h3>MARTE</h3></div>
            <div class="card"><span class="tag t-gas">GIGANTE GASOSO</span><img src="https://pngimg.com/uploads/jupiter/jupiter_PNG9.png" class="planet-img"><h3>JÚPITER</h3></div>
            <div class="card"><span class="tag t-gas">GIGANTE GASOSO</span><img src="https://pngimg.com/uploads/saturn/saturn_PNG46.png" class="planet-img"><h3>SATURNO</h3></div>
            <div class="card"><span class="tag t-ice">GIGANTE DE GELO</span><img src="https://upload.wikimedia.org/wikipedia/commons/c/bb/Uranus.jpg" class="planet-img" style="border-radius:50%"><h3>URANO</h3></div>
            <div class="card"><span class="tag t-ice">GIGANTE DE GELO</span><img src="https://upload.wikimedia.org/wikipedia/commons/0/06/Neptune.jpg" class="planet-img" style="border-radius:50%"><h3>NETUNO</h3></div>
        </div>
    </section>

    <section class="section">
        <h2>Planetas Anões</h2>
        <div class="container">
            <div class="card"><span class="tag t-dwarf">ANÃO</span><img src="https://upload.wikimedia.org/wikipedia/commons/e/ef/Pluto_in_True_Color_-_High-Res.jpg" class="planet-img" style="border-radius:50%"><h3>PLUTÃO</h3></div>
            <div class="card"><span class="tag t-dwarf">ANÃO</span><img src="https://upload.wikimedia.org/wikipedia/commons/5/58/Ceres_Optimized.jpg" class="planet-img" style="border-radius:50%"><h3>CERES</h3></div>
        </div>
    </section>

    <section class="section">
        <h2>Peso no Espaço</h2>
        <div class="tool-box">
            <p>O teu peso na Terra (kg):</p>
            <input type="number" id="pesoIn" value="70" oninput="calc()">
            <div id="resP" style="margin-top:15px; color:#00d4ff; font-weight:bold;"></div>
        </div>
    </section>

    <section class="section" id="quiz">
        <h2>Quiz Galáctico</h2>
        <div class="tool-box">
            <p id="q-txt" style="margin-bottom:15px; font-size:1.2rem;"></p>
            <div id="q-opts"></div>
        </div>
    </section>

    <script>
        // NASA API
        async function getNASA() {
            const r = await fetch('https://api.nasa.gov/planetary/apod?api_key=DEMO_KEY');
            const d = await r.json();
            document.getElementById('nasa-title').innerText = d.title;
            document.getElementById('nasa-desc').innerText = d.explanation;
            if(d.media_type==='image'){const i=document.getElementById('nasa-image'); i.src=d.url; i.style.display='block';}
        }

        // Calculadora
        function calc() {
            const p = document.getElementById('pesoIn').value;
            document.getElementById('resP').innerHTML = `Em Marte: ${(p*0.38).toFixed(1)}kg | Em Júpiter: ${(p*2.34).toFixed(1)}kg`;
        }

        // Quiz
        const qs = [{q:"Qual é o planeta mais quente?", o:["Marte","Vénus","Terra"], a:1}, {q:"Quantos planetas principais existem?", o:["8","9","10"], a:0}];
        let cur = 0;
        function loadQ() {
            const q = qs[cur]; document.getElementById('q-txt').innerText = q.q;
            const div = document.getElementById('q-opts'); div.innerHTML = '';
            q.o.forEach((o, i) => {
                const b = document.createElement('button'); b.className='opt-btn'; b.innerText=o;
                b.onclick = () => { alert(i===q.a ? "Correto!" : "Errado!"); cur=(cur+1)%qs.length; loadQ(); };
                div.appendChild(b);
            });
        }

        // Canvas Stars
        const c = document.getElementById('starfield'); const ctx = c.getContext('2d');
        let s = [];
        function init() {
            c.width=window.innerWidth; c.height=window.innerHeight;
            s = Array(200).fill().map(() => ({x:Math.random()*c.width, y:Math.random()*c.height, r:Math.random()*2, v:Math.random()*0.5}));
        }
        function draw() {
            ctx.fillStyle='black'; ctx.fillRect(0,0,c.width,c.height); ctx.fillStyle='white';
            s.forEach(p => { ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI*2); ctx.fill(); p.y+=p.v; if(p.y>c.height)p.y=0; });
            requestAnimationFrame(draw);
        }

        window.onresize=init; init(); draw(); getNASA(); calc(); loadQ();
    </script>
</body>
</html>
