<!DOCTYPE рtml>

<html class="light" lang="ru"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
      tailwind.config = {
        darkMode: "class",
        theme: {
          extend: {
            "colors": {
                    "background": "#f9f9f9",
                    "secondary-fixed": "#d9e6da",
                    "secondary-container": "#d9e6da",
                    "primary": "#106d39",
                    "on-background": "#1a1c1c",
                    "secondary-fixed-dim": "#bdcabe",
                    "primary-container": "#5db075",
                    "tertiary": "#43664b",
                    "tertiary-fixed-dim": "#a9d0af",
                    "surface-variant": "#e2e2e2",
                    "on-surface": "#1a1c1c",
                    "on-secondary-fixed-variant": "#3e4a41",
                    "on-tertiary-container": "#1b3d25",
                    "on-primary-container": "#003f1d",
                    "surface-dim": "#dadada",
                    "inverse-on-surface": "#f1f1f1",
                    "surface-container": "#eeeeee",
                    "on-tertiary": "#ffffff",
                    "error": "#ba1a1a",
                    "on-error": "#ffffff",
                    "outline": "#6f7a6f",
                    "tertiary-fixed": "#c5ecca",
                    "primary-fixed-dim": "#84d99a",
                    "on-secondary": "#ffffff",
                    "on-surface-variant": "#3f4940",
                    "on-error-container": "#93000a",
                    "surface-container-high": "#e8e8e8",
                    "surface-container-lowest": "#ffffff",
                    "primary-fixed": "#a0f5b4",
                    "surface-tint": "#106d39",
                    "tertiary-container": "#83a889",
                    "on-tertiary-fixed": "#00210d",
                    "outline-variant": "#bfc9bd",
                    "error-container": "#ffdad6",
                    "surface-container-low": "#f3f3f3",
                    "surface-bright": "#f9f9f9",
                    "inverse-primary": "#84d99a",
                    "surface": "#f9f9f9",
                    "on-secondary-container": "#5b675e",
                    "secondary": "#556158",
                    "inverse-surface": "#2f3131",
                    "on-primary-fixed-variant": "#005228",
                    "on-primary": "#ffffff",
                    "on-primary-fixed": "#00210c",
                    "on-tertiary-fixed-variant": "#2c4e35",
                    "surface-container-highest": "#e2e2e2",
                    "on-secondary-fixed": "#131e17"
            },
            "borderRadius": {
                    "DEFAULT": "0.25rem",
                    "lg": "0.5rem",
                    "xl": "0.75rem",
                    "2xl": "1rem",
                    "3xl": "1.5rem",
                    "full": "9999px"
            },
            "spacing": {
                    "unit-xs": "4px",
                    "unit-xl": "40px",
                    "unit-lg": "24px",
                    "margin-mobile": "20px",
                    "gutter-mobile": "16px",
                    "unit-md": "16px",
                    "unit-sm": "8px"
            },
            "fontFamily": {
                    "label-sm": ["Plus Jakarta Sans"],
                    "body-lg": ["Plus Jakarta Sans"],
                    "h3": ["Plus Jakarta Sans"],
                    "h1": ["Plus Jakarta Sans"],
                    "body-md": ["Plus Jakarta Sans"],
                    "h2": ["Plus Jakarta Sans"]
            },
            "fontSize": {
                    "label-sm": ["14px", {"lineHeight": "1.2", "letterSpacing": "0.02em", "fontWeight": "600"}],
                    "body-lg": ["18px", {"lineHeight": "1.6", "letterSpacing": "0", "fontWeight": "400"}],
                    "h3": ["20px", {"lineHeight": "1.4", "letterSpacing": "0", "fontWeight": "600"}],
                    "h1": ["32px", {"lineHeight": "1.2", "letterSpacing": "-0.02em", "fontWeight": "700"}],
                    "body-md": ["16px", {"lineHeight": "1.6", "letterSpacing": "0", "fontWeight": "400"}],
                    "h2": ["24px", {"lineHeight": "1.3", "letterSpacing": "-0.01em", "fontWeight": "600"}]
            }
          },
        },
      }
    </script>
<style>
        body { font-family: 'Plus Jakarta Sans', sans-serif; }
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
            display: inline-block;
            line-height: 1;
            text-transform: none;
            letter-spacing: normal;
            word-wrap: normal;
            white-space: nowrap;
            direction: ltr;
        }
        .soft-card-shadow {
            box-shadow: 0 4px 20px rgba(45, 79, 54, 0.04);
        }
    </style>
<style>
    body {
      min-height: max(884px, 100dvh);
    }
  </style>
  </head>
