# JUUEGO-MULAN
<!DOCTYPE html>
<html lang="es" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Serpientes y Escaleras – Dinámica para el Stream</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #09090b;
            background-image:
                radial-gradient(at 0% 0%, rgba(124, 58, 237, 0.22) 0px, transparent 50%),
                radial-gradient(at 100% 0%, rgba(236, 72, 153, 0.17) 0px, transparent 50%),
                radial-gradient(at 100% 100%, rgba(16, 185, 129, 0.13) 0px, transparent 50%);
            color: #f8fafc;
            overflow-x: hidden;
        }
        .font-display {
            font-family: 'Fredoka', sans-serif;
        }
        .glass-panel {
            background: rgba(24, 24, 27, 0.84);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            box-shadow: 0 12px 32px -12px rgba(0, 0, 0, 0.78);
        }

        .dice-scene {
            width: 78px;
            height: 78px;
            perspective: 440px;
        }
        .dice-cube {
            width: 100%;
            height: 100%;
            position: relative;
            transform-style: preserve-3d;
            transition: transform 0.72s cubic-bezier(0.2, 0.9, 0.3, 1.12);
        }
        .dice-cube.rolling {
            animation: diceSpin 0.4s infinite linear;
        }
        @keyframes diceSpin {
            0% { transform: rotateX(0deg) rotateY(0deg) rotateZ(0deg); }
            100% { transform: rotateX(360deg) rotateY(720deg) rotateZ(360deg); }
        }
        .dice-face {
            position: absolute;
            width: 78px;
            height: 78px;
            background: linear-gradient(145deg, #ffffff, #e2e8f0);
            border: 2px solid #cbd5e1;
            border-radius: 16px;
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-template-rows: repeat(3, 1fr);
            padding: 10px;
            box-shadow: inset 0 0 12px rgba(0, 0, 0, 0.16);
        }
        .pip {
            width: 13px;
            height: 13px;
            background: #1e1b4b;
            border-radius: 50%;
            align-self: center;
            justify-self: center;
            box-shadow: inset 0 2px 3px rgba(0, 0, 0, 0.5);
        }
        .pip.red {
            background: #e11d48;
            width: 16px;
            height: 16px;
        }
        .face-1 { transform: rotateY(0deg) translateZ(39px); }
        .face-2 { transform: rotateY(90deg) translateZ(39px); }
        .face-3 { transform: rotateY(180deg) translateZ(39px); }
        .face-4 { transform: rotateY(-90deg) translateZ(39px); }
        .face-5 { transform: rotateX(90deg) translateZ(39px); }
        .face-6 { transform: rotateX(-90deg) translateZ(39px); }

        .player-token {
            transition: left 0.42s cubic-bezier(0.34, 1.56, 0.64, 1), top 0.42s cubic-bezier(0.34, 1.56, 0.64, 1);
            filter: drop-shadow(0 4px 6px rgba(0, 0, 0, 0.85));
        }
        .token-active-ring {
            animation: pulseRing 1.5s infinite;
        }
        @keyframes pulseRing {
            0% { transform: scale(1); opacity: 0.85; }
            100% { transform: scale(1.75); opacity: 0; }
        }
        @keyframes modalPop {
            0% { transform: scale(0.86) translateY(14px); opacity: 0; }
            100% { transform: scale(1) translateY(0); opacity: 1; }
        }
        .animate-pop {
            animation: modalPop 0.26s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(24, 24, 27, 0.5);
            border-radius: 999px;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(139, 92, 246, 0.45);
            border-radius: 999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(139, 92, 246, 0.75);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- ENCABEZADO PRINCIPAL -->
    <header class="glass-panel sticky top-0 z-40 border-b border-white/10 px-3 sm:px-6 py-3">
        <div class="max-w-[1640px] mx-auto flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3 min-w-0">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-purple-600 via-pink-600 to-amber-500 flex items-center justify-center text-xl shadow-lg shadow-purple-600/30 shrink-0">
                    🐍
                </div>
                <div class="min-w-0">
                    <div class="flex items-center gap-2 flex-wrap">
                        <h1 class="font-display text-base sm:text-xl font-bold tracking-tight bg-gradient-to-r from-white via-purple-200 to-amber-200 bg-clip-text text-transparent truncate">
                            Serpientes y Escaleras – Dinámica para el Stream
                        </h1>
                        <span id="roleBadge" class="px-2.5 py-0.5 rounded-full text-[10px] sm:text-xs font-extrabold tracking-wide uppercase"></span>
                    </div>
                    <p id="headerStatusLine" class="text-[11px] text-purple-300/85 font-medium flex items-center gap-2 flex-wrap"></p>
                </div>
            </div>

            <div id="streamerControlsBar" class="hidden flex-wrap items-center gap-2">
                <button type="button" onclick="openAddPlayerModal()"
                    class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-purple-600 to-pink-600 hover:brightness-110 text-white text-xs sm:text-sm font-bold shadow-lg shadow-purple-600/25 transition flex items-center gap-1.5 cursor-pointer">
                    <i class="fa-solid fa-user-plus"></i>
                    <span>+ Agregar Jugador</span>
                </button>

                <button type="button" onclick="openRestartModal()"
                    class="px-3.5 py-2 rounded-xl bg-rose-600/20 hover:bg-rose-600/35 border border-rose-500/45 text-rose-200 text-xs sm:text-sm font-bold transition flex items-center gap-1.5 cursor-pointer">
                    <i class="fa-solid fa-rotate-left"></i>
                    <span>Reiniciar Partida</span>
                </button>

                <button type="button" onclick="openShareSpectatorModal()"
                    class="px-3.5 py-2 rounded-xl bg-sky-500/20 hover:bg-sky-500/35 border border-sky-400/50 text-sky-200 text-xs sm:text-sm font-bold transition flex items-center gap-1.5 cursor-pointer">
                    <i class="fa-solid fa-share-nodes"></i>
                    <span>Compartir Espectador</span>
                </button>

                <button type="button" onclick="openSpecialListModal()"
                    class="px-3 py-2 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/40 text-amber-300 text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 cursor-pointer">
                    <i class="fa-solid fa-gift"></i>
                    <span class="hidden sm:inline">Dinámicas</span>
                </button>

                <button type="button" onclick="toggleToolsDrawer()"
                    class="px-3 py-2 rounded-xl bg-zinc-800/90 hover:bg-zinc-700 border border-white/10 text-zinc-200 text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 cursor-pointer">
                    <i class="fa-solid fa-sliders"></i>
                    <span class="hidden md:inline">JSON / Turnos</span>
                </button>

                <button type="button" onclick="lockStreamerSession()"
                    class="px-3 py-2 rounded-xl bg-zinc-800/80 hover:bg-zinc-700 border border-white/10 text-amber-300 text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 cursor-pointer"
                    title="Bloquear panel de streamer">
                    <i class="fa-solid fa-lock"></i>
                    <span class="hidden xl:inline">Bloquear</span>
                </button>

                <button type="button" onclick="toggleSound()"
                    class="p-2 rounded-xl bg-zinc-800/80 hover:bg-zinc-700 border border-white/10 text-zinc-200 transition cursor-pointer"
                    title="Activar/Silenciar Sonido">
                    <i id="soundIconStreamer" class="fa-solid fa-volume-high text-emerald-400"></i>
                </button>
            </div>

            <div id="spectatorControlsBar" class="flex flex-wrap items-center gap-2">
                <button type="button" onclick="openSpecialListModal()"
                    class="px-3 py-2 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/40 text-amber-300 text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 cursor-pointer">
                    <i class="fa-solid fa-gift"></i>
                    <span>Dinámicas</span>
                </button>

                <button type="button" id="unlockStreamerBtn" onclick="openStreamerPinModal()"
                    class="px-3 py-2 rounded-xl bg-purple-600/25 hover:bg-purple-600/40 border border-purple-500/45 text-purple-200 text-xs sm:text-sm font-bold transition flex items-center gap-1.5 cursor-pointer">
                    <i class="fa-solid fa-key"></i>
                    <span>Acceso Streamer</span>
                </button>

                <button type="button" onclick="toggleSound()"
                    class="p-2 rounded-xl bg-zinc-800/80 hover:bg-zinc-700 border border-white/10 text-zinc-200 transition cursor-pointer"
                    title="Activar/Silenciar Sonido">
                    <i id="soundIconSpectator" class="fa-solid fa-volume-high text-emerald-400"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- CONTENIDO PRINCIPAL -->
    <main class="flex-1 max-w-[1640px] w-full mx-auto p-3 sm:p-4 lg:p-5 gap-4 lg:gap-5 flex flex-col lg:flex-row items-start">

        <!-- TABLERO 10x10 -->
        <section class="w-full lg:w-[63%] xl:w-[65%] flex flex-col items-center">
            <div class="glass-panel w-full rounded-2xl sm:rounded-3xl p-2 sm:p-3.5 border border-purple-500/25 relative">
                <div id="boardWrapper" class="relative w-full aspect-square max-w-[780px] mx-auto rounded-xl sm:rounded-2xl overflow-hidden border-2 border-purple-500/40 bg-zinc-950 select-none">
                    <div id="boardGrid" class="w-full h-full grid grid-cols-10 grid-rows-10"></div>

                    <svg id="boardOverlaySvg" viewBox="0 0 1000 1000" class="absolute inset-0 w-full h-full pointer-events-none z-10" preserveAspectRatio="none">
                        <defs>
                            <filter id="boardShadow" x="-20%" y="-20%" width="140%" height="140%">
                                <feDropShadow dx="0" dy="4" stdDeviation="4" flood-color="#000000" flood-opacity="0.78"/>
                            </filter>
                            <linearGradient id="ladderGradient" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" stop-color="#fde047"/>
                                <stop offset="50%" stop-color="#f59e0b"/>
                                <stop offset="100%" stop-color="#d97706"/>
                            </linearGradient>
                        </defs>
                        <g id="laddersLayer" filter="url(#boardShadow)"></g>
                        <g id="snakesLayer" filter="url(#boardShadow)"></g>
                    </svg>

                    <div id="tokensLayer" class="absolute inset-0 w-full h-full pointer-events-none z-20"></div>
                </div>

                <div class="mt-3 px-2 flex flex-wrap items-center justify-between gap-2 text-[11px] text-zinc-400">
                    <div class="flex flex-wrap items-center gap-3">
                        <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-sm bg-amber-400 inline-block"></span> Escaleras (Suben)</span>
                        <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-sm bg-rose-500 inline-block"></span> Serpientes (Bajan)</span>
                        <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-pink-500 inline-block"></span> Casilla con Reto</span>
                    </div>
                    <span class="font-semibold text-amber-300/90">1 abajo izq. → 100 arriba izq.</span>
                </div>
            </div>
        </section>

        <!-- COLUMNA DERECHA -->
        <aside class="w-full lg:w-[37%] xl:w-[35%] flex flex-col gap-4">

            <div class="glass-panel rounded-2xl p-4 sm:p-5 border border-purple-500/30">
                <div class="flex items-center justify-between gap-4">
                    <div class="flex-1 min-w-0">
                        <span class="text-[11px] font-bold uppercase tracking-wider text-purple-400 block mb-1">Turno en Juego</span>
                        <div id="currentTurnDisplay" class="flex items-center gap-2.5">
                            <span class="text-2xl">🎲</span>
                            <span class="font-display text-xl font-bold text-white truncate">Esperando partida</span>
                        </div>
                        <p id="turnDescription" class="text-xs text-zinc-400 mt-1"></p>
                    </div>

                    <div class="dice-scene shrink-0">
                        <div id="diceCube" class="dice-cube">
                            <div class="dice-face face-1">
                                <div></div><div></div><div></div>
                                <div></div><div class="pip red"></div><div></div>
                                <div></div><div></div><div></div>
                            </div>
                            <div class="dice-face face-2">
                                <div class="pip"></div><div></div><div></div>
                                <div></div><div></div><div></div>
                                <div></div><div></div><div class="pip"></div>
                            </div>
                            <div class="dice-face face-3">
                                <div class="pip"></div><div></div><div></div>
                                <div></div><div class="pip"></div><div></div>
                                <div></div><div></div><div class="pip"></div>
                            </div>
                            <div class="dice-face face-4">
                                <div class="pip"></div><div></div><div class="pip"></div>
                                <div></div><div></div><div></div>
                                <div class="pip"></div><div></div><div class="pip"></div>
                            </div>
                            <div class="dice-face face-5">
                                <div class="pip"></div><div></div><div class="pip"></div>
                                <div></div><div class="pip"></div><div></div>
                                <div class="pip"></div><div></div><div class="pip"></div>
                            </div>
                            <div class="dice-face face-6">
                                <div class="pip"></div><div></div><div class="pip"></div>
                                <div></div><div></div><div class="pip"></div>
                                <div></div><div></div><div class="pip"></div>
                            </div>
                        </div>
                    </div>
                </div>

                <div id="rollDiceContainer" class="hidden mt-4">
                    <button type="button" id="rollDiceBtn" onclick="rollDiceForActivePlayer()" disabled
                        class="w-full py-3.5 px-5 rounded-xl bg-gradient-to-r from-emerald-400 via-teal-400 to-cyan-400 disabled:from-zinc-800 disabled:to-zinc-800 disabled:text-zinc-500 hover:brightness-110 active:scale-[0.98] text-zinc-950 font-display font-bold text-lg shadow-lg shadow-emerald-500/20 disabled:shadow-none transition flex items-center justify-center gap-2 cursor-pointer disabled:cursor-not-allowed">
                        <i class="fa-solid fa-dice text-xl"></i>
                        <span id="rollDiceLabel">AGREGA UN JUGADOR</span>
                    </button>
                </div>

                <div id="spectatorBanner" class="mt-4 p-2.5 rounded-xl bg-sky-950/50 border border-sky-500/30 text-center text-xs text-sky-200 flex items-center justify-center gap-2">
                    <i class="fa-solid fa-eye text-sky-400"></i>
                    <span>Modo espectador en vivo • Solo lectura</span>
                </div>
            </div>

            <div id="toolsDrawer" class="hidden glass-panel rounded-2xl p-4 border border-amber-500/40 bg-amber-950/15 space-y-3">
                <div class="flex items-center justify-between border-b border-white/10 pb-2">
                    <h3 class="font-display font-bold text-amber-300 text-sm flex items-center gap-2">
                        <i class="fa-solid fa-sliders"></i> Respaldo JSON y Turnos
                    </h3>
                    <button type="button" onclick="toggleToolsDrawer()" class="text-zinc-400 hover:text-white text-xs cursor-pointer">
                        <i class="fa-solid fa-xmark"></i>
                    </button>
                </div>

                <div class="grid grid-cols-2 gap-2">
                    <button type="button" onclick="passTurnToNext()"
                        class="p-2.5 rounded-xl bg-purple-600/25 hover:bg-purple-600/40 border border-purple-500/40 text-purple-200 text-xs font-semibold flex items-center justify-center gap-1.5 transition cursor-pointer">
                        <i class="fa-solid fa-forward-step"></i> Siguiente Turno
                    </button>
                    <button type="button" onclick="openRestartModal()"
                        class="p-2.5 rounded-xl bg-rose-600/20 hover:bg-rose-600/35 border border-rose-500/40 text-rose-200 text-xs font-semibold flex items-center justify-center gap-1.5 transition cursor-pointer">
                        <i class="fa-solid fa-rotate-left"></i> Reiniciar Partida
                    </button>
                    <button type="button" onclick="exportBackupJSON()"
                        class="p-2.5 rounded-xl bg-sky-600/25 hover:bg-sky-600/40 border border-sky-500/40 text-sky-200 text-xs font-semibold flex items-center justify-center gap-1.5 transition cursor-pointer">
                        <i class="fa-solid fa-download"></i> Exportar JSON
                    </button>
                    <label class="p-2.5 rounded-xl bg-emerald-600/25 hover:bg-emerald-600/40 border border-emerald-500/40 text-emerald-200 text-xs font-semibold flex items-center justify-center gap-1.5 transition cursor-pointer">
                        <i class="fa-solid fa-upload"></i> Importar JSON
                        <input type="file" id="importJsonInput" accept=".json,application/json" onchange="importBackupJSON(event)" class="hidden">
                    </label>
                </div>
            </div>

            <div class="glass-panel rounded-2xl p-4 border border-white/10">
                <div class="flex items-center justify-between mb-2.5">
                    <div>
                        <h3 class="font-display font-bold text-sm text-zinc-100 flex items-center gap-2">
                            <i class="fa-solid fa-users text-purple-400"></i>
                            Participantes (<span id="playersCountBadge">0</span>)
                        </h3>
                        <p id="playersHelperText" class="text-[11px] text-zinc-400"></p>
                    </div>
                    <button type="button" id="quickAddPlayerBtn" onclick="openAddPlayerModal()"
                        class="hidden text-xs px-2.5 py-1.5 rounded-lg bg-purple-600/30 hover:bg-purple-600/50 border border-purple-500/40 text-purple-200 font-bold transition cursor-pointer">
                        + Nuevo
                    </button>
                </div>

                <div id="playersListContainer" class="space-y-2 max-h-[280px] overflow-y-auto pr-1"></div>
            </div>

            <div class="glass-panel rounded-2xl p-4 border border-white/10 flex-1 flex flex-col min-h-[170px] max-h-[240px]">
                <h3 class="font-display font-bold text-sm text-zinc-100 flex items-center gap-2 mb-2.5">
                    <i class="fa-solid fa-bolt text-amber-400"></i>
                    Historial en Vivo
                </h3>
                <div id="activityLogContainer" class="space-y-1.5 overflow-y-auto pr-1 text-xs flex-1"></div>
            </div>
        </aside>
    </main>

    <!-- MODALES -->
    <div id="streamerPinModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="animate-pop glass-panel max-w-sm w-full rounded-3xl p-6 border border-purple-500/45 shadow-2xl">
            <div class="flex items-center justify-between border-b border-white/10 pb-3 mb-4">
                <h3 class="font-display text-lg font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-shield-halved text-purple-400"></i> Acceso Oficial Streamer
                </h3>
                <button type="button" onclick="closeStreamerPinModal()" class="w-8 h-8 rounded-full bg-zinc-800 hover:bg-zinc-700 text-zinc-300 flex items-center justify-center cursor-pointer">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <form onsubmit="submitStreamerPin(event)" class="space-y-4">
                <p class="text-xs text-zinc-300 leading-relaxed">
                    Ingresa el PIN de Streamer para controlar el tablero. Si cancelas o cierras esta ventana, entrarás en modo espectador.
                </p>
                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">PIN de Streamer</label>
                    <input type="password" id="streamerPinInput" required autocomplete="off" placeholder="Ingresa el PIN"
                        class="w-full bg-zinc-950 border border-white/15 focus:border-purple-500 rounded-xl px-4 py-2.5 text-sm text-white font-mono outline-none transition">
                    <p id="streamerPinError" class="hidden text-[11px] text-rose-400 mt-1.5 font-medium"></p>
                </div>

                <div class="flex gap-2">
                    <button type="button" onclick="closeStreamerPinModal()" class="flex-1 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-zinc-300 text-xs font-bold transition cursor-pointer">
                        Modo Espectador
                    </button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-gradient-to-r from-purple-600 to-pink-600 hover:brightness-110 text-white font-display font-bold text-sm shadow-lg transition cursor-pointer">
                        Desbloquear
                    </button>
                </div>
            </form>
        </div>
    </div>

    <div id="addPlayerModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="animate-pop glass-panel max-w-md w-full rounded-3xl p-6 border border-purple-500/40 shadow-2xl">
            <div class="flex items-center justify-between border-b border-white/10 pb-3 mb-4">
                <h3 class="font-display text-xl font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-user-plus text-purple-400"></i> Agregar Participante
                </h3>
                <button type="button" onclick="closeAddPlayerModal()" class="w-8 h-8 rounded-full bg-zinc-800 hover:bg-zinc-700 text-zinc-300 flex items-center justify-center cursor-pointer">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <form onsubmit="submitNewPlayer(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">Nombre del Participante</label>
                    <input type="text" id="newPlayerName" required maxlength="24" placeholder="Ej. Vale_Stream, Sofi99..."
                        class="w-full bg-zinc-900/90 border border-white/15 focus:border-purple-500 rounded-xl px-4 py-2.5 text-sm text-white outline-none transition">
                </div>

                <div>
                    <div class="flex items-center justify-between mb-1.5">
                        <label class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Emoji / Avatar</label>
                        <button type="button" onclick="toggleCustomAvatarBox()" class="text-[11px] text-purple-300 hover:text-purple-200 underline cursor-pointer">
                            Subir imagen o URL
                        </button>
                    </div>
                    <div id="avatarGridPicker" class="grid grid-cols-6 gap-2 bg-zinc-900/70 p-2.5 rounded-2xl border border-white/10"></div>

                    <div id="customAvatarBox" class="hidden mt-2.5 p-3 rounded-xl bg-zinc-900 border border-purple-500/30 space-y-2">
                        <input type="file" id="avatarFileInput" accept="image/*" onchange="handleAvatarUpload(event)" class="block w-full text-xs text-zinc-300">
                        <input type="url" id="avatarUrlInput" placeholder="O pega una URL de imagen (https://...)"
                            class="w-full bg-zinc-950 border border-white/10 rounded-lg px-3 py-1.5 text-xs text-white outline-none">
                        <div id="avatarPreviewRow" class="hidden items-center gap-2 pt-1">
                            <img id="avatarPreviewImg" src="" alt="Vista previa" class="w-9 h-9 rounded-full object-cover border border-purple-400">
                            <span class="text-[11px] text-emerald-300">Imagen lista</span>
                            <button type="button" onclick="resetCustomAvatar()" class="text-[11px] text-rose-400 hover:underline ml-auto cursor-pointer">Quitar</button>
                        </div>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">Color de Aura</label>
                    <div id="colorGridPicker" class="grid grid-cols-10 gap-1.5 bg-zinc-900/70 p-2.5 rounded-2xl border border-white/10"></div>
                </div>

                <div class="flex gap-2.5 pt-1">
                    <button type="button" onclick="closeAddPlayerModal()" class="flex-1 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-zinc-300 text-xs font-bold transition cursor-pointer">
                        Cancelar
                    </button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-gradient-to-r from-purple-600 to-pink-600 hover:brightness-110 text-white font-display font-bold text-sm shadow-lg transition cursor-pointer">
                        Entrar en Casilla 1
                    </button>
                </div>
            </form>
        </div>
    </div>

    <div id="restartModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="animate-pop glass-panel max-w-md w-full rounded-3xl p-6 border border-rose-500/40 shadow-2xl">
            <div class="flex items-center justify-between border-b border-white/10 pb-3 mb-4">
                <h3 class="font-display text-xl font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-rotate-left text-rose-400"></i> Reiniciar Partida
                </h3>
                <button type="button" onclick="closeRestartModal()" class="w-8 h-8 rounded-full bg-zinc-800 hover:bg-zinc-700 text-zinc-300 flex items-center justify-center cursor-pointer">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <p class="text-xs text-zinc-300 mb-4 leading-relaxed">
                Elige cómo deseas reiniciar la partida. El cambio se sincronizará en vivo.
            </p>

            <div class="space-y-3">
                <button type="button" onclick="restartKeepPlayers()"
                    class="w-full text-left p-4 rounded-2xl bg-gradient-to-r from-amber-500/20 to-orange-500/15 hover:from-amber-500/30 hover:to-orange-500/25 border border-amber-500/45 transition cursor-pointer">
                    <div class="font-display font-bold text-amber-300 text-sm sm:text-base flex items-center justify-between">
                        <span>Reiniciar a Casilla 1 (Mantener Jugadores)</span>
                        <i class="fa-solid fa-flag-checkered"></i>
                    </div>
                    <p class="text-[11px] text-zinc-300 mt-1">
                        Regresa todas las fichas a la casilla 1, limpia el historial y devuelve el turno al primer jugador.
                    </p>
                </button>

                <button type="button" onclick="restartClearEverything()"
                    class="w-full text-left p-4 rounded-2xl bg-rose-950/45 hover:bg-rose-900/55 border border-rose-500/40 transition cursor-pointer">
                    <div class="font-display font-bold text-rose-300 text-sm sm:text-base flex items-center justify-between">
                        <span>Borrar jugadores y empezar de cero</span>
                        <i class="fa-solid fa-trash-can"></i>
                    </div>
                    <p class="text-[11px] text-zinc-400 mt-1">
                        Elimina todos los jugadores, reinicia el tablero y limpia el historial por completo.
                    </p>
                </button>
            </div>

            <button type="button" onclick="closeRestartModal()" class="w-full mt-4 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-zinc-300 text-xs font-bold transition cursor-pointer">
                Cancelar
            </button>
        </div>
    </div>

    <div id="shareSpectatorModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="animate-pop glass-panel max-w-lg w-full rounded-3xl p-6 border border-sky-500/45 shadow-2xl">
            <div class="flex items-center justify-between border-b border-white/10 pb-3 mb-4">
                <h3 class="font-display text-xl font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-share-nodes text-sky-400"></i> Compartir Enlace de Espectador
                </h3>
                <button type="button" onclick="closeShareSpectatorModal()" class="w-8 h-8 rounded-full bg-zinc-800 hover:bg-zinc-700 text-zinc-300 flex items-center justify-center cursor-pointer">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <div class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-zinc-400 mb-1.5">
                        Enlace Público de Solo Lectura (?view=spectator)
                    </label>
                    <div class="flex gap-2">
                        <input type="text" id="spectatorLinkInput" readonly
                            class="flex-1 bg-zinc-950 border border-white/15 rounded-xl px-3.5 py-2.5 text-xs text-sky-300 font-mono outline-none select-all">
                        <button type="button" onclick="copySpectatorLink()"
                            class="px-4 py-2.5 rounded-xl bg-gradient-to-r from-sky-500 to-blue-600 hover:brightness-110 text-white text-xs font-bold transition flex items-center gap-1.5 shrink-0 cursor-pointer">
                            <i class="fa-solid fa-copy"></i> Copiar
                        </button>
                    </div>
                    <p id="copyFeedbackText" class="text-[11px] text-emerald-400 mt-1.5 hidden"></p>
                </div>

                <div class="p-3 rounded-2xl bg-zinc-900/80 border border-white/10 text-[11px] text-zinc-400 space-y-1 leading-relaxed">
                    <p><strong class="text-zinc-200">Cómo funciona en GitHub Pages:</strong></p>
                    <p>• Comparte ese enlace para que vean el tablero en vivo y en solo lectura.</p>
                    <p>• Al abrir la página se solicita el PIN de Streamer; si se cancela, queda en modo espectador.</p>
                </div>
            </div>
        </div>
    </div>

    <div id="challengeModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md">
        <div class="animate-pop glass-panel max-w-md w-full rounded-3xl p-6 sm:p-7 border-2 border-amber-400/60 text-center relative overflow-hidden">
            <div id="challengeHeaderTag" class="inline-block px-3 py-1 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-300 text-xs font-bold uppercase tracking-wider mb-3">
                ¡Casilla Especial!
            </div>
            <div id="challengeEmoji" class="text-5xl mb-2">🎁</div>
            <div class="flex items-center justify-center gap-2 text-sm text-zinc-300 mb-3">
                <span id="challengePlayerLabel" class="font-bold text-white">Jugador</span>
                <span>•</span>
                <span id="challengeTileLabel" class="font-mono text-amber-300 font-bold">Casilla #1</span>
            </div>
            <div class="bg-zinc-900/90 border border-white/10 rounded-2xl p-4 mb-5">
                <p id="challengePromptText" class="font-display text-xl sm:text-2xl font-bold text-white leading-snug"></p>
            </div>
            <button type="button" onclick="closeChallengeModal()"
                class="w-full py-3 rounded-xl bg-gradient-to-r from-amber-500 to-pink-600 hover:brightness-110 text-white font-display font-bold text-base shadow-lg transition cursor-pointer">
                ¡Continuar!
            </button>
        </div>
    </div>

    <div id="specialListModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="animate-pop glass-panel max-w-2xl w-full rounded-3xl p-5 sm:p-6 border border-amber-500/30 max-h-[85vh] flex flex-col">
            <div class="flex items-center justify-between border-b border-white/10 pb-3 mb-4">
                <h3 class="font-display text-xl font-bold text-amber-300 flex items-center gap-2">
                    <i class="fa-solid fa-gift"></i> Casillas Especiales del Stream
                </h3>
                <button type="button" onclick="closeSpecialListModal()" class="w-8 h-8 rounded-full bg-zinc-800 hover:bg-zinc-700 text-zinc-300 flex items-center justify-center cursor-pointer">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="specialListBody" class="overflow-y-auto grid grid-cols-1 sm:grid-cols-2 gap-2.5 pr-1 text-xs"></div>
        </div>
    </div>

    <div id="toastStack" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <script>
        const LADDERS = {
            4: 14,
            17: 29,
            32: 46,
            51: 66,
            72: 86,
            89: 99
        };

        const SNAKES = {
            21: 9,
            36: 24,
            49: 31,
            64: 42,
            82: 61,
            96: 74
        };

        const SPECIAL_TILES = {
            3:  { icon: "👋", text: "Saludo personalizado" },
            5:  { icon: "💃", text: "Baile de 15 segundos" },
            8:  { icon: "❤️", text: "Mandar un corazón con las manos ❤️" },
            10: { icon: "🕺", text: "Baile" },
            12: { icon: "😘", text: "Mandar un beso a la cámara" },
            15: { icon: "🎵", text: "Elegir una canción" },
            16: { icon: "💃", text: "Baile" },
            18: { icon: "👠", text: "Pasarela de modelaje" },
            20: { icon: "📸", text: "Zing" },
            23: { icon: "🎶", text: "Baile con canción elegida por el administrador" },
            25: { icon: "🔥", text: "Baile de 30 segundos" },

            28: { icon: "💌", text: "Declaración romántica" },
            30: { icon: "😉", text: "Mirada coqueta a la cámara" },
            33: { icon: "🎤", text: "Cantar una canción" },
            35: { icon: "📱", text: "Baile de TikTok" },
            38: { icon: "🎉", text: "Baile sorpresa" },
            40: { icon: "🎶", text: "Cantar el coro de una canción" },
            43: { icon: "✨", text: "Dedicatoria especial" },
            45: { icon: "💃", text: "Baile" },
            48: { icon: "🔇", text: "Baile de 10 segundos sin música" },
            50: { icon: "🌟", text: "Zing especial" },

            53: { icon: "❓", text: "Reto de preguntas" },
            55: { icon: "🕺", text: "Baile de 30 segundos" },
            58: { icon: "🎙️", text: "Cantar sin música" },
            60: { icon: "💋", text: "Beso con dedicatoria" },
            63: { icon: "🗣️", text: "Imitar una voz" },
            65: { icon: "👑", text: "Saludo VIP" },
            68: { icon: "🎁", text: "Reto sorpresa" },
            70: { icon: "💃", text: "Baile" },
            73: { icon: "📷", text: "Pose de revista" },
            75: { icon: "💫", text: "Zing especial" },

            78: { icon: "🌶️", text: "Baile sexy" },
            80: { icon: "🎧", text: "El chat elige una canción" },
            83: { icon: "🎭", text: "Recrear una escena de telenovela" },
            85: { icon: "⏱️", text: "Baile de 1 minuto" },
            88: { icon: "🔥", text: "Reto picante" },
            90: { icon: "🎊", text: "Baile sorpresa de 30 segundos" },
            93: { icon: "💃", text: "Pasarela con vuelta incluida" },
            95: { icon: "🪩", text: "Baile especial" },
            98: { icon: "😈", text: "Elegir un castigo para el streamer" }
        };

        const AVATAR_PRESETS = ["🦊", "🐼", "🐸", "🦁", "🦄", "🐙", "🐲", "👾", "🤖", "👻", "🐯", "🐶"];
        const AURA_COLORS = ["#ef4444", "#f97316", "#eab308", "#22c55e", "#06b6d4", "#3b82f6", "#8b5cf6", "#d946ef", "#f43f5e", "#14b8a6"];

        const STORAGE_GAME_KEY = "serpientes_stream_game_state_v1";
        const SESSION_AUTH_KEY = "serpientes_stream_admin_unlocked_v1";
        const DEFAULT_PIN = "0626";

        // =========================================================================
        // CONEXIÓN EN VIVO CON FIREBASE REALTIME DATABASE
        // =========================================================================
        const FIREBASE_CONFIG = {
            dbUrl: "https://juegomulan-default-rtdb.firebaseio.com",
            roomId: "Juego-",
            secretKey: "1234"
        };

        let firebaseSource = null;
        let lastLocalSyncTs = 0;

        function getFirebaseRoomUrl() {
            const base = (FIREBASE_CONFIG.dbUrl || "").trim().replace(/\/+$/, "");
            const room = encodeURIComponent((FIREBASE_CONFIG.roomId || "Juego-").trim());
            return base ? `${base}/salas/${room}.json` : "";
        }

        async function syncStateToFirebase() {
            if (!isStreamerActive()) return;
            const url = getFirebaseRoomUrl();
            if (!url) return;

            lastLocalSyncTs = gameState.updatedAt || Date.now();
            try {
                await fetch(url, {
                    method: "PUT",
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify({
                        secretKey: FIREBASE_CONFIG.secretKey,
                        state: gameState
                    })
                });
            } catch (e) {}
        }

        function applyRemoteGameState(remoteState) {
            if (!remoteState || !Array.isArray(remoteState.players)) return;
            const remoteTs = Number(remoteState.updatedAt) || 0;
            if (isStreamerActive() && (isRollingDice || remoteTs <= lastLocalSyncTs)) return;
            if (remoteTs > 0 && remoteTs <= (gameState.updatedAt || 0) && gameState.players.length > 0) return;

            gameState = {
                players: remoteState.players,
                activeTurnId: remoteState.activeTurnId || (remoteState.players[0]?.id ?? null),
                lastDice: Number(remoteState.lastDice) || 1,
                logs: Array.isArray(remoteState.logs) ? remoteState.logs : [],
                updatedAt: remoteTs
            };
            safeSetStorage(localStorage, STORAGE_GAME_KEY, JSON.stringify(gameState));
            renderAll();
        }

        function startFirebaseRealtimeListener() {
            const url = getFirebaseRoomUrl();
            if (!url) return;

            fetch(url)
                .then(res => res.ok ? res.json() : null)
                .then(data => {
                    if (data && data.state) {
                        applyRemoteGameState(data.state);
                    }
                })
                .catch(() => {});

            if (typeof EventSource === "undefined") return;
            if (firebaseSource) {
                firebaseSource.close();
                firebaseSource = null;
            }

            firebaseSource = new EventSource(url);
            firebaseSource.addEventListener("put", (event) => {
                try {
                    const parsed = JSON.parse(event.data);
                    if (parsed && parsed.data && parsed.data.state) {
                        applyRemoteGameState(parsed.data.state);
                    }
                } catch (e) {}
            });

            firebaseSource.onerror = () => {
                if (firebaseSource) {
                    firebaseSource.close();
                    firebaseSource = null;
                }
                setTimeout(startFirebaseRealtimeListener, 4000);
            };
        }

        function safeGetStorage(store, key) {
            try {
                return store.getItem(key);
            } catch (e) {
                return null;
            }
        }

        function safeSetStorage(store, key, value) {
            try {
                store.setItem(key, value);
                return true;
            } catch (e) {
                return false;
            }
        }

        function getConfiguredPin() {
            return DEFAULT_PIN;
        }

        let isStreamerUnlocked = false;
        let isRollingDice = false;
        let soundOn = true;
        let chosenAvatar = AVATAR_PRESETS[0];
        let uploadedAvatarData = null;
        let chosenColor = AURA_COLORS[6];

        let gameState = {
            players: [],
            activeTurnId: null,
            lastDice: 1,
            logs: [],
            updatedAt: 0
        };

        function isStreamerActive() {
            return Boolean(isStreamerUnlocked);
        }

        function openStreamerPinModal() {
            document.getElementById("streamerPinInput").value = "";
            const errEl = document.getElementById("streamerPinError");
            errEl.classList.add("hidden");
            errEl.textContent = "";
            document.getElementById("streamerPinModal").classList.remove("hidden");
            setTimeout(() => document.getElementById("streamerPinInput").focus(), 50);
        }

        function closeStreamerPinModal() {
            document.getElementById("streamerPinModal").classList.add("hidden");
            if (!isStreamerUnlocked) {
                renderAll();
            }
        }

        function submitStreamerPin(ev) {
            ev.preventDefault();
            const entered = document.getElementById("streamerPinInput").value.trim();
            const validPin = getConfiguredPin();
            const errEl = document.getElementById("streamerPinError");

            if (entered === validPin) {
                isStreamerUnlocked = true;
                safeSetStorage(sessionStorage, SESSION_AUTH_KEY, "1");
                document.getElementById("streamerPinModal").classList.add("hidden");
                renderAll();
                showToast("Acceso oficial de Streamer desbloqueado");
            } else {
                errEl.textContent = "PIN incorrecto. Verifica tu clave de streamer.";
                errEl.classList.remove("hidden");
            }
        }

        function lockStreamerSession() {
            isStreamerUnlocked = false;
            try {
                sessionStorage.removeItem(SESSION_AUTH_KEY);
            } catch (e) {}
            document.getElementById("toolsDrawer").classList.add("hidden");
            renderAll();
            showToast("Sesión de Streamer bloqueada • Modo Espectador");
        }

        const SoundFX = {
            ctx: null,
            ensureCtx() {
                if (!this.ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) this.ctx = new AudioCtx();
                }
                if (this.ctx && this.ctx.state === "suspended") {
                    this.ctx.resume().catch(() => {});
                }
            },
            tone(freq, type, duration, delay = 0, vol = 0.14) {
                if (!soundOn) return;
                try {
                    this.ensureCtx();
                    if (!this.ctx) return;
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = type;
                    osc.frequency.setValueAtTime(freq, this.ctx.currentTime + delay);
                    gain.gain.setValueAtTime(vol, this.ctx.currentTime + delay);
                    gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + delay + duration);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(this.ctx.currentTime + delay);
                    osc.stop(this.ctx.currentTime + delay + duration);
                } catch (e) {}
            },
            dice() {
                for (let i = 0; i < 5; i++) {
                    this.tone(220 + i * 55, "triangle", 0.07, i * 0.065, 0.12);
                }
            },
            ladder() {
                [330, 392, 494, 587, 659, 784].forEach((f, i) => this.tone(f, "triangle", 0.15, i * 0.065, 0.15));
            },
            snake() {
                [480, 400, 320, 240, 170].forEach((f, i) => this.tone(f, "sawtooth", 0.16, i * 0.075, 0.11));
            },
            special() {
                [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => this.tone(f, "sine", 0.25, i * 0.08, 0.16));
            },
            win() {
                [523, 659, 784, 1046, 784, 1046].forEach((f, i) => this.tone(f, "triangle", 0.28, i * 0.11, 0.18));
            }
        };

        function toggleSound() {
            soundOn = !soundOn;
            const cls = soundOn
                ? "fa-solid fa-volume-high text-emerald-400"
                : "fa-solid fa-volume-xmark text-rose-400";
            const i1 = document.getElementById("soundIconStreamer");
            const i2 = document.getElementById("soundIconSpectator");
            if (i1) i1.className = cls;
            if (i2) i2.className = cls;
            showToast(soundOn ? "Sonidos activados" : "Sonidos silenciados");
        }

        function persistGameState() {
            gameState.updatedAt = Date.now();
            safeSetStorage(localStorage, STORAGE_GAME_KEY, JSON.stringify(gameState));
            syncStateToFirebase();
            const saveText = document.getElementById("saveStatusText");
            if (saveText) {
                const hora = new Date(gameState.updatedAt).toLocaleTimeString([], {
                    hour: "2-digit",
                    minute: "2-digit",
                    second: "2-digit"
                });
                saveText.textContent = `Autoguardado ${hora}`;
            }
        }

        function loadSavedGameState() {
            const raw = safeGetStorage(localStorage, STORAGE_GAME_KEY);
            if (!raw) return false;
            try {
                const parsed = JSON.parse(raw);
                if (Array.isArray(parsed.players)) {
                    gameState = {
                        players: parsed.players,
                        activeTurnId: parsed.activeTurnId || (parsed.players[0]?.id ?? null),
                        lastDice: Number(parsed.lastDice) || 1,
                        logs: Array.isArray(parsed.logs) ? parsed.logs : [],
                        updatedAt: Number(parsed.updatedAt) || 0
                    };
                    return true;
                }
            } catch (e) {}
            return false;
        }

        function exportBackupJSON() {
            if (!isStreamerActive()) return;
            const payload = {
                app: "SerpientesYEscalerasStream",
                exportedAt: new Date().toISOString(),
                players: gameState.players,
                activeTurnId: gameState.activeTurnId,
                lastDice: gameState.lastDice,
                logs: gameState.logs
            };
            const blob = new Blob([JSON.stringify(payload, null, 2)], { type: "application/json" });
            const url = URL.createObjectURL(blob);
            const anchor = document.createElement("a");
            anchor.href = url;
            anchor.download = `serpientes_stream_${new Date().toISOString().slice(0, 10)}.json`;
            anchor.click();
            URL.revokeObjectURL(url);
            showToast("Respaldo JSON descargado");
        }

        function importBackupJSON(ev) {
            if (!isStreamerActive()) return;
            const file = ev.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                try {
                    const data = JSON.parse(e.target.result);
                    if (!Array.isArray(data.players)) throw new Error("Formato inválido");
                    gameState = {
                        players: data.players,
                        activeTurnId: data.activeTurnId || (data.players[0]?.id ?? null),
                        lastDice: Number(data.lastDice) || 1,
                        logs: Array.isArray(data.logs) ? data.logs : [],
                        updatedAt: Date.now()
                    };
                    appendLog(`📂 Partida cargada desde JSON (${gameState.players.length} jugadores).`);
                    persistGameState();
                    renderAll();
                    showToast("Partida restaurada desde JSON");
                } catch (err) {
                    showToast("Archivo JSON no válido");
                } finally {
                    ev.target.value = "";
                }
            };
            reader.readAsText(file);
        }

        function tileToRowCol(tile) {
            const clamped = Math.max(1, Math.min(100, tile));
            const idx = clamped - 1;
            const rowFromBottom = Math.floor(idx / 10);
            const rem = idx % 10;
            const col = (rowFromBottom % 2 === 0) ? rem : (9 - rem);
            const row = 9 - rowFromBottom;
            return { row, col };
        }

        function tileToSvgCenter(tile) {
            const { row, col } = tileToRowCol(tile);
            return { x: col * 100 + 50, y: row * 100 + 50 };
        }

        function buildBoardGrid() {
            const grid = document.getElementById("boardGrid");
            grid.innerHTML = "";

            for (let row = 0; row < 10; row++) {
                const rowFromBottom = 9 - row;
                for (let col = 0; col < 10; col++) {
                    const offset = (rowFromBottom % 2 === 0) ? col : (9 - col);
                    const tileNum = rowFromBottom * 10 + offset + 1;

                    const special = SPECIAL_TILES[tileNum];
                    const ladderDest = LADDERS[tileNum];
                    const snakeDest = SNAKES[tileNum];

                    let bgClass = ((row + col) % 2 === 0) ? "bg-zinc-900/95" : "bg-purple-950/45";
                    if (tileNum === 100) bgClass = "bg-gradient-to-br from-amber-500/40 via-yellow-500/30 to-amber-600/40";
                    else if (tileNum === 1) bgClass = "bg-emerald-600/25";
                    else if (special) bgClass = "bg-gradient-to-br from-pink-950/75 to-purple-900/70";

                    const cell = document.createElement("div");
                    cell.className = `relative border border-white/[0.06] flex flex-col justify-between p-0.5 sm:p-1 ${bgClass} overflow-hidden`;
                    cell.title = special ? `Casilla ${tileNum}: ${special.text}` : `Casilla ${tileNum}`;

                    let centerBadge = "";
                    if (tileNum === 100) {
                        centerBadge = `<span class="text-xs sm:text-base self-center my-auto">👑</span>`;
                    } else if (tileNum === 1) {
                        centerBadge = `<span class="text-[8px] sm:text-[10px] font-extrabold text-emerald-400 self-center my-auto">INICIO</span>`;
                    } else if (special) {
                        centerBadge = `<span class="text-xs sm:text-base md:text-lg self-center my-auto leading-none">${special.icon}</span>`;
                    } else if (ladderDest) {
                        centerBadge = `<span class="text-[9px] font-bold text-amber-300/90 self-end">▲${ladderDest}</span>`;
                    } else if (snakeDest) {
                        centerBadge = `<span class="text-[9px] font-bold text-rose-400/90 self-end">▼${snakeDest}</span>`;
                    }

                    cell.innerHTML = `
                        <div class="flex items-center justify-between leading-none">
                            <span class="font-display font-bold text-[9px] sm:text-[11px] md:text-xs ${special ? "text-amber-300" : "text-zinc-400"}">${tileNum}</span>
                            ${special ? '<span class="w-1.5 h-1.5 rounded-full bg-pink-500"></span>' : ""}
                        </div>
                        ${centerBadge}
                    `;
                    grid.appendChild(cell);
                }
            }

            drawBoardConnectors();
        }

        function drawBoardConnectors() {
            const laddersLayer = document.getElementById("laddersLayer");
            const snakesLayer = document.getElementById("snakesLayer");
            laddersLayer.innerHTML = "";
            snakesLayer.innerHTML = "";

            Object.entries(LADDERS).forEach(([startStr, endNum]) => {
                const start = tileToSvgCenter(Number(startStr));
                const end = tileToSvgCenter(Number(endNum));
                const dx = end.x - start.x;
                const dy = end.y - start.y;
                const len = Math.hypot(dx, dy) || 1;
                const nx = (-dy / len) * 14;
                const ny = (dx / len) * 14;

                const railA = `<line x1="${start.x + nx}" y1="${start.y + ny}" x2="${end.x + nx}" y2="${end.y + ny}" stroke="url(#ladderGradient)" stroke-width="7" stroke-linecap="round"/>`;
                const railB = `<line x1="${start.x - nx}" y1="${start.y - ny}" x2="${end.x - nx}" y2="${end.y - ny}" stroke="url(#ladderGradient)" stroke-width="7" stroke-linecap="round"/>`;

                let rungs = "";
                const steps = Math.max(4, Math.floor(len / 34));
                for (let i = 1; i < steps; i++) {
                    const t = i / steps;
                    const rx = start.x + dx * t;
                    const ry = start.y + dy * t;
                    rungs += `<line x1="${rx + nx}" y1="${ry + ny}" x2="${rx - nx}" y2="${ry - ny}" stroke="#fef3c7" stroke-width="5" stroke-linecap="round"/>`;
                }
                laddersLayer.innerHTML += `<g opacity="0.92">${railA}${railB}${rungs}</g>`;
            });

            const snakePalette = ["#f43f5e", "#ec4899", "#a855f7", "#ef4444", "#e11d48", "#db2777"];
            Object.entries(SNAKES).forEach(([headStr, tailNum], idx) => {
                const head = tileToSvgCenter(Number(headStr));
                const tail = tileToSvgCenter(Number(tailNum));
                const col = snakePalette[idx % snakePalette.length];

                const mx = (head.x + tail.x) / 2;
                const my = (head.y + tail.y) / 2;
                const dx = tail.x - head.x;
                const dy = tail.y - head.y;
                const perpX = -dy * 0.28;
                const perpY = dx * 0.28;

                const c1x = (head.x + mx) / 2 + perpX;
                const c1y = (head.y + my) / 2 + perpY;
                const c2x = (mx + tail.x) / 2 - perpX;
                const c2y = (my + tail.y) / 2 - perpY;

                const pathData = `M ${head.x} ${head.y} Q ${c1x} ${c1y}, ${mx} ${my} T ${tail.x} ${tail.y}`;
                snakesLayer.innerHTML += `
                    <g opacity="0.92">
                        <path d="${pathData}" fill="none" stroke="#18181b" stroke-width="18" stroke-linecap="round"/>
                        <path d="${pathData}" fill="none" stroke="${col}" stroke-width="12" stroke-linecap="round"/>
                        <path d="${pathData}" fill="none" stroke="#fde047" stroke-width="3" stroke-dasharray="8 12" stroke-linecap="round"/>
                        <circle cx="${head.x}" cy="${head.y}" r="14" fill="${col}" stroke="#fff" stroke-width="2"/>
                        <circle cx="${head.x - 4}" cy="${head.y - 3}" r="2.4" fill="#fff"/>
                        <circle cx="${head.x + 4}" cy="${head.y - 3}" r="2.4" fill="#fff"/>
                        <circle cx="${head.x - 4}" cy="${head.y - 3}" r="1.1" fill="#000"/>
                        <circle cx="${head.x + 4}" cy="${head.y - 3}" r="1.1" fill="#000"/>
                    </g>
                `;
            });
        }

        function initPickersAndList() {
            const avPicker = document.getElementById("avatarGridPicker");
            avPicker.innerHTML = AVATAR_PRESETS.map((av, idx) => `
                <button type="button" onclick="pickPresetAvatar('${av}', this)"
                    class="preset-av-btn text-xl p-1.5 rounded-lg transition cursor-pointer ${idx === 0 ? "bg-purple-600 ring-2 ring-amber-400 scale-105" : "hover:bg-zinc-800"}">
                    ${av}
                </button>
            `).join("");

            const colPicker = document.getElementById("colorGridPicker");
            colPicker.innerHTML = AURA_COLORS.map((hex, idx) => `
                <button type="button" onclick="pickAuraColor('${hex}', this)"
                    class="aura-col-btn w-6 h-6 rounded-full mx-auto transition cursor-pointer ${idx === 6 ? "ring-2 ring-white scale-110" : "opacity-80 hover:opacity-100"}"
                    style="background-color: ${hex}">
                </button>
            `).join("");

            const listBody = document.getElementById("specialListBody");
            listBody.innerHTML = Object.entries(SPECIAL_TILES).map(([num, item]) => `
                <div class="flex items-center gap-3 p-2.5 rounded-xl bg-zinc-900/90 border border-white/5">
                    <div class="w-9 h-9 rounded-lg bg-purple-600/25 border border-purple-500/30 flex items-center justify-center font-display font-bold text-amber-300 shrink-0">
                        ${num}
                    </div>
                    <span class="text-xl shrink-0">${item.icon}</span>
                    <span class="text-zinc-200 font-medium">${escapeHtml(item.text)}</span>
                </div>
            `).join("");
        }

        function openAddPlayerModal() {
            if (!isStreamerActive()) return;
            const suggestedAv = AVATAR_PRESETS[gameState.players.length % AVATAR_PRESETS.length];
            const suggestedCol = AURA_COLORS[gameState.players.length % AURA_COLORS.length];
            chosenAvatar = suggestedAv;
            chosenColor = suggestedCol;
            resetCustomAvatar();

            document.querySelectorAll(".preset-av-btn").forEach((btn, i) => {
                const match = AVATAR_PRESETS[i] === suggestedAv;
                btn.className = match
                    ? "preset-av-btn text-xl p-1.5 rounded-lg transition cursor-pointer bg-purple-600 ring-2 ring-amber-400 scale-105"
                    : "preset-av-btn text-xl p-1.5 rounded-lg transition cursor-pointer hover:bg-zinc-800";
            });

            document.querySelectorAll(".aura-col-btn").forEach((btn, i) => {
                const match = AURA_COLORS[i] === suggestedCol;
                btn.className = match
                    ? "aura-col-btn w-6 h-6 rounded-full mx-auto transition cursor-pointer ring-2 ring-white scale-110"
                    : "aura-col-btn w-6 h-6 rounded-full mx-auto transition cursor-pointer opacity-80 hover:opacity-100";
            });

            document.getElementById("newPlayerName").value = "";
            document.getElementById("addPlayerModal").classList.remove("hidden");
            setTimeout(() => document.getElementById("newPlayerName").focus(), 50);
        }

        function closeAddPlayerModal() {
            document.getElementById("addPlayerModal").classList.add("hidden");
        }

        function pickPresetAvatar(av, btn) {
            chosenAvatar = av;
            resetCustomAvatar();
            document.querySelectorAll(".preset-av-btn").forEach(b => {
                b.className = "preset-av-btn text-xl p-1.5 rounded-lg transition cursor-pointer hover:bg-zinc-800";
            });
            btn.className = "preset-av-btn text-xl p-1.5 rounded-lg transition cursor-pointer bg-purple-600 ring-2 ring-amber-400 scale-105";
        }

        function pickAuraColor(hex, btn) {
            chosenColor = hex;
            document.querySelectorAll(".aura-col-btn").forEach(b => {
                b.className = "aura-col-btn w-6 h-6 rounded-full mx-auto transition cursor-pointer opacity-80 hover:opacity-100";
            });
            btn.className = "aura-col-btn w-6 h-6 rounded-full mx-auto transition cursor-pointer ring-2 ring-white scale-110";
        }

        function toggleCustomAvatarBox() {
            document.getElementById("customAvatarBox").classList.toggle("hidden");
        }

        function handleAvatarUpload(ev) {
            const file = ev.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                const img = new Image();
                img.onload = () => {
                    const canvas = document.createElement("canvas");
                    canvas.width = 72;
                    canvas.height = 72;
                    const ctx = canvas.getContext("2d");
                    ctx.drawImage(img, 0, 0, 72, 72);
                    uploadedAvatarData = canvas.toDataURL("image/webp", 0.72);
                    document.getElementById("avatarPreviewImg").src = uploadedAvatarData;
                    document.getElementById("avatarPreviewRow").classList.remove("hidden");
                    document.getElementById("avatarPreviewRow").classList.add("flex");
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function resetCustomAvatar() {
            uploadedAvatarData = null;
            const fileEl = document.getElementById("avatarFileInput");
            const urlEl = document.getElementById("avatarUrlInput");
            const rowEl = document.getElementById("avatarPreviewRow");
            if (fileEl) fileEl.value = "";
            if (urlEl) urlEl.value = "";
            if (rowEl) {
                rowEl.classList.add("hidden");
                rowEl.classList.remove("flex");
            }
        }

        function submitNewPlayer(ev) {
            ev.preventDefault();
            if (!isStreamerActive()) return;
            const nameInput = document.getElementById("newPlayerName");
            const name = nameInput.value.trim();
            if (!name) return;

            const typedUrl = document.getElementById("avatarUrlInput").value.trim();
            const imageSrc = uploadedAvatarData || (typedUrl || null);

            const player = {
                id: "pl_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
                name,
                avatar: chosenAvatar,
                avatarImg: imageSrc,
                color: chosenColor,
                position: 1
            };

            gameState.players.push(player);
            if (!gameState.activeTurnId) {
                gameState.activeTurnId = player.id;
            }

            appendLog(`✨ ${player.avatar} ${player.name} entró a la partida en la casilla 1.`);
            persistGameState();
            renderAll();
            closeAddPlayerModal();
            showToast(`${player.name} añadido en casilla 1`);
        }

        function renderPlayerBadge(player, sizeClasses = "w-8 h-8 text-base") {
            if (player.avatarImg) {
                return `
                    <div class="${sizeClasses} rounded-full overflow-hidden shrink-0 border-2 bg-zinc-900 flex items-center justify-center" style="border-color: ${player.color}">
                        <img src="${escapeHtml(player.avatarImg)}" alt="${escapeHtml(player.name)}" class="w-full h-full object-cover" onerror="this.style.display='none'; this.parentElement.textContent='${player.avatar}';">
                    </div>
                `;
            }
            return `
                <div class="${sizeClasses} rounded-full flex items-center justify-center shrink-0 border-2" style="background-color: ${player.color}33; border-color: ${player.color}">
                    ${player.avatar}
                </div>
            `;
        }

        function appendLog(message) {
            gameState.logs.push({
                id: "l_" + Date.now() + "_" + Math.random().toString(36).slice(2, 5),
                text: message
            });
            if (gameState.logs.length > 60) {
                gameState.logs = gameState.logs.slice(-60);
            }
        }

        function syncRoleChrome() {
            const admin = isStreamerActive();
            const badge = document.getElementById("roleBadge");
            const statusLine = document.getElementById("headerStatusLine");

            document.getElementById("streamerControlsBar").classList.toggle("hidden", !admin);
            document.getElementById("streamerControlsBar").classList.toggle("flex", admin);
            document.getElementById("spectatorControlsBar").classList.toggle("hidden", admin);
            document.getElementById("spectatorControlsBar").classList.toggle("flex", !admin);
            document.getElementById("rollDiceContainer").classList.toggle("hidden", !admin);
            document.getElementById("spectatorBanner").classList.toggle("hidden", admin);
            document.getElementById("quickAddPlayerBtn").classList.toggle("hidden", !admin);

            if (!admin) {
                document.getElementById("toolsDrawer").classList.add("hidden");
            }

            if (admin) {
                badge.textContent = "👑 STREAMER OFICIAL";
                badge.className = "px-2.5 py-0.5 rounded-full bg-amber-500/20 border border-amber-400/60 text-amber-300 text-[10px] sm:text-xs font-extrabold tracking-wide uppercase";
                const hora = gameState.updatedAt
                    ? new Date(gameState.updatedAt).toLocaleTimeString([], { hour: "2-digit", minute: "2-digit", second: "2-digit" })
                    : "listo";
                statusLine.innerHTML = `
                    <span class="inline-flex items-center gap-1.5 text-emerald-300 font-semibold">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                        En Vivo • Control Total
                    </span>
                    <span class="text-zinc-600">•</span>
                    <span id="saveStatusText" class="text-purple-200/90">Autoguardado ${hora}</span>
                `;
                document.getElementById("playersHelperText").textContent = "Clic para asignar turno; usa -1 / +1 o casilla exacta.";
            } else {
                badge.textContent = "👁️ MODO ESPECTADOR • SOLO LECTURA";
                badge.className = "px-2.5 py-0.5 rounded-full bg-sky-500/20 border border-sky-400/60 text-sky-200 text-[10px] sm:text-xs font-extrabold tracking-wide uppercase";
                statusLine.innerHTML = `
                    <span class="inline-flex items-center gap-1.5 text-sky-300 font-semibold">
                        <span class="w-2 h-2 rounded-full bg-sky-400 animate-pulse"></span>
                        En Vivo • Solo Lectura
                    </span>
                `;
                document.getElementById("playersHelperText").textContent = "Solo lectura: se actualiza automáticamente con cada tiro.";
            }
        }

        function renderAll() {
            syncRoleChrome();

            const admin = isStreamerActive();
            const players = gameState.players;
            let activePlayer = players.find(p => p.id === gameState.activeTurnId) || null;
            if (!activePlayer && players.length > 0) {
                activePlayer = players[0];
                if (admin) gameState.activeTurnId = activePlayer.id;
            }

            document.getElementById("playersCountBadge").textContent = players.length;
            const listEl = document.getElementById("playersListContainer");

            if (players.length === 0) {
                listEl.innerHTML = admin
                    ? `<div class="text-center py-5 px-3 rounded-xl bg-zinc-900/50 border border-dashed border-zinc-700">
                           <p class="text-xs text-zinc-400 mb-2">Sin participantes todavía.</p>
                           <button type="button" onclick="openAddPlayerModal()" class="px-3 py-1.5 rounded-lg bg-purple-600 hover:bg-purple-500 text-white text-xs font-bold transition cursor-pointer">
                               + Agregar Primer Jugador
                           </button>
                       </div>`
                    : `<div class="text-center py-5 px-3 rounded-xl bg-zinc-900/50 border border-dashed border-zinc-700 text-xs text-zinc-400">
                           Aún no hay participantes en el tablero.
                       </div>`;
            } else {
                listEl.innerHTML = players.map(p => {
                    const isTurn = activePlayer && p.id === activePlayer.id;
                    const clickAttr = admin ? `onclick="setTurnToPlayer('${p.id}')" title="Clic para darle el turno"` : "";
                    const cursorCls = admin ? "cursor-pointer hover:bg-zinc-800/80" : "cursor-default";

                    const controlsHtml = !admin ? "" : `
                        <div class="flex items-center gap-1 shrink-0" onclick="event.stopPropagation()">
                            <button type="button" onclick="nudgePlayer('${p.id}', -1)" title="Retroceder 1" class="w-6 h-6 rounded-md bg-zinc-800 hover:bg-zinc-700 text-zinc-300 text-xs font-bold cursor-pointer">-1</button>
                            <button type="button" onclick="nudgePlayer('${p.id}', 1)" title="Avanzar 1" class="w-6 h-6 rounded-md bg-zinc-800 hover:bg-zinc-700 text-zinc-300 text-xs font-bold cursor-pointer">+1</button>
                            <select aria-label="Casilla exacta" onchange="setPlayerTile('${p.id}', this.value)" title="Casilla exacta"
                                class="h-6 rounded-md bg-zinc-800 hover:bg-zinc-700 text-amber-300 text-[10px] font-bold px-1 border border-white/10 outline-none cursor-pointer">
                                <option value="">#</option>
                                ${Array.from({ length: 100 }, (_, i) => i + 1).map(n => `<option value="${n}" ${p.position === n ? "selected" : ""}>${n}</option>`).join("")}
                            </select>
                            <button type="button" onclick="removePlayer('${p.id}')" title="Eliminar jugador" class="w-6 h-6 rounded-md hover:bg-rose-500/20 text-zinc-500 hover:text-rose-400 text-xs transition cursor-pointer">
                                <i class="fa-solid fa-xmark"></i>
                            </button>
                        </div>
                    `;

                    return `
                        <div ${clickAttr} class="${cursorCls} flex items-center justify-between gap-2 p-2 rounded-xl border transition ${isTurn ? "bg-purple-600/25 border-amber-400/70" : "bg-zinc-900/75 border-white/5"}">
                            <div class="flex items-center gap-2.5 min-w-0">
                                ${renderPlayerBadge(p, "w-8 h-8 text-base")}
                                <div class="min-w-0">
                                    <div class="flex items-center gap-1.5">
                                        <span class="font-bold text-xs text-white truncate">${escapeHtml(p.name)}</span>
                                        ${isTurn ? '<span class="text-[9px] px-1.5 py-0.5 rounded bg-amber-500/30 text-amber-300 font-bold">TURNO</span>' : ""}
                                    </div>
                                    <span class="text-[11px] text-zinc-400">Casilla <strong class="text-amber-300">#${p.position}</strong></span>
                                </div>
                            </div>
                            ${controlsHtml}
                        </div>
                    `;
                }).join("");
            }

            const turnDisplay = document.getElementById("currentTurnDisplay");
            const turnDesc = document.getElementById("turnDescription");
            const rollBtn = document.getElementById("rollDiceBtn");
            const rollLabel = document.getElementById("rollDiceLabel");

            if (!activePlayer) {
                turnDisplay.innerHTML = `<span class="text-2xl">🎲</span><span class="font-display text-lg font-bold text-zinc-300">${admin ? "Agrega participantes" : "Esperando partida"}</span>`;
                turnDesc.textContent = admin
                    ? "Usa '+ Agregar Jugador' para sumar espectadores en cualquier momento."
                    : "El tablero está en modo de visualización pública.";
                rollBtn.disabled = true;
                rollLabel.textContent = "AGREGA UN JUGADOR";
            } else {
                turnDisplay.innerHTML = `
                    ${renderPlayerBadge(activePlayer, "w-9 h-9 text-xl")}
                    <span class="font-display text-xl font-bold text-white truncate">${escapeHtml(activePlayer.name)}</span>
                `;
                turnDesc.innerHTML = admin
                    ? `Casilla actual: <strong class="text-amber-300">#${activePlayer.position}</strong>. Tira el dado o haz clic en otro jugador para darle turno.`
                    : `Casilla actual: <strong class="text-amber-300">#${activePlayer.position}</strong>.`;
                rollBtn.disabled = isRollingDice || !admin;
                rollLabel.textContent = isRollingDice ? "TIRANDO DADO..." : `TIRAR POR ${activePlayer.name.toUpperCase()}`;
            }

            if (!isRollingDice && gameState.lastDice) {
                setDiceFace(gameState.lastDice);
            }

            renderTokens(players, activePlayer?.id);

            const logEl = document.getElementById("activityLogContainer");
            const reversedLogs = [...gameState.logs].reverse();
            logEl.innerHTML = reversedLogs.length === 0
                ? `<div class="text-zinc-500 text-center py-4">Sin movimientos registrados todavía.</div>`
                : reversedLogs.map(item => `
                    <div class="p-2 rounded-xl bg-zinc-900/80 border border-white/5 text-zinc-300 leading-relaxed">
                        ${escapeHtml(item.text)}
                    </div>
                `).join("");
        }

        function renderTokens(players, activeId) {
            const layer = document.getElementById("tokensLayer");
            const groups = {};
            players.forEach(p => {
                if (!groups[p.position]) groups[p.position] = [];
                groups[p.position].push(p);
            });

            const existing = new Map();
            layer.querySelectorAll("[data-pid]").forEach(el => existing.set(el.dataset.pid, el));

            players.forEach(p => {
                const { row, col } = tileToRowCol(p.position);
                const group = groups[p.position];
                const idx = group.findIndex(item => item.id === p.id);

                let dx = 0, dy = 0;
                if (group.length > 1) {
                    const angle = (idx / group.length) * Math.PI * 2;
                    dx = Math.cos(angle) * 1.4;
                    dy = Math.sin(angle) * 1.4;
                }

                const leftPct = (col * 10 + 5) + dx;
                const topPct = (row * 10 + 5) + dy;
                const isTurn = p.id === activeId;

                let token = existing.get(p.id);
                if (!token) {
                    token = document.createElement("div");
                    token.dataset.pid = p.id;
                    token.className = "player-token absolute -translate-x-1/2 -translate-y-1/2 flex flex-col items-center";
                    layer.appendChild(token);
                } else {
                    existing.delete(p.id);
                }

                token.style.left = `${leftPct}%`;
                token.style.top = `${topPct}%`;
                token.style.zIndex = isTurn ? "30" : "20";

                const avatarContent = p.avatarImg
                    ? `<img src="${escapeHtml(p.avatarImg)}" alt="" class="w-full h-full object-cover rounded-full" onerror="this.style.display='none'; this.parentElement.textContent='${p.avatar}';">`
                    : p.avatar;

                token.innerHTML = `
                    <div class="relative flex items-center justify-center">
                        ${isTurn ? `<span class="absolute inset-0 rounded-full token-active-ring" style="background-color: ${p.color}"></span>` : ""}
                        <div class="w-6 h-6 sm:w-8 sm:h-8 rounded-full overflow-hidden flex items-center justify-center text-xs sm:text-base border-2 bg-zinc-950 shadow-lg"
                             style="border-color: ${p.color}; box-shadow: 0 0 10px ${p.color}88">
                            ${avatarContent}
                        </div>
                    </div>
                    <span class="mt-0.5 px-1.5 py-0.5 rounded bg-zinc-950/90 border border-white/15 text-[8px] sm:text-[10px] font-bold text-white whitespace-nowrap max-w-[76px] truncate">
                        ${escapeHtml(p.name)}
                    </span>
                `;
            });

            existing.forEach(el => el.remove());
        }

        function setDiceFace(val) {
            const cube = document.getElementById("diceCube");
            cube.classList.remove("rolling");
            const map = {
                1: "rotateX(0deg) rotateY(0deg)",
                2: "rotateX(0deg) rotateY(-90deg)",
                3: "rotateX(0deg) rotateY(-180deg)",
                4: "rotateX(0deg) rotateY(90deg)",
                5: "rotateX(-90deg) rotateY(0deg)",
                6: "rotateX(90deg) rotateY(0deg)"
            };
            cube.style.transform = map[val] || map[1];
        }

        async function rollDiceForActivePlayer() {
            if (!isStreamerActive() || isRollingDice || gameState.players.length === 0) return;

            const activeIdx = Math.max(0, gameState.players.findIndex(p => p.id === gameState.activeTurnId));
            const player = gameState.players[activeIdx];

            isRollingDice = true;
            document.getElementById("rollDiceBtn").disabled = true;
            document.getElementById("diceCube").classList.add("rolling");
            SoundFX.dice();

            const rolled = Math.floor(Math.random() * 6) + 1;
            await new Promise(resolve => setTimeout(resolve, 640));

            gameState.lastDice = rolled;
            setDiceFace(rolled);

            const fromPos = player.position;
            let tentativePos = fromPos + rolled;
            let bounceText = "";

            if (tentativePos > 100) {
                tentativePos = 100 - (tentativePos - 100);
                bounceText = ` (rebota en 100 hasta ${tentativePos})`;
            }

            let finalPos = tentativePos;
            let logMsg = `🎲 ${player.avatar} ${player.name} sacó ${rolled} (${fromPos} → ${tentativePos}${bounceText}).`;

            if (LADDERS[tentativePos]) {
                finalPos = LADDERS[tentativePos];
                logMsg += ` 🪜 Escalera ${tentativePos} → ${finalPos}.`;
                SoundFX.ladder();
            } else if (SNAKES[tentativePos]) {
                finalPos = SNAKES[tentativePos];
                logMsg += ` 🐍 Serpiente ${tentativePos} → ${finalPos}.`;
                SoundFX.snake();
            }

            player.position = finalPos;
            const nextIdx = (activeIdx + 1) % gameState.players.length;
            gameState.activeTurnId = gameState.players[nextIdx].id;

            if (finalPos === 100) {
                logMsg = `👑 ¡${player.avatar} ${player.name} llegó a la casilla 100 y ganó!`;
                SoundFX.win();
                showWinPopup(player.name, player.avatar);
            } else if (SPECIAL_TILES[finalPos]) {
                const sp = SPECIAL_TILES[finalPos];
                logMsg += ` 🎁 Casilla ${finalPos}: ${sp.text}`;
                SoundFX.special();
                showChallengePopup(player.name, player.avatar, finalPos, sp.icon, sp.text);
            }

            appendLog(logMsg);
            isRollingDice = false;
            persistGameState();
            renderAll();
        }

        function setTurnToPlayer(playerId) {
            if (!isStreamerActive() || isRollingDice) return;
            const found = gameState.players.find(p => p.id === playerId);
            if (!found) return;
            gameState.activeTurnId = found.id;
            persistGameState();
            renderAll();
            showToast(`Turno de ${found.name}`);
        }

        function nudgePlayer(playerId, delta) {
            if (!isStreamerActive()) return;
            const found = gameState.players.find(p => p.id === playerId);
            if (!found) return;
            const nextPos = Math.max(1, Math.min(100, found.position + delta));
            if (nextPos === found.position) return;
            found.position = nextPos;
            appendLog(`🛠️ ${found.name} movido a casilla #${nextPos}.`);
            persistGameState();
            renderAll();
        }

        function setPlayerTile(playerId, tileVal) {
            if (!isStreamerActive()) return;
            const num = Number(tileVal);
            if (!num || num < 1 || num > 100) return;
            const found = gameState.players.find(p => p.id === playerId);
            if (!found) return;
            found.position = num;
            appendLog(`🎯 ${found.name} colocado en casilla #${num}.`);
            persistGameState();
            renderAll();
        }

        function removePlayer(playerId) {
            if (!isStreamerActive()) return;
            const target = gameState.players.find(p => p.id === playerId);
            if (!target) return;
            gameState.players = gameState.players.filter(p => p.id !== playerId);
            if (gameState.activeTurnId === playerId) {
                gameState.activeTurnId = gameState.players[0]?.id || null;
            }
            appendLog(`🗑️ ${target.name} salió de la partida.`);
            persistGameState();
            renderAll();
            showToast(`${target.name} eliminado`);
        }

        function passTurnToNext() {
            if (!isStreamerActive()) return;
            if (gameState.players.length < 2) {
                showToast("Agrega al menos 2 jugadores");
                return;
            }
            const idx = Math.max(0, gameState.players.findIndex(p => p.id === gameState.activeTurnId));
            const next = gameState.players[(idx + 1) % gameState.players.length];
            gameState.activeTurnId = next.id;
            persistGameState();
            renderAll();
            showToast(`Turno de ${next.name}`);
        }

        function toggleToolsDrawer() {
            if (!isStreamerActive()) return;
            document.getElementById("toolsDrawer").classList.toggle("hidden");
        }

        function openRestartModal() {
            if (!isStreamerActive()) return;
            document.getElementById("restartModal").classList.remove("hidden");
        }

        function closeRestartModal() {
            document.getElementById("restartModal").classList.add("hidden");
        }

        function restartKeepPlayers() {
            if (!isStreamerActive()) return;
            closeRestartModal();
            if (gameState.players.length === 0) {
                showToast("No hay jugadores en el tablero");
                return;
            }
            gameState.players.forEach(p => { p.position = 1; });
            gameState.activeTurnId = gameState.players[0].id;
            gameState.lastDice = 1;
            gameState.logs = [];
            appendLog("🔄 Partida reiniciada en Casilla 1 manteniendo jugadores.");
            document.getElementById("challengeModal").classList.add("hidden");
            persistGameState();
            renderAll();
            showToast("Reiniciada a Casilla 1");
        }

        function restartClearEverything() {
            if (!isStreamerActive()) return;
            closeRestartModal();
            gameState = {
                players: [],
                activeTurnId: null,
                lastDice: 1,
                logs: [],
                updatedAt: Date.now()
            };
            document.getElementById("challengeModal").classList.add("hidden");
            persistGameState();
            renderAll();
            showToast("Jugadores borrados • Desde cero");
        }

        function buildSpectatorShareUrl() {
            try {
                const rawHref = window.location.href || "";
                const cleanBase = rawHref.startsWith("blob:")
                    ? (rawHref.slice(5).split("#")[0].split("?")[0])
                    : rawHref.split("#")[0].split("?")[0];
                const url = new URL(cleanBase);
                url.searchParams.set("view", "spectator");
                return url.toString();
            } catch (e) {
                return "?view=spectator";
            }
        }

        function openShareSpectatorModal() {
            if (!isStreamerActive()) return;
            document.getElementById("spectatorLinkInput").value = buildSpectatorShareUrl();
            document.getElementById("copyFeedbackText").classList.add("hidden");
            document.getElementById("shareSpectatorModal").classList.remove("hidden");
            copySpectatorLink(true);
        }

        function closeShareSpectatorModal() {
            document.getElementById("shareSpectatorModal").classList.add("hidden");
        }

        function copySpectatorLink(isAuto = false) {
            const input = document.getElementById("spectatorLinkInput");
            const feedback = document.getElementById("copyFeedbackText");
            if (!input) return;

            input.focus();
            input.select();
            input.setSelectionRange(0, 99999);

            let copied = false;
            try {
                copied = document.execCommand("copy");
            } catch (e) {
                copied = false;
            }

            if (feedback) {
                feedback.textContent = copied
                    ? (isAuto ? "¡Enlace de espectador copiado automáticamente!" : "¡Enlace copiado al portapapeles!")
                    : "Selecciona el enlace y cópialo manualmente.";
                feedback.classList.remove("hidden");
            }
            showToast(copied ? "¡Enlace copiado!" : "Enlace listo");
        }

        function showChallengePopup(name, avatar, tile, icon, text) {
            document.getElementById("challengeHeaderTag").textContent = "¡CASILLA ESPECIAL!";
            document.getElementById("challengeEmoji").textContent = icon || "🎁";
            document.getElementById("challengePlayerLabel").textContent = `${avatar} ${name}`;
            document.getElementById("challengeTileLabel").textContent = `Casilla #${tile}`;
            document.getElementById("challengePromptText").textContent = text;
            document.getElementById("challengeModal").classList.remove("hidden");
        }

        function showWinPopup(name, avatar) {
            document.getElementById("challengeHeaderTag").textContent = "¡GANADOR DEL STREAM!";
            document.getElementById("challengeEmoji").textContent = "👑";
            document.getElementById("challengePlayerLabel").textContent = `${avatar} ${name}`;
            document.getElementById("challengeTileLabel").textContent = "Casilla #100";
            document.getElementById("challengePromptText").textContent = "¡Llegó a la casilla 100 y ganó la partida!";
            document.getElementById("challengeModal").classList.remove("hidden");
        }

        function closeChallengeModal() {
            document.getElementById("challengeModal").classList.add("hidden");
        }

        function openSpecialListModal() {
            document.getElementById("specialListModal").classList.remove("hidden");
        }

        function closeSpecialListModal() {
            document.getElementById("specialListModal").classList.add("hidden");
        }

        function showToast(msg) {
            const stack = document.getElementById("toastStack");
            const toast = document.createElement("div");
            toast.className = "px-4 py-2.5 rounded-xl bg-zinc-900/95 border border-purple-500/50 text-white text-xs font-semibold shadow-xl";
            toast.textContent = msg;
            stack.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = "0";
                toast.style.transition = "opacity 0.25s ease";
                setTimeout(() => toast.remove(), 250);
            }, 2600);
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;");
        }

        window.addEventListener("DOMContentLoaded", () => {
            initPickersAndList();
            buildBoardGrid();
            loadSavedGameState();

            const sessionUnlocked = safeGetStorage(sessionStorage, SESSION_AUTH_KEY) === "1";

            if (sessionUnlocked) {
                isStreamerUnlocked = true;
                renderAll();
            } else {
                isStreamerUnlocked = false;
                renderAll();
                openStreamerPinModal();
            }

            startFirebaseRealtimeListener();
        });
    </script>
</body>
</html>
