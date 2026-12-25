<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>طاولة برو | TablePro DZ — معاينة تفاعلية</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Cairo & Tajawal -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Cairo', 'Tajawal', 'sans-serif'],
          },
          colors: {
            slatebg: '#0b0f17',
            cardbg: '#131a26',
            cardborder: '#1f293b',
            amberpro: '#f59e0b',
            emeraldpro: '#10b981',
          }
        }
      }
    }
  </script>

  <style>
    body {
      font-family: 'Cairo', 'Tajawal', sans-serif;
      background-color: #0b0f17;
      color: #f1f5f9;
      overflow-x: hidden;
    }

    /* Custom subtle scrollbar */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #0b0f17; }
    ::-webkit-scrollbar-thumb { background: #263248; border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: #3b4c6b; }

    /* Smooth fade transition for views */
    .view-section {
      animation: fadeSlide 0.28s ease-out;
    }
    @keyframes fadeSlide {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Pulse indicator for live status */
    @keyframes pulseDot {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(1.25); }
    }
    .pulse-dot {
      animation: pulseDot 1.8s infinite ease-in-out;
    }

    /* Phone mockup shadow & frame */
    .phone-frame {
      box-shadow: 0 25px 60px -15px rgba(0, 0, 0, 0.75), 0 0 0 1px rgba(255,255,255,0.08);
    }

    /* Drawer animation */
    .drawer-enter {
      animation: slideLeft 0.25s ease-out;
    }
    @keyframes slideLeft {
      from { opacity: 0; transform: translateX(-24px); }
      to { opacity: 1; transform: translateX(0); }
    }

    /* Story Card Themes */
    .story-dark {
      background: radial-gradient(circle at top right, #292524 0%, #09090b 65%, #1c1917 100%);
      border-color: rgba(245, 158, 11, 0.35);
    }
    .story-warm {
      background: linear-gradient(155deg, #451a03 0%, #1c1917 50%, #7c2d12 100%);
      border-color: rgba(251, 146, 60, 0.45);
    }
    .story-emerald {
      background: linear-gradient(155deg, #064e3b 0%, #090d16 55%, #022c22 100%);
      border-color: rgba(16, 185, 129, 0.45);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-[#0b0f17] text-slate-100">

  <!-- Toast Notification Container (No alert()) -->
  <div id="toast-container" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[100] flex flex-col gap-2 items-center pointer-events-none w-full max-w-sm px-4"></div>

  <!-- Top Navigation & View Switcher Bar -->
  <header class="sticky top-0 z-40 border-b border-slate-800/80 bg-[#0b0f17]/90 backdrop-blur-xl">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3 flex flex-col md:flex-row items-center justify-between gap-3">
      
      <!-- Brand -->
      <div class="flex items-center gap-3 w-full md:w-auto justify-between md:justify-start">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-amber-400 to-orange-600 flex items-center justify-center shadow-lg shadow-amber-500/20 text-slate-950 font-extrabold text-lg">
            <i class="fa-solid fa-utensils"></i>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <h1 class="text-lg font-extrabold tracking-tight text-white">طاولة برو</h1>
              <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-amber-500/15 text-amber-400 border border-amber-500/30">TablePro DZ</span>
            </div>
            <p class="text-[11px] text-slate-400 flex items-center gap-1.5">
              <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 pulse-dot inline-block"></span>
              مقهى ومطعم لافلا — برج بوعريريج
            </p>
          </div>
        </div>

        <!-- Mobile Quick Live Badge -->
        <span class="md:hidden text-[11px] px-2.5 py-1 rounded-full bg-emerald-500/10 text-emerald-400 border border-emerald-500/25 font-semibold">
          مباشر الآن
        </span>
      </div>

      <!-- 3-View Interactive Switcher -->
      <nav class="flex items-center p-1 rounded-2xl bg-slate-900/90 border border-slate-800 w-full md:w-auto overflow-x-auto">
        <button onclick="switchView('dashboard')" id="tab-dashboard" class="tab-btn flex-1 md:flex-none whitespace-nowrap px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all flex items-center justify-center gap-2 bg-amber-500 text-slate-950 shadow-md">
          <i class="fa-solid fa-chart-pie"></i>
          <span>لوحة المحل</span>
        </button>
        <button onclick="switchView('customer')" id="tab-customer" class="tab-btn flex-1 md:flex-none whitespace-nowrap px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all flex items-center justify-center gap-2 text-slate-400 hover:text-white">
          <i class="fa-solid fa-qrcode"></i>
          <span>واجهة الزبون</span>
          <span id="cart-badge-nav" class="hidden px-1.5 py-0.5 text-[10px] rounded-full bg-emerald-500 text-slate-950 font-extrabold">0</span>
        </button>
        <button onclick="switchView('story')" id="tab-story" class="tab-btn flex-1 md:flex-none whitespace-nowrap px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all flex items-center justify-center gap-2 text-slate-400 hover:text-white">
          <i class="fa-brands fa-instagram"></i>
          <span>بطاقة الستوري</span>
        </button>
      </nav>

    </div>
  </header>

  <!-- Main Content Area -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6">

    <!-- =========================================================
         VIEW 1: PRO DASHBOARD (لوحة المحل)
         ========================================================= -->
    <section id="view-dashboard" class="view-section space-y-6">
      
      <!-- Stats Row -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
        <!-- Active Orders -->
        <div class="rounded-2xl bg-[#131a26] border border-slate-800/90 p-4 sm:p-5 relative overflow-hidden">
          <div class="flex items-center justify-between mb-3">
            <span class="text-xs sm:text-sm text-slate-400 font-medium">الطلبات النشطة</span>
            <div class="w-9 h-9 rounded-xl bg-amber-500/15 text-amber-400 flex items-center justify-center">
              <i class="fa-solid fa-bell-concierge"></i>
            </div>
          </div>
          <div id="stat-active-orders" class="text-2xl sm:text-3xl font-extrabold text-white">5</div>
          <p class="text-[11px] text-amber-400 mt-1 flex items-center gap-1">
            <i class="fa-solid fa-arrow-trend-up"></i>
            <span id="stat-new-count">1</span> طلب جديد ينتظر التأكيد
          </p>
        </div>

        <!-- Today's Revenue -->
        <div class="rounded-2xl bg-[#131a26] border border-slate-800/90 p-4 sm:p-5 relative overflow-hidden">
          <div class="flex items-center justify-between mb-3">
            <span class="text-xs sm:text-sm text-slate-400 font-medium">مداخيل اليوم</span>
            <div class="w-9 h-9 rounded-xl bg-emerald-500/15 text-emerald-400 flex items-center justify-center">
              <i class="fa-solid fa-coins"></i>
            </div>
          </div>
          <div class="flex items-baseline gap-1.5">
            <span id="stat-revenue" class="text-2xl sm:text-3xl font-extrabold text-white">68,400</span>
            <span class="text-xs font-bold text-slate-400">دج</span>
          </div>
          <p class="text-[11px] text-emerald-400 mt-1">+18% مقارنة بأمس</p>
        </div>

        <!-- Avg Prep Time -->
        <div class="rounded-2xl bg-[#131a26] border border-slate-800/90 p-4 sm:p-5 relative overflow-hidden">
          <div class="flex items-center justify-between mb-3">
            <span class="text-xs sm:text-sm text-slate-400 font-medium">متوسط التحضير</span>
            <div class="w-9 h-9 rounded-xl bg-sky-500/15 text-sky-400 flex items-center justify-center">
              <i class="fa-regular fa-clock"></i>
            </div>
          </div>
          <div class="flex items-baseline gap-1.5">
            <span class="text-2xl sm:text-3xl font-extrabold text-white">11</span>
            <span class="text-xs font-bold text-slate-400">دقيقة</span>
          </div>
          <p class="text-[11px] text-sky-400 mt-1">أسرع بـ 3 دقائق في الذروة</p>
        </div>

        <!-- Occupied Tables -->
        <div class="rounded-2xl bg-[#131a26] border border-slate-800/90 p-4 sm:p-5 relative overflow-hidden">
          <div class="flex items-center justify-between mb-3">
            <span class="text-xs sm:text-sm text-slate-400 font-medium">الطاولات المشغولة</span>
            <div class="w-9 h-9 rounded-xl bg-rose-500/15 text-rose-400 flex items-center justify-center">
              <i class="fa-solid fa-chair"></i>
            </div>
          </div>
          <div class="flex items-baseline gap-1.5">
            <span id="stat-occupied" class="text-2xl sm:text-3xl font-extrabold text-white">5</span>
            <span class="text-xs font-bold text-slate-400">/ 8 طاولات</span>
          </div>
          <p class="text-[11px] text-slate-400 mt-1">نسبة الإشغال الحالية: <span id="stat-occupancy-pct" class="text-white font-bold">63%</span></p>
        </div>
      </div>

      <!-- Floor Plan + Table Drawer Grid -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        
        <!-- Interactive Floor Plan (8 cols) -->
        <div class="lg:col-span-8 rounded-2xl bg-[#131a26] border border-slate-800/90 p-5">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
            <div>
              <h2 class="text-base sm:text-lg font-extrabold text-white flex items-center gap-2">
                <i class="fa-solid fa-table-cells-large text-amber-400"></i>
                خريطة الطاولات الحيّة (Floor Plan)
              </h2>
              <p class="text-xs text-slate-400 mt-0.5">اضغط على أي طاولة لعرض تفاصيل الطلب وتحديث الحالة فورًا</p>
            </div>
            <!-- Status Legend -->
            <div class="flex flex-wrap items-center gap-2 text-[11px]">
              <span class="flex items-center gap-1.5 px-2 py-1 rounded-lg bg-slate-900 border border-slate-800">
                <span class="w-2 h-2 rounded-full bg-emerald-400"></span> شاغرة
              </span>
              <span class="flex items-center gap-1.5 px-2 py-1 rounded-lg bg-slate-900 border border-slate-800">
                <span class="w-2 h-2 rounded-full bg-sky-400"></span> طلب جديد
              </span>
              <span class="flex items-center gap-1.5 px-2 py-1 rounded-lg bg-slate-900 border border-slate-800">
                <span class="w-2 h-2 rounded-full bg-amber-400"></span> قيد التحضير
              </span>
              <span class="flex items-center gap-1.5 px-2 py-1 rounded-lg bg-slate-900 border border-slate-800">
                <span class="w-2 h-2 rounded-full bg-rose-400"></span> بانتظار الدفع
              </span>
            </div>
          </div>

          <!-- 8 Interactive Tables Grid -->
          <div id="floor-plan-grid" class="grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-4">
            <!-- Rendered by JS -->
          </div>
        </div>

        <!-- Side Drawer: Selected Table Details (4 cols) -->
        <div class="lg:col-span-4 rounded-2xl bg-[#131a26] border border-slate-800/90 p-5 flex flex-col min-h-[340px]">
          <div id="table-drawer-content" class="flex-1 flex flex-col">
            <!-- Rendered by JS -->
          </div>
        </div>

      </div>

      <!-- Bottom Row: Kitchen Queue + Mini Revenue Chart -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        
        <!-- Live Kitchen Queue (7 cols) -->
        <div class="lg:col-span-7 rounded-2xl bg-[#131a26] border border-slate-800/90 p-5">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-base font-extrabold text-white flex items-center gap-2">
              <i class="fa-solid fa-fire-burner text-orange-400"></i>
              شاشة المطبخ (Live Kitchen Queue)
            </h3>
            <span class="text-[11px] px-2.5 py-1 rounded-full bg-slate-900 border border-slate-800 text-slate-300">
              تحديث لحظي
            </span>
          </div>
          <div id="kitchen-queue" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <!-- Rendered by JS -->
          </div>
        </div>

        <!-- Top Items / Daily Revenue Mini Bar Chart (5 cols) -->
        <div class="lg:col-span-5 rounded-2xl bg-[#131a26] border border-slate-800/90 p-5">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-base font-extrabold text-white flex items-center gap-2">
              <i class="fa-solid fa-ranking-star text-emerald-400"></i>
              الأصناف الأكثر طلبًا اليوم
            </h3>
            <span class="text-[11px] text-slate-400">بالدينار الجزائري</span>
          </div>
          <div class="space-y-4">
            <div>
              <div class="flex justify-between text-xs mb-1.5">
                <span class="font-semibold text-slate-200">بيتزا بوايي رويال (Royale)</span>
                <span class="text-amber-400 font-bold">24 طلب — 19,200 دج</span>
              </div>
              <div class="w-full h-2.5 bg-slate-900 rounded-full overflow-hidden">
                <div class="h-full bg-gradient-to-l from-amber-400 to-orange-500 rounded-full" style="width: 92%"></div>
              </div>
            </div>
            <div>
              <div class="flex justify-between text-xs mb-1.5">
                <span class="font-semibold text-slate-200">برغر لافلا كريسبي (Double)</span>
                <span class="text-emerald-400 font-bold">19 طلب — 12,350 دج</span>
              </div>
              <div class="w-full h-2.5 bg-slate-900 rounded-full overflow-hidden">
                <div class="h-full bg-gradient-to-l from-emerald-400 to-teal-500 rounded-full" style="width: 76%"></div>
              </div>
            </div>
            <div>
              <div class="flex justify-between text-xs mb-1.5">
                <span class="font-semibold text-slate-200">موهيتو لافلا بالنعناع والليمون</span>
                <span class="text-sky-400 font-bold">31 طلب — 10,850 دج</span>
              </div>
              <div class="w-full h-2.5 bg-slate-900 rounded-full overflow-hidden">
                <div class="h-full bg-gradient-to-l from-sky-400 to-blue-500 rounded-full" style="width: 68%"></div>
              </div>
            </div>
            <div>
              <div class="flex justify-between text-xs mb-1.5">
                <span class="font-semibold text-slate-200">تيراميسو إيطالي منزلي</span>
                <span class="text-rose-400 font-bold">14 طلب — 7,000 دج</span>
              </div>
              <div class="w-full h-2.5 bg-slate-900 rounded-full overflow-hidden">
                <div class="h-full bg-gradient-to-l from-rose-400 to-pink-500 rounded-full" style="width: 48%"></div>
              </div>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- =========================================================
         VIEW 2: CUSTOMER QR MENU (واجهة الزبون)
         ========================================================= -->
    <section id="view-customer" class="view-section hidden">
      <div class="flex flex-col lg:flex-row items-center lg:items-start justify-center gap-8">
        
        <!-- Left Context Guide -->
        <div class="max-w-sm text-center lg:text-right space-y-4 lg:mt-10">
          <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/10 text-emerald-400 border border-emerald-500/25 text-xs font-bold">
            <i class="fa-solid fa-bolt"></i> تجربة تفاعلية حقيقية
          </span>
          <h2 class="text-2xl font-extrabold text-white leading-snug">
            واجهة الزبون عبر مسح QR على الطاولة
          </h2>
          <p class="text-sm text-slate-400 leading-relaxed">
            أضف أصنافًا من القائمة على الهاتف وجرّب ميزة <strong class="text-white">تقسيم الفاتورة</strong> أو <strong class="text-amber-400">دعوة على الطاولة</strong>. عند الضغط على <strong class="text-emerald-400">إرسال الطلب للمطبخ</strong>، سيصل الطلب فورًا إلى <strong class="text-white">الطاولة 04</strong> في لوحة المحل!
          </p>
          <div class="p-4 rounded-2xl bg-[#131a26] border border-slate-800/80 text-xs text-slate-300 space-y-2 text-right">
            <div class="flex items-center gap-2">
              <i class="fa-solid fa-check-circle text-emerald-400"></i>
              <span>بدون تحميل تطبيق — يفتح فورًا في المتصفح</span>
            </div>
            <div class="flex items-center gap-2">
              <i class="fa-solid fa-check-circle text-emerald-400"></i>
              <span>واجهة سريعة بالدارجة/العربية والأسعار بالدينار (دج)</span>
            </div>
            <div class="flex items-center gap-2">
              <i class="fa-solid fa-check-circle text-emerald-400"></i>
              <span>مزامنة لحظية مع شاشة المطبخ والكاشير</span>
            </div>
          </div>
        </div>

        <!-- Realistic Mobile Phone Frame Mockup -->
        <div class="phone-frame w-full max-w-[390px] rounded-[42px] bg-[#0f141e] border-[10px] border-slate-900 overflow-hidden flex flex-col relative h-[760px]">
          
          <!-- Phone Top Notch / Status Bar -->
          <div class="bg-[#0f141e] pt-3 pb-2 px-6 flex items-center justify-between text-[11px] text-slate-300 shrink-0">
            <span class="font-bold">21:45</span>
            <div class="w-24 h-5 bg-slate-950 rounded-full flex items-center justify-center">
              <div class="w-2 h-2 rounded-full bg-slate-800"></div>
            </div>
            <div class="flex items-center gap-1.5">
              <i class="fa-solid fa-wifi"></i>
              <i class="fa-solid fa-battery-three-quarters"></i>
            </div>
          </div>

          <!-- Venue Header inside Phone -->
          <div class="px-4 py-3 bg-gradient-to-b from-slate-900 to-[#0f141e] border-b border-slate-800/80 shrink-0">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-2.5">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-amber-400 to-orange-600 text-slate-950 flex items-center justify-center font-extrabold">
                  <i class="fa-solid fa-mug-hot"></i>
                </div>
                <div>
                  <h3 class="text-sm font-extrabold text-white">مقهى ومطعم لافلا</h3>
                  <p class="text-[11px] text-amber-400 font-semibold flex items-center gap-1">
                    <i class="fa-solid fa-location-dot"></i> طاولة 04 — الجلسة الداخلية
                  </p>
                </div>
              </div>
              <!-- Gift a Round Button -->
              <button onclick="openGiftModal()" class="px-2.5 py-1.5 rounded-xl bg-gradient-to-l from-amber-500/20 to-orange-500/20 border border-amber-500/40 text-amber-300 text-[11px] font-bold flex items-center gap-1 hover:bg-amber-500/30 transition">
                <i class="fa-solid fa-gift"></i>
                <span>دعوة</span>
              </button>
            </div>

            <!-- Category Tabs -->
            <div class="flex items-center gap-2 mt-3.5 overflow-x-auto pb-1">
              <button onclick="setMenuCategory('drinks')" id="cat-drinks" class="menu-cat-btn whitespace-nowrap px-3.5 py-1.5 rounded-xl text-xs font-bold bg-amber-500 text-slate-950 transition">
                قهوة ومشروبات
              </button>
              <button onclick="setMenuCategory('food')" id="cat-food" class="menu-cat-btn whitespace-nowrap px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-800/80 text-slate-300 hover:bg-slate-800 transition">
                بيتزا وبرغر
              </button>
              <button onclick="setMenuCategory('desserts')" id="cat-desserts" class="menu-cat-btn whitespace-nowrap px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-800/80 text-slate-300 hover:bg-slate-800 transition">
                تحليات
              </button>
            </div>
          </div>

          <!-- Menu Items Scrollable List -->
          <div id="qr-menu-list" class="flex-1 overflow-y-auto px-4 py-3 space-y-3 pb-44">
            <!-- Rendered by JS -->
          </div>

          <!-- Floating Order Summary Bar inside Phone -->
          <div class="absolute bottom-0 inset-x-0 p-3 bg-gradient-to-t from-[#0b0f17] via-[#0f141e]/95 to-transparent pt-6">
            <div class="rounded-2xl bg-[#161e2e] border border-slate-700/80 p-3.5 shadow-2xl space-y-3">
              
              <!-- Split Bill Toggle -->
              <div class="flex items-center justify-between text-xs border-b border-slate-700/60 pb-2.5">
                <label class="flex items-center gap-2 cursor-pointer select-none">
                  <input type="checkbox" id="split-bill-toggle" onchange="updateCartUI()" class="w-4 h-4 accent-amber-500 rounded" />
                  <span class="font-bold text-slate-200">تقسيم الفاتورة (Split Bill)</span>
                </label>
                <div id="split-controls" class="hidden items-center gap-2 bg-slate-900 rounded-lg px-2 py-0.5 border border-slate-700">
                  <button onclick="changeSplitCount(-1)" class="text-slate-300 hover:text-white font-bold px-1">-</button>
                  <span id="split-count" class="text-amber-400 font-extrabold">2</span>
                  <button onclick="changeSplitCount(1)" class="text-slate-300 hover:text-white font-bold px-1">+</button>
                  <span class="text-[10px] text-slate-400">أشخاص</span>
                </div>
              </div>

              <!-- Total & Submit -->
              <div class="flex items-center justify-between gap-3">
                <div>
                  <p class="text-[10px] text-slate-400">
                    المجموع (<span id="cart-items-count">0</span> أصناف)
                  </p>
                  <div class="flex items-baseline gap-1">
                    <span id="cart-total" class="text-lg font-extrabold text-white">0</span>
                    <span class="text-[11px] font-bold text-amber-400">دج</span>
                  </div>
                  <p id="split-per-person" class="hidden text-[10px] text-emerald-400 font-bold"></p>
                </div>

                <button onclick="submitCustomerOrder()" id="submit-order-btn" class="px-4 py-2.5 rounded-xl bg-gradient-to-l from-emerald-500 to-teal-500 hover:from-emerald-400 hover:to-teal-400 text-slate-950 font-extrabold text-xs flex items-center gap-2 shadow-lg shadow-emerald-500/20 transition active:scale-95">
                  <i class="fa-solid fa-paper-plane"></i>
                  <span>إرسال الطلب للمطبخ</span>
                </button>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- =========================================================
         VIEW 3: VIRAL STORY CARD (بطاقة الستوري)
         ========================================================= -->
    <section id="view-story" class="view-section hidden">
      <div class="flex flex-col lg:flex-row items-center justify-center gap-8">
        
        <!-- Controls Side -->
        <div class="w-full max-w-sm space-y-5">
          <div>
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/10 text-amber-400 border border-amber-500/25 text-xs font-bold mb-3">
              <i class="fa-brands fa-instagram"></i> محرك الانتشار الفيروسي
            </span>
            <h2 class="text-2xl font-extrabold text-white">بطاقة الستوري التفاعلية</h2>
            <p class="text-sm text-slate-400 mt-1.5 leading-relaxed">
              بعد نهاية كل سهرة، يحصل الزبون على بطاقة أنيقة جاهزة للمشاركة على Instagram Story بدون إظهار المبلغ الكلي، مع كود QR يدعو أصدقاءه لتجربة المحل والحصول على خصم.
            </p>
          </div>

          <!-- Theme Selector -->
          <div class="rounded-2xl bg-[#131a26] border border-slate-800 p-4 space-y-3">
            <h3 class="text-xs font-bold text-slate-300">اختر طابع البطاقة (Theme)</h3>
            <div class="grid grid-cols-3 gap-2">
              <button onclick="setStoryTheme('dark')" id="theme-dark" class="story-theme-btn py-2.5 rounded-xl text-xs font-bold border-2 border-amber-500 bg-zinc-900 text-amber-400 transition">
                داكن فخم
              </button>
              <button onclick="setStoryTheme('warm')" id="theme-warm" class="story-theme-btn py-2.5 rounded-xl text-xs font-bold border border-slate-700 bg-orange-950/60 text-orange-300 transition">
                دافئ
              </button>
              <button onclick="setStoryTheme('emerald')" id="theme-emerald" class="story-theme-btn py-2.5 rounded-xl text-xs font-bold border border-slate-700 bg-emerald-950/60 text-emerald-300 transition">
                زمردي
              </button>
            </div>
          </div>

          <!-- Share CTA -->
          <button onclick="showToast('تم تجهيز بطاقة الستوري للمشاركة بنجاح!', 'success')" class="w-full py-3 rounded-2xl bg-gradient-to-l from-amber-500 to-orange-500 text-slate-950 font-extrabold text-sm flex items-center justify-center gap-2 shadow-lg shadow-amber-500/20 hover:opacity-95 transition active:scale-95">
            <i class="fa-solid fa-share-nodes"></i>
            <span>مشاركة البطاقة على ستوري إنستغرام</span>
          </button>
        </div>

        <!-- Instagram Story 9:16 Card Preview -->
        <div id="story-card" class="story-dark w-full max-w-[340px] aspect-[9/16] rounded-[34px] border-2 p-6 flex flex-col justify-between relative overflow-hidden shadow-2xl transition-all duration-300">
          
          <!-- Subtle Decorative Glow -->
          <div class="absolute -top-16 -right-16 w-48 h-48 rounded-full bg-amber-500/15 blur-3xl pointer-events-none"></div>
          <div class="absolute -bottom-16 -left-16 w-48 h-48 rounded-full bg-orange-500/10 blur-3xl pointer-events-none"></div>

          <!-- Story Top Header -->
          <div class="relative z-10 flex items-center justify-between">
            <div class="flex items-center gap-2.5">
              <div class="w-9 h-9 rounded-xl bg-amber-500/20 border border-amber-400/40 flex items-center justify-center text-amber-400 font-bold">
                <i class="fa-solid fa-mug-hot"></i>
              </div>
              <div>
                <p class="text-xs font-extrabold text-white">مقهى ومطعم لافلا</p>
                <p class="text-[10px] text-slate-300/80">برج بوعريريج • DZ</p>
              </div>
            </div>
            <span class="text-[10px] font-bold px-2.5 py-1 rounded-full bg-white/10 backdrop-blur-md text-white border border-white/15">
              طاولة 04
            </span>
          </div>

          <!-- Centerpiece -->
          <div class="relative z-10 text-center space-y-4 my-auto py-4">
            <p class="text-[11px] uppercase tracking-widest text-amber-400 font-bold">
              ★ سهرة لافلا الليلة ★
            </p>
            <h3 class="text-3xl font-extrabold text-white leading-tight">
              أفضل طبق<br />اليوم
            </h3>
            
            <!-- Highlighted Dish Box -->
            <div class="rounded-2xl bg-black/35 backdrop-blur-md border border-white/15 p-4 text-center">
              <div class="text-4xl mb-2">🍕</div>
              <p class="text-base font-extrabold text-white">بيتزا بوايي رويال</p>
              <p class="text-[11px] text-slate-300 mt-1">مع موهيتو لافلا بالنعناع والليمون</p>
              <div class="mt-3 inline-flex items-center gap-1.5 text-[11px] font-bold text-amber-300">
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <i class="fa-solid fa-star"></i>
                <span class="text-white mr-1">5.0</span>
              </div>
            </div>

            <p class="text-xs text-slate-300/90 italic">
              «الأجواء، السرعة، والطعم… مستوى آخر»
            </p>
          </div>

          <!-- Bottom QR Invite Footer -->
          <div class="relative z-10 rounded-2xl bg-white/10 backdrop-blur-md border border-white/15 p-3 flex items-center justify-between">
            <div>
              <p class="text-[11px] font-extrabold text-white">امسح الكود وخذ 10% خصم</p>
              <p class="text-[10px] text-slate-300">مدعوم عبر <span class="text-amber-400 font-bold">طاولة برو DZ</span></p>
            </div>
            <!-- Minimalist QR SVG Placeholder -->
            <div class="w-12 h-12 rounded-xl bg-white p-1.5 shrink-0 flex items-center justify-center">
              <svg viewBox="0 0 36 36" class="w-full h-full text-slate-950" fill="currentColor">
                <path d="M2 2h12v12H2V2zm3 3v6h6V5H5zm17-3h12v12H22V2zm3 3v6h6V5h-6zM2 22h12v12H2V22zm3 3v6h6v-6H5zm17-3h4v4h-4v-4zm8 0h4v4h-4v-4zm-4 4h4v4h-4v-4zm-4 4h4v4h-4v-4zm8 0h4v4h-4v-4z"/>
              </svg>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- Gift a Round Modal -->
  <div id="gift-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="w-full max-w-sm rounded-3xl bg-[#131a26] border border-amber-500/30 p-5 space-y-4 shadow-2xl view-section">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center">
            <i class="fa-solid fa-gift"></i>
          </div>
          <div>
            <h3 class="text-sm font-extrabold text-white">دعوة على الطاولة (Gift a Round)</h3>
            <p class="text-[11px] text-slate-400">ابعث قهوة أو تحلية لطاولة صديقك</p>
          </div>
        </div>
        <button onclick="closeGiftModal()" class="text-slate-400 hover:text-white p-1">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <div class="space-y-3">
        <div>
          <label class="text-[11px] font-bold text-slate-300 block mb-1">رقم الطاولة المُهدى إليها</label>
          <select id="gift-table-select" class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3 py-2 text-xs text-white focus:outline-none focus:border-amber-500">
            <option value="2">طاولة 02 (مشغولة)</option>
            <option value="6">طاولة 06 (مشغولة)</option>
            <option value="7">طاولة 07 (مشغولة)</option>
          </select>
        </div>
        <div>
          <label class="text-[11px] font-bold text-slate-300 block mb-1">اختر الهدية</label>
          <select id="gift-item-select" class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3 py-2 text-xs text-white focus:outline-none focus:border-amber-500">
            <option value="موهيتو لافلا بالنعناع|350">موهيتو لافلا بالنعناع — 350 دج</option>
            <option value="لاتيه كراميل مثلج|380">لاتيه كراميل مثلج — 380 دج</option>
            <option value="تيراميسو إيطالي منزلي|500">تيراميسو إيطالي منزلي — 500 دج</option>
          </select>
        </div>
        <div>
          <label class="text-[11px] font-bold text-slate-300 block mb-1">رسالة قصيرة (تظهر مع الطلب)</label>
          <input id="gift-note" type="text" placeholder="بصحتكم السهرة يا خويا!" class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3 py-2 text-xs text-white focus:outline-none focus:border-amber-500" />
        </div>
      </div>

      <button onclick="sendGiftRound()" class="w-full py-2.5 rounded-xl bg-gradient-to-l from-amber-500 to-orange-500 text-slate-950 font-extrabold text-xs flex items-center justify-center gap-2 hover:opacity-95 transition">
        <i class="fa-solid fa-paper-plane"></i>
        <span>إرسال الدعوة للطاولة الآن</span>
      </button>
    </div>
  </div>

  <!-- Application Logic -->
  <script>
    // =========================================================
    // 1. STATE & MOCK DATA (Algerian Cafe/Restaurant Pricing in DZD)
    // =========================================================
    const statusMeta = {
      free:      { label: 'شاغرة',         badge: 'bg-emerald-500/15 text-emerald-400 border-emerald-500/30', border: 'border-emerald-500/30', dot: 'bg-emerald-400' },
      new:       { label: 'طلب جديد',      badge: 'bg-sky-500/15 text-sky-400 border-sky-500/30',             border: 'border-sky-400/60',     dot: 'bg-sky-400 pulse-dot' },
      preparing: { label: 'قيد التحضير',   badge: 'bg-amber-500/15 text-amber-400 border-amber-500/30',       border: 'border-amber-400/50',   dot: 'bg-amber-400' },
      billing:   { label: 'بانتظار الدفع', badge: 'bg-rose-500/15 text-rose-400 border-rose-500/30',          border: 'border-rose-400/50',    dot: 'bg-rose-400' },
    };

    let todayRevenue = 68400;
    let selectedTableId = 2;

    let tables = [
      { id: 1, name: 'طاولة 01', seats: 2, status: 'free', elapsed: 0, items: [] },
      { id: 2, name: 'طاولة 02', seats: 4, status: 'preparing', elapsed: 9, items: [
        { name: 'بيتزا بوايي رويال', qty: 2, price: 800 },
        { name: 'موهيتو لافلا بالنعناع', qty: 2, price: 350 }
      ]},
      { id: 3, name: 'طاولة 03', seats: 4, status: 'free', elapsed: 0, items: [] },
      { id: 4, name: 'طاولة 04', seats: 4, status: 'new', elapsed: 2, items: [
        { name: 'برغر لافلا كريسبي', qty: 1, price: 650 },
        { name: 'إسبريسو دابل إيطالي', qty: 2, price: 200 }
      ]},
      { id: 5, name: 'طاولة 05', seats: 6, status: 'free', elapsed: 0, items: [] },
      { id: 6, name: 'طاولة 06', seats: 2, status: 'billing', elapsed: 34, items: [
        { name: 'تيراميسو إيطالي منزلي', qty: 2, price: 500 },
        { name: 'لاتيه كراميل مثلج', qty: 2, price: 380 }
      ]},
      { id: 7, name: 'طاولة 07', seats: 4, status: 'preparing', elapsed: 14, items: [
        { name: 'طاكوس ميكس فاست فود', qty: 2, price: 550 },
        { name: 'كوكا كولا زجاج', qty: 2, price: 120 }
      ]},
      { id: 8, name: 'طاولة 08', seats: 6, status: 'billing', elapsed: 41, items: [
        { name: 'بيتزا 4 فصول', qty: 1, price: 750 },
        { name: 'برغر لافلا كريسبي', qty: 2, price: 650 },
        { name: 'عصير برتقال طبيعي', qty: 3, price: 280 }
      ]}
    ];

    const menuItems = [
      // Drinks
      { id: 'd1', category: 'drinks', name: 'إسبريسو دابل إيطالي', desc: 'حبوب أرابيكا محمصة طازجة', price: 200, emoji: '☕' },
      { id: 'd2', category: 'drinks', name: 'لاتيه كراميل مثلج', desc: 'حليب بارد مع صوص كراميل بيتي', price: 380, emoji: '🧋' },
      { id: 'd3', category: 'drinks', name: 'موهيتو لافلا بالنعناع', desc: 'ليمون طازج، نعناع، ومياه غازية', price: 350, emoji: '🍹' },
      { id: 'd4', category: 'drinks', name: 'عصير برتقال طبيعي', desc: 'معصور طازج عند الطلب', price: 280, emoji: '🍊' },
      // Food
      { id: 'f1', category: 'food', name: 'بيتزا بوايي رويال', desc: 'صلصة طماطم بيتية، دجاج، موزاريلا', price: 800, emoji: '🍕' },
      { id: 'f2', category: 'food', name: 'برغر لافلا كريسبي', desc: 'شريحتا دجاج مقرمش، شيدار، صوص خاص', price: 650, emoji: '🍔' },
      { id: 'f3', category: 'food', name: 'طاكوس ميكس فاست فود', desc: 'دجاج ومرقاز مع صوص جبن ساخن', price: 550, emoji: '🌯' },
      { id: 'f4', category: 'food', name: 'بيتزا 4 فصول', desc: 'خضار مشوية، تونة، زيتون وموزاريلا', price: 750, emoji: '🍕' },
      // Desserts
      { id: 's1', category: 'desserts', name: 'تيراميسو إيطالي منزلي', desc: 'ماسكاربوني وقهوة إسبريسو فاخرة', price: 500, emoji: '🍰' },
      { id: 's2', category: 'desserts', name: 'كريب نوتيلا وموز', desc: 'كريب دافئ مع مكسرات محمصة', price: 420, emoji: '🥞' },
      { id: 's3', category: 'desserts', name: 'تشيز كيك فواكه حمراء', desc: 'طبقة بسكويت مقرمشة مع كولي توت', price: 550, emoji: '🍓' },
    ];

    let currentCategory = 'drinks';
    let cart = {}; // { itemId: qty }
    let splitCount = 2;

    // =========================================================
    // 2. HELPERS
    // =========================================================
    const formatDZD = (num) => Number(num || 0).toLocaleString('en-US');

    function tableTotal(table) {
      return table.items.reduce((sum, it) => sum + (it.price * it.qty), 0);
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const colors = {
        success: 'bg-emerald-500 text-slate-950',
        warning: 'bg-amber-500 text-slate-950',
        info: 'bg-slate-800 text-white border border-slate-700'
      };
      el.className = `pointer-events-auto px-4 py-2.5 rounded-2xl text-xs font-extrabold shadow-2xl flex items-center gap-2 transition-all duration-300 ${colors[type] || colors.info}`;
      el.innerHTML = `<i class="fa-solid ${type === 'success' ? 'fa-circle-check' : 'fa-bell'}"></i><span>${message}</span>`;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transform = 'translateY(10px)';
        setTimeout(() => el.remove(), 300);
      }, 3000);
    }

    // =========================================================
    // 3. VIEW SWITCHER
    // =========================================================
    function switchView(view) {
      ['dashboard', 'customer', 'story'].forEach(v => {
        const sec = document.getElementById(`view-${v}`);
        const btn = document.getElementById(`tab-${v}`);
        if (v === view) {
          sec.classList.remove('hidden');
          btn.className = 'tab-btn flex-1 md:flex-none whitespace-nowrap px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all flex items-center justify-center gap-2 bg-amber-500 text-slate-950 shadow-md';
        } else {
          sec.classList.add('hidden');
          btn.className = 'tab-btn flex-1 md:flex-none whitespace-nowrap px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all flex items-center justify-center gap-2 text-slate-400 hover:text-white';
        }
      });
    }

    // =========================================================
    // 4. DASHBOARD RENDERING
    // =========================================================
    function renderDashboard() {
      // Update Stats
      const occupiedTables = tables.filter(t => t.status !== 'free');
      const newOrders = tables.filter(t => t.status === 'new').length;
      const activeOrders = tables.filter(t => t.status === 'new' || t.status === 'preparing').length;

      document.getElementById('stat-active-orders').textContent = activeOrders;
      document.getElementById('stat-new-count').textContent = newOrders;
      document.getElementById('stat-revenue').textContent = formatDZD(todayRevenue);
      document.getElementById('stat-occupied').textContent = occupiedTables.length;
      document.getElementById('stat-occupancy-pct').textContent = Math.round((occupiedTables.length / tables.length) * 100) + '%';

      // Render Floor Plan Grid
      const grid = document.getElementById('floor-plan-grid');
      grid.innerHTML = tables.map(t => {
        const meta = statusMeta[t.status];
        const isSelected = t.id === selectedTableId;
        const total = tableTotal(t);
        return `
          <button onclick="selectTable(${t.id})"
            class="text-right rounded-2xl p-3.5 border transition-all duration-200 flex flex-col justify-between min-h-[118px] relative
              ${isSelected ? 'bg-slate-800/90 ring-2 ring-amber-400 border-amber-400' : 'bg-slate-900/70 hover:bg-slate-800/60 ' + meta.border}">
            <div class="flex items-center justify-between w-full">
              <span class="text-sm font-extrabold text-white">${t.name}</span>
              <span class="w-2.5 h-2.5 rounded-full ${meta.dot}"></span>
            </div>
            <div class="my-2">
              <span class="inline-block text-[10px] font-bold px-2 py-0.5 rounded-full border ${meta.badge}">
                ${meta.label}
              </span>
            </div>
            <div class="flex items-center justify-between w-full text-[11px] text-slate-400 pt-1.5 border-t border-slate-800/80">
              <span>${t.status === 'free' ? `${t.seats} مقاعد` : `${t.elapsed} د`}</span>
              <span class="font-extrabold ${t.status === 'free' ? 'text-slate-500' : 'text-amber-400'}">
                ${t.status === 'free' ? '—' : formatDZD(total) + ' دج'}
              </span>
            </div>
          </button>
        `;
      }).join('');

      renderTableDrawer();
      renderKitchenQueue();
    }

    function selectTable(id) {
      selectedTableId = id;
      renderDashboard();
    }

    function renderTableDrawer() {
      const container = document.getElementById('table-drawer-content');
      const table = tables.find(t => t.id === selectedTableId);
      if (!table) return;

      const meta = statusMeta[table.status];
      const total = tableTotal(table);

      const itemsHTML = table.items.length
        ? table.items.map(it => `
            <div class="flex items-center justify-between py-2 border-b border-slate-800/80 text-xs">
              <div>
                <p class="font-bold text-slate-200">${it.name}</p>
                <p class="text-[10px] text-slate-400">${it.qty} × ${formatDZD(it.price)} دج</p>
              </div>
              <span class="font-extrabold text-amber-400">${formatDZD(it.qty * it.price)} دج</span>
            </div>
          `).join('')
        : `<div class="flex-1 flex flex-col items-center justify-center text-slate-500 py-8 text-xs gap-2">
             <i class="fa-solid fa-chair text-2xl opacity-40"></i>
             <span>الطاولة شاغرة حاليًا ولا توجد طلبات نشطة</span>
           </div>`;

      container.innerHTML = `
        <div class="drawer-enter flex flex-col h-full">
          <div class="flex items-center justify-between pb-3 border-b border-slate-800">
            <div>
              <h3 class="text-base font-extrabold text-white">${table.name}</h3>
              <p class="text-[11px] text-slate-400">${table.seats} مقاعد ${table.elapsed ? `• منذ ${table.elapsed} دقيقة` : ''}</p>
            </div>
            <span class="text-[11px] font-bold px-2.5 py-1 rounded-full border ${meta.badge}">
              ${meta.label}
            </span>
          </div>

          <div class="flex-1 overflow-y-auto my-2 pr-1">
            ${itemsHTML}
          </div>

          ${table.items.length ? `
            <div class="pt-3 border-t border-slate-800 space-y-3">
              <div class="flex items-center justify-between">
                <span class="text-xs text-slate-400 font-bold">الإجمالي الحالي</span>
                <span class="text-lg font-extrabold text-white">${formatDZD(total)} <span class="text-xs text-amber-400">دج</span></span>
              </div>
              <div class="grid grid-cols-3 gap-2">
                <button onclick="updateTableStatus(${table.id}, 'preparing')" class="py-2 rounded-xl text-[11px] font-bold bg-amber-500/15 text-amber-400 border border-amber-500/30 hover:bg-amber-500/25 transition">
                  إرسال للمطبخ
                </button>
                <button onclick="updateTableStatus(${table.id}, 'billing')" class="py-2 rounded-xl text-[11px] font-bold bg-sky-500/15 text-sky-400 border border-sky-500/30 hover:bg-sky-500/25 transition">
                  جاهز
                </button>
                <button onclick="updateTableStatus(${table.id}, 'free')" class="py-2 rounded-xl text-[11px] font-bold bg-emerald-500 text-slate-950 hover:bg-emerald-400 transition">
                  تم الدفع
                </button>
              </div>
            </div>
          ` : `
            <button onclick="switchView('customer')" class="w-full py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-bold transition">
              محاكاة طلب من واجهة الزبون
            </button>
          `}
        </div>
      `;
    }

    function updateTableStatus(id, newStatus) {
      const table = tables.find(t => t.id === id);
      if (!table) return;

      if (newStatus === 'free' && table.items.length > 0) {
        const paid = tableTotal(table);
        todayRevenue += paid;
        table.items = [];
        table.elapsed = 0;
        table.status = 'free';
        showToast(`تم تسجيل دفع ${formatDZD(paid)} دج لـ ${table.name}`, 'success');
      } else {
        table.status = newStatus;
        if (newStatus === 'preparing') showToast(`تم إرسال طلب ${table.name} إلى المطبخ`, 'warning');
        if (newStatus === 'billing') showToast(`طلب ${table.name} جاهز وبانتظار الدفع`, 'info');
      }
      renderDashboard();
    }

    function renderKitchenQueue() {
      const queue = document.getElementById('kitchen-queue');
      const active = tables.filter(t => t.status === 'new' || t.status === 'preparing');

      if (!active.length) {
        queue.innerHTML = `<div class="col-span-2 text-center py-6 text-xs text-slate-500">لا توجد طلبات قيد التحضير في المطبخ حاليًا.</div>`;
        return;
      }

      queue.innerHTML = active.map(t => `
        <div class="rounded-xl bg-slate-900/90 border border-slate-800 p-3 space-y-2">
          <div class="flex items-center justify-between">
            <span class="text-xs font-extrabold text-white">${t.name}</span>
            <span class="text-[10px] font-bold px-2 py-0.5 rounded-full border ${statusMeta[t.status].badge}">
              ${t.status === 'new' ? 'جديد!' : `منذ ${t.elapsed} د`}
            </span>
          </div>
          <ul class="text-[11px] text-slate-300 space-y-1">
            ${t.items.map(it => `<li class="flex justify-between"><span>• ${it.name}</span><span class="text-amber-400 font-bold">×${it.qty}</span></li>`).join('')}
          </ul>
          <button onclick="updateTableStatus(${t.id}, 'billing')" class="w-full py-1.5 rounded-lg bg-slate-800 hover:bg-emerald-500 hover:text-slate-950 text-[11px] font-bold text-slate-200 transition">
            تأكيد الجاهزية ✓
          </button>
        </div>
      `).join('');
    }

    // =========================================================
    // 5. CUSTOMER QR MENU
    // =========================================================
    function setMenuCategory(cat) {
      currentCategory = cat;
      document.querySelectorAll('.menu-cat-btn').forEach(btn => {
        btn.className = 'menu-cat-btn whitespace-nowrap px-3.5 py-1.5 rounded-xl text-xs font-bold bg-slate-800/80 text-slate-300 hover:bg-slate-800 transition';
      });
      document.getElementById(`cat-${cat}`).className = 'menu-cat-btn whitespace-nowrap px-3.5 py-1.5 rounded-xl text-xs font-bold bg-amber-500 text-slate-950 transition';
      renderQRMenu();
    }

    function renderQRMenu() {
      const list = document.getElementById('qr-menu-list');
      const items = menuItems.filter(i => i.category === currentCategory);

      list.innerHTML = items.map(item => {
        const qty = cart[item.id] || 0;
        return `
          <div class="rounded-2xl bg-[#161e2e] border border-slate-800/90 p-3 flex items-center justify-between gap-3">
            <div class="flex items-center gap-3">
              <div class="w-12 h-12 rounded-xl bg-slate-900 flex items-center justify-center text-2xl shrink-0">
                ${item.emoji}
              </div>
              <div>
                <h4 class="text-xs font-extrabold text-white">${item.name}</h4>
                <p class="text-[10px] text-slate-400 mt-0.5 leading-snug">${item.desc}</p>
                <p class="text-xs font-extrabold text-amber-400 mt-1">${formatDZD(item.price)} دج</p>
              </div>
            </div>
            <div class="shrink-0">
              ${qty === 0 ? `
                <button onclick="updateCart('${item.id}', 1)" class="w-8 h-8 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 flex items-center justify-center font-extrabold text-sm transition active:scale-90">
                  <i class="fa-solid fa-plus"></i>
                </button>
              ` : `
                <div class="flex items-center gap-2 bg-slate-900 rounded-xl px-1.5 py-1 border border-amber-500/40">
                  <button onclick="updateCart('${item.id}', -1)" class="w-6 h-6 rounded-lg bg-slate-800 text-white text-xs font-bold">-</button>
                  <span class="text-xs font-extrabold text-amber-400 w-3 text-center">${qty}</span>
                  <button onclick="updateCart('${item.id}', 1)" class="w-6 h-6 rounded-lg bg-amber-500 text-slate-950 text-xs font-bold">+</button>
                </div>
              `}
            </div>
          </div>
        `;
      }).join('');
    }

    function updateCart(itemId, delta) {
      cart[itemId] = (cart[itemId] || 0) + delta;
      if (cart[itemId] <= 0) delete cart[itemId];
      renderQRMenu();
      updateCartUI();
    }

    function changeSplitCount(delta) {
      splitCount = Math.max(2, Math.min(10, splitCount + delta));
      document.getElementById('split-count').textContent = splitCount;
      updateCartUI();
    }

    function updateCartUI() {
      let total = 0;
      let count = 0;
      Object.entries(cart).forEach(([id, qty]) => {
        const item = menuItems.find(m => m.id === id);
        if (item) {
          total += item.price * qty;
          count += qty;
        }
      });

      document.getElementById('cart-items-count').textContent = count;
      document.getElementById('cart-total').textContent = formatDZD(total);

      const navBadge = document.getElementById('cart-badge-nav');
      if (count > 0) {
        navBadge.textContent = count;
        navBadge.classList.remove('hidden');
      } else {
        navBadge.classList.add('hidden');
      }

      const splitChecked = document.getElementById('split-bill-toggle').checked;
      const splitControls = document.getElementById('split-controls');
      const perPersonEl = document.getElementById('split-per-person');

      if (splitChecked) {
        splitControls.classList.remove('hidden');
        splitControls.classList.add('flex');
        perPersonEl.classList.remove('hidden');
        perPersonEl.textContent = `حصة كل شخص: ${formatDZD(Math.ceil(total / splitCount))} دج`;
      } else {
        splitControls.classList.add('hidden');
        splitControls.classList.remove('flex');
        perPersonEl.classList.add('hidden');
      }
    }

    function submitCustomerOrder() {
      const entries = Object.entries(cart);
      if (!entries.length) {
        showToast('أضف صنفًا واحدًا على الأقل قبل الإرسال!', 'warning');
        return;
      }

      // Push live into Table 04 in the Dashboard!
      const table4 = tables.find(t => t.id === 4);
      entries.forEach(([id, qty]) => {
        const item = menuItems.find(m => m.id === id);
        const existing = table4.items.find(i => i.name === item.name);
        if (existing) {
          existing.qty += qty;
        } else {
          table4.items.push({ name: item.name, qty, price: item.price });
        }
      });
      table4.status = 'new';
      table4.elapsed = 1;
      selectedTableId = 4;

      cart = {};
      renderQRMenu();
      updateCartUI();
      renderDashboard();

      showToast('تم إرسال طلبك إلى المطبخ وظهوره في طاولة 04!', 'success');
    }

    // Gift a Round Modal
    function openGiftModal() {
      const modal = document.getElementById('gift-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }
    function closeGiftModal() {
      const modal = document.getElementById('gift-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }
    function sendGiftRound() {
      const targetId = Number(document.getElementById('gift-table-select').value);
      const [itemName, priceStr] = document.getElementById('gift-item-select').value.split('|');
      const note = document.getElementById('gift-note').value.trim();

      const targetTable = tables.find(t => t.id === targetId);
      if (targetTable) {
        targetTable.items.push({
          name: `🎁 ${itemName}${note ? ` (${note})` : ''}`,
          qty: 1,
          price: Number(priceStr)
        });
        renderDashboard();
        showToast(`تم إرسال «${itemName}» كدعوة إلى ${targetTable.name}!`, 'success');
      }
      document.getElementById('gift-note').value = '';
      closeGiftModal();
    }

    // =========================================================
    // 6. STORY CARD THEMES
    // =========================================================
    function setStoryTheme(theme) {
      const card = document.getElementById('story-card');
      card.classList.remove('story-dark', 'story-warm', 'story-emerald');
      card.classList.add(`story-${theme}`);

      document.querySelectorAll('.story-theme-btn').forEach(b => {
        b.classList.remove('border-2', 'border-amber-500');
        b.classList.add('border', 'border-slate-700');
      });
      const activeBtn = document.getElementById(`theme-${theme}`);
      activeBtn.classList.remove('border', 'border-slate-700');
      activeBtn.classList.add('border-2', 'border-amber-500');
    }

    // Initial Load
    window.addEventListener('DOMContentLoaded', () => {
      renderDashboard();
      renderQRMenu();
      updateCartUI();
    });
  </script>
</body>
</html>