<body class="bg-background text-on-background min-h-screen flex flex-col">
<!-- TopAppBar -->
<header class="fixed top-0 w-full z-50 bg-white/90 backdrop-blur-md border-b border-slate-100 shadow-sm shadow-[#2D4F36]/5">
<div class="flex justify-between items-center px-5 py-3 w-full max-w-7xl mx-auto">
<div class="flex items-center gap-3">
<span class="material-symbols-outlined text-[#5DB075]">menu</span>
<h1 class="text-lg font-extrabold text-[#5DB075] font-['Plus_Jakarta_Sans'] tracking-tight">Приложения для интересной уборки</h1>
</div>
<div class="w-10 h-10 rounded-full bg-secondary-fixed overflow-hidden border-2 border-white">
<img alt="User avatar" data-alt="A friendly, stylized cartoon avatar of a happy child with short brown hair and a bright green t-shirt. The background is a soft, solid mint green. The illustration style is modern and minimalist with clean lines and soft lighting, conveying a sense of warmth and accomplishment." src="https://lh3.googleusercontent.com/aida-public/AB6AXuDF7lUUASSqfX03XnqiScUhzUC0Va-bNbshfpftPLrO8dZJ8pkt9oNtCtCDxGjuT2vsyVQAwMmJwQwQUoH9tJTpXGd51e6NeJ2yqtV7AwLSx1v5Z1Oo0SO6RMvOOM6y7gTm-ATRfE-iCdMo8vvfilRVCjdd8sck9llQ1Lwk3KRTRhW4o__ltAbRICbXArULb_PmyofLmYmaLF3RzPtP1l-i1IXA-LIH1q9VD-AYgHjFn7u3zt0QAgyBsFC45zUhEUihBRwQCFPdApI"/>
</div>
</div>
</header>
<main class="flex-grow pt-20 pb-32">
<!-- Hero Section -->
<section class="px-margin-mobile mb-unit-xl">
<div class="relative overflow-hidden rounded-3xl bg-primary-container p-unit-lg text-white">
<div class="relative z-10 max-w-md">
<h2 class="font-h1 text-h1 mb-unit-sm">Помощь по дому — это круто!</h2>
<p class="font-body-md text-body-md opacity-90 mb-unit-lg">Твои маленькие дела делают наш дом уютнее, а семью — счастливее. Учись ответственности с радостью!</p>
<button class="bg-white text-primary px-unit-lg py-unit-sm rounded-full font-label-sm shadow-sm active:scale-95 transition-transform">Узнать больше</button>
</div>
<div class="absolute -bottom-6 -right-6 w-48 h-48 opacity-20">
<span class="material-symbols-outlined text-[160px]" style="font-variation-settings: 'FILL' 1;">volunteer_activism</span>
</div>
</div>
</section>
<!-- Tasks Section (Bento Style) -->
<section class="px-margin-mobile mb-unit-xl">
<div class="flex justify-between items-center mb-unit-md">
<h3 class="font-h2 text-h2 text-on-surface">Что я делаю по дому</h3>
<span class="text-primary font-label-sm">Смотреть все</span>
</div>
<div class="grid grid-cols-2 gap-unit-md">
<!-- Large Card -->
<div class="col-span-2 bg-white p-unit-lg rounded-3xl soft-card-shadow flex items-center justify-between border-l-4 border-[#5DB075]">
<div>
<div class="bg-secondary-fixed w-12 h-12 rounded-2xl flex items-center justify-center mb-unit-sm">
<span class="material-symbols-outlined text-primary text-3xl" data-icon="cleaning_services">cleaning_services</span>
</div>
<h4 class="font-h3 text-h3 mb-1">Уборка в комнате</h4>
<p class="font-body-md text-on-surface-variant text-sm">Сложи игрушки и заправь кровать</p>
</div>
<div class="h-20 w-20 rounded-full border-4 border-secondary-fixed flex items-center justify-center relative">
<span class="text-primary font-bold">75%</span>
<svg class="absolute inset-0 w-full h-full -rotate-90">
<circle class="transition-all duration-1000" cx="40" cy="40" fill="transparent" r="36" stroke="#5DB075" stroke-dasharray="226" stroke-dashoffset="56" stroke-width="4"></circle>
</svg>
</div>
</div>
<!-- Small Cards -->
<div class="bg-white p-unit-md rounded-3xl soft-card-shadow hover:scale-[1.02] transition-transform">
<div class="bg-secondary-fixed w-10 h-10 rounded-xl flex items-center justify-center mb-unit-sm">
<span class="material-symbols-outlined text-primary" data-icon="flatware">flatware</span>
</div>
<h4 class="font-label-sm mb-1">Мытье посуды</h4>
<p class="text-[12px] text-on-surface-variant">Чистые тарелки — это радость!</p>
</div>
<div class="bg-white p-unit-md rounded-3xl soft-card-shadow hover:scale-[1.02] transition-transform">
<div class="bg-secondary-fixed w-10 h-10 rounded-xl flex items-center justify-center mb-unit-sm">
<span class="material-symbols-outlined text-primary" data-icon="delete">delete</span>
</div>
<h4 class="font-label-sm mb-1">Вынос мусора</h4>
<p class="text-[12px] text-on-surface-variant">Заботимся о чистоте природы</p>
</div>
</div>
</section>
<!-- Importance Section -->
<section class="px-margin-mobile mb-unit-xl">
<div class="bg-surface-container-low p-unit-lg rounded-3xl border border-white">
<h3 class="font-h2 text-h2 mb-unit-md">Почему это важно</h3>
<div class="space-y-unit-md">
<div class="flex gap-unit-md">
<div class="mt-1 bg-white p-2 rounded-lg soft-card-shadow">
<span class="material-symbols-outlined text-primary" data-icon="psychology">psychology</span>
</div>
<div>
<h5 class="font-label-sm text-primary mb-1">Ответственность</h5>
<p class="text-sm text-on-surface-variant">Ты учишься управлять своими делами и временем, становясь самостоятельным.</p>
</div>
</div>
<div class="flex gap-unit-md">
<div class="mt-1 bg-white p-2 rounded-lg soft-card-shadow">
<span class="material-symbols-outlined text-primary" data-icon="favorite">favorite</span>
</div>
<div>
<h5 class="font-label-sm text-primary mb-1">Уважение</h5>
<p class="text-sm text-on-surface-variant">Твой вклад показывает, как сильно ты ценишь труд родителей и уют нашего дома.</p>
</div>
</div>
</div>
</div>
</section>
<!-- Goal Section -->
<section class="px-margin-mobile mb-unit-lg">
<div class="bg-white p-unit-lg rounded-3xl soft-card-shadow relative overflow-hidden">
<div class="absolute top-0 right-0 p-unit-md opacity-10">
<span class="material-symbols-outlined text-7xl" data-icon="flag">flag</span>
</div>
<h3 class="font-h2 text-h2 mb-unit-sm">Моя цель</h3>
<p class="font-body-md text-on-surface-variant mb-unit-lg italic">"Я обещаю помогать каждый день, чтобы стать настоящим героем дома!"</p>
<div class="flex items-center gap-unit-md bg-background p-unit-sm rounded-2xl">
<div class="flex -space-x-2">
<div class="w-8 h-8 rounded-full border-2 border-white bg-primary-fixed flex items-center justify-center text-[10px] font-bold">ПН</div>
<div class="w-8 h-8 rounded-full border-2 border-white bg-primary-fixed flex items-center justify-center text-[10px] font-bold">ВТ</div>
<div class="w-8 h-8 rounded-full border-2 border-white bg-primary-fixed flex items-center justify-center text-[10px] font-bold">СР</div>
<div class="w-8 h-8 rounded-full border-2 border-white bg-surface-container flex items-center justify-center text-[10px] font-bold">ЧТ</div>
<div class="w-8 h-8 rounded-full border-2 border-white bg-surface-container flex items-center justify-center text-[10px] font-bold">ПТ</div>
</div>
<span class="font-label-sm text-primary">3 дня подряд!</span>
</div>
</div>
</section>
<!-- Image Gallery (Visual Reinforcement) -->
<section class="px-margin-mobile overflow-x-auto flex gap-unit-md no-scrollbar">
<div class="flex-shrink-0 w-64 h-40 rounded-3xl overflow-hidden shadow-md">
<img alt="Clean room" class="w-full h-full object-cover" data-alt="A brightly lit, perfectly organized child's bedroom featuring a neatly made bed with white linens and a plush green throw blanket. Minimalist wooden toys are arranged on a light grey rug. The afternoon sun streams through a large window, creating soft, warm highlights on the pale walls. The overall mood is peaceful and tidy, reflecting the success of a daily cleaning habit in a modern eco-friendly home." src="https://lh3.googleusercontent.com/aida-public/AB6AXuBYvECmlM_T8YzDyblB6Z4iVo89t5siweFRn9q--XB-t6OFWa_u68jqPJadajzm822smWXQbtcUkO3ElmfdVIXBFJTq-ANyBzlOgEHJ2FSR5XWAYSiznopmpZBAJTF8ONxROXkkDkZLG7ELMGZ5mTPYjoI1sY-hR2_ls67ZCIZO4k20N2oo7anCrJKxxJ4t8k4PQN0qfX6s2bTeFAQU6by8bRLn-_9dQkWCOGVuQDivH4tJ_N7sPcL15EzWs68ZDN9949JOFNwXnFQ"/>
</div>
<div class="flex-shrink-0 w-64 h-40 rounded-3xl overflow-hidden shadow-md">
<img alt="Helping in kitchen" class="w-full h-full object-cover" data-alt="A modern, high-key minimalist kitchen with white countertops and light oak cabinetry. A child's small hands are visible placing a clean, white ceramic plate into a dishwasher. The lighting is soft and airy, emphasizing the cleanliness of the space. Scattered throughout are small green plants that echo the primary brand color, creating a nurturing and productive family atmosphere." src="https://lh3.googleusercontent.com/aida-public/AB6AXuAau_pBe6kLPrBIpgYJS-IsBcy1WZQMvUAoieCc1xCBeiQYRz2r7wiG0qzE8RNxFBZGSG1j4MXI-cUHg8thZVr3eDmRoLChttD08YvxZTn8dtymRVMkHHwXi7jdISdN-z5sQrtSc9Q-zkN6AJ8EGzQGW_4iMWRWhWByulo6EGKPIgu8lZEYVrfx0RYANRRn7Tz6Q_vGysYFbW1ilIA7LbPa3P5vqQhEgPHmif5fL2hKZUJ-miCJuHhaJ9fPT3PVhetDejMSwJndGFE"/>
</div>
</section>
</main>
<!-- Footer -->
<footer class="w-full mt-auto bg-slate-50">
<div class="w-full px-6 py-12 flex flex-col items-center text-center gap-6">
<div class="font-bold text-[#5DB075] text-lg">Помощь по дому</div>
<div class="flex gap-6">
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Родителям</a>
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Правила</a>
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Поддержка</a>
</div>
<p class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] opacity-70">© 2024 Помощь по дому. Вместе веселее!</p>
</div>
</footer>
<!-- BottomNavBar -->
<nav class="fixed bottom-0 left-0 w-full flex justify-around items-center px-4 pb-6 pt-3 bg-white rounded-t-[20px] shadow-[0_-4px_20px_rgba(45,79,54,0.04)] z-50">
<div class="flex flex-col items-center justify-center bg-[#5DB075]/10 text-[#5DB075] rounded-xl px-4 py-1.5 transition-transform duration-300 scale-105">
<span class="material-symbols-outlined" style="font-variation-settings: 'FILL' 1;">home</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Главная</span>
</div>
<div class="flex flex-col items-center justify-center text-slate-400 hover:opacity-80">
<span class="material-symbols-outlined">assignment</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Задания</span>
</div>
<div class="flex flex-col items-center justify-center text-slate-400 hover:opacity-80">
<span class="material-symbols-outlined">emoji_events</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Цели</span>
</div>
<div class="flex flex-col items-center justify-center text-slate-400 hover:opacity-80">
<span class="material-symbols-outlined">person</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Профиль</span>
</div>
</nav>
<!-- FAB (Contextual for Home/Tasks) -->
<button class="fixed bottom-24 right-6 w-14 h-14 bg-primary text-white rounded-full flex items-center justify-center shadow-lg active:scale-90 transition-transform">
<span class="material-symbols-outlined text-2xl">add</span>
</button>
</body></html>
<!DOCTYPE html>

