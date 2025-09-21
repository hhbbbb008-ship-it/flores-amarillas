# flores-amarillas<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flores Amarillas - For You</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(135deg, #FF69B4 0%, #FFB6C1 25%, #FFC0CB 50%, #FFCCCB 75%, #FFE4E1 100%);
            min-height: 100vh;
            overflow-x: hidden;
            font-family: 'Arial', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
            animation: backgroundPulse 8s ease-in-out infinite alternate;
        }

        @keyframes backgroundPulse {
            0% { background: linear-gradient(135deg, #FF69B4 0%, #FFB6C1 25%, #FFC0CB 50%, #FFCCCB 75%, #FFE4E1 100%); }
            100% { background: linear-gradient(135deg, #FF1493 0%, #FF69B4 25%, #FFB6C1 50%, #FFC0CB 75%, #FFE4E1 100%); }
        }

        .container {
            text-align: center;
            z-index: 10;
            position: relative;
        }

        .main-text {
            font-size: 3.5rem;
            font-weight: bold;
            color: #FFD700;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
            margin-bottom: 20px;
            animation: textPulse 2s ease-in-out infinite alternate;
            line-height: 1.2;
        }

        .subtitle {
            font-size: 2.5rem;
            font-weight: bold;
            color: #FFA500;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
            margin-bottom: 20px;
            animation: textPulse 2s ease-in-out infinite alternate;
            animation-delay: 0.5s;
            line-height: 1.2;
        }

        .heart {
            color: #FF1744;
            font-size: 3rem;
            display: inline-block;
            animation: heartBeat 1.5s ease-in-out infinite;
            margin-left: 15px;
            filter: drop-shadow(0 0 10px rgba(255, 23, 68, 0.5));
        }

        /* Animación del texto principal */
        @keyframes textPulse {
            0% { transform: scale(1); }
            100% { transform: scale(1.05); }
        }

        /* Animación del corazón */
        @keyframes heartBeat {
            0% { transform: scale(1); }
            25% { transform: scale(1.2); }
            50% { transform: scale(1); }
            75% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        /* Flores amarillas */
        .flower {
            position: absolute;
            font-size: 4rem;
            animation: float 4s ease-in-out infinite;
            filter: drop-shadow(0 0 15px rgba(255, 215, 0, 0.8));
        }

        .flower:nth-child(odd) {
            animation-delay: -2s;
        }

        .flower:nth-child(3n) {
            animation-duration: 5s;
        }

        .flower:nth-child(4n) {
            animation-duration: 3s;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            25% { transform: translateY(-20px) rotate(5deg); }
            50% { transform: translateY(-10px) rotate(-5deg); }
            75% { transform: translateY(-15px) rotate(3deg); }
        }

        /* Pétalos flotantes */
        .petals {
            position: absolute;
            top: -10px;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            overflow: hidden;
        }

        .petal {
            position: absolute;
            width: 15px;
            height: 15px;
            background: linear-gradient(45deg, #FFD700, #FFA500);
            border-radius: 50% 0;
            animation: fall linear infinite;
            opacity: 0.9;
            filter: drop-shadow(0 0 8px rgba(255, 215, 0, 0.5));
        }

        /* Corazones flotantes */
        .heart-petal {
            position: absolute;
            width: 20px;
            height: 20px;
            animation: fall linear infinite;
            opacity: 0.7;
            color: #FF69B4;
            font-size: 1.2rem;
        }

        @keyframes fall {
            0% {
                transform: translateY(-100vh) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }

        /* Flores de fondo grandes */
        .background-flower {
            position: absolute;
            font-size: 6rem;
            opacity: 0.4;
            animation: backgroundFloat 8s ease-in-out infinite;
            color: #FFD700;
            filter: drop-shadow(0 0 20px rgba(255, 215, 0, 0.6));
        }

        @keyframes backgroundFloat {
            0%, 100% { transform: translateY(0px) rotate(0deg) scale(1); }
            25% { transform: translateY(-30px) rotate(90deg) scale(1.1); }
            50% { transform: translateY(-20px) rotate(180deg) scale(0.9); }
            75% { transform: translateY(-25px) rotate(270deg) scale(1.05); }
        }

        /* Efecto de brillo */
        .glow {
            position: absolute;
            width: 200px;
            height: 200px;
            background: radial-gradient(circle, rgba(255, 215, 0, 0.3) 0%, transparent 70%);
            border-radius: 50%;
            animation: glow 3s ease-in-out infinite;
            pointer-events: none;
        }

        @keyframes glow {
            0%, 100% { transform: scale(1); opacity: 0.3; }
            50% { transform: scale(1.5); opacity: 0.6; }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .main-text {
                font-size: 2rem;
            }
            .subtitle {
                font-size: 1.5rem;
            }
            .heart {
                font-size: 2rem;
                margin-left: 10px;
            }
            .flower {
                font-size: 3rem;
            }
            .background-flower {
                font-size: 4rem;
            }
        }

        /* Ramo de flores en el centro */
        .flower-bouquet {
            position: absolute;
            top: 60%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 2.5rem;
            z-index: 5;
            animation: bouquetFloat 3s ease-in-out infinite;
            filter: drop-shadow(0 0 20px rgba(255, 215, 0, 0.8));
        }

        .flower-bouquet .bouquet-flower {
            display: inline-block;
            margin: 0 5px;
            animation: individualFloat 2s ease-in-out infinite;
        }

        .flower-bouquet .bouquet-flower:nth-child(1) { animation-delay: 0s; }
        .flower-bouquet .bouquet-flower:nth-child(2) { animation-delay: 0.3s; }
        .flower-bouquet .bouquet-flower:nth-child(3) { animation-delay: 0.6s; }
        .flower-bouquet .bouquet-flower:nth-child(4) { animation-delay: 0.9s; }
        .flower-bouquet .bouquet-flower:nth-child(5) { animation-delay: 1.2s; }

        @keyframes bouquetFloat {
            0%, 100% { transform: translate(-50%, -50%) translateY(0px) rotate(0deg); }
            50% { transform: translate(-50%, -50%) translateY(-15px) rotate(2deg); }
        }

        @keyframes individualFloat {
            0%, 100% { transform: translateY(0px) scale(1); }
            50% { transform: translateY(-8px) scale(1.1); }
        }

        /* Ramo súper realista */
        .bouquet-wrapper {
            position: relative;
            display: inline-block;
            margin-top: 40px;
        }

        .flower-bouquet {
            position: relative;
            width: 200px;
            height: 150px;
            display: flex;
            justify-content: center;
            align-items: flex-end;
            filter: drop-shadow(0 5px 15px rgba(0,0,0,0.3));
            animation: bouquetSway 6s ease-in-out infinite;
        }

        /* Flores individuales con posiciones muy realistas */
        .bouquet-flower {
            position: absolute;
            animation: flowerBreath 4s ease-in-out infinite;
            cursor: pointer;
        }

        /* Distribución circular natural del ramo */
        .bouquet-flower:nth-child(1) { 
            bottom: 20px; left: 30px;
            font-size: 2.5rem;
            transform: rotate(-25deg);
            animation-delay: 0s;
            z-index: 3;
        }
        .bouquet-flower:nth-child(2) { 
            bottom: 35px; left: 60px;
            font-size: 3rem;
            transform: rotate(-10deg);
            animation-delay: 0.5s;
            z-index: 5;
        }
        .bouquet-flower:nth-child(3) { 
            bottom: 45px; left: 85px;
            font-size: 3.5rem;
            transform: rotate(5deg);
            animation-delay: 1s;
            z-index: 7; /* Flor principal al frente */
        }
        .bouquet-flower:nth-child(4) { 
            bottom: 40px; left: 115px;
            font-size: 3.2rem;
            transform: rotate(15deg);
            animation-delay: 1.5s;
            z-index: 6;
        }
        .bouquet-flower:nth-child(5) { 
            bottom: 25px; left: 145px;
            font-size: 2.8rem;
            transform: rotate(30deg);
            animation-delay: 2s;
            z-index: 4;
        }
        .bouquet-flower:nth-child(6) { 
            bottom: 15px; left: 50px;
            font-size: 2.3rem;
            transform: rotate(-35deg);
            animation-delay: 2.5s;
            z-index: 2;
        }
        .bouquet-flower:nth-child(7) { 
            bottom: 30px; left: 100px;
            font-size: 2.7rem;
            transform: rotate(-5deg);
            animation-delay: 3s;
            z-index: 4;
        }
        .bouquet-flower:nth-child(8) { 
            bottom: 10px; left: 125px;
            font-size: 2.4rem;
            transform: rotate(25deg);
            animation-delay: 3.5s;
            z-index: 1;
        }
        .bouquet-flower:nth-child(9) { 
            bottom: 50px; left: 70px;
            font-size: 2.6rem;
            transform: rotate(-15deg);
            animation-delay: 4s;
            z-index: 3;
        }

        /* Tallos realistas que convergen al centro */
        .flower-stem {
            position: absolute;
            bottom: -60px;
            left: 50%;
            width: 3px;
            height: 80px;
            background: linear-gradient(to bottom, #90EE90 0%, #228B22 50%, #006400 100%);
            border-radius: 1.5px;
            transform-origin: bottom center;
            z-index: -1;
        }

        .bouquet-flower:nth-child(1) .flower-stem { transform: translateX(-50%) rotate(15deg); }
        .bouquet-flower:nth-child(2) .flower-stem { transform: translateX(-50%) rotate(8deg); }
        .bouquet-flower:nth-child(3) .flower-stem { transform: translateX(-50%) rotate(0deg); height: 85px; }
        .bouquet-flower:nth-child(4) .flower-stem { transform: translateX(-50%) rotate(-8deg); }
        .bouquet-flower:nth-child(5) .flower-stem { transform: translateX(-50%) rotate(-15deg); }
        .bouquet-flower:nth-child(6) .flower-stem { transform: translateX(-50%) rotate(20deg); height: 75px; }
        .bouquet-flower:nth-child(7) .flower-stem { transform: translateX(-50%) rotate(3deg); }
        .bouquet-flower:nth-child(8) .flower-stem { transform: translateX(-50%) rotate(-12deg); height: 70px; }
        .bouquet-flower:nth-child(9) .flower-stem { transform: translateX(-50%) rotate(5deg); }

        /* Hojas en tallos */
        .flower-leaf {
            position: absolute;
            width: 8px;
            height: 4px;
            background: #32CD32;
            border-radius: 50% 0;
            top: 30px;
        }

        .flower-leaf:nth-child(1) { left: -4px; transform: rotate(45deg); }
        .flower-leaf:nth-child(2) { right: -4px; top: 45px; transform: rotate(-45deg); }

        /* Papel envolvente realista */
        .bouquet-paper {
            position: absolute;
            bottom: -80px;
            left: 50%;
            transform: translateX(-50%);
            width: 120px;
            height: 60px;
            background: linear-gradient(45deg, #FFB6C1 0%, #FFC0CB 50%, #FFCCCB 100%);
            border-radius: 60px 60px 15px 15px;
            z-index: -2;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .bouquet-paper::before {
            content: '';
            position: absolute;
            top: -10px;
            left: 10px;
            right: 10px;
            height: 20px;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            border-radius: 50px;
        }

        /* Lazo decorativo */
        .bouquet-ribbon {
            position: absolute;
            bottom: -65px;
            left: 50%;
            transform: translateX(-50%);
            width: 40px;
            height: 15px;
            background: #FF69B4;
            border-radius: 20px;
            z-index: -1;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .bouquet-ribbon::before,
        .bouquet-ribbon::after {
            content: '';
            position: absolute;
            top: 5px;
            width: 0;
            height: 0;
            border: 5px solid #FF69B4;
        }

        .bouquet-ribbon::before {
            left: -8px;
            border-right-color: transparent;
            border-bottom-color: transparent;
        }

        .bouquet-ribbon::after {
            right: -8px;
            border-left-color: transparent;
            border-bottom-color: transparent;
        }

        /* Animaciones realistas */
        @keyframes bouquetSway {
            0%, 100% { transform: rotate(0deg); }
            25% { transform: rotate(1deg); }
            50% { transform: rotate(0deg); }
            75% { transform: rotate(-1deg); }
        }

        @keyframes flowerBreath {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.03); }
        }

        /* Efecto hover realista */
        .bouquet-flower:hover {
            transform: scale(1.1) !important;
            filter: brightness(1.2) drop-shadow(0 0 20px rgba(255, 215, 0, 0.8));
            transition: all 0.3s ease;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .flower-bouquet {
                width: 160px;
                height: 120px;
            }
            .bouquet-flower {
                font-size: 0.8em !important;
            }
        }

        /* Control de música */
        .music-control {
            position: fixed;
            top: 20px;
            right: 20px;
            background: rgba(255, 255, 255, 0.9);
            border: none;
            border-radius: 50px;
            padding: 15px 25px;
            font-size: 1rem;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            transition: all 0.3s ease;
            z-index: 1000;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .music-control:hover {
            background: rgba(255, 255, 255, 1);
            transform: scale(1.05);
        }

        .music-control.playing {
            background: rgba(255, 215, 0, 0.9);
            color: white;
        }
        .romantic-glow {
            position: absolute;
            width: 300px;
            height: 300px;
            background: radial-gradient(circle, rgba(255, 105, 180, 0.2) 0%, rgba(255, 182, 193, 0.1) 50%, transparent 70%);
            border-radius: 50%;
            animation: romanticPulse 4s ease-in-out infinite;
            pointer-events: none;
        }

        @keyframes romanticPulse {
            0%, 100% { transform: scale(0.8); opacity: 0.3; }
            50% { transform: scale(1.3); opacity: 0.6; }
        }
    </style>
</head>
<body>
    <button class="music-control" onclick="toggleMusic()" id="musicBtn">
        🎵 Reproducir música
    </button>

    <audio id="backgroundMusic" loop preload="auto">
        <source src="flores-amarillas.mp3" type="audio/mpeg">
        <source src="flores-amarillas.ogg" type="audio/ogg">  
        Tu navegador no soporta audio HTML5.
    </audio>

    <div class="petals" id="petals"></div>
    
    <div class="container">
        <div class="glow" style="top: 50%; left: 50%; transform: translate(-50%, -50%);"></div>
        <div class="romantic-glow" style="top: 30%; left: 20%; transform: translate(-50%, -50%);"></div>
        <div class="romantic-glow" style="top: 70%; left: 80%; transform: translate(-50%, -50%); animation-delay: 2s;"></div>
        <h1 class="main-text">Feliz 21 de Septiembre</h1>
        <h2 class="subtitle">Ten tus flores amarillas<span class="heart">❤️</span></h2>
    </div>

    <script>
        // Crear flores flotantes
        function createFlower() {
            const flower = document.createElement('div');
            flower.className = 'flower';
            flower.innerHTML = '🌻';
            flower.style.left = Math.random() * 100 + '%';
            flower.style.top = Math.random() * 100 + '%';
            flower.style.animationDelay = Math.random() * 4 + 's';
            document.body.appendChild(flower);
            
            // Eliminar la flor después de un tiempo para evitar acumulación
            setTimeout(() => {
                if (flower.parentNode) {
                    flower.parentNode.removeChild(flower);
                }
            }, 10000);
        }

        // Crear flores de fondo
        function createBackgroundFlower() {
            const bgFlower = document.createElement('div');
            bgFlower.className = 'background-flower';
            bgFlower.innerHTML = '🌼';
            bgFlower.style.left = Math.random() * 100 + '%';
            bgFlower.style.top = Math.random() * 100 + '%';
            bgFlower.style.animationDelay = Math.random() * 8 + 's';
            document.body.appendChild(bgFlower);
            
            setTimeout(() => {
                if (bgFlower.parentNode) {
                    bgFlower.parentNode.removeChild(bgFlower);
                }
            }, 15000);
        }

        // Crear pétalos cayendo (incluyendo corazones)
        function createPetal() {
            const petal = document.createElement('div');
            
            // Alternar entre pétalos y corazones
            if (Math.random() > 0.7) {
                petal.className = 'heart-petal';
                petal.innerHTML = '💕';
            } else {
                petal.className = 'petal';
                // Diferentes formas de pétalos
                const shapes = ['50% 0', '0 50%', '50% 50%'];
                petal.style.borderRadius = shapes[Math.floor(Math.random() * shapes.length)];
            }
            
            petal.style.left = Math.random() * 100 + '%';
            petal.style.animationDuration = (Math.random() * 5 + 5) + 's';
            petal.style.animationDelay = Math.random() * 2 + 's';
            
            document.getElementById('petals').appendChild(petal);
            
            setTimeout(() => {
                if (petal.parentNode) {
                    petal.parentNode.removeChild(petal);
                }
            }, 10000);
        }

        // Control de música con archivo local
        let isPlaying = false;
        const music = document.getElementById('backgroundMusic');
        const musicBtn = document.getElementById('musicBtn');

        function toggleMusic() {
            if (isPlaying) {
                music.pause();
                musicBtn.innerHTML = '🎵 Reproducir música';
                musicBtn.classList.remove('playing');
                isPlaying = false;
            } else {
                // Intentar reproducir el audio desde archivo local
                music.play().then(() => {
                    musicBtn.innerHTML = '🎵 Pausar música';
                    musicBtn.classList.add('playing');
                    isPlaying = true;
                }).catch(error => {
                    console.log('Error al cargar el archivo de audio:', error);
                    // Fallback: melodía instrumental
                    startInstrumentalMusic();
                    musicBtn.innerHTML = '🎵 Pausar música';
                    musicBtn.classList.add('playing');
                    isPlaying = true;
                    
                    // Mostrar mensaje informativo
                    showAudioMessage();
                });
            }
        }

        function showAudioMessage() {
            // Crear mensaje temporal
            const message = document.createElement('div');
            message.style.cssText = `
                position: fixed;
                top: 80px;
                right: 20px;
                background: rgba(255, 215, 0, 0.9);
                color: white;
                padding: 15px 20px;
                border-radius: 10px;
                font-size: 14px;
                max-width: 300px;
                z-index: 1001;
                box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            `;
            message.innerHTML = `
                <strong>💡 Para escuchar "Flores Amarillas":</strong><br>
                1. Descarga la canción en formato MP3<br>
                2. Renómbrala como "flores-amarillas.mp3"<br>
                3. Colócala en la misma carpeta que este archivo HTML
            `;
            
            document.body.appendChild(message);
            
            // Remover mensaje después de 8 segundos
            setTimeout(() => {
                if (message.parentNode) {
                    message.parentNode.removeChild(message);
                }
            }, 8000);
        }

        // Función de respaldo con melodía instrumental
        function startInstrumentalMusic() {
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                playRomanticMelody(audioContext);
            } catch (error) {
                console.log('Audio no disponible');
            }
        }

        function playRomanticMelody(audioContext) {
            if (!isPlaying) return;

            // Melodía alegre y romántica (inspirada en el estilo de Floricienta)
            const notes = [
                330, 370, 415, 370, 330, 294, 330, // Mi Fa# Sol# Fa# Mi Re Mi
                370, 415, 466, 415, 370, 330, 370, // Fa# Sol# La# Sol# Fa# Mi Fa#
                415, 466, 523, 466, 415, 370, 415, // Sol# La# Do La# Sol# Fa# Sol#
                330, 370, 330, 294, 330, 294, 262  // Mi Fa# Mi Re Mi Re Do
            ];

            let noteIndex = 0;
            const duration = 0.3;

            function playNote() {
                if (!isPlaying || noteIndex >= notes.length) {
                    if (isPlaying) {
                        setTimeout(() => {
                            noteIndex = 0;
                            if (isPlaying) playNote();
                        }, 1000);
                    }
                    return;
                }

                const oscillator = audioContext.createOscillator();
                const gainNode = audioContext.createGain();
                
                oscillator.connect(gainNode);
                gainNode.connect(audioContext.destination);
                
                oscillator.frequency.setValueAtTime(notes[noteIndex], audioContext.currentTime);
                oscillator.type = 'triangle'; // Sonido más suave
                
                gainNode.gain.setValueAtTime(0, audioContext.currentTime);
                gainNode.gain.linearRampToValueAtTime(0.15, audioContext.currentTime + 0.05);
                gainNode.gain.linearRampToValueAtTime(0, audioContext.currentTime + duration - 0.05);
                
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + duration);

                noteIndex++;
                setTimeout(playNote, duration * 800); // Tempo alegre
            }

            playNote();
        }

        // Configurar volumen del audio
        music.volume = 0.7;

        // Inicializar flores existentes
        for (let i = 0; i < 15; i++) {
            setTimeout(createFlower, i * 500);
        }

        for (let i = 0; i < 8; i++) {
            setTimeout(createBackgroundFlower, i * 1000);
        }

        // Crear flores y pétalos continuamente
        setInterval(createFlower, 2000);
        setInterval(createBackgroundFlower, 4000);
        setInterval(createPetal, 300);

        // Efecto de cursor con flores más grandes
        let mouseFlowers = [];
        document.addEventListener('mousemove', function(e) {
            if (mouseFlowers.length < 3) {
                const mouseFlower = document.createElement('div');
                mouseFlower.innerHTML = '🌻';
                mouseFlower.style.position = 'fixed';
                mouseFlower.style.left = e.clientX + 'px';
                mouseFlower.style.top = e.clientY + 'px';
                mouseFlower.style.fontSize = '2rem';
                mouseFlower.style.pointerEvents = 'none';
                mouseFlower.style.zIndex = '1000';
                mouseFlower.style.animation = 'float 2s ease-out forwards';
                mouseFlower.style.filter = 'drop-shadow(0 0 10px rgba(255, 215, 0, 0.8))';
                
                document.body.appendChild(mouseFlower);
                mouseFlowers.push(mouseFlower);
                
                setTimeout(() => {
                    if (mouseFlower.parentNode) {
                        mouseFlower.parentNode.removeChild(mouseFlower);
                    }
                    mouseFlowers = mouseFlowers.filter(f => f !== mouseFlower);
                }, 2000);
            }
        });

        // Efecto de click con explosión de flores más grandes
        document.addEventListener('click', function(e) {
            for (let i = 0; i < 10; i++) {
                const clickFlower = document.createElement('div');
                clickFlower.innerHTML = i % 3 === 0 ? '💖' : '🌻';
                clickFlower.style.position = 'fixed';
                clickFlower.style.left = e.clientX + 'px';
                clickFlower.style.top = e.clientY + 'px';
                clickFlower.style.fontSize = '2.5rem';
                clickFlower.style.pointerEvents = 'none';
                clickFlower.style.zIndex = '1000';
                clickFlower.style.filter = 'drop-shadow(0 0 15px rgba(255, 215, 0, 0.8))';
                
                const angle = (i * 36) * Math.PI / 180;
                const distance = 120;
                const endX = e.clientX + Math.cos(angle) * distance;
                const endY = e.clientY + Math.sin(angle) * distance;
                
                clickFlower.animate([
                    { transform: 'translate(-50%, -50%) scale(0) rotate(0deg)', opacity: 1 },
                    { transform: `translate(${endX - e.clientX}px, ${endY - e.clientY}px) scale(1) rotate(360deg)`, opacity: 0 }
                ], {
                    duration: 1500,
                    easing: 'ease-out'
                });
                
                document.body.appendChild(clickFlower);
                
                setTimeout(() => {
                    if (clickFlower.parentNode) {
                        clickFlower.parentNode.removeChild(clickFlower);
                    }
                }, 1500);
            }
        });
    </script>
</body>
</html>
