```html
<!DOCTYPE html>
<html lang="ar" dir="rtl" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أبو جنا للأسماك | كفر الباز - عند المدرسة الإعدادي</title>

    <!-- خط Cairo من Google Fonts لدعم اللغة العربية بوضوح وأناقة -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">

    <!-- مكتبة أيقونات Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- مكتبة Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        cairo: ['Cairo', 'sans-serif'],
                    },
                    colors: {
                        ocean: {
                            950: '#020914',
                            900: '#041226',
                            800: '#08203e',
                            700: '#0e3461',
                            500: '#0ea5e9',
                            400: '#38bdf8',
                            300: '#00f2fe',
                        },
                        gold: {
                            300: '#fde68a',
                            400: '#fbbf24',
                            500: '#f59e0b',
                        }
                    },
                    animation: {
                        'float': 'floatSlow 5.5s ease-in-out infinite',
                        'float-delayed': 'floatSlow 7.5s ease-in-out 1.2s infinite',
                    },
                    keyframes: {
                        floatSlow: {
                            '0%, 100%': { transform: 'translateY(0px)' },
                            '50%': { transform: 'translateY(-12px)' },
                        }
                    }
                }
            }
        };
    </script>

    <style>
        body {
            font-family: 'Cairo', sans-serif;
            background-color: #020914;
            color: #f8fafc;
            overflow-x: hidden;
        }

        /* ==================== 1. الدخلة السينمائية الافتتاحية (Splash Screen) ==================== */
        #splash-screen {
            position: fixed;
            inset: 0;
            z-index: 9999;
            background: radial-gradient(circle at 50% 45%, #0b2d56 0%, #041328 58%, #01060e 100%);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            transition: opacity 0.8s cubic-bezier(0.22, 1, 0.36, 1), transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
        }

        #splash-screen.hide-splash {
            opacity: 0;
            transform: scale(1.12);
            pointer-events: none;
        }

        .ocean-rays {
            position: absolute;
            inset: -25%;
            background: repeating-conic-gradient(
                from 0deg at 50% -15%,
                rgba(0, 242, 254, 0.07) 0deg 7deg,
                transparent 7deg 22deg
            );
            animation: raysSweep 16s ease-in-out infinite;
            pointer-events: none;
        }

        @keyframes raysSweep {
            0%, 100% { transform: rotate(-4deg) scale(1.08); }
            50% { transform: rotate(4deg) scale(1.14); }
        }

        .fish-stage {
            position: relative;
            width: min(94vw, 560px);
            height: min(66vw, 390px);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        @media (min-width: 768px) {
            .fish-stage {
                width: 670px;
                height: 450px;
            }
        }

        .big-fish-motion {
            width: 100%;
            height: 100%;
            animation: swimToCenter 1.15s cubic-bezier(0.22, 1, 0.36, 1) forwards;
            filter: drop-shadow(0 24px 45px rgba(0, 242, 254, 0.32));
            transition: transform 0.9s cubic-bezier(0.65, 0, 0.35, 1), opacity 0.8s ease;
        }

        @keyframes swimToCenter {
            0% {
                transform: translateX(115vw) scale(0.65) rotate(-7deg);
                opacity: 0;
            }
            72% {
                transform: translateX(-14px) scale(1.03) rotate(1.5deg);
                opacity: 1;
            }
            100% {
                transform: translateX(0) scale(1) rotate(0deg);
                opacity: 1;
            }
        }

        #splash-screen.zoom-reveal .big-fish-motion {
            transform: scale(5.2) translateX(22%);
            opacity: 0;
        }

        #intro-tail {
            transform-origin: 298px 140px;
            animation: tailWave 0.6s ease-in-out infinite alternate;
        }

        @keyframes tailWave {
            0% { transform: rotate(-11deg) scaleX(0.95); }
            100% { transform: rotate(11deg) scaleX(1.04); }
        }

        #intro-fin {
            transform-origin: 205px 155px;
            animation: finWave 0.8s ease-in-out infinite alternate;
        }

        @keyframes finWave {
            0% { transform: rotate(-9deg); }
            100% { transform: rotate(15deg); }
        }

        #intro-upper-jaw {
            transform-origin: 158px 124px;
            transition: transform 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        #intro-lower-jaw {
            transform-origin: 162px 154px;
            transition: transform 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        #intro-mouth-glow {
            opacity: 0;
            transform: scale(0.2);
            transform-origin: 92px 142px;
            transition: all 0.75s ease;
        }

        .jaw-wide-open #intro-upper-jaw {
            transform: rotate(35deg) translateY(-9px);
        }

        .jaw-wide-open #intro-lower-jaw {
            transform: rotate(-42deg) translateY(11px);
        }

        .jaw-wide-open #intro-mouth-glow {
            opacity: 1;
            transform: scale(1.7);
        }

        #splash-burst-layer {
            position: absolute;
            inset: 0;
            pointer-events: none;
            z-index: 20;
            overflow: hidden;
        }

        .splash-particle {
            position: absolute;
            left: 34%;
            top: 43%;
            opacity: 0;
            will-change: transform, opacity;
            animation: shootFromMouth var(--dur, 1.5s) cubic-bezier(0.16, 1, 0.3, 1) forwards;
            animation-delay: var(--delay, 0s);
        }

        @keyframes shootFromMouth {
            0% {
                transform: translate(-50%, -50%) scale(0.1) rotate(0deg);
                opacity: 0;
            }
            15% { opacity: 1; }
            85% { opacity: 1; }
            100% {
                transform: translate(var(--tx), var(--ty)) scale(var(--scale, 2.8)) rotate(var(--rot, 25deg));
                opacity: 0;
            }
        }

        #splash-brand-box {
            opacity: 0;
            transform: scale(0.2) translateY(25px);
            transition: all 0.85s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        #splash-brand-box.visible {
            opacity: 1;
            transform: scale(1) translateY(0);
        }

        /* ==================== 2. فقاعات الخلفية والبطاقات الزجاجية ==================== */
        .bg-bubble {
            position: absolute;
            bottom: -40px;
            border-radius: 50%;
            background: radial-gradient(circle at 30% 30%, rgba(255, 255, 255, 0.35), rgba(0, 242, 254, 0.08));
            pointer-events: none;
            animation: bubbleUp var(--dur) linear infinite;
            opacity: 0;
        }

        @keyframes bubbleUp {
            0% { transform: translateY(0) scale(0.8); opacity: 0; }
            20% { opacity: 0.55; }
            80% { opacity: 0.25; }
            100% { transform: translateY(-108vh) scale(1.25); opacity: 0; }
        }

        .glass-panel {
            background: rgba(8, 32, 62, 0.58);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(56, 189, 248, 0.2);
            transition: border-color 0.3s ease, box-shadow 0.3s ease, transform 0.3s ease;
        }

        .glass-panel:hover {
            border-color: rgba(0, 242, 254, 0.5);
            box-shadow: 0 18px 40px -12px rgba(0, 242, 254, 0.2);
        }

        .gradient-title-aqua {
            background: linear-gradient(135deg, #ffffff 0%, #38bdf8 55%, #00f2fe 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .gradient-title-gold {
            background: linear-gradient(135deg, #fde68a 0%, #fbbf24 55%, #f59e0b 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .scroll-reveal {
            opacity: 0;
            transform: translateY(28px);
            transition: opacity 0.7s ease, transform 0.7s ease;
        }

        .scroll-reveal.revealed {
            opacity: 1;
            transform: translateY(0);
        }

        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #020914; }
        ::-webkit-scrollbar-thumb { background: #0e3461; border-radius: 999px; }
        ::-webkit-scrollbar-thumb:hover { background: #0ea5e9; }
    </style>
</head>
<body class="antialiased selection:bg-ocean-400 selection:text-ocean-950">

    <!-- ==================== الدخلة السينمائية الافتتاحية ==================== -->
    <div id="splash-screen">
        <div class="ocean-rays"></div>

        <!-- زر تخطي الدخلة -->
        <button onclick="dismissSplash()" class="absolute top-5 left-5 z-30 px-4 py-2 rounded-full bg-ocean-800/80 hover:bg-ocean-700 border border-ocean-400/30 text-ocean-300 hover:text-white text-xs sm:text-sm font-bold backdrop-blur-md transition flex items-center gap-2 cursor-pointer">
            <span>تخطي الدخلة</span>
            <i class="fa-solid fa-forward-step"></i>
        </button>

        <!-- طبقة خروج الأسماك والجمبري والليمون والفقاعات من فم السمكة -->
        <div id="splash-burst-layer"></div>

        <div class="relative z-10 flex flex-col items-center text-center px-4">
            <div id="splash-fish-stage" class="fish-stage">
                <div class="big-fish-motion">
                    <svg viewBox="0 0 380 280" class="w-full h-full overflow-visible" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <defs>
                            <linearGradient id="splashBodyGrad" x1="60" y1="60" x2="310" y2="220" gradientUnits="userSpaceOnUse">
                                <stop offset="0%" stop-color="#00f2fe"/>
                                <stop offset="45%" stop-color="#0284c7"/>
                                <stop offset="100%" stop-color="#08203e"/>
                            </linearGradient>
                            <linearGradient id="splashGoldGrad" x1="120" y1="40" x2="330" y2="230" gradientUnits="userSpaceOnUse">
                                <stop offset="0%" stop-color="#fde68a"/>
                                <stop offset="50%" stop-color="#f59e0b"/>
                                <stop offset="100%" stop-color="#b45309"/>
                            </linearGradient>
                            <radialGradient id="splashMouthGlow" cx="50%" cy="50%" r="50%">
                                <stop offset="0%" stop-color="#ffffff" stop-opacity="1"/>
                                <stop offset="38%" stop-color="#fde68a" stop-opacity="0.9"/>
                                <stop offset="72%" stop-color="#00f2fe" stop-opacity="0.75"/>
                                <stop offset="100%" stop-color="#0ea5e9" stop-opacity="0"/>
                            </radialGradient>
                        </defs>

                        <!-- الذيل المتحرك -->
                        <g id="intro-tail">
                            <path d="M295 140 L374 72 C358 116 358 164 374 208 L295 140 Z" fill="url(#splashGoldGrad)" stroke="#fde68a" stroke-width="2.2" stroke-linejoin="round"/>
                            <path d="M305 140 L356 98 M305 140 L360 140 M305 140 L356 182" stroke="#020914" stroke-width="2.2" stroke-opacity="0.35" stroke-linecap="round"/>
                        </g>

                        <!-- الزعنفتان العلوية والسفلية -->
                        <path d="M148 76 C180 22 248 28 275 86 C235 82 190 80 148 76 Z" fill="url(#splashGoldGrad)" stroke="#fde68a" stroke-width="2"/>
                        <path d="M185 202 C215 246 258 240 274 192 C240 198 210 200 185 202 Z" fill="url(#splashGoldGrad)" stroke="#fde68a" stroke-width="2"/>

                        <!-- توهج الفم -->
                        <circle id="intro-mouth-glow" cx="92" cy="142" r="65" fill="url(#splashMouthGlow)"/>
                        <path d="M82 138 C115 110 158 118 168 142 C158 168 115 172 82 138 Z" fill="#01060e"/>

                        <!-- جسم السمكة -->
                        <path d="M135 78 C205 64 275 95 305 140 C275 185 205 216 135 202 C145 165 145 115 135 78 Z" fill="url(#splashBodyGrad)" stroke="#38bdf8" stroke-width="2.8"/>

                        <!-- قشور لامعة -->
                        <path d="M178 106 C190 118 190 136 178 148 M204 98 C218 116 218 144 204 162 M230 104 C244 120 244 148 230 164 M254 114 C264 126 264 148 254 160" stroke="#fde68a" stroke-width="2.2" stroke-opacity="0.55" stroke-linecap="round"/>

                        <!-- الفك السفلي -->
                        <g id="intro-lower-jaw">
                            <path d="M56 146 C82 192 125 208 166 198 C158 175 155 160 158 148 C122 154 88 152 56 146 Z" fill="url(#splashGoldGrad)" stroke="#fde68a" stroke-width="2.2" stroke-linejoin="round"/>
                            <path d="M54 145 C72 153 95 153 114 149" stroke="#ffffff" stroke-width="3.5" stroke-linecap="round"/>
                        </g>

                        <!-- الفك العلوي والعين -->
                        <g id="intro-upper-jaw">
                            <path d="M50 138 C72 84 122 70 166 78 C158 102 156 122 160 142 C122 136 84 136 50 138 Z" fill="url(#splashBodyGrad)" stroke="#00f2fe" stroke-width="2.8" stroke-linejoin="round"/>
                            <path d="M49 138 C70 131 94 132 116 137" stroke="#fbbf24" stroke-width="4" stroke-linecap="round"/>
                            <path d="M150 92 C164 112 164 132 152 144" stroke="#fbbf24" stroke-width="3.5" stroke-linecap="round"/>
                            <circle cx="112" cy="108" r="15" fill="#ffffff" stroke="#020914" stroke-width="2.5"/>
                            <circle cx="108" cy="108" r="8.5" fill="#020914"/>
                            <circle cx="105" cy="105" r="3.5" fill="#00f2fe"/>
                        </g>

                        <!-- الزعنفة الجانبية -->
                        <g id="intro-fin">
                            <path d="M186 150 C216 138 242 156 234 184 C212 184 194 170 186 150 Z" fill="url(#splashGoldGrad)" stroke="#fde68a" stroke-width="2"/>
                        </g>
                    </svg>
                </div>
            </div>

            <!-- شعار أبو جنا الذي يظهر من الفم -->
            <div id="splash-brand-box" class="mt-2">
                <span class="inline-block px-4 py-1 rounded-full bg-gold-500/20 border border-gold-400/40 text-gold-400 font-black text-xs sm:text-sm mb-2">
                    🐟 أهلاً بيك في أبو جنا للأسماك 🐟
                </span>
                <h2 class="text-4xl sm:text-6xl font-black gradient-title-aqua drop-shadow-lg mb-2">
                    أبو جنا للأسماك
                </h2>
                <p class="text-gold-400 font-extrabold text-sm sm:text-base flex items-center justify-center gap-2">
                    <i class="fa-solid fa-location-dot"></i>
                    <span>كفر الباز - عند المدرسة الإعدادي</span>
                </p>
            </div>
        </div>
    </div>

    <!-- فقاعات البحر المتحركة في الخلفية -->
    <div id="bubbles-layer" class="fixed inset-0 pointer-events-none z-0 overflow-hidden"></div>

    <!-- ==================== الهيدر (شريط التنقل العلوي) ==================== -->
    <header class="fixed top-0 inset-x-0 z-40 py-3.5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="glass-panel rounded-2xl px-4 sm:px-6 py-3 flex items-center justify-between shadow-xl">
                <a href="#hero" class="flex items-center gap-3 group">
                    <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-ocean-400 to-ocean-700 flex items-center justify-center text-gold-400 shadow-md group-hover:scale-105 transition-transform shrink-0">
                        <i class="fa-solid fa-fish-fins text-xl"></i>
                    </div>
                    <div>
                        <span class="block text-lg sm:text-xl font-black text-white leading-none">أبو جنا للأسماك</span>
                        <span class="text-[11px] sm:text-xs text-gold-400 font-bold flex items-center gap-1 mt-1">
                            <i class="fa-solid fa-location-dot text-ocean-300"></i>
                            <span>كفر الباز - عند المدرسة الإعدادي</span>
                        </span>
                    </div>
                </a>

                <nav class="hidden lg:flex items-center gap-7 font-bold text-sm">
                    <a href="#hero" class="text-white hover:text-ocean-300 transition">الرئيسية</a>
                    <a href="#menu-section" class="text-slate-300 hover:text-ocean-300 transition">المنيو</a>
                    <a href="#location-section" class="text-slate-300 hover:text-gold-400 transition">العنوان والمواعيد</a>
                </nav>

                <div class="flex items-center gap-2 sm:gap-2.5">
                    <!-- زر إعادة تشغيل الدخلة -->
                    <button onclick="replayIntro()" title="إعادة تشغيل الدخلة" aria-label="إعادة تشغيل الدخلة" class="p-3 rounded-xl bg-ocean-800/85 hover:bg-ocean-700 text-gold-400 border border-gold-400/30 transition cursor-pointer group">
                        <i class="fa-solid fa-fish text-base sm:text-lg group-hover:rotate-12 transition-transform"></i>
                    </button>

                    <!-- زر سلة الطلبات -->
                    <button onclick="toggleDrawer()" title="سلة الطلبات" aria-label="سلة الطلبات" class="relative p-3 rounded-xl bg-ocean-800/85 hover:bg-ocean-700 text-ocean-300 border border-ocean-500/30 transition cursor-pointer group">
                        <i class="fa-solid fa-basket-shopping text-lg group-hover:scale-110 transition-transform"></i>
                        <span id="cart-count-badge" class="absolute -top-1.5 -right-1.5 w-5 h-5 rounded-full bg-gold-500 text-ocean-950 text-xs font-black flex items-center justify-center shadow">0</span>
                    </button>

                    <!-- زر اتصال مباشر -->
                    <a href="tel:+201033560378" title="اتصال مباشر +20 10 33560378" class="hidden sm:inline-flex items-center gap-2 bg-ocean-800/90 hover:bg-ocean-700 text-ocean-300 border border-ocean-400/30 font-extrabold px-3.5 py-2.5 rounded-xl transition text-sm">
                        <i class="fa-solid fa-phone"></i>
                        <span>اتصال</span>
                    </a>

                    <!-- زر واتساب مباشر -->
                    <a href="https://wa.me/201033560378?text=%D8%A3%D9%87%D9%84%D8%A7%D9%8B%20%D8%A3%D8%A8%D9%88%20%D8%AC%D9%86%D8%A7%20%D9%84%D9%84%D8%A3%D8%B3%D9%85%D8%A7%D9%83%20(%D9%83%D9%81%D8%B1%20%D8%A7%D9%84%D8%A8%D8%A7%D8%B2%20-%20%D8%B9%D9%86%D8%AF%20%D8%A7%D9%84%D9%85%D8%AF%D8%B1%D8%B3%D8%A9%20%D8%A7%D9%84%D8%A5%D8%B9%D8%AF%D8%A7%D8%AF%D9%8A)%D8%8C%20%D8%B9%D8%A7%D9%88%D8%B2%20%D8%A3%D8%B7%D9%84%D8%A8%20%D8%A3%D9%88%D8%B1%D8%AF%D8%B1%20%D8%B3%D9%85%D9%83%20%F0%9F%90%9F" target="_blank" rel="noopener" class="inline-flex items-center gap-2 bg-gradient-to-l from-emerald-500 to-teal-400 hover:from-emerald-400 hover:to-teal-300 text-ocean-950 font-extrabold px-4 py-2.5 rounded-xl shadow-lg shadow-emerald-500/25 transition transform hover:-translate-y-0.5 text-sm">
                        <i class="fa-brands fa-whatsapp text-lg"></i>
                        <span>واتساب</span>
                    </a>
                </div>
            </div>
        </div>
    </header>

    <!-- ==================== القسم البطل (Hero) ==================== -->
    <section id="hero" class="relative min-h-screen flex items-center pt-32 pb-24 overflow-hidden">
        <div class="absolute top-20 right-10 w-96 h-96 bg-ocean-500/20 rounded-full blur-[125px] pointer-events-none"></div>
        <div class="absolute bottom-12 left-10 w-96 h-96 bg-gold-500/10 rounded-full blur-[125px] pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 w-full">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">

                <div class="lg:col-span-7 text-center lg:text-right">
                    <div class="inline-flex flex-wrap items-center justify-center lg:justify-start gap-2 px-4 py-2 rounded-full bg-ocean-800/90 border border-gold-400/40 text-xs sm:text-sm font-bold mb-6 shadow-lg">
                        <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-ping"></span>
                        <span class="text-gold-400 font-black"><i class="fa-solid fa-location-dot ml-1"></i> كفر الباز - عند المدرسة الإعدادي</span>
                        <span class="text-slate-500 hidden sm:inline">|</span>
                        <span class="text-ocean-300">طازة يوم بيوم 🔥</span>
                    </div>

                    <h1 class="text-4xl sm:text-6xl lg:text-7xl font-black leading-tight mb-6">
                        <span class="block text-white">أصل الفسفور والطعم</span>
                        <span class="gradient-title-aqua">أبو جنا للأسماك</span>
                    </h1>

                    <p class="text-slate-300 text-lg sm:text-xl leading-relaxed mb-8 max-w-2xl mx-auto lg:mx-0">
                        "السمك الطازة ميتفوتش.. واللي يدوّق شغل <strong class="text-gold-400">أبو جنا للأسماك</strong> في <strong class="text-white">كفر الباز - عند المدرسة الإعدادي</strong> هيرجعله كل مرة!"
                        نقّي سمكتك وجمبريك بالواحدة، واختار تسويتك المفضلة واحنا نظبطلك أحلى سفرة.
                    </p>

                    <div class="flex flex-col sm:flex-row flex-wrap items-center justify-center lg:justify-start gap-3.5 mb-10">
                        <a href="#menu-section" class="w-full sm:w-auto px-7 py-4 rounded-2xl bg-gradient-to-l from-gold-500 to-gold-400 hover:from-gold-400 hover:to-amber-300 text-ocean-950 font-black text-base sm:text-lg shadow-xl shadow-gold-500/20 transition transform hover:-translate-y-1 flex items-center justify-center gap-2.5">
                            <span>استعرض المنيو</span>
                            <i class="fa-solid fa-fish"></i>
                        </a>

                        <a href="https://wa.me/201033560378?text=%D8%A3%D9%87%D9%84%D8%A7%D9%8B%20%D8%A3%D8%A8%D9%88%20%D8%AC%D9%86%D8%A7%20%D9%84%D9%84%D8%A3%D8%B3%D9%85%D8%A7%D9%83%20(%D9%83%D9%81%D8%B1%20%D8%A7%D9%84%D8%A8%D8%A7%D8%B2%20-%20%D8%B9%D9%86%D8%AF%20%D8%A7%D9%84%D9%85%D8%AF%D8%B1%D8%B3%D8%A9%20%D8%A7%D9%84%D8%A5%D8%B9%D8%AF%D8%A7%D8%AF%D9%8A)%D8%8C%20%D8%B9%D8%A7%D9%88%D8%B2%20%D8%A3%D8%B7%D9%84%D8%A8%20%D8%A3%D9%88%D8%B1%D8%AF%D8%B1%20%D8%B3%D9%85%D9%83%20%F0%9F%90%9F" target="_blank" rel="noopener" class="w-full sm:w-auto px-7 py-4 rounded-2xl bg-gradient-to-l from-emerald-500 to-teal-400 hover:from-emerald-400 hover:to-teal-300 text-ocean-950 font-black text-base sm:text-lg shadow-xl shadow-emerald-500/25 transition transform hover:-translate-y-1 flex items-center justify-center gap-2.5">
                            <i class="fa-brands fa-whatsapp text-2xl"></i>
                            <span>اطلب واتساب مباشر</span>
                        </a>

                        <a href="tel:+201033560378" class="w-full sm:w-auto px-6 py-4 rounded-2xl glass-panel hover:bg-ocean-800/80 text-ocean-300 font-extrabold text-base sm:text-lg transition flex items-center justify-center gap-2">
                            <i class="fa-solid fa-phone text-gold-400"></i>
                            <span dir="ltr">+20 10 33560378</span>
                        </a>
                    </div>

                    <div class="grid grid-cols-3 gap-3 sm:gap-6 max-w-xl mx-auto lg:mx-0 pt-4 border-t border-slate-800">
                        <div class="flex items-center gap-2.5">
                            <div class="w-10 h-10 rounded-xl bg-ocean-800 flex items-center justify-center text-ocean-300 shrink-0">
                                <i class="fa-solid fa-fire-burner"></i>
                            </div>
                            <div class="text-right">
                                <p class="font-bold text-white text-xs sm:text-sm">تسوية على مزاجك</p>
                                <p class="text-[11px] text-slate-400">مشوي، مقلي، سنجاري</p>
                            </div>
                        </div>
                        <div class="flex items-center gap-2.5">
                            <div class="w-10 h-10 rounded-xl bg-ocean-800 flex items-center justify-center text-gold-400 shrink-0">
                                <i class="fa-solid fa-fish-fins"></i>
                            </div>
                            <div class="text-right">
                                <p class="font-bold text-white text-xs sm:text-sm">بحري طازة</p>
                                <p class="text-[11px] text-slate-400">اختيار وتنظيف فوري</p>
                            </div>
                        </div>
                        <div class="flex items-center gap-2.5">
                            <div class="w-10 h-10 rounded-xl bg-ocean-800 flex items-center justify-center text-emerald-400 shrink-0">
                                <i class="fa-solid fa-location-dot"></i>
                            </div>
                            <div class="text-right">
                                <p class="font-bold text-white text-xs sm:text-sm">كفر الباز</p>
                                <p class="text-[11px] text-slate-400">عند المدرسة الإعدادي</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="lg:col-span-5 relative">
                    <div class="relative mx-auto max-w-md lg:max-w-none">
                        <div class="relative rounded-3xl overflow-hidden border-2 border-ocean-400/30 shadow-2xl shadow-ocean-500/20 animate-float">
                            <img
                                src="https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?auto=format&fit=crop&w=900&q=85"
                                alt="سمك طازة من أبو جنا للأسماك"
                                onerror="this.src='https://placehold.co/800x600/08203e/38bdf8?text=أبو+جنا+للأسماك'"
                                class="w-full h-[380px] sm:h-[450px] object-cover transform hover:scale-105 transition duration-700"
                            >
                            <div class="absolute inset-0 bg-gradient-to-t from-ocean-950 via-transparent to-transparent"></div>
                            <div class="absolute bottom-5 inset-x-5 glass-panel rounded-2xl p-4 flex items-center justify-between">
                                <div>
                                    <span class="text-xs text-gold-400 font-bold block">صيادين وسفرة عامرة 🐟</span>
                                    <h3 class="text-white font-black text-base sm:text-lg">أبو جنا للأسماك</h3>
                                </div>
                                <span class="px-3 py-1.5 rounded-xl bg-ocean-400/20 text-ocean-300 font-black text-xs sm:text-sm border border-ocean-400/30">
                                    طازة يومياً
                                </span>
                            </div>
                        </div>

                        <div class="hidden sm:flex items-center gap-3 glass-panel rounded-2xl p-3.5 absolute -bottom-6 -right-6 shadow-xl animate-float-delayed">
                            <img
                                src="https://images.unsplash.com/photo-1565680018434-b513d5e5fd47?auto=format&fit=crop&w=200&q=80"
                                alt="جمبري جامبو"
                                onerror="this.src='https://placehold.co/100x100/08203e/fbbf24?text=جمبري'"
                                class="w-16 h-16 rounded-xl object-cover border border-gold-400/40"
                            >
                            <div>
                                <p class="text-white font-extrabold text-sm">جمبري وسبيط وطواجن</p>
                                <p class="text-xs text-gold-400 font-bold">تجهيز سريع للطلبات ⚡</p>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>

        <!-- موجة بحرية فاصلة SVG -->
        <div class="absolute bottom-0 inset-x-0 overflow-hidden leading-none pointer-events-none">
            <svg class="relative block w-full h-12 sm:h-20" viewBox="0 0 1200 120" preserveAspectRatio="none">
                <path d="M321.39,56.44c58-10.79,114.16-30.13,172-41.86,82.39-16.72,168.19-17.73,250.45-.39C823.78,31,906.67,72,985.66,92.83c70.05,18.48,146.53,26.09,214.34,3V120H0V95.8C59.71,118.08,130.83,119.83,192.39,105.7,236.4,95.6,278.4,72.4,321.39,56.44Z" fill="#041226"></path>
            </svg>
        </div>
    </section>

    <!-- ==================== المنيو التفاعلي ==================== -->
    <section id="menu-section" class="py-20 bg-ocean-900 relative z-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-12 scroll-reveal">
                <span class="text-ocean-300 font-bold text-sm block mb-2">
                    <i class="fa-solid fa-anchor ml-1"></i> منيو أبو جنا للأسماك
                </span>
                <h2 class="text-3xl sm:text-5xl font-black text-white mb-4">
                    اختار الصنف <span class="gradient-title-aqua">وطريقة التسوية</span>
                </h2>
                <p class="text-slate-300 text-base sm:text-lg">
                    كل صنف تقدر تختار تسويته (مشوي ردة، زيت وليمون، سنجاري، مقلي مقرمش، نيء متنضف) وتضيفه للسلة أو تطلبه فوراً على الواتساب.
                </p>
            </div>

            <!-- أزرار تصفية المنيو -->
            <div class="flex flex-wrap items-center justify-center gap-3 mb-12 scroll-reveal" id="menu-filter-bar">
                <button onclick="setMenuFilter('all')" data-filter="all" class="filter-chip px-6 py-2.5 rounded-xl font-bold text-sm transition cursor-pointer bg-ocean-400 text-ocean-950 shadow-lg shadow-ocean-400/25">
                    الكل 🌊
                </button>
                <button onclick="setMenuFilter('fish')" data-filter="fish" class="filter-chip px-6 py-2.5 rounded-xl font-bold text-sm transition cursor-pointer glass-panel text-slate-200 hover:text-white">
                    أسماك بحر 🐟
                </button>
                <button onclick="setMenuFilter('shrimp')" data-filter="shrimp" class="filter-chip px-6 py-2.5 rounded-xl font-bold text-sm transition cursor-pointer glass-panel text-slate-200 hover:text-white">
                    جمبري وسبيط 🦐
                </button>
                <button onclick="setMenuFilter('casserole')" data-filter="casserole" class="filter-chip px-6 py-2.5 rounded-xl font-bold text-sm transition cursor-pointer glass-panel text-slate-200 hover:text-white">
                    طواجن سي فود 🥘
                </button>
            </div>

            <!-- شبكة أصناف المنيو -->
            <div id="menu-items-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8"></div>
        </div>

        <!-- موجة بحرية فاصلة SVG -->
        <div class="relative mt-20 overflow-hidden leading-none pointer-events-none">
            <svg class="relative block w-full h-12 sm:h-16" viewBox="0 0 1200 120" preserveAspectRatio="none">
                <path d="M321.39,56.44c58-10.79,114.16-30.13,172-41.86,82.39-16.72,168.19-17.73,250.45-.39C823.78,31,906.67,72,985.66,92.83c70.05,18.48,146.53,26.09,214.34,3V120H0V95.8C59.71,118.08,130.83,119.83,192.39,105.7,236.4,95.6,278.4,72.4,321.39,56.44Z" fill="#020914"></path>
            </svg>
        </div>
    </section>

    <!-- ==================== قسم العنوان والمواعيد ==================== -->
    <section id="location-section" class="py-16 bg-ocean-950 relative z-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="glass-panel rounded-3xl p-8 sm:p-10 border border-ocean-400/30 scroll-reveal">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div class="lg:col-span-5 text-center lg:text-right">
                        <div class="w-16 h-16 rounded-2xl bg-gold-500/20 border border-gold-400/40 text-gold-400 flex items-center justify-center text-3xl mx-auto lg:mx-0 mb-4">
                            <i class="fa-solid fa-location-dot"></i>
                        </div>
                        <span class="text-ocean-300 font-bold text-sm block mb-1">مستنيينكم تنورونا</span>
                        <h3 class="text-2xl sm:text-3xl font-black text-white mb-2">أبو جنا للأسماك</h3>
                        <p class="text-gold-400 font-black text-xl mb-3">
                            كفر الباز - عند المدرسة الإعدادي
                        </p>
                        <p class="text-slate-300 text-sm leading-relaxed">
                            موقعنا في كفر الباز بجوار المدرسة الإعدادي مباشرة — اطلب أونلاين أو شرفنا بنفسك.
                        </p>
                    </div>

                    <div class="lg:col-span-7 space-y-4">
                        <div class="p-5 rounded-2xl bg-ocean-900/90 border border-ocean-500/25 flex flex-col sm:flex-row items-center justify-between gap-4">
                            <div class="flex items-center gap-3">
                                <div class="w-12 h-12 rounded-xl bg-emerald-500/20 text-emerald-400 flex items-center justify-center text-2xl shrink-0">
                                    <i class="fa-brands fa-whatsapp"></i>
                                </div>
                                <div>
                                    <span class="text-xs text-slate-400 block font-bold">رقم الطلبات والواتساب:</span>
                                    <a href="https://wa.me/201033560378?text=%D8%A3%D9%87%D9%84%D8%A7%D9%8B%20%D8%A3%D8%A8%D9%88%20%D8%AC%D9%86%D8%A7%20%D9%84%D9%84%D8%A3%D8%B3%D9%85%D8%A7%D9%83%20(%D9%83%D9%81%D8%B1%20%D8%A7%D9%84%D8%A8%D8%A7%D8%B2%20-%20%D8%B9%D9%86%D8%AF%20%D8%A7%D9%84%D9%85%D8%AF%D8%B1%D8%B3%D8%A9%20%D8%A7%D9%84%D8%A5%D8%B9%D8%AF%D8%A7%D8%AF%D9%8A)%D8%8C%20%D8%B9%D8%A7%D9%88%D8%B2%20%D8%A3%D8%B7%D9%84%D8%A8%20%D8%A3%D9%88%D8%B1%D8%AF%D8%B1%20%D8%B3%D9%85%D9%83%20%F0%9F%90%9F" target="_blank" rel="noopener" dir="ltr" class="text-xl sm:text-2xl font-black text-emerald-400 hover:text-emerald-300 transition">
                                        +20 10 33560378
                                    </a>
                                </div>
                            </div>

                            <div class="flex flex-wrap items-center gap-2 w-full sm:w-auto">
                                <a href="https://www.google.com/maps/search/?api=1&query=%D9%83%D9%81%D8%B1+%D8%A7%D9%84%D8%A8%D8%A7%D8%B2+%D8%A7%D9%84%D9%85%D8%AF%D8%B1%D8%B3%D8%A9+%D8%A7%D9%84%D8%A5%D8%B9%D8%AF%D8%A7%D8%AF%D9%8A" target="_blank" rel="noopener" class="flex-1 sm:flex-initial px-4 py-3 rounded-xl bg-ocean-800 hover:bg-ocean-700 border border-ocean-400/30 text-ocean-300 font-black text-xs sm:text-sm transition flex items-center justify-center gap-2">
                                    <i class="fa-solid fa-map-location-dot text-gold-400"></i>
                                    <span>خرائط جوجل</span>
                                </a>
                                <a href="https://wa.me/201033560378?text=%D8%A3%D9%87%D9%84%D8%A7%D9%8B%20%D8%A3%D8%A8%D9%88%20%D8%AC%D9%86%D8%A7%20%D9%84%D9%84%D8%A3%D8%B3%D9%85%D8%A7%D9%83%20(%D9%83%D9%81%D8%B1%20%D8%A7%D9%84%D8%A8%D8%A7%D8%B2%20-%20%D8%B9%D9%86%D8%AF%20%D8%A7%D9%84%D9%85%D8%AF%D8%B1%D8%B3%D8%A9%20%D8%A7%D9%84%D8%A5%D8%B9%D8%AF%D8%A7%D8%AF%D9%8A)%D8%8C%20%D8%B9%D8%A7%D9%88%D8%B2%20%D8%A3%D8%B7%D9%84%D8%A8%20%D8%A3%D9%88%D8%B1%D8%AF%D8%B1%20%D8%B3%D9%85%D9%83%20%F0%9F%90%9F" target="_blank" rel="noopener" class="flex-1 sm:flex-initial px-5 py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-ocean-950 font-black text-xs sm:text-sm transition flex items-center justify-center gap-2">
                                    <i class="fa-brands fa-whatsapp text-lg"></i>
                                    <span>توجيه واتساب</span>
                                </a>
                            </div>
                        </div>

                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-slate-200 text-sm font-bold px-2">
                            <div class="flex items-center gap-2.5">
                                <i class="fa-regular fa-clock text-ocean-400 text-lg"></i>
                                <span>مواعيد العمل: يومياً من ١١ صباحاً حتى ٢ بعد منتصف الليل</span>
                            </div>
                            <a href="tel:+201033560378" class="text-gold-400 hover:underline flex items-center gap-1.5">
                                <i class="fa-solid fa-phone"></i>
                                <span>اتصال مباشر</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== الفوتر ==================== -->
    <footer class="bg-ocean-900 border-t border-slate-800 py-10 relative z-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6 text-center md:text-right">
            <div>
                <h4 class="text-xl font-black text-white gradient-title-gold">أبو جنا للأسماك</h4>
                <p class="text-slate-300 text-sm font-bold mt-1">
                    <i class="fa-solid fa-location-dot text-gold-400 ml-1"></i>
                    كفر الباز - عند المدرسة الإعدادي
                </p>
            </div>
            <div class="flex flex-wrap items-center justify-center gap-4 text-sm font-bold">
                <a href="https://wa.me/201033560378" target="_blank" rel="noopener" dir="ltr" class="text-emerald-400 hover:underline flex items-center gap-1.5">
                    <i class="fa-brands fa-whatsapp text-lg"></i>
                    <span>+20 10 33560378</span>
                </a>
                <span class="text-slate-600">|</span>
                <a href="tel:+201033560378" dir="ltr" class="text-ocean-300 hover:underline flex items-center gap-1.5">
                    <i class="fa-solid fa-phone"></i>
                    <span>+20 10 33560378</span>
                </a>
            </div>
            <p class="text-xs text-slate-400">
                © ٢٠٢٦ أبو جنا للأسماك — جميع الحقوق محفوظة
            </p>
        </div>
    </footer>

    <!-- ==================== سلة الطلبات الجانبية (Drawer) ==================== -->
    <div id="drawer-backdrop" onclick="toggleDrawer()" class="fixed inset-0 bg-black/70 backdrop-blur-sm z-50 hidden opacity-0 transition-opacity duration-300"></div>

    <aside id="cart-drawer" class="fixed top-0 left-0 h-full w-full max-w-md bg-ocean-900 border-r border-ocean-500/30 z-50 transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="p-5 border-b border-slate-800 flex items-center justify-between bg-ocean-950/70">
            <div>
                <div class="flex items-center gap-2.5">
                    <i class="fa-solid fa-basket-shopping text-ocean-300 text-xl"></i>
                    <h3 class="text-xl font-black text-white">سلة طلبات أبو جنا</h3>
                </div>
                <span class="text-[11px] text-gold-400 font-bold block mt-0.5">كفر الباز - عند المدرسة الإعدادي</span>
            </div>
            <button onclick="toggleDrawer()" aria-label="إغلاق السلة" class="w-9 h-9 rounded-xl bg-slate-800 hover:bg-red-500/20 hover:text-red-400 text-slate-300 flex items-center justify-center transition cursor-pointer">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div id="drawer-items-list" class="flex-1 overflow-y-auto p-5 space-y-4"></div>

        <div class="p-5 border-t border-slate-800 bg-ocean-950/85 space-y-4">
            <div class="rounded-2xl bg-ocean-900/90 border border-ocean-500/20 p-3.5 flex items-center justify-between text-sm">
                <span class="text-slate-300 font-bold">إجمالي الكميات:</span>
                <span id="drawer-total-qty" class="font-black text-gold-400">0</span>
            </div>

            <div class="space-y-2.5">
                <input type="text" id="order-customer-name" placeholder="اسمك الكريم" class="w-full px-4 py-2.5 rounded-xl bg-ocean-900 border border-slate-700 text-white text-sm focus:outline-none focus:border-ocean-400">
                <input type="tel" id="order-customer-phone" placeholder="رقم هاتفك للتواصل" class="w-full px-4 py-2.5 rounded-xl bg-ocean-900 border border-slate-700 text-white text-sm focus:outline-none focus:border-ocean-400 text-right">
                <input type="text" id="order-customer-address" placeholder="عنوان التوصيل بالتفصيل" class="w-full px-4 py-2.5 rounded-xl bg-ocean-900 border border-slate-700 text-white text-sm focus:outline-none focus:border-ocean-400">
            </div>

            <button onclick="sendCartToWhatsapp()" class="w-full py-3.5 rounded-xl bg-gradient-to-l from-emerald-500 to-teal-400 hover:from-emerald-400 hover:to-teal-300 text-ocean-950 font-black text-base shadow-lg transition cursor-pointer flex items-center justify-center gap-2">
                <i class="fa-brands fa-whatsapp text-xl"></i>
                <span>إرسال الطلب على واتساب</span>
            </button>
        </div>
    </aside>

    <!-- رسالة تنبيه سريعة (Toast) -->
    <div id="status-toast" class="fixed bottom-6 right-6 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="glass-panel border-ocean-400/50 rounded-2xl px-5 py-3.5 shadow-2xl flex items-center gap-3">
            <div class="w-8 h-8 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center">
                <i class="fa-solid fa-check"></i>
            </div>
            <p id="status-toast-text" class="text-white font-bold text-sm"></p>
        </div>
    </div>

    <!-- زر واتساب عائم أسفل الشاشة -->
    <a href="https://wa.me/201033560378?text=%D8%A3%D9%87%D9%84%D8%A7%D9%8B%20%D8%A3%D8%A8%D9%88%20%D8%AC%D9%86%D8%A7%20%D9%84%D9%84%D8%A3%D8%B3%D9%85%D8%A7%D9%83%20(%D9%83%D9%81%D8%B1%20%D8%A7%D9%84%D8%A8%D8%A7%D8%B2%20-%20%D8%B9%D9%86%D8%AF%20%D8%A7%D9%84%D9%85%D8%AF%D8%B1%D8%B3%D8%A9%20%D8%A7%D9%84%D8%A5%D8%B9%D8%AF%D8%A7%D8%AF%D9%8A)%D8%8C%20%D8%B9%D8%A7%D9%88%D8%B2%20%D8%A3%D8%B7%D9%84%D8%A8%20%D8%A3%D9%88%D8%B1%D8%AF%D8%B1%20%D8%B3%D9%85%D9%83%20%F0%9F%90%9F" target="_blank" rel="noopener" aria-label="تواصل واتساب مع أبو جنا للأسماك" class="fixed bottom-6 left-6 z-40 flex items-center gap-2.5 bg-gradient-to-l from-emerald-500 to-teal-400 hover:from-emerald-400 hover:to-teal-300 text-ocean-950 font-black px-4 py-3.5 rounded-full shadow-2xl shadow-emerald-500/40 transition transform hover:scale-105">
        <i class="fa-brands fa-whatsapp text-2xl"></i>
        <span class="hidden sm:inline text-sm">واتساب أبو جنا</span>
    </a>

    <!-- ==================== كود JavaScript ==================== -->
    <script>
        const SHOP_WHATSAPP = '201033560378';
        const SHOP_ADDRESS = 'كفر الباز - عند المدرسة الإعدادي';

        const COOKING_STYLES = [
            'مشوي ردة',
            'زيت وليمون',
            'سنجاري',
            'مقلي مقرمش',
            'نيء متنضف'
        ];

        const MENU_ITEMS = [
            {
                id: 1,
                name: 'سمك دنيس طازج',
                category: 'fish',
                unit: 'كيلو',
                badge: 'الأكثر طلباً ⭐',
                tagline: 'طعم بحر أصيل ولحم طري يذوب في الفم بأي تسوية تختارها.',
                image: 'https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?auto=format&fit=crop&w=750&q=80'
            },
            {
                id: 2,
                name: 'جمبري جامبو',
                category: 'shrimp',
                unit: 'كيلو',
                badge: 'فسفور عالي ⚡',
                tagline: 'حجم جامبو مميز يتشوي أو يتقلي أو ينزل في الطاجن على أصوله.',
                image: 'https://images.unsplash.com/photo-1565680018434-b513d5e5fd47?auto=format&fit=crop&w=750&q=80'
            },
            {
                id: 3,
                name: 'بوري مبطرخ',
                category: 'fish',
                unit: 'كيلو',
                badge: 'طازة اليوم 🐟',
                tagline: 'مبطرخ ويشرف أي سفرة مشوي ردة أو سنجاري بتتبيلة أبو جنا.',
                image: 'https://images.unsplash.com/photo-1534604973900-c43ab4c2e0ab?auto=format&fit=crop&w=750&q=80'
            },
            {
                id: 4,
                name: 'قاروص بحر',
                category: 'fish',
                unit: 'كيلو',
                badge: 'اختيار العزومات 🏆',
                tagline: 'قوام مثالي ونكهة بحرية غنية تناسب الغدا والعزومات.',
                image: 'https://images.unsplash.com/photo-1580476262798-bddd9f4b7369?auto=format&fit=crop&w=750&q=80'
            },
            {
                id: 5,
                name: 'سبيط وكاليماري',
                category: 'shrimp',
                unit: 'كيلو',
                badge: 'قرمشة مميزة 🔥',
                tagline: 'حلقات سبيط مقرمشة ومجهزة بعناية حسب ذوقك.',
                image: 'https://images.unsplash.com/photo-1599487488170-d11ec9c172f0?auto=format&fit=crop&w=750&q=80'
            },
            {
                id: 6,
                name: 'طاجن سي فود أبو جنا',
                category: 'casserole',
                unit: 'طاجن',
                badge: 'طاجن ساخن 🥘',
                tagline: 'تشكيلة بحرية شهية بتجهيز مميز يفتح النفس.',
                image: 'https://images.unsplash.com/photo-1559737558-2f5a35f4523b?auto=format&fit=crop&w=750&q=80'
            }
        ];

        let cartItems = [];
        let introTimerHandles = [];

        // تشغيل الدخلة السينمائية بالسمكة الكبيرة
        function startIntroSequence() {
            const splash = document.getElementById('splash-screen');
            const stage = document.getElementById('splash-fish-stage');
            const brandBox = document.getElementById('splash-brand-box');
            const burstLayer = document.getElementById('splash-burst-layer');

            if (!splash || !stage) return;

            introTimerHandles.forEach(id => clearTimeout(id));
            introTimerHandles = [];

            splash.classList.remove('hide-splash', 'zoom-reveal');
            stage.classList.remove('jaw-wide-open');
            if (brandBox) brandBox.classList.remove('visible');
            if (burstLayer) burstLayer.innerHTML = '';

            // 1. فتح الفم بزاوية واسعة بعد وصول السمكة للمنتصف
            introTimerHandles.push(setTimeout(() => {
                stage.classList.add('jaw-wide-open');
            }, 1150));

            // 2. اندفاع الأسماك والجمبري والليمون والفقاعات من الفم
            introTimerHandles.push(setTimeout(() => {
                emitMouthBurst();
            }, 1500));

            // 3. إظهار شعار أبو جنا
            introTimerHandles.push(setTimeout(() => {
                if (brandBox) brandBox.classList.add('visible');
            }, 2100));

            // 4. زوم ناعم يكشف الموقع
            introTimerHandles.push(setTimeout(() => {
                splash.classList.add('zoom-reveal');
            }, 3700));

            introTimerHandles.push(setTimeout(() => {
                dismissSplash();
            }, 4450));
        }

        function emitMouthBurst() {
            const container = document.getElementById('splash-burst-layer');
            if (!container) return;

            const creatures = [
                createMiniFish('#00f2fe', '#fbbf24'),
                createMiniFish('#fbbf24', '#f97316'),
                createMiniFish('#38bdf8', '#ffffff'),
                createMiniFish('#34d399', '#0ea5e9'),
                createMiniShrimp(),
                createLemonWheel()
            ];

            for (let i = 0; i < 28; i++) {
                const node = document.createElement('div');
                node.className = 'splash-particle';

                const angle = (Math.PI * 2 * i) / 28 + (Math.random() * 0.35 - 0.175);
                const radius = 260 + Math.random() * 410;
                const tx = Math.cos(angle) * radius - 65;
                const ty = Math.sin(angle) * radius;
                const rot = (Math.random() * 60 - 30) + 'deg';
                const scale = (1.9 + Math.random() * 1.7).toFixed(2);
                const delay = (Math.random() * 0.45).toFixed(2) + 's';
                const dur = (1.3 + Math.random() * 0.6).toFixed(2) + 's';

                node.style.setProperty('--tx', `${tx}px`);
                node.style.setProperty('--ty', `${ty}px`);
                node.style.setProperty('--rot', rot);
                node.style.setProperty('--scale', scale);
                node.style.setProperty('--delay', delay);
                node.style.setProperty('--dur', dur);

                if (i % 4 === 3) {
                    const bubbleSize = 18 + Math.random() * 24;
                    node.innerHTML = `<div style="width:${bubbleSize}px;height:${bubbleSize}px;border-radius:50%;background:radial-gradient(circle at 30% 30%, #fff, rgba(0,242,254,0.45));border:1px solid rgba(255,255,255,0.7);"></div>`;
                } else {
                    const size = 48 + Math.random() * 20;
                    node.style.width = `${size}px`;
                    node.style.height = `${size}px`;
                    node.innerHTML = creatures[i % creatures.length];
                }

                container.appendChild(node);
            }
        }

        function createMiniFish(mainColor, tailColor) {
            return `<svg viewBox="0 0 64 44" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-full h-full">
                <path d="M50 22 L62 10 V34 L50 22 Z" fill="${tailColor}"/>
                <path d="M6 22 C14 8 36 8 52 22 C36 36 14 36 6 22 Z" fill="${mainColor}"/>
                <circle cx="16" cy="19" r="2.5" fill="#020914"/>
                <circle cx="15" cy="18" r="1" fill="#ffffff"/>
            </svg>`;
        }

        function createMiniShrimp() {
            return `<svg viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-full h-full">
                <path d="M44 18 C24 12 12 26 16 42 C19 52 30 54 36 46 C31 45 27 40 28 34 C29 27 37 25 44 26 L52 16 L44 18 Z" fill="#fb923c" stroke="#fde047" stroke-width="2"/>
                <path d="M36 46 L44 54 L34 55 L36 46 Z" fill="#f97316"/>
                <circle cx="43" cy="21" r="2" fill="#020914"/>
            </svg>`;
        }

        function createLemonWheel() {
            return `<svg viewBox="0 0 50 50" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-full h-full">
                <circle cx="25" cy="25" r="22" fill="#facc15" stroke="#fef08a" stroke-width="3"/>
                <circle cx="25" cy="25" r="17" fill="#fef9c3"/>
                <path d="M25 8 V42 M8 25 H42 M13 13 L37 37 M37 13 L13 37" stroke="#facc15" stroke-width="2.5"/>
            </svg>`;
        }

        function dismissSplash() {
            const splash = document.getElementById('splash-screen');
            if (!splash) return;
            introTimerHandles.forEach(id => clearTimeout(id));
            splash.classList.add('hide-splash');
        }

        function replayIntro() {
            window.scrollTo({ top: 0, behavior: 'smooth' });
            startIntroSequence();
        }

        // توليد فقاعات الخلفية
        function renderBackgroundBubbles() {
            const layer = document.getElementById('bubbles-layer');
            if (!layer) return;
            for (let i = 0; i < 16; i++) {
                const b = document.createElement('div');
                b.className = 'bg-bubble';
                const sz = 10 + Math.random() * 26;
                b.style.width = `${sz}px`;
                b.style.height = `${sz}px`;
                b.style.left = `${Math.random() * 100}%`;
                b.style.setProperty('--dur', `${8 + Math.random() * 11}s`);
                b.style.animationDelay = `${Math.random() * 7}s`;
                layer.appendChild(b);
            }
        }

        // عرض المنيو حسب الفلتر
        function renderMenuGrid(filter = 'all') {
            const grid = document.getElementById('menu-items-grid');
            if (!grid) return;

            const list = filter === 'all'
                ? MENU_ITEMS
                : MENU_ITEMS.filter(item => item.category === filter);

            grid.innerHTML = list.map(item => `
                <article class="glass-panel rounded-3xl overflow-hidden flex flex-col justify-between hover:-translate-y-1.5 group">
                    <div>
                        <div class="relative h-56 overflow-hidden">
                            <img
                                src="${item.image}"
                                alt="${item.name}"
                                onerror="this.src='https://placehold.co/600x400/08203e/38bdf8?text=${encodeURIComponent(item.name)}'"
                                class="w-full h-full object-cover group-hover:scale-110 transition duration-700"
                            >
                            <div class="absolute inset-0 bg-gradient-to-t from-ocean-950/90 via-transparent to-transparent"></div>
                            <span class="absolute top-3 right-3 px-3 py-1 rounded-full bg-ocean-950/80 border border-ocean-400/30 text-ocean-300 text-xs font-bold">
                                ${item.badge}
                            </span>
                            <div class="absolute bottom-3 inset-x-4">
                                <h3 class="text-xl font-black text-white">${item.name}</h3>
                            </div>
                        </div>

                        <div class="p-5">
                            <p class="text-slate-300 text-sm leading-relaxed mb-4 min-h-[42px]">
                                ${item.tagline}
                            </p>
                            <div>
                                <label for="style-${item.id}" class="block text-xs text-slate-400 font-bold mb-1.5">طريقة التسوية:</label>
                                <select id="style-${item.id}" class="w-full px-3 py-2.5 rounded-xl bg-ocean-950/85 border border-slate-700 text-white text-xs sm:text-sm font-bold focus:outline-none focus:border-ocean-400">
                                    ${COOKING_STYLES.map(style => `<option value="${style}">${style}</option>`).join('')}
                                </select>
                            </div>
                        </div>
                    </div>

                    <div class="px-5 pb-5 pt-3 border-t border-slate-800/80 flex items-center gap-2">
                        <button onclick="orderSingleWhatsapp(${item.id})" class="px-3.5 py-2.5 rounded-xl bg-emerald-500/20 hover:bg-emerald-500 text-emerald-300 hover:text-ocean-950 border border-emerald-400/40 font-extrabold text-xs transition flex items-center gap-1.5 cursor-pointer">
                            <i class="fa-brands fa-whatsapp text-base"></i>
                            <span>واتساب</span>
                        </button>
                        <button onclick="addItemToCart(${item.id})" class="flex-1 px-4 py-2.5 rounded-xl bg-ocean-500 hover:bg-ocean-400 text-ocean-950 font-extrabold text-xs sm:text-sm transition flex items-center justify-center gap-1.5 cursor-pointer shadow-md">
                            <i class="fa-solid fa-plus"></i>
                            <span>إضافة للسلة</span>
                        </button>
                    </div>
                </article>
            `).join('');
        }

        function setMenuFilter(filter) {
            document.querySelectorAll('.filter-chip').forEach(btn => {
                const isSelected = btn.dataset.filter === filter;
                btn.className = isSelected
                    ? 'filter-chip px-6 py-2.5 rounded-xl font-bold text-sm transition cursor-pointer bg-ocean-400 text-ocean-950 shadow-lg shadow-ocean-400/25'
                    : 'filter-chip px-6 py-2.5 rounded-xl font-bold text-sm transition cursor-pointer glass-panel text-slate-200 hover:text-white';
            });
            renderMenuGrid(filter);
        }

        function orderSingleWhatsapp(itemId) {
            const product = MENU_ITEMS.find(p => p.id === itemId);
            if (!product) return;

            const selectEl = document.getElementById(`style-${itemId}`);
            const chosenStyle = selectEl ? selectEl.value : COOKING_STYLES[0];

            const text =
                `🐟 *طلب من أبو جنا للأسماك* 🐟\n` +
                `📍 *العنوان:* ${SHOP_ADDRESS}\n\n` +
                `• *الصنف:* ${product.name}\n` +
                `• *طريقة التسوية:* ${chosenStyle}\n` +
                `• *الوحدة:* ${product.unit}\n\n` +
                `برجاء تأكيد الطلب.`;

            window.open(`https://wa.me/${SHOP_WHATSAPP}?text=${encodeURIComponent(text)}`, '_blank');
        }

        // إدارة سلة الطلبات
        function addItemToCart(itemId) {
            const product = MENU_ITEMS.find(p => p.id === itemId);
            if (!product) return;

            const selectEl = document.getElementById(`style-${itemId}`);
            const chosenStyle = selectEl ? selectEl.value : COOKING_STYLES[0];

            const existing = cartItems.findIndex(c => c.id === itemId && c.style === chosenStyle);
            if (existing > -1) {
                cartItems[existing].qty += 1;
            } else {
                cartItems.push({
                    id: product.id,
                    name: product.name,
                    unit: product.unit,
                    style: chosenStyle,
                    qty: 1
                });
            }

            refreshCartUI();
            showToast(`تمت إضافة "${product.name}" (${chosenStyle}) إلى السلة.`);
        }

        function changeItemQty(index, delta) {
            if (!cartItems[index]) return;
            cartItems[index].qty += delta;
            if (cartItems[index].qty <= 0) {
                cartItems.splice(index, 1);
            }
            refreshCartUI();
        }

        function removeCartItem(index) {
            if (!cartItems[index]) return;
            cartItems.splice(index, 1);
            refreshCartUI();
            showToast('تم حذف الصنف من السلة.');
        }

        function refreshCartUI() {
            const badge = document.getElementById('cart-count-badge');
            const listEl = document.getElementById('drawer-items-list');
            const totalQtyEl = document.getElementById('drawer-total-qty');

            const totalQty = cartItems.reduce((sum, item) => sum + item.qty, 0);
            if (badge) badge.textContent = totalQty;
            if (totalQtyEl) totalQtyEl.textContent = totalQty;

            if (!listEl) return;

            if (cartItems.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-16">
                        <div class="w-16 h-16 rounded-full bg-ocean-800 text-slate-500 flex items-center justify-center mx-auto mb-4 text-2xl">
                            <i class="fa-solid fa-basket-shopping"></i>
                        </div>
                        <p class="text-slate-300 font-bold mb-1">السلة فارغة حالياً</p>
                        <p class="text-xs text-slate-500">اختر الأصناف وطريقة التسوية من المنيو</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cartItems.map((item, idx) => `
                <div class="glass-panel rounded-2xl p-4 flex items-center justify-between gap-3">
                    <div>
                        <h4 class="font-bold text-white text-sm">${item.name}</h4>
                        <span class="text-xs text-ocean-300 block mb-1">التسوية: ${item.style}</span>
                        <span class="text-xs font-bold text-gold-400">الكمية: ${item.qty} ${item.unit}</span>
                    </div>
                    <div class="flex items-center gap-1.5">
                        <div class="flex items-center gap-1.5 bg-ocean-950 rounded-xl p-1 border border-slate-800">
                            <button onclick="changeItemQty(${idx}, -1)" aria-label="تقليل الكمية" class="w-7 h-7 rounded-lg bg-slate-800 hover:bg-ocean-700 text-white text-xs font-bold cursor-pointer">-</button>
                            <span class="text-xs font-black px-1 text-white">${item.qty}</span>
                            <button onclick="changeItemQty(${idx}, 1)" aria-label="زيادة الكمية" class="w-7 h-7 rounded-lg bg-ocean-500 text-ocean-950 text-xs font-black cursor-pointer">+</button>
                        </div>
                        <button onclick="removeCartItem(${idx})" title="حذف الصنف" aria-label="حذف الصنف" class="w-8 h-8 rounded-xl bg-red-500/15 hover:bg-red-500/30 text-red-400 flex items-center justify-center transition cursor-pointer">
                            <i class="fa-solid fa-trash-can text-xs"></i>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function toggleDrawer(forceState = null) {
            const drawer = document.getElementById('cart-drawer');
            const backdrop = document.getElementById('drawer-backdrop');
            if (!drawer || !backdrop) return;

            const isHidden = drawer.classList.contains('-translate-x-full');
            const openIt = forceState !== null ? forceState : isHidden;

            if (openIt) {
                backdrop.classList.remove('hidden');
                setTimeout(() => backdrop.classList.remove('opacity-0'), 10);
                drawer.classList.remove('-translate-x-full');
            } else {
                backdrop.classList.add('opacity-0');
                drawer.classList.add('-translate-x-full');
                setTimeout(() => backdrop.classList.add('hidden'), 300);
            }
        }

        function sendCartToWhatsapp() {
            if (cartItems.length === 0) {
                showToast('من فضلك أضف صنفاً واحداً على الأقل إلى السلة.');
                return;
            }

            const name = document.getElementById('order-customer-name').value.trim();
            const phone = document.getElementById('order-customer-phone').value.trim();
            const address = document.getElementById('order-customer-address').value.trim();

            if (!name || !phone || !address) {
                showToast('يرجى إدخال الاسم ورقم الهاتف والعنوان.');
                return;
            }

            const totalQty = cartItems.reduce((sum, item) => sum + item.qty, 0);
            let message = `🐟 *أوردر جديد - أبو جنا للأسماك* 🐟\n`;
            message += `📍 *الفرع:* ${SHOP_ADDRESS}\n\n`;
            message += `👤 *الاسم:* ${name}\n`;
            message += `📞 *الهاتف:* ${phone}\n`;
            message += `🏠 *عنوان التوصيل:* ${address}\n\n`;
            message += `🛒 *تفاصيل الطلب:*\n`;

            cartItems.forEach((item, index) => {
                message += `${index + 1}. ${item.name} — الكمية: ${item.qty} ${item.unit} — التسوية: ${item.style}\n`;
            });

            message += `\n📦 *إجمالي الكميات:* ${totalQty}`;

            const url = `https://wa.me/${SHOP_WHATSAPP}?text=${encodeURIComponent(message)}`;
            window.open(url, '_blank');
            showToast('جاري فتح واتساب لإرسال الطلب...');
        }

        function showToast(msg) {
            const toast = document.getElementById('status-toast');
            const textEl = document.getElementById('status-toast-text');
            if (!toast || !textEl) return;

            textEl.textContent = msg;
            toast.classList.remove('translate-y-24', 'opacity-0');

            clearTimeout(window.toastTimeoutId);
            window.toastTimeoutId = setTimeout(() => {
                toast.classList.add('translate-y-24', 'opacity-0');
            }, 2800);
        }

        function setupScrollAnimations() {
            const els = document.querySelectorAll('.scroll-reveal');
            const obs = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('revealed');
                    }
                });
            }, { threshold: 0.12 });

            els.forEach(el => obs.observe(el));
        }

        window.addEventListener('DOMContentLoaded', () => {
            startIntroSequence();
            renderBackgroundBubbles();
            renderMenuGrid('all');
            refreshCartUI();
            setupScrollAnimations();
        });
    </script>
</body>
</html>
```