<html class="light" lang="ru"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
      tailwind.config = {
        darkMode: "class",
        theme: {
          extend: {
            "colors": {
                    "background": "#f9f9f9",
                    "secondary-fixed": "#d9e6da",
                    "secondary-container": "#d9e6da",
                    "primary": "#106d39",
                    "on-background": "#1a1c1c",
                    "secondary-fixed-dim": "#bdcabe",
                    "primary-container": "#5db075",
                    "tertiary": "#43664b",
                    "tertiary-fixed-dim": "#a9d0af",
                    "surface-variant": "#e2e2e2",
                    "on-surface": "#1a1c1c",
                    "on-secondary-fixed-variant": "#3e4a41",
                    "on-tertiary-container": "#1b3d25",
                    "on-primary-container": "#003f1d",
                    "surface-dim": "#dadada",
                    "inverse-on-surface": "#f1f1f1",
                    "surface-container": "#eeeeee",
                    "on-tertiary": "#ffffff",
                    "error": "#ba1a1a",
                    "on-error": "#ffffff",
                    "outline": "#6f7a6f",
                    "tertiary-fixed": "#c5ecca",
                    "primary-fixed-dim": "#84d99a",
                    "on-secondary": "#ffffff",
                    "on-surface-variant": "#3f4940",
                    "on-error-container": "#93000a",
                    "surface-container-high": "#e8e8e8",
                    "surface-container-lowest": "#ffffff",
                    "primary-fixed": "#a0f5b4",
                    "surface-tint": "#106d39",
                    "tertiary-container": "#83a889",
                    "on-tertiary-fixed": "#00210d",
                    "outline-variant": "#bfc9bd",
                    "error-container": "#ffdad6",
                    "surface-container-low": "#f3f3f3",
                    "surface-bright": "#f9f9f9",
                    "inverse-primary": "#84d99a",
                    "surface": "#f9f9f9",
                    "on-secondary-container": "#5b675e",
                    "secondary": "#556158",
                    "inverse-surface": "#2f3131",
                    "on-primary-fixed-variant": "#005228",
                    "on-primary": "#ffffff",
                    "on-primary-fixed": "#00210c",
                    "on-tertiary-fixed-variant": "#2c4e35",
                    "surface-container-highest": "#e2e2e2",
                    "on-secondary-fixed": "#131e17"
            },
            "borderRadius": {
                    "DEFAULT": "0.25rem",
                    "lg": "0.5rem",
                    "xl": "0.75rem",
                    "full": "9999px"
            },
            "spacing": {
                    "unit-xs": "4px",
                    "unit-xl": "40px",
                    "unit-lg": "24px",
                    "margin-mobile": "20px",
                    "gutter-mobile": "16px",
                    "unit-md": "16px",
                    "unit-sm": "8px"
            },
            "fontFamily": {
                    "label-sm": ["Plus Jakarta Sans"],
                    "body-lg": ["Plus Jakarta Sans"],
                    "h3": ["Plus Jakarta Sans"],
                    "h1": ["Plus Jakarta Sans"],
                    "body-md": ["Plus Jakarta Sans"],
                    "h2": ["Plus Jakarta Sans"]
            },
            "fontSize": {
                    "label-sm": ["14px", {"lineHeight": "1.2", "letterSpacing": "0.02em", "fontWeight": "600"}],
                    "body-lg": ["18px", {"lineHeight": "1.6", "letterSpacing": "0", "fontWeight": "400"}],
                    "h3": ["20px", {"lineHeight": "1.4", "letterSpacing": "0", "fontWeight": "600"}],
                    "h1": ["32px", {"lineHeight": "1.2", "letterSpacing": "-0.02em", "fontWeight": "700"}],
                    "body-md": ["16px", {"lineHeight": "1.6", "letterSpacing": "0", "fontWeight": "400"}],
                    "h2": ["24px", {"lineHeight": "1.3", "letterSpacing": "-0.01em", "fontWeight": "600"}]
            }
          },
        },
      }
    </script>
<style>
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        body {
            background-color: #f9f9f9;
        }
    </style>
<style>
    body {
      min-height: max(884px, 100dvh);
    }
  </style>
  </head>
