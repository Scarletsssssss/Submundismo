<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Submundismo • Manual do Submundo</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Creepster&family=Press+Start+2P&display=swap" rel="stylesheet">
    <style>
        body {
            background: linear-gradient(180deg, #0a0a0a, #1a0033);
            color: #ff00ff;
            font-family: 'Press Start 2P', system-ui;
        }
        .glitch {
            animation: glitch 1s infinite;
        }
        @keyframes glitch {
            0% { text-shadow: 2px 0 #00ffff, -2px 0 #ff00ff; }
            50% { text-shadow: -2px 0 #00ffff, 2px 0 #ff00ff; }
            100% { text-shadow: 2px 0 #00ffff, -2px 0 #ff00ff; }
        }
        .card {
            transition: all 0.3s;
        }
        .card:hover {
            transform: translateY(-10px) scale(1.05);
            box-shadow: 0 0 30px #ff00ff;
        }
        .scanline {
            position: relative;
        }
        .scanline::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(transparent, rgba(255,0,255,0.1), transparent);
            animation: scan 4s linear infinite;
            pointer-events: none;
        }
        @keyframes scan {
            0% { transform: translateY(-100%); }
            100% { transform: translateY(300%); }
        }

        /* Modal Lightbox */
        #imageModal {
            display: none;
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.95);
            z-index: 1000;
            align-items: center;
            justify-content: center;
        }
        #modalImage {
            max-width: 90%;
            max-height: 90vh;
            border: 4px solid #ff00ff;
            box-shadow: 0 0 40px #ff00ff;
        }
        .close-btn {
            position: absolute;
            top: 20px;
            right: 30px;
            font-size: 40px;
            color: #ff00ff;
            cursor: pointer;
            transition: transform 0.2s;
        }
        .close-btn:hover {
            transform: scale(1.2);
        }
    </style>