<body class="font-body-md text-on-background selection:bg-primary-container selection:text-white">
<header class="bg-white/90 backdrop-blur-md fixed top-0 w-full z-50 border-b border-slate-100 shadow-sm shadow-[#2D4F36]/5">
<div class="flex justify-between items-center px-5 py-3 w-full max-w-7xl mx-auto">
<div class="flex items-center gap-3">
<button class="material-symbols-outlined text-[#5DB075] hover:bg-slate-50 transition-colors p-2 rounded-xl active:scale-95 duration-200 ease-out" data-icon="menu">menu</button>
<h1 class="text-lg font-extrabold text-[#5DB075] font-['Plus_Jakarta_Sans'] tracking-tight">Маленький помощник</h1>
</div>
<div class="w-10 h-10 rounded-full overflow-hidden bg-secondary-fixed ring-2 ring-primary-container/20">
<img alt="Avatar" class="w-full h-full object-cover" data-alt="A close-up high-quality portrait of a cheerful, smiling young child with bright eyes, photographed in soft, natural daylight. The background is a gently blurred interior of a clean, modern home with pastel green and wood accents. The lighting is warm and nurturing, creating a friendly and encouraging atmosphere in a high-key minimalist style." src="https://lh3.googleusercontent.com/aida-public/AB6AXuDSqWldIQ0qRjREEazEdYKHtnF4U1J2_czYm6sEl6I065zzz2M_9eI2bYKhc2scEYo18NCE0Nv0tM_QMBq39oKmpywKOj1pxNWvrXFu9_NyyrXJKCw3NESvUi5-bQHHUfGkwy3FkFapvtNj4dtNAswPhyPjTv28cp-rz3kWNNykiQDVX3yrHFcHkXHSbDt2ABgVMD9vO9IOQtOawBqPfhszHER18zrXicX8BB_0Nbc6xC79FP6s73Q6fdDYKyZJnXGtUnJ0Te4WbVA"/>
</div>
</div>
</header>
<main class="pt-24 pb-32 px-5 max-w-2xl mx-auto">
<div class="mb-8">
<h2 class="font-h1 text-h1 text-on-background mb-2">Мои задания</h2>
<p class="font-body-md text-on-surface-variant">Давай сделаем наш дом уютнее вместе! Выбери задачу, которую хочешь выполнить сейчас.</p>
</div>
<div class="flex items-center justify-between bg-white p-4 rounded-xl shadow-[0_4px_20px_rgba(45,79,54,0.04)] mb-8">
<div class="flex-1 mr-4">
<div class="flex justify-between mb-2">
<span class="font-label-sm text-primary">Прогресс за сегодня</span>
<span class="font-label-sm text-on-surface-variant">1 / 3 выполнено</span>
</div>
<div class="w-full h-3 bg-secondary-fixed rounded-full overflow-hidden">
<div class="w-1/3 h-full bg-primary-container rounded-full"></div>
</div>
</div>
<div class="bg-primary/5 p-3 rounded-xl border border-primary/10">
<span class="material-symbols-outlined text-primary text-3xl" data-icon="emoji_events" style="font-variation-settings: 'FILL' 1;">emoji_events</span>
</div>
</div>
<div class="space-y-6">
<div class="bg-white rounded-[24px] overflow-hidden shadow-[0_4px_20px_rgba(45,79,54,0.04)] hover:scale-[1.01] transition-transform duration-300">
<div class="h-48 w-full relative">
<img alt="Cleaning room" class="w-full h-full object-cover" data-alt="A clean and bright modern children's room with organized toys, a neatly made bed, and soft sunlight streaming through a window. The style is minimalist with white walls and light wood furniture. The atmosphere is calm and productive, using a primary color palette of soft greens and whites to create a nurturing environment." src="https://lh3.googleusercontent.com/aida-public/AB6AXuCWga790L03l7ZBmcfNUrBNw_0bDGo1thUYKP7376MGAwUzZBzRo5JxDrSjW4iCjfMtw8tOwAtuCI-LOCRoqYrjKY6kIoKRwr-d5kmubV4Aqbksis3K84kXiqcBU4eFtdAYeaLWAMXnH-J-OENf9YYA2My2iwS0IhbGMEfWVmRaI0_NthWW8U_Oc2IWtOA9P4xhpdn_Y527vo8HRy6eoBb-ldUpHlysSqDvAOTs5Ex8kEfZHezVVx_bQ8Em7TTuoC_FRWTFZpcu_To"/>
<div class="absolute top-4 right-4 bg-white/90 backdrop-blur-md px-3 py-1.5 rounded-full shadow-sm">
<span class="font-label-sm text-primary">+15 баллов</span>
</div>
</div>
<div class="p-6">
<div class="flex justify-between items-start mb-4">
<div>
<span class="font-label-sm text-secondary px-2 py-1 bg-secondary-fixed rounded-md mb-2 inline-block">Уборка</span>
<h3 class="font-h2 text-h2 text-on-background">Убрать игрушки</h3>
</div>
<button class="w-10 h-10 rounded-full border-2 border-primary-container/30 flex items-center justify-center text-primary-container hover:bg-primary-container hover:text-white transition-all active:scale-90">
<span class="material-symbols-outlined" data-icon="check">check</span>
</button>
</div>
<div class="space-y-3">
<div class="flex items-start gap-3">
<span class="material-symbols-outlined text-primary-container mt-1" data-icon="tips_and_updates">tips_and_updates</span>
<p class="font-body-md text-on-surface-variant">Сначала собери крупные игрушки в большие корзины, а мелкие детали конструктора положи в контейнеры по цветам.</p>
</div>
<div class="flex items-center gap-2 text-on-surface-variant font-label-sm">
<span class="material-symbols-outlined text-sm" data-icon="schedule">schedule</span>
<span>Займет около 10 минут</span>
</div>
</div>
</div>
</div>
<div class="bg-white rounded-[24px] overflow-hidden shadow-[0_4px_20px_rgba(45,79,54,0.04)] hover:scale-[1.01] transition-transform duration-300">
<div class="h-48 w-full relative">
<img alt="Washing dishes" class="w-full h-full object-cover" data-alt="Close-up of clean ceramic plates stacked neatly in a modern kitchen. Soft daylight reflects off the smooth surfaces. The aesthetic is clean, minimalist, and organized, using a palette of white and very light grey with subtle green accents. The lighting is bright and cheerful, evoking a sense of household pride and order." src="https://lh3.googleusercontent.com/aida-public/AB6AXuDTp4rd_IJ6KsgmEmZgysDubKRs_-7gDD9NJ52yhVA9bWWa09C_DJoD5vPwNnhhWrQrvXfcR5btKBLB9LXcstyG0E1VOoQo0qliZy0TUX1QcLHH-8ub9qwExq4Vnl7a4yMuHIBl0XQE7AqIWmc6ROLNq4wzK6TvdBkeEHHr_HZzxLQ5LaCbkOU0fmyaQ-Rc0UfTln0nIIxM0X9rn2ZCUeTge5iV6yVL37e2ExUBS9jWS-2QVdrZkpiRNjIyE1YJOiHfFMehLEvmSQE"/>
<div class="absolute top-4 right-4 bg-white/90 backdrop-blur-md px-3 py-1.5 rounded-full shadow-sm">
<span class="font-label-sm text-primary">+20 баллов</span>
</div>
</div>
<div class="p-6">
<div class="flex justify-between items-start mb-4">
<div>
<span class="font-label-sm text-secondary px-2 py-1 bg-secondary-fixed rounded-md mb-2 inline-block">Кухня</span>
<h3 class="font-h2 text-h2 text-on-background">Помыть посуду</h3>
</div>
<div class="w-10 h-10 rounded-full bg-primary-container flex items-center justify-center text-white shadow-lg shadow-primary-container/30">
<span class="material-symbols-outlined" data-icon="done_all">done_all</span>
</div>
</div>
<div class="space-y-3">
<div class="flex items-start gap-3 opacity-60">
<span class="material-symbols-outlined text-primary-container mt-1" data-icon="tips_and_updates">tips_and_updates</span>
<p class="font-body-md text-on-surface-variant line-through">Используй теплую воду и совсем немного мыла. Обязательно сполосни тарелки с двух сторон!</p>
</div>
<div class="flex items-center gap-2 text-primary font-label-sm">
<span class="material-symbols-outlined text-sm" data-icon="verified">verified</span>
<span>Выполнено сегодня в 14:30</span>
</div>
</div>
</div>
</div>
<div class="bg-white rounded-[24px] overflow-hidden shadow-[0_4px_20px_rgba(45,79,54,0.04)] hover:scale-[1.01] transition-transform duration-300">
<div class="h-48 w-full relative">
<img alt="Trash recycle" class="w-full h-full object-cover" data-alt="An organized recycling corner in a minimalist home featuring clean bins for paper and plastic. High-key lighting fills the space, highlighting the tidy environment. The color scheme focuses on whites, soft greys, and primary green accents. The mood is environmentally conscious and responsible, emphasizing structured productivity and home care." src="https://lh3.googleusercontent.com/aida-public/AB6AXuBpQPswjeDWzfHo7VBSLM_kT9rhIep_x4lCCMYMYGzVzDMlmP9xJ8oI6Zi4VIwwSXdjfDMAeYIIVU2o7kjV_pwkA1zXfniXyEslN8D-KGhNd6_hUL_i4eEeHuhpUfyohsFTXqSYpcHv37Nyaoobs3jUZROplDiYmLm_kuCoqDgCpdoV-33Acf2PIWjGuduBZCro9VBj2Dmj6pw-ew4XzvsiU7GEr7d_5WCnazqMNqvMSUqr_fYRkWOs0E8FF6VlSxfjaJWbHUW4T2E"/>
<div class="absolute top-4 right-4 bg-white/90 backdrop-blur-md px-3 py-1.5 rounded-full shadow-sm">
<span class="font-label-sm text-primary">+10 баллов</span>
</div>
</div>
<div class="p-6">
<div class="flex justify-between items-start mb-4">
<div>
<span class="font-label-sm text-secondary px-2 py-1 bg-secondary-fixed rounded-md mb-2 inline-block">Двор</span>
<h3 class="font-h2 text-h2 text-on-background">Вынести мусор</h3>
</div>
<button class="w-10 h-10 rounded-full border-2 border-primary-container/30 flex items-center justify-center text-primary-container hover:bg-primary-container hover:text-white transition-all active:scale-90">
<span class="material-symbols-outlined" data-icon="check">check</span>
</button>
</div>
<div class="space-y-3">
<div class="flex items-start gap-3">
<span class="material-symbols-outlined text-primary-container mt-1" data-icon="tips_and_updates">tips_and_updates</span>
<p class="font-body-md text-on-surface-variant">Проверь, чтобы пакет был плотно завязан. Не забудь надеть новый пакет в корзину после того, как вынесешь старый.</p>
</div>
<div class="flex items-center gap-2 text-on-surface-variant font-label-sm">
<span class="material-symbols-outlined text-sm" data-icon="schedule">schedule</span>
<span>Займет около 5 минут</span>
</div>
</div>
</div>
</div>
</div>
</main>
<nav class="fixed bottom-0 left-0 w-full flex justify-around items-center px-4 pb-6 pt-3 bg-white shadow-[0_-4px_20px_rgba(45,79,54,0.04)] rounded-t-[20px] z-50 border-t border-slate-100">
<a class="flex flex-col items-center justify-center text-slate-400 hover:opacity-80 transition-transform duration-300" href="#">
<span class="material-symbols-outlined mb-1" data-icon="home">home</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Главная</span>
</a>
<a class="flex flex-col items-center justify-center bg-[#5DB075]/10 text-[#5DB075] rounded-xl px-4 py-1.5 scale-105 transition-transform duration-300" href="#">
<span class="material-symbols-outlined mb-1" data-icon="assignment" style="font-variation-settings: 'FILL' 1;">assignment</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Задания</span>
</a>
<a class="flex flex-col items-center justify-center text-slate-400 hover:opacity-80 transition-transform duration-300" href="#">
<span class="material-symbols-outlined mb-1" data-icon="emoji_events">emoji_events</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Цели</span>
</a>
<a class="flex flex-col items-center justify-center text-slate-400 hover:opacity-80 transition-transform duration-300" href="#">
<span class="material-symbols-outlined mb-1" data-icon="person">person</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Профиль</span>
</a>
</nav>
<footer class="w-full mt-auto px-6 py-12 flex flex-col items-center text-center gap-6 bg-slate-50">
<div class="flex gap-4">
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Родителям</a>
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Правила</a>
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Поддержка</a>
</div>
<p class="text-xs text-slate-500 font-['Plus_Jakarta_Sans']">© 2024 Помощь по дому. Вместе веселее!</p>
</footer>
</body></html>
<html lang="ru"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    "colors": {
                        "background": "#f9f9f9",
                        "secondary-fixed": "#d9e6da",
                        "secondary-container": "#d9e6da",
                        "primary": "#106d39",
                        "on-background": "#1a1c1c",
                        "secondary-fixed-dim": "#bdcabe",
                        "primary-container": "#5db075",
                        "tertiary": "#43664b",
                        "tertiary-fixed-dim": "#a9d0af",
                        "surface-variant": "#e2e2e2",
                        "on-surface": "#1a1c1c",
                        "on-secondary-fixed-variant": "#3e4a41",
                        "on-tertiary-container": "#1b3d25",
                        "on-primary-container": "#003f1d",
                        "surface-dim": "#dadada",
                        "inverse-on-surface": "#f1f1f1",
                        "surface-container": "#eeeeee",
                        "on-tertiary": "#ffffff",
                        "error": "#ba1a1a",
                        "on-error": "#ffffff",
                        "outline": "#6f7a6f",
                        "tertiary-fixed": "#c5ecca",
                        "primary-fixed-dim": "#84d99a",
                        "on-secondary": "#ffffff",
                        "on-surface-variant": "#3f4940",
                        "on-error-container": "#93000a",
                        "surface-container-high": "#e8e8e8",
                        "surface-container-lowest": "#ffffff",
                        "primary-fixed": "#a0f5b4",
                        "surface-tint": "#106d39",
                        "tertiary-container": "#83a889",
                        "on-tertiary-fixed": "#00210d",
                        "outline-variant": "#bfc9bd",
                        "error-container": "#ffdad6",
                        "surface-container-low": "#f3f3f3",
                        "surface-bright": "#f9f9f9",
                        "inverse-primary": "#84d99a",
                        "surface": "#f9f9f9",
                        "on-secondary-container": "#5b675e",
                        "secondary": "#556158",
                        "inverse-surface": "#2f3131",
                        "on-primary-fixed-variant": "#005228",
                        "on-primary": "#ffffff",
                        "on-primary-fixed": "#00210c",
                        "on-tertiary-fixed-variant": "#2c4e35",
                        "surface-container-highest": "#e2e2e2",
                        "on-secondary-fixed": "#131e17"
                    },
                    "borderRadius": {
                        "DEFAULT": "0.25rem",
                        "lg": "0.5rem",
                        "xl": "0.75rem",
                        "full": "9999px"
                    },
                    "spacing": {
                        "unit-xs": "4px",
                        "unit-xl": "40px",
                        "unit-lg": "24px",
                        "margin-mobile": "20px",
                        "gutter-mobile": "16px",
                        "unit-md": "16px",
                        "unit-sm": "8px"
                    },
                    "fontFamily": {
                        "label-sm": ["Plus Jakarta Sans"],
                        "body-lg": ["Plus Jakarta Sans"],
                        "h3": ["Plus Jakarta Sans"],
                        "h1": ["Plus Jakarta Sans"],
                        "body-md": ["Plus Jakarta Sans"],
                        "h2": ["Plus Jakarta Sans"]
                    },
                    "fontSize": {
                        "label-sm": ["14px", {"lineHeight": "1.2", "letterSpacing": "0.02em", "fontWeight": "600"}],
                        "body-lg": ["18px", {"lineHeight": "1.6", "letterSpacing": "0", "fontWeight": "400"}],
                        "h3": ["20px", {"lineHeight": "1.4", "letterSpacing": "0", "fontWeight": "600"}],
                        "h1": ["32px", {"lineHeight": "1.2", "letterSpacing": "-0.02em", "fontWeight": "700"}],
                        "body-md": ["16px", {"lineHeight": "1.6", "letterSpacing": "0", "fontWeight": "400"}],
                        "h2": ["24px", {"lineHeight": "1.3", "letterSpacing": "-0.01em", "fontWeight": "600"}]
                    }
                },
            },
        }
    </script>
<style>
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        .achievement-glow {
            box-shadow: 0 0 30px rgba(93, 176, 117, 0.2);
        }
    </style>
<style>
    body {
      min-height: max(884px, 100dvh);
    }
  </style>
  </head>
<body class="bg-background text-on-background font-body-md min-h-screen pb-32">
<header class="bg-white/90 dark:bg-slate-900/90 backdrop-blur-md text-[#5DB075] dark:text-[#72c28a] font-['Plus_Jakarta_Sans'] font-semibold tracking-tight fixed top-0 w-full z-50 border-b border-slate-100 dark:border-slate-800 shadow-sm shadow-[#2D4F36]/5">
<div class="flex justify-between items-center px-5 py-3 w-full max-w-7xl mx-auto">
<div class="flex items-center gap-3">
<span class="material-symbols-outlined text-primary-container" data-icon="menu">menu</span>
<span class="text-lg font-extrabold text-[#5DB075] dark:text-[#72c28a]">Маленький помощник</span>
</div>
<div class="w-10 h-10 rounded-full overflow-hidden border-2 border-primary-container/20">
<img class="w-full h-full object-cover" data-alt="A charming, stylized 3D avatar of a young smiling child with bright eyes, wearing a clean green apron. The background is a soft, out-of-focus home interior with warm natural lighting. The visual style is friendly and high-quality 3D animation, featuring vibrant colors and a clean, modern aesthetic that feels nurturing and positive." src="https://lh3.googleusercontent.com/aida-public/AB6AXuACfofFLwcqiEhpgthOdZrnfzM18UV-s6772ygb3zOdJFsRIwAHyfxdrbZTL-Rdwiw9Ic6-B9E7snfznUv5k41bMNLL3dhU2WM2_AwTx-iMo3Q4NRfSgLJb1IWa9o-zmsrFVSj0puGKz60RMS7hHCrq_xiFIlbn1Yb5mR0lb_lkfRFjQxy1RIMGa5kxH7OQKo0kRCImDQFQLNkq22CN-j8un7B6Y2lp7lepWjmIrGtoQkmjx9ljel5P0_xCKo4yojtDtAiJpBfZgtI"/>
</div>
</div>
</header>
<main class="mt-20 px-5 max-w-2xl mx-auto space-y-8">
<section class="text-center pt-6">
<div class="relative inline-block mb-6">
<div class="w-32 h-32 bg-primary-container/10 rounded-full flex items-center justify-center achievement-glow relative overflow-hidden">
<span class="material-symbols-outlined text-[64px] text-primary-container" data-icon="auto_awesome" style="font-variation-settings: 'FILL' 1;">auto_awesome</span>
</div>
<div class="absolute -bottom-2 -right-2 bg-primary text-white p-2 rounded-xl shadow-lg">
<span class="material-symbols-outlined text-sm" data-icon="verified" style="font-variation-settings: 'FILL' 1;">verified</span>
</div>
</div>
<h1 class="font-h1 text-h1 mb-2">Ты молодец!</h1>
<p class="font-body-lg text-body-lg text-on-surface-variant">Твой прогресс за эту неделю просто впечатляет!</p>
</section>
<section class="bg-white rounded-[32px] p-6 shadow-[0_4px_20px_rgba(45,79,54,0.04)] space-y-6">
<div class="flex items-center justify-between">
<div>
<h2 class="font-h2 text-h2 text-primary">Маленький помощник</h2>
<p class="font-label-sm text-label-sm text-on-surface-variant mt-1">Твой текущий ранг</p>
</div>
<div class="bg-secondary-container px-4 py-2 rounded-full">
<span class="font-label-sm text-on-secondary-container">Уровень 5</span>
</div>
</div>
<div class="space-y-3">
<div class="flex justify-between items-end">
<span class="font-label-sm text-label-sm">Прогресс цели</span>
<span class="text-primary font-bold text-h3">85%</span>
</div>
<div class="h-4 bg-surface-container rounded-full overflow-hidden">
<div class="h-full bg-primary-container w-[85%] rounded-full shadow-[inset_0_1px_2px_rgba(0,0,0,0.1)]"></div>
</div>
<p class="font-body-md text-body-md text-on-surface-variant text-center">«Быть полезным каждый день» — почти достигнуто!</p>
</div>
</section>
<section class="grid grid-cols-2 gap-4">
<div class="bg-white p-5 rounded-[24px] shadow-[0_4px_20px_rgba(45,79,54,0.04)] hover:scale-105 transition-transform duration-300">
<div class="w-10 h-10 bg-[#5DB075]/10 rounded-xl flex items-center justify-center mb-3 text-primary">
<span class="material-symbols-outlined" data-icon="task_alt">task_alt</span>
</div>
<div class="text-2xl font-bold text-on-surface">12</div>
<div class="font-label-sm text-on-surface-variant">Заданий выполнено</div>
</div>
<div class="bg-white p-5 rounded-[24px] shadow-[0_4px_20px_rgba(45,79,54,0.04)] hover:scale-105 transition-transform duration-300">
<div class="w-10 h-10 bg-[#5DB075]/10 rounded-xl flex items-center justify-center mb-3 text-primary">
<span class="material-symbols-outlined" data-icon="local_fire_department">local_fire_department</span>
</div>
<div class="text-2xl font-bold text-on-surface">5 дней</div>
<div class="font-label-sm text-on-surface-variant">Ударный темп</div>
</div>
</section>
<section class="space-y-4">
<div class="flex items-center justify-between px-2">
<h3 class="font-h3 text-h3">Достижения</h3>
<span class="text-primary font-label-sm">Смотреть все</span>
</div>
<div class="flex gap-4 overflow-x-auto pb-4 scrollbar-hide px-2">
<div class="flex-shrink-0 w-32 text-center space-y-2">
<div class="w-24 h-24 mx-auto rounded-3xl bg-secondary-container flex items-center justify-center text-primary-container">
<span class="material-symbols-outlined text-[40px]" data-icon="cleaning_services">cleaning_services</span>
</div>
<p class="font-label-sm text-[12px] leading-tight">Чистая комната</p>
</div>
<div class="flex-shrink-0 w-32 text-center space-y-2 opacity-50 grayscale">
<div class="w-24 h-24 mx-auto rounded-3xl bg-surface-container flex items-center justify-center text-outline">
<span class="material-symbols-outlined text-[40px]" data-icon="garden_cart">garden_cart</span>
</div>
<p class="font-label-sm text-[12px] leading-tight">Мастер сада</p>
</div>
<div class="flex-shrink-0 w-32 text-center space-y-2">
<div class="w-24 h-24 mx-auto rounded-3xl bg-secondary-container flex items-center justify-center text-primary-container">
<span class="material-symbols-outlined text-[40px]" data-icon="restaurant">restaurant</span>
</div>
<p class="font-label-sm text-[12px] leading-tight">Шеф-помощник</p>
</div>
</div>
</section>
<button class="w-full py-5 bg-primary text-white rounded-[24px] font-h3 shadow-lg shadow-primary/20 active:scale-[0.98] transition-all flex items-center justify-center gap-3">
<span>Новое задание</span>
<span class="material-symbols-outlined" data-icon="add_circle">add_circle</span>
</button>
</main>
<footer class="w-full mt-auto bg-slate-50 dark:bg-slate-900/50 w-full px-6 py-12 flex flex-col items-center text-center gap-6">
<div class="font-bold text-[#5DB075]">Маленький помощник</div>
<div class="flex gap-6">
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Родителям</a>
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Правила</a>
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Поддержка</a>
</div>
<p class="text-xs text-slate-500 font-['Plus_Jakarta_Sans']">© 2024 Помощь по дому. Вместе веселее!</p>
</footer>
<nav class="fixed bottom-0 left-0 w-full flex justify-around items-center px-4 pb-6 pt-3 bg-white dark:bg-slate-950 rounded-t-[20px] border-t border-slate-100 dark:border-slate-800 shadow-[0_-4px_20px_rgba(45,79,54,0.04)] z-50">
<a class="flex flex-col items-center justify-center text-slate-400 dark:text-slate-500 hover:opacity-80" href="#">
<span class="material-symbols-outlined" data-icon="home">home</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Главная</span>
</a>
<a class="flex flex-col items-center justify-center text-slate-400 dark:text-slate-500 hover:opacity-80" href="#">
<span class="material-symbols-outlined" data-icon="assignment">assignment</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Задания</span>
</a>
<a class="flex flex-col items-center justify-center text-slate-400 dark:text-slate-500 hover:opacity-80" href="#">
<span class="material-symbols-outlined" data-icon="emoji_events">emoji_events</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Цели</span>
</a>
<a class="flex flex-col items-center justify-center bg-[#5DB075]/10 text-[#5DB075] dark:text-[#72c28a] rounded-xl px-4 py-1.5 transition-transform duration-300 scale-105" href="#">
<span class="material-symbols-outlined" data-icon="person" style="font-variation-settings: 'FILL' 1;">person</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Профиль</span>
</a>
</nav>
</body></html>
<!DOCTYPE html>