</head>
<body class="min-h-screen text-pink-400">

    <!-- NAV -->
    <nav class="bg-black border-b-4 border-pink-600 sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 bg-pink-600 rounded-full flex items-center justify-center text-2xl">🌎</div>
                <h1 class="text-3xl font-bold glitch">SUBMUNDISMO</h1>
            </div>
            <div class="flex gap-8 text-sm">
                <a href="#deuses" class="hover:text-white transition">DEUSES</a>
                <a href="#messias" class="hover:text-white transition">MESSIAS</a>
                <a href="#apostolos" class="hover:text-white transition">APÓSTOLOS</a>
                <a href="#mandamentos" class="hover:text-white transition">MANDAMENTOS</a>
                <a href="#manual" class="hover:text-white transition">MANUAL SAGRADO</a>
            </div>
        </div>
    </nav>

    <!-- HERO -->
    <header class="scanline relative h-screen flex items-center justify-center text-center overflow-hidden">
        <div class="absolute inset-0 bg-[radial-gradient(circle,#ff00ff22_0%,transparent_70%)]"></div>
        <div class="relative z-10 px-6">
            <h1 class="text-8xl font-bold mb-4 glitch">SUBMUNDISMO</h1>
            <p class="text-3xl text-pink-300 mb-8">A RELIGIÃO DO CAOS, MEMES E SUBMUNDO GAÚCHO</p>
            <p class="max-w-2xl mx-auto text-lg mb-12 text-pink-200">
                "Aqui não tem salvação. Tem tutorial, tem baitaca e tem gol de placa."
            </p>
            <a href="#manual" class="inline-block bg-pink-600 hover:bg-pink-500 text-white px-12 py-6 text-xl border-4 border-white transition">
                LER O MANUAL SAGRADO
            </a>
        </div>
    </header>

    <!-- DEUSES -->
    <section id="deuses" class="py-20">
        <div class="max-w-7xl mx-auto px-6">
            <h2 class="text-6xl font-bold text-center mb-16 border-b-4 border-pink-600 inline-block pb-2">🏛️ OS DEUSES</h2>
            
            <div class="grid md:grid-cols-2 gap-12">
                <div class="card bg-zinc-900 border-4 border-pink-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://tse2.mm.bing.net/th/id/OIP.Rv_sdaQ7CKyDvsqYDeiSzwHaHa?r=0&rs=1&pid=ImgDetMain&o=7&rm=3" 
                         class="w-full h-80 object-contain mx-auto mb-6 rounded-lg border-4 border-pink-400 cursor-pointer">
                    <h3 class="text-4xl mb-3">Sonic Feio</h3>
                    <p class="text-pink-300">Deus do Caos e da Velocidade Descontrolada.</p>
                </div>

                <div class="card bg-zinc-900 border-4 border-pink-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://th.bing.com/th/id/OIP.9tvp7TXJrR68w06t0RZwsQHaJQ?w=131&h=180&c=7&r=0&o=7&pid=1.7&rm=3" 
                         class="w-full h-80 object-contain mx-auto mb-6 rounded-lg border-4 border-pink-400 cursor-pointer">
                    <h3 class="text-4xl mb-3">Baitaca</h3>
                    <p class="text-pink-300">Deus da Música Gaúcha e da Tradição do Pampa.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- MESSIAS -->
    <section id="messias" class="py-20 bg-black/80">
        <div class="max-w-7xl mx-auto px-6">
            <h2 class="text-6xl font-bold text-center mb-16 border-b-4 border-yellow-400 inline-block pb-2 text-yellow-400">⭐ O MESSIAS</h2>
            <div class="max-w-2xl mx-auto">
                <div class="card bg-gradient-to-br from-yellow-900 to-amber-950 border-4 border-yellow-400 p-8 rounded-2xl text-center">
                    <img onclick="openModal(this)" src="https://th.bing.com/th/id/OIP.5689wNGu__vw7JKRroFZ-wHaEK?w=326&h=183&c=7&r=0&o=7&pid=1.7&rm=3" 
                         class="w-full h-96 object-cover mx-auto mb-8 rounded-xl border-4 border-yellow-300 cursor-pointer">
                    <h3 class="text-5xl mb-4">Iberé</h3>
                    <p class="text-yellow-300 text-xl">O Messias do Submundo.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- APÓSTOLOS -->
    <section id="apostolos" class="py-20">
        <div class="max-w-7xl mx-auto px-6">
            <h2 class="text-6xl font-bold text-center mb-16 border-b-4 border-cyan-400 inline-block pb-2 text-cyan-400">✝️ APÓSTOLOS</h2>
            
            <div class="grid md:grid-cols-3 gap-10">
                <!-- Todos os apóstolos com onclick -->
                <div class="card bg-zinc-900 border-4 border-cyan-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://th.bing.com/th/id/OIP.F8PjHNKpvVucmGHc0bNXjgHaEK?w=298&h=180&c=7&r=0&o=7&pid=1.7&rm=" class="w-full aspect-video object-cover mb-6 rounded-lg cursor-pointer">
                    <h3 class="text-3xl">Douglassola</h3>
                </div>
                <div class="card bg-zinc-900 border-4 border-cyan-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://tse3.mm.bing.net/th/id/OIP.yP5d18j8Yrk2uhorjXWfPQHaKe?r=0&rs=1&pid=ImgDetMain&o=7&rm=3" class="w-full aspect-video object-cover mb-6 rounded-lg cursor-pointer">
                    <h3 class="text-3xl">Hatsune Miku</h3>
                </div>
                <div class="card bg-zinc-900 border-4 border-cyan-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://i.metroimg.com/jqwrvcb9dFHfpCP18_6hyo1nV1NJyyMeeAa8jEhass0/w:900/q:85/f:webp/plain/https://images.metroimg.com/2025/11/27181941/Cristiano-Ronaldo-34.jpg" class="w-full aspect-video object-cover mb-6 rounded-lg cursor-pointer">
                    <h3 class="text-3xl">CR7</h3>
                </div>
                <div class="card bg-zinc-900 border-4 border-cyan-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://static.wikia.nocookie.net/villains/images/c/c9/Roland_(Library_of_Ruina).jpg/revision/latest?cb=20230320120245" class="w-full aspect-video object-cover mb-6 rounded-lg cursor-pointer">
                    <h3 class="text-3xl">Roland</h3>
                </div>
                <div class="card bg-zinc-900 border-4 border-cyan-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://i.pinimg.com/736x/58/07/ce/5807ce91ab755a89cac16b528a7292f5.jpg" class="w-full aspect-video object-cover mb-6 rounded-lg cursor-pointer">
                    <h3 class="text-3xl">Dante</h3>
                </div>
                <div class="card bg-zinc-900 border-4 border-cyan-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://th.bing.com/th/id/OIP.OnS39KMFmoJcMnzFjqJmlQAAAA?w=167&h=180&c=7&r=0&o=7&pid=1.7&rm=3" class="w-full aspect-video object-cover mb-6 rounded-lg cursor-pointer">
                    <h3 class="text-3xl">Punishing Bird</h3>
                </div>
                <div class="card bg-zinc-900 border-4 border-cyan-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://tse3.mm.bing.net/th/id/OIP.poSZUnZqrIdiIoBtuCz_rgAAAA?r=0&rs=1&pid=ImgDetMain&o=7&rm=3" class="w-full aspect-video object-cover mb-6 rounded-lg cursor-pointer">
                    <h3 class="text-3xl">Steve</h3>
                </div>
                <div class="card bg-zinc-900 border-4 border-cyan-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://th.bing.com/th/id/OIP.vPaGYmPHbmEEEoKfQ5gFrQHaFj?w=233&h=180&c=7&r=0&o=7&pid=1.7&rm=3" class="w-full aspect-video object-cover mb-6 rounded-lg cursor-pointer">
                    <h3 class="text-3xl">Mario & Luigi</h3>
                </div>
                <div class="card bg-zinc-900 border-4 border-cyan-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://tse1.mm.bing.net/th/id/OIP.6dP8RMQYRLcMaDBzLZxJRgHaEi?r=0&rs=1&pid=ImgDetMain&o=7&rm=3" class="w-full aspect-video object-cover mb-6 rounded-lg cursor-pointer">
                    <h3 class="text-3xl">Thukuna</h3>
                </div>
                <div class="card bg-zinc-900 border-4 border-cyan-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://media1.tenor.com/m/O5a1zkUB_C4AAAAC/nah-id-swim.gif" class="w-full aspect-video object-cover mb-6 rounded-lg cursor-pointer">
                    <h3 class="text-3xl">Satoru Peixe</h3>
                </div>
                <div class="card bg-zinc-900 border-4 border-cyan-500 p-6 rounded-xl">
                    <img onclick="openModal(this)" src="https://tse1.mm.bing.net/th/id/OIP.GGa-TuEU-d9GdwmoxIS6mAHaG3?r=0&rs=1&pid=ImgDetMain&o=7&rm=3" class="w-full aspect-video object-cover mb-6 rounded-lg cursor-pointer">
                    <h3 class="text-3xl">Marshall</h3>
                </div>
            </div>
        </div>
    </section>

    <!-- Outras seções (Mandamentos e Manual) permanecem iguais -->
    <!-- ... (mantive as seções de Mandamentos e Manual iguais ao anterior) ... -->

    <!-- MODAL -->
    <div id="imageModal">
        <span onclick="closeModal()" class="close-btn">×</span>
        <img id="modalImage" src="" alt="Imagem ampliada">
    </div>

    <script>
        function openModal(img) {
            const modal = document.getElementById('imageModal');
            const modalImg = document.getElementById('modalImage');
            modalImg.src = img.src;
            modal.style.display = 'flex';
        }

        function closeModal() {
            const modal = document.getElementById('imageModal');
            modal.style.display = 'none';
        }

        // Fechar ao clicar fora da imagem
        document.getElementById('imageModal').addEventListener('click', function(e) {
            if (e.target.id === 'imageModal') {
                closeModal();
            }
        });
    </script>

    <footer class="bg-black py-12 text-center border-t-4 border-pink-600">
        <p>© 2026 Igreja do Submundismo • Todos os direitos reservados ao Caos Gaúcho</p>
    </footer>
</body>
</html>