<html lang="ru"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
      tailwind.config = {
        darkMode: "class",
        theme: {
          extend: {
            "colors": {
                    "background": "#f9f9f9",
                    "secondary-fixed": "#d9e6da",
                    "secondary-container": "#d9e6da",
                    "primary": "#106d39",
                    "on-background": "#1a1c1c",
                    "secondary-fixed-dim": "#bdcabe",
                    "primary-container": "#5db075",
                    "tertiary": "#43664b",
                    "tertiary-fixed-dim": "#a9d0af",
                    "surface-variant": "#e2e2e2",
                    "on-surface": "#1a1c1c",
                    "on-secondary-fixed-variant": "#3e4a41",
                    "on-tertiary-container": "#1b3d25",
                    "on-primary-container": "#003f1d",
                    "surface-dim": "#dadada",
                    "inverse-on-surface": "#f1f1f1",
                    "surface-container": "#eeeeee",
                    "on-tertiary": "#ffffff",
                    "error": "#ba1a1a",
                    "on-error": "#ffffff",
                    "outline": "#6f7a6f",
                    "tertiary-fixed": "#c5ecca",
                    "primary-fixed-dim": "#84d99a",
                    "on-secondary": "#ffffff",
                    "on-surface-variant": "#3f4940",
                    "on-error-container": "#93000a",
                    "surface-container-high": "#e8e8e8",
                    "surface-container-lowest": "#ffffff",
                    "primary-fixed": "#a0f5b4",
                    "surface-tint": "#106d39",
                    "tertiary-container": "#83a889",
                    "on-tertiary-fixed": "#00210d",
                    "outline-variant": "#bfc9bd",
                    "error-container": "#ffdad6",
                    "surface-container-low": "#f3f3f3",
                    "surface-bright": "#f9f9f9",
                    "inverse-primary": "#84d99a",
                    "surface": "#f9f9f9",
                    "on-secondary-container": "#5b675e",
                    "secondary": "#556158",
                    "inverse-surface": "#2f3131",
                    "on-primary-fixed-variant": "#005228",
                    "on-primary": "#ffffff",
                    "on-primary-fixed": "#00210c",
                    "on-tertiary-fixed-variant": "#2c4e35",
                    "surface-container-highest": "#e2e2e2",
                    "on-secondary-fixed": "#131e17"
            },
            "borderRadius": {
                    "DEFAULT": "0.25rem",
                    "lg": "0.5rem",
                    "xl": "0.75rem",
                    "xxl": "24px",
                    "full": "9999px"
            },
            "spacing": {
                    "unit-xs": "4px",
                    "unit-xl": "40px",
                    "unit-lg": "24px",
                    "margin-mobile": "20px",
                    "gutter-mobile": "16px",
                    "unit-md": "16px",
                    "unit-sm": "8px"
            },
            "fontFamily": {
                    "label-sm": ["Plus Jakarta Sans"],
                    "body-lg": ["Plus Jakarta Sans"],
                    "h3": ["Plus Jakarta Sans"],
                    "h1": ["Plus Jakarta Sans"],
                    "body-md": ["Plus Jakarta Sans"],
                    "h2": ["Plus Jakarta Sans"]
            },
            "fontSize": {
                    "label-sm": ["14px", {"lineHeight": "1.2", "letterSpacing": "0.02em", "fontWeight": "600"}],
                    "body-lg": ["18px", {"lineHeight": "1.6", "letterSpacing": "0", "fontWeight": "400"}],
                    "h3": ["20px", {"lineHeight": "1.4", "letterSpacing": "0", "fontWeight": "600"}],
                    "h1": ["32px", {"lineHeight": "1.2", "letterSpacing": "-0.02em", "fontWeight": "700"}],
                    "body-md": ["16px", {"lineHeight": "1.6", "letterSpacing": "0", "fontWeight": "400"}],
                    "h2": ["24px", {"lineHeight": "1.3", "letterSpacing": "-0.01em", "fontWeight": "600"}]
            }
          },
        },
      }
    </script>
<style>
        body {
            background-color: #f9f9f9;
            color: #1a1c1c;
        }
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
        }
    </style>
<style>
    body {
      min-height: max(884px, 100dvh);
    }
  </style>
  </head>
<body class="font-body-md min-h-screen pb-32">
<header class="bg-white/90 dark:bg-slate-900/90 backdrop-blur-md text-[#5DB075] font-['Plus_Jakarta_Sans'] font-semibold tracking-tight fixed top-0 w-full z-50 border-b border-slate-100 dark:border-slate-800 shadow-sm shadow-[#2D4F36]/5">
<div class="flex justify-between items-center px-5 py-3 w-full max-w-7xl mx-auto">
<button class="active:scale-95 duration-200 ease-out p-2 rounded-xl hover:bg-slate-50">
<span class="material-symbols-outlined" data-icon="menu">menu</span>
</button>
<h1 class="text-lg font-extrabold text-[#5DB075]">Маленький помощник</h1>
<div class="w-10 h-10 rounded-full overflow-hidden border-2 border-primary-container shadow-inner">
<img alt="User" data-alt="A detailed digital 3D illustration of a friendly young child's avatar with bright expressive eyes and a warm smile. The lighting is soft and natural, coming from the side to create gentle depth. The style is modern, minimalist, and high-quality, fitting a premium family app aesthetic. The background is a soft, solid pastel green consistent with the brand palette." src="https://lh3.googleusercontent.com/aida-public/AB6AXuCh1ULtWFeSHYLkJ8Oa_6ZEKDdKlDa6S17kCX16eh2mMS_yzB76WcpRkT1JbNFsZMRp3EI3Qmj2gHSW3Hj0QXD-drMELDgxXbM1d4q0jjExT0xacNx2tHKM5ejdcTCbvCFaNqMjVBY40KD_GOv2GixK1bmeCMkUIzDEjAfKtfVzJMNbBAIDw_eTmsU5_ROZkXEExgHwhoG3HEA8irrtbO59lAAhYDtBF7rAfjs04pnhEAZGVKLt0URtlk-pZ6HJDweB0xKQq1xkn5Y"/>
</div>
</div>
</header>
<main class="pt-20 px-5 max-w-xl mx-auto space-y-8">
<section class="space-y-2 py-4">
<h2 class="font-h1 text-h1 text-on-background">Мои цели и ценности</h2>
<p class="font-body-md text-on-surface-variant leading-relaxed">Помощь по дому — это не просто дела, это наш вклад в счастье всей семьи.</p>
</section>
<section class="grid grid-cols-2 gap-4">
<div class="bg-surface-container-lowest p-5 rounded-xxl shadow-[0_4px_20px_rgba(45,79,54,0.04)] flex flex-col items-center text-center space-y-3 transition-transform active:scale-95">
<div class="w-12 h-12 bg-primary-container/10 rounded-full flex items-center justify-center text-primary-container">
<span class="material-symbols-outlined text-3xl" data-icon="favorite" style="font-variation-settings: 'FILL' 1;">favorite</span>
</div>
<h3 class="font-label-sm text-label-sm text-on-surface">Любовь</h3>
<p class="text-[12px] leading-tight text-on-surface-variant">Забота о близких через дела</p>
</div>
<div class="bg-surface-container-lowest p-5 rounded-xxl shadow-[0_4px_20px_rgba(45,79,54,0.04)] flex flex-col items-center text-center space-y-3 transition-transform active:scale-95">
<div class="w-12 h-12 bg-primary-container/10 rounded-full flex items-center justify-center text-primary-container">
<span class="material-symbols-outlined text-3xl" data-icon="handshake" style="font-variation-settings: 'FILL' 1;">handshake</span>
</div>
<h3 class="font-label-sm text-label-sm text-on-surface">Уважение</h3>
<p class="text-[12px] leading-tight text-on-surface-variant">Ценим труд других людей</p>
</div>
<div class="bg-surface-container-lowest p-5 rounded-xxl shadow-[0_4px_20px_rgba(45,79,54,0.04)] flex flex-col items-center text-center space-y-3 transition-transform active:scale-95">
<div class="w-12 h-12 bg-primary-container/10 rounded-full flex items-center justify-center text-primary-container">
<span class="material-symbols-outlined text-3xl" data-icon="groups" style="font-variation-settings: 'FILL' 1;">groups</span>
</div>
<h3 class="font-label-sm text-label-sm text-on-surface">Единство</h3>
<p class="text-[12px] leading-tight text-on-surface-variant">Мы — одна сильная команда</p>
</div>
<div class="bg-surface-container-lowest p-5 rounded-xxl shadow-[0_4px_20px_rgba(45,79,54,0.04)] flex flex-col items-center text-center space-y-3 transition-transform active:scale-95">
<div class="w-12 h-12 bg-primary-container/10 rounded-full flex items-center justify-center text-primary-container">
<span class="material-symbols-outlined text-3xl" data-icon="shield_person" style="font-variation-settings: 'FILL' 1;">shield_person</span>
</div>
<h3 class="font-label-sm text-label-sm text-on-surface">Ответственность</h3>
<p class="text-[12px] leading-tight text-on-surface-variant">Становимся взрослее каждый день</p>
</div>
</section>
<section class="bg-primary-container text-white p-8 rounded-xxl space-y-4 shadow-xl relative overflow-hidden">
<div class="absolute top-0 right-0 p-4 opacity-20">
<span class="material-symbols-outlined text-8xl" data-icon="lightbulb">lightbulb</span>
</div>
<div class="relative z-10">
<h2 class="font-h2 text-h2 mb-2">Почему это важно?</h2>
<div class="space-y-4 font-body-md opacity-95">
<p>Когда ты помогаешь родителям, у них остается больше времени на отдых и игры с тобой! </p>
<p>Каждое маленькое дело — как чистая тарелка или собранные игрушки — делает наш дом уютнее и радостнее.</p>
</div>
<div class="pt-4">
<div class="bg-white/20 backdrop-blur-sm rounded-xl p-4 border border-white/30">
<p class="font-label-sm italic text-center">"Маленькие шаги ведут к большим победам!"</p>
</div>
</div>
</div>
</section>
<section class="bg-secondary-container/30 p-6 rounded-xxl space-y-4 border border-secondary-container/50">
<div class="flex items-center gap-3 mb-2">
<span class="material-symbols-outlined text-primary" data-icon="family_history">family_history</span>
<h2 class="font-h3 text-h3 text-on-background">Уголок родителей</h2>
</div>
<p class="font-body-md text-on-secondary-container leading-relaxed">
                Помните, что вовлечение ребенка в домашние дела развивает эмпатию и самостоятельность. Хвалите не только за результат, но и за старание. Вместе мы строим надежный фундамент для будущего.
            </p>
<div class="flex justify-end pt-2">
<button class="bg-primary text-white font-label-sm px-6 py-3 rounded-full active:scale-95 transition-transform shadow-md">
                    Узнать больше
                </button>
</div>
</section>
<section class="space-y-4 pb-12">
<h3 class="font-h3 text-h3 text-on-background px-1">Моя мотивация</h3>
<div class="bg-surface-container-low rounded-xxl p-6 border-l-4 border-primary-container flex gap-4 items-start shadow-sm">
<div class="bg-white p-3 rounded-xl shadow-sm flex-shrink-0">
<span class="material-symbols-outlined text-primary-container text-3xl" data-icon="star" style="font-variation-settings: 'FILL' 1;">star</span>
</div>
<div class="space-y-1">
<h4 class="font-label-sm text-on-surface">Быть полезным каждый день</h4>
<p class="text-sm text-on-surface-variant">Помогая сегодня, я учусь быть настоящим героем для своей семьи.</p>
</div>
</div>
</section>
</main>
<nav class="fixed bottom-0 left-0 w-full bg-white dark:bg-slate-950 flex justify-around items-center px-4 pb-6 pt-3 z-50 rounded-t-[20px] border-t border-slate-100 dark:border-slate-800 shadow-[0_-4px_20px_rgba(45,79,54,0.04)]">
<a class="flex flex-col items-center justify-center text-slate-400 dark:text-slate-500 hover:opacity-80" href="#">
<span class="material-symbols-outlined" data-icon="home">home</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Главная</span>
</a>
<a class="flex flex-col items-center justify-center text-slate-400 dark:text-slate-500 hover:opacity-80" href="#">
<span class="material-symbols-outlined" data-icon="assignment">assignment</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Задания</span>
</a>
<a class="flex flex-col items-center justify-center bg-[#5DB075]/10 text-[#5DB075] dark:text-[#72c28a] rounded-xl px-4 py-1.5 scale-105 transition-transform duration-300" href="#">
<span class="material-symbols-outlined" data-icon="emoji_events">emoji_events</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Цели</span>
</a>
<a class="flex flex-col items-center justify-center text-slate-400 dark:text-slate-500 hover:opacity-80" href="#">
<span class="material-symbols-outlined" data-icon="person">person</span>
<span class="text-[11px] font-medium font-['Plus_Jakarta_Sans']">Профиль</span>
</a>
</nav>
<footer class="w-full mt-auto bg-slate-50 dark:bg-slate-900/50 w-full px-6 py-12 flex flex-col items-center text-center gap-6">
<div class="font-bold text-[#5DB075] text-lg">Помощь по дому</div>
<div class="flex gap-6">
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Родителям</a>
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Правила</a>
<a class="text-xs text-slate-500 font-['Plus_Jakarta_Sans'] hover:text-[#5DB075]" href="#">Поддержка</a>
</div>
<p class="text-xs text-slate-500 font-['Plus_Jakarta_Sans']">© 2024 Помощь по дому. Вместе веселее!</p>
</footer>
</body></html>
