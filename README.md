<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>طاولة برو | TablePro DZ — بيتزا دار الزليج</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Cairo & Tajawal -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800;900&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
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
            cream: '#FAF6F0',
            espresso: '#1F1410',
            terracotta: '#C25934',
            oven: '#D97706',
            brass: '#C99A3B',
            zelligeBlue: '#1B4B5A',
            darkSlate: '#0E131B',
            darkCard: '#161F2E',
          }
        }
      }
    }
  </script>

  <style>
    body {
      font-family: 'Cairo', 'Tajawal', sans-serif;
      background-color: #140E0C;
      color: #1F1410;
      -webkit-tap-highlight-color: transparent;
      overflow-x: hidden;
    }

    /* Algerian Zellige Geometric Tile Pattern */
    .zellige-bg {
      background-color: #1F1410;
      background-image:
        linear-gradient(30deg, rgba(194, 89, 52, 0.24) 12%, transparent 12.5%, transparent 87%, rgba(194, 89, 52, 0.24) 87.5%, rgba(194, 89, 52, 0.24)),
        linear-gradient(150deg, rgba(194, 89, 52, 0.24) 12%, transparent 12.5%, transparent 87%, rgba(194, 89, 52, 0.24) 87.5%, rgba(194, 89, 52, 0.24)),
        linear-gradient(30deg, rgba(201, 154, 59, 0.16) 12%, transparent 12.5%, transparent 87%, rgba(201, 154, 59, 0.16) 87.5%, rgba(201, 154, 59, 0.16)),
        linear-gradient(150deg, rgba(201, 154, 59, 0.16) 12%, transparent 12.5%, transparent 87%, rgba(201, 154, 59, 0.16) 87.5%, rgba(201, 154, 59, 0.16)),
        linear-gradient(60deg, rgba(27, 75, 90, 0.38) 25%, transparent 25.5%, transparent 75%, rgba(27, 75, 90, 0.38) 75%, rgba(27, 75, 90, 0.38)),
        linear-gradient(60deg, rgba(27, 75, 90, 0.38) 25%, transparent 25.5%, transparent 75%, rgba(27, 75, 90, 0.38) 75%, rgba(27, 75, 90, 0.38));
      background-size: 40px 70px;
      background-position: 0 0, 0 0, 20px 35px, 20px 35px, 0 0, 20px 35px;
    }

    .zellige-strip {
      height: 8px;
      background: repeating-linear-gradient(
        90deg,
        #1B4B5A 0px, #1B4B5A 16px,
        #FAF6F0 16px, #FAF6F0 18px,
        #C25934 18px, #C25934 34px,
        #FAF6F0 34px, #FAF6F0 36px,
        #C99A3B 36px, #C99A3B 52px,
        #FAF6F0 52px, #FAF6F0 54px
      );
    }

    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    .fade-in {
      animation: fadeIn 0.25s ease-out;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .slide-up {
      animation: slideUp 0.28s cubic-bezier(0.16, 1, 0.3, 1);
    }
    @keyframes slideUp {
      from { transform: translateY(100%); opacity: 0.6; }
      to { transform: translateY(0); opacity: 1; }
    }

    @keyframes pulseSoft {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(1.25); }
    }
    .pulse-soft { animation: pulseSoft 1.8s infinite ease-in-out; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Toast Container (Zero alert() usage) -->
  <div id="toast-container" class="fixed top-5 left-1/2 -translate-x-1/2 z-[150] flex flex-col gap-2 items-center pointer-events-none w-full max-w-sm px-4"></div>

  <!-- =========================================================
       1. ENTRY GATE / ROLE SELECTOR SCREEN
       ========================================================= -->
  <section id="gate-screen" class="min-h-screen zellige-bg text-cream flex flex-col justify-between relative overflow-hidden">
    <div class="absolute inset-0 bg-gradient-to-b from-espresso/80 via-espresso/60 to-espresso/95 pointer-events-none"></div>
    <div class="zellige-strip relative z-10"></div>

    <div class="relative z-10 max-w-lg w-full mx-auto px-5 py-10 my-auto space-y-7 fade-in">
      <!-- Brand Header -->
      <div class="text-center space-y-3">
        <div class="w-20 h-20 mx-auto rounded-3xl bg-gradient-to-br from-terracotta via-oven to-brass text-cream flex items-center justify-center text-3xl shadow-2xl shadow-terracotta/30 border border-amber-300/30">
          <i class="fa-solid fa-fire-flame-curved"></i>
        </div>
        <div>
          <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-brass/15 border border-brass/40 text-amber-300 text-xs font-bold mb-2">
            <i class="fa-solid fa-sparkles"></i> TablePro DZ • طاولة برو
          </span>
          <h1 id="gate-brand-name" class="text-3xl font-black text-white tracking-tight">بيتزا دار الزليج</h1>
          <p id="gate-brand-tagline" class="text-sm text-amber-100/80 mt-1">بيتزا على الحطب • أجواء جزائرية أصيلة</p>
        </div>
      </div>

      <!-- Role Selection Cards -->
      <div id="role-cards" class="grid grid-cols-1 gap-4">
        <!-- Customer Entry -->
        <button onclick="enterCustomerMode()" class="group w-full text-right rounded-3xl bg-cream text-espresso p-5 shadow-2xl border-2 border-transparent hover:border-brass transition-all active:scale-[0.98] flex items-center justify-between gap-4">
          <div class="flex items-center gap-4">
            <div class="w-14 h-14 rounded-2xl bg-terracotta/15 text-terracotta flex items-center justify-center text-2xl shrink-0 group-hover:bg-terracotta group-hover:text-white transition">
              <i class="fa-solid fa-utensils"></i>
            </div>
            <div>
              <h2 class="text-lg font-black text-espresso">دخول كزبون</h2>
              <p class="text-xs text-stone-600 mt-0.5 leading-relaxed">
                تصفح القائمة والأسعار، اطلب لطاولتك، قسّم الحساب أو أهدِ ضيافة.
              </p>
            </div>
          </div>
          <i class="fa-solid fa-chevron-left text-terracotta text-lg shrink-0"></i>
        </button>

        <!-- Owner Login Trigger -->
        <button onclick="showOwnerLoginForm()" class="group w-full text-right rounded-3xl bg-darkCard/95 text-cream p-5 shadow-2xl border border-brass/35 hover:border-brass transition-all active:scale-[0.98] flex items-center justify-between gap-4">
          <div class="flex items-center gap-4">
            <div class="w-14 h-14 rounded-2xl bg-brass/15 text-amber-300 flex items-center justify-center text-2xl shrink-0 group-hover:bg-brass group-hover:text-espresso transition">
              <i class="fa-solid fa-store"></i>
            </div>
            <div>
              <h2 class="text-lg font-black text-white">تسجيل دخول صاحب المطعم</h2>
              <p class="text-xs text-slate-300 mt-0.5 leading-relaxed">
                إدارة الطاولات، استقبال الطلبات، تعديل القائمة ونشر النسخ (Draft/Publish).
              </p>
            </div>
          </div>
          <i class="fa-solid fa-lock text-amber-300 text-base shrink-0"></i>
        </button>
      </div>

      <!-- Owner Login Form (Hidden until selected) -->
      <div id="owner-login-box" class="hidden rounded-3xl bg-darkCard/95 border border-brass/40 p-6 shadow-2xl space-y-4 fade-in">
        <div class="flex items-center justify-between border-b border-slate-700/70 pb-3">
          <div class="flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-xl bg-brass/20 text-amber-300 flex items-center justify-center">
              <i class="fa-solid fa-shield-halved"></i>
            </div>
            <div>
              <h3 class="text-base font-black text-white">بوابة الإدارة والتسيير</h3>
              <p class="text-[11px] text-slate-400">صلاحيات صاحب المطعم والكاشير</p>
            </div>
          </div>
          <button onclick="backToGateCards()" class="text-xs font-bold text-amber-300 hover:text-white flex items-center gap-1">
            <i class="fa-solid fa-arrow-right"></i>
            <span>رجوع</span>
          </button>
        </div>

        <form onsubmit="handleOwnerLogin(event)" class="space-y-3.5">
          <div>
            <label class="text-xs font-bold text-slate-300 block mb-1">البريد الإلكتروني أو اسم المستخدم</label>
            <input id="login-email" type="text" value="owner@darzellige.dz" required
              class="w-full rounded-xl bg-darkSlate border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-brass" />
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="text-xs font-bold text-slate-300 block mb-1">كلمة المرور</label>
              <input id="login-password" type="password" value="123456" required
                class="w-full rounded-xl bg-darkSlate border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-brass" />
            </div>
            <div>
              <label class="text-xs font-bold text-slate-300 block mb-1">رمز PIN السريع</label>
              <input id="login-pin" type="text" value="2026" maxlength="6"
                class="w-full rounded-xl bg-darkSlate border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-brass" />
            </div>
          </div>

          <div class="rounded-xl bg-amber-500/10 border border-amber-500/30 px-3 py-2 text-[11px] text-amber-200 flex items-center gap-2">
            <i class="fa-solid fa-circle-info text-amber-400 shrink-0"></i>
            <span>بيانات تجريبية مفعّلة: <strong dir="ltr">owner@darzellige.dz</strong> / <strong dir="ltr">123456</strong> أو PIN <strong>2026</strong></span>
          </div>

          <button type="submit" class="w-full py-3 rounded-2xl bg-gradient-to-l from-brass to-oven text-espresso font-black text-sm shadow-lg hover:opacity-95 transition active:scale-[0.98]">
            دخول إلى لوحة التسيير
          </button>
        </form>
      </div>
    </div>

    <footer class="relative z-10 text-center py-4 text-[11px] text-amber-100/60">
      نظام طاولة برو • عزل تام بين واجهة الزبون وبوابة الإدارة
    </footer>
  </section>

  <!-- =========================================================
       2. ISOLATED CUSTOMER MODE (NO ADMIN TABS / NO STATS)
       ========================================================= -->
  <section id="customer-screen" class="hidden min-h-screen bg-[#EFE8DE] flex justify-center items-start py-0 sm:py-5">
    <div class="w-full max-w-md min-h-screen sm:min-h-[820px] bg-cream sm:rounded-[34px] sm:shadow-2xl sm:border border-[#DFD4C4] overflow-hidden flex flex-col relative pb-28">
      <div class="zellige-strip shrink-0"></div>

      <!-- Customer Header (Pure Guest Controls Only) -->
      <header class="sticky top-0 z-30 bg-cream/95 backdrop-blur-md border-b border-[#E5DACB] px-4 py-3 flex items-center justify-between gap-2">
        <div class="flex items-center gap-2.5 min-w-0">
          <button onclick="returnToEntryGate()" title="تغيير وضع الدخول" class="w-9 h-9 rounded-xl bg-white border border-[#E0D4C3] text-espresso flex items-center justify-center hover:bg-stone-100 shrink-0">
            <i class="fa-solid fa-right-from-bracket text-xs"></i>
          </button>
          <div class="min-w-0">
            <h1 id="cust-brand-name" class="text-sm font-black text-espresso truncate">بيتزا دار الزليج</h1>
            <div class="flex items-center gap-1.5 text-[11px] text-zelligeBlue font-bold">
              <span class="w-2 h-2 rounded-full bg-emerald-500 pulse-soft inline-block"></span>
              <select id="cust-table-select" onchange="onCustomerTableChange()" class="bg-transparent font-extrabold text-zelligeBlue focus:outline-none cursor-pointer">
                <!-- Populated dynamically from tableCount -->
              </select>
            </div>
          </div>
        </div>

        <button onclick="openStoryModal()" class="px-3 py-1.5 rounded-xl bg-espresso text-cream text-[11px] font-bold flex items-center gap-1.5 shrink-0 hover:bg-terracotta transition">
          <i class="fa-brands fa-instagram text-amber-400"></i>
          <span>فاتورة الستوري</span>
        </button>
      </header>

      <!-- Menu View -->
      <div id="cust-menu-view" class="flex-1 space-y-4">
        <!-- Hero -->
        <div class="px-4 pt-4">
          <div class="zellige-bg rounded-3xl p-5 text-cream relative overflow-hidden shadow-lg">
            <div class="absolute inset-0 bg-gradient-to-l from-espresso/90 via-espresso/70 to-transparent"></div>
            <div class="relative z-10 flex items-center justify-between gap-3">
              <div class="space-y-1">
                <span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full bg-brass/25 border border-brass/50 text-amber-300 text-[10px] font-bold">
                  <i class="fa-solid fa-fire"></i> قائمة منشورة <span id="cust-version-badge" class="mr-1">v1</span>
                </span>
                <h2 class="text-xl font-black leading-snug">أطباق ومشروبات</h2>
                <p id="cust-brand-tagline" class="text-[11px] text-amber-100/85">بيتزا على الحطب • أجواء جزائرية أصيلة</p>
              </div>
              <div class="text-5xl select-none">🍕</div>
            </div>
          </div>
        </div>

        <!-- Viral Quick Actions -->
        <div class="px-4 grid grid-cols-2 gap-2.5">
          <button onclick="openGiftModal()" class="p-3 rounded-2xl bg-white border border-[#E5DACB] shadow-sm flex items-center gap-2.5 text-right hover:border-terracotta transition">
            <div class="w-9 h-9 rounded-xl bg-amber-100 text-terracotta flex items-center justify-center shrink-0">
              <i class="fa-solid fa-gift"></i>
            </div>
            <div>
              <p class="text-xs font-extrabold text-espresso">دعوة على الطاولة</p>
              <p class="text-[10px] text-stone-500">أهدِ مشروبًا أو تحلية</p>
            </div>
          </button>

          <button onclick="callWaiter()" class="p-3 rounded-2xl bg-white border border-[#E5DACB] shadow-sm flex items-center gap-2.5 text-right hover:border-zelligeBlue transition">
            <div class="w-9 h-9 rounded-xl bg-teal-50 text-zelligeBlue flex items-center justify-center shrink-0">
              <i class="fa-solid fa-bell-concierge"></i>
            </div>
            <div>
              <p class="text-xs font-extrabold text-espresso">استدعاء النادل</p>
              <p class="text-[10px] text-stone-500">خدمة فورية لطاولتك</p>
            </div>
          </button>
        </div>

        <!-- Category Pills -->
        <div class="sticky top-[62px] z-20 bg-cream/95 backdrop-blur-sm py-2.5 border-b border-[#EAE0D2]/70">
          <div class="flex items-center gap-2 overflow-x-auto no-scrollbar px-4">
            <button onclick="setCustCategory('الكل')" id="cpill-الكل" class="cpill whitespace-nowrap px-4 py-2 rounded-full text-xs font-extrabold bg-espresso text-cream transition">الكل</button>
            <button onclick="setCustCategory('بيتزا حطب')" id="cpill-بيتزا حطب" class="cpill whitespace-nowrap px-4 py-2 rounded-full text-xs font-bold bg-white text-espresso border border-[#E0D4C3] transition">بيتزا حطب</button>
            <button onclick="setCustCategory('مشروبات')" id="cpill-مشروبات" class="cpill whitespace-nowrap px-4 py-2 rounded-full text-xs font-bold bg-white text-espresso border border-[#E0D4C3] transition">مشروبات</button>
            <button onclick="setCustCategory('إضافات')" id="cpill-إضافات" class="cpill whitespace-nowrap px-4 py-2 rounded-full text-xs font-bold bg-white text-espresso border border-[#E0D4C3] transition">إضافات</button>
          </div>
        </div>

        <!-- Dynamic Published Menu Items -->
        <div id="cust-menu-list" class="px-4 space-y-3 pb-4"></div>
      </div>

      <!-- Customer Order Tracking View -->
      <div id="cust-tracking-view" class="hidden flex-1 px-4 py-6 space-y-4">
        <div class="rounded-3xl bg-white border border-[#E5DACB] p-6 text-center shadow-sm space-y-4">
          <div class="w-16 h-16 mx-auto rounded-2xl bg-amber-100 text-terracotta flex items-center justify-center text-3xl">🔥</div>
          <div>
            <span id="track-table-badge" class="inline-block px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 text-[11px] font-extrabold border border-emerald-200 mb-2">
              طلب طاولة 04 مؤكد
            </span>
            <h2 id="track-status-title" class="text-xl font-black text-espresso">تم إرسال طلبك للمطبخ</h2>
            <p id="track-status-sub" class="text-xs text-stone-500 mt-1">يمكنك متابعة حالة التحضير مباشرة من هنا.</p>
          </div>

          <div class="space-y-3 text-right pt-2">
            <div class="flex items-center gap-3">
              <span class="w-7 h-7 rounded-full bg-emerald-500 text-white flex items-center justify-center text-xs"><i class="fa-solid fa-check"></i></span>
              <span class="text-xs font-extrabold text-espresso">تم الاستلام وتأكيد الطاولة</span>
            </div>
            <div class="flex items-center gap-3">
              <span id="track-step-prep" class="w-7 h-7 rounded-full bg-amber-100 text-terracotta border border-terracotta flex items-center justify-center text-xs"><i class="fa-solid fa-fire-burner"></i></span>
              <span class="text-xs font-extrabold text-espresso">قيد التحضير في الفرن</span>
            </div>
            <div class="flex items-center gap-3">
              <span id="track-step-done" class="w-7 h-7 rounded-full bg-stone-100 text-stone-400 flex items-center justify-center text-xs"><i class="fa-solid fa-utensils"></i></span>
              <span class="text-xs font-extrabold text-espresso">جاهز للتقديم</span>
            </div>
          </div>

          <div class="pt-3 flex flex-col gap-2">
            <button onclick="openStoryModal()" class="w-full py-3 rounded-2xl bg-espresso text-cream font-extrabold text-xs flex items-center justify-center gap-2">
              <i class="fa-brands fa-instagram text-amber-400"></i>
              <span>إنشاء فاتورة الستوري</span>
            </button>
            <button onclick="backToCustomerMenu()" class="w-full py-2.5 rounded-2xl bg-cream border border-[#E0D4C3] text-espresso font-bold text-xs">
              العودة إلى القائمة
            </button>
          </div>
        </div>
      </div>

      <!-- Floating Cart Bar -->
      <div id="cust-cart-bar" class="fixed bottom-4 left-1/2 -translate-x-1/2 w-[calc(100%-24px)] max-w-[424px] z-40 hidden">
        <button onclick="openCartDrawer()" class="w-full rounded-2xl bg-espresso text-cream px-4 py-3.5 shadow-2xl flex items-center justify-between border border-brass/40 active:scale-[0.98] transition">
          <div class="flex items-center gap-3">
            <div id="cust-bar-count" class="w-8 h-8 rounded-xl bg-terracotta text-white font-black text-sm flex items-center justify-center">0</div>
            <div class="text-right">
              <p class="text-xs font-extrabold">عرض السلة</p>
              <p class="text-[10px] text-amber-200/80">تقسيم الحساب • ملاحظات المطبخ</p>
            </div>
          </div>
          <span id="cust-bar-total" class="text-base font-black text-amber-400">0 دج</span>
        </button>
      </div>
    </div>
  </section>

  <!-- =========================================================
       3. OWNER MANAGEMENT PORTAL (AFTER LOGIN)
       ========================================================= -->
  <section id="owner-screen" class="hidden min-h-screen bg-darkSlate text-slate-100 flex flex-col">
    <div class="zellige-strip shrink-0"></div>

    <!-- Owner Top Bar -->
    <header class="sticky top-0 z-30 bg-darkSlate/95 backdrop-blur-md border-b border-slate-800 px-4 sm:px-6 py-3">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-brass to-oven text-espresso flex items-center justify-center font-black text-lg">
            <i class="fa-solid fa-crown"></i>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <h1 id="owner-brand-name" class="text-base sm:text-lg font-black text-white">بيتزا دار الزليج</h1>
              <span id="owner-version-pill" class="text-[10px] font-extrabold px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">منشور v1</span>
            </div>
            <p class="text-[11px] text-slate-400">بوابة الإدارة • مزامنة لحظية مع واجهة الزبون</p>
          </div>
        </div>

        <div class="flex items-center gap-2 overflow-x-auto">
          <button onclick="switchOwnerTab('ops')" id="otab-ops" class="otab px-4 py-2 rounded-xl text-xs font-extrabold bg-brass text-espresso whitespace-nowrap transition">
            <i class="fa-solid fa-table-cells-large ml-1"></i> التشغيل والطلبات
          </button>
          <button onclick="switchOwnerTab('editor')" id="otab-editor" class="otab px-4 py-2 rounded-xl text-xs font-extrabold bg-darkCard text-slate-300 border border-slate-700 whitespace-nowrap transition">
            <i class="fa-solid fa-pen-to-square ml-1"></i> محرر القائمة والنسخ
          </button>
          <button onclick="logoutOwner()" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-rose-500/15 text-rose-300 border border-rose-500/30 hover:bg-rose-500 hover:text-white whitespace-nowrap transition">
            <i class="fa-solid fa-arrow-right-from-bracket ml-1"></i> خروج
          </button>
        </div>
      </div>
    </header>

    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 space-y-6">

      <!-- OWNER TAB A: OPERATIONS (Floor Plan + Orders + Revenue) -->
      <div id="owner-tab-ops" class="space-y-6 fade-in">
        <!-- KPI Cards -->
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
          <div class="rounded-2xl bg-darkCard border border-slate-800 p-4">
            <p class="text-xs text-slate-400">مداخيل اليوم</p>
            <p id="kpi-revenue" class="text-2xl font-black text-amber-400 mt-1">0 دج</p>
          </div>
          <div class="rounded-2xl bg-darkCard border border-slate-800 p-4">
            <p class="text-xs text-slate-400">الطلبات الواردة</p>
            <p id="kpi-orders" class="text-2xl font-black text-sky-400 mt-1">0</p>
          </div>
          <div class="rounded-2xl bg-darkCard border border-slate-800 p-4">
            <p class="text-xs text-slate-400">الطاولات المشغولة</p>
            <p id="kpi-occupied" class="text-2xl font-black text-emerald-400 mt-1">0 / 8</p>
          </div>
          <div class="rounded-2xl bg-darkCard border border-slate-800 p-4">
            <p class="text-xs text-slate-400">النسخة المنشورة</p>
            <p id="kpi-version" class="text-2xl font-black text-white mt-1">v1</p>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- 8-Table Live Floor Plan -->
          <div class="lg:col-span-7 rounded-2xl bg-darkCard border border-slate-800 p-5 space-y-4">
            <div class="flex items-center justify-between">
              <h2 class="text-base font-black text-white">خريطة الطاولات الحيّة (8 طاولات)</h2>
              <span class="text-[11px] text-slate-400">اضغط لتغيير الحالة</span>
            </div>
            <div id="owner-floor-grid" class="grid grid-cols-2 sm:grid-cols-4 gap-3"></div>
          </div>

          <!-- Live Incoming Orders Queue -->
          <div class="lg:col-span-5 rounded-2xl bg-darkCard border border-slate-800 p-5 space-y-4">
            <div class="flex items-center justify-between">
              <h2 class="text-base font-black text-white flex items-center gap-2">
                <i class="fa-solid fa-bell text-amber-400"></i> الطلبات الواردة من الزبائن
              </h2>
              <button onclick="clearCompletedOrders()" class="text-[11px] text-slate-400 hover:text-white">تنظيف المكتملة</button>
            </div>
            <div id="owner-orders-list" class="space-y-3 max-h-[460px] overflow-y-auto pr-1"></div>
          </div>
        </div>
      </div>

      <!-- OWNER TAB B: MENU EDITOR (Draft / Publish / Versioning / Branding) -->
      <div id="owner-tab-editor" class="hidden space-y-6 fade-in">

        <!-- Draft / Publish Action Bar -->
        <div class="rounded-2xl bg-darkCard border border-brass/35 p-4 flex flex-col md:flex-row md:items-center justify-between gap-3">
          <div>
            <div class="flex items-center gap-2">
              <h2 class="text-base font-black text-white">إدارة المسودات والنشر (Draft / Publish)</h2>
              <span id="draft-status-badge" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-slate-800 text-slate-300">متزامن</span>
            </div>
            <p class="text-xs text-slate-400 mt-0.5">عدّل الأسعار أو أضف أطباقًا في المسودة، ثم اضغط «نشر التحديث» ليظهر فورًا للزبائن.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button onclick="saveDraftAction()" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-xs font-extrabold border border-slate-600 transition">
              <i class="fa-regular fa-floppy-disk ml-1"></i> حفظ مسودة
            </button>
            <button onclick="publishDraftAction()" class="px-5 py-2.5 rounded-xl bg-gradient-to-l from-emerald-500 to-teal-500 text-slate-950 text-xs font-black shadow-lg hover:opacity-95 transition">
              <i class="fa-solid fa-cloud-arrow-up ml-1"></i> نشر التحديث للزبون
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Add New Item + Branding (5 cols) -->
          <div class="lg:col-span-5 space-y-6">
            <!-- Add Dish/Drink Form -->
            <form onsubmit="addMenuItemToDraft(event)" class="rounded-2xl bg-darkCard border border-slate-800 p-5 space-y-3.5">
              <h3 class="text-sm font-black text-white flex items-center gap-2">
                <i class="fa-solid fa-plus-circle text-amber-400"></i> إضافة طبق أو مشروب جديد
              </h3>
              <div>
                <label class="text-xs text-slate-300 block mb-1">اسم الصنف</label>
                <input id="new-item-name" type="text" required placeholder="مثال: بيتزا فرومادج حطب"
                  class="w-full rounded-xl bg-darkSlate border border-slate-700 px-3 py-2 text-xs text-white focus:outline-none focus:border-brass" />
              </div>
              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="text-xs text-slate-300 block mb-1">التصنيف</label>
                  <select id="new-item-cat" class="w-full rounded-xl bg-darkSlate border border-slate-700 px-3 py-2 text-xs text-white focus:outline-none focus:border-brass">
                    <option value="بيتزا حطب">بيتزا حطب</option>
                    <option value="مشروبات">مشروبات</option>
                    <option value="إضافات">إضافات</option>
                  </select>
                </div>
                <div>
                  <label class="text-xs text-slate-300 block mb-1">السعر (دج)</label>
                  <input id="new-item-price" type="number" min="50" step="10" required placeholder="900"
                    class="w-full rounded-xl bg-darkSlate border border-slate-700 px-3 py-2 text-xs text-white focus:outline-none focus:border-brass" />
                </div>
              </div>
              <div>
                <label class="text-xs text-slate-300 block mb-1">الوصف</label>
                <input id="new-item-desc" type="text" placeholder="مكونات مختصرة وطريقة التحضير"
                  class="w-full rounded-xl bg-darkSlate border border-slate-700 px-3 py-2 text-xs text-white focus:outline-none focus:border-brass" />
              </div>
              <div class="grid grid-cols-2 gap-3 items-center">
                <div>
                  <label class="text-xs text-slate-300 block mb-1">أيقونة / صورة مسبقة</label>
                  <select id="new-item-emoji" class="w-full rounded-xl bg-darkSlate border border-slate-700 px-3 py-2 text-xs text-white focus:outline-none focus:border-brass">
                    <option value="🍕">🍕 بيتزا حطب</option>
                    <option value="🥤">🥤 مشروب غازي</option>
                    <option value="🍋">🍋 عصير ليمون</option>
                    <option value="🌶️">🌶️ هريسة / إضافة</option>
                    <option value="🍰">🍰 تحلية</option>
                  </select>
                </div>
                <label class="flex items-center gap-2 text-xs font-bold text-emerald-400 mt-4 cursor-pointer">
                  <input id="new-item-avail" type="checkbox" checked class="w-4 h-4 accent-emerald-500" />
                  <span>متوفر للبيع</span>
                </label>
              </div>
              <button type="submit" class="w-full py-2.5 rounded-xl bg-brass text-espresso font-black text-xs hover:opacity-95 transition">
                إضافة إلى المسودة
              </button>
            </form>

            <!-- Restaurant Branding Settings -->
            <div class="rounded-2xl bg-darkCard border border-slate-800 p-5 space-y-3">
              <h3 class="text-sm font-black text-white flex items-center gap-2">
                <i class="fa-solid fa-sliders text-sky-400"></i> هوية المطعم والطاولات
              </h3>
              <div>
                <label class="text-xs text-slate-300 block mb-1">اسم المطعم</label>
                <input id="brand-name-input" type="text" class="w-full rounded-xl bg-darkSlate border border-slate-700 px-3 py-2 text-xs text-white" />
              </div>
              <div>
                <label class="text-xs text-slate-300 block mb-1">الشعار الوصفي</label>
                <input id="brand-tagline-input" type="text" class="w-full rounded-xl bg-darkSlate border border-slate-700 px-3 py-2 text-xs text-white" />
              </div>
              <div>
                <label class="text-xs text-slate-300 block mb-1">عدد الطاولات في القاعة</label>
                <input id="brand-tables-input" type="number" min="4" max="30" class="w-full rounded-xl bg-darkSlate border border-slate-700 px-3 py-2 text-xs text-white" />
              </div>
              <button onclick="saveBrandingDraft()" class="w-full py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-extrabold text-amber-300 border border-slate-700 transition">
                تحديث هوية المسودة
              </button>
            </div>
          </div>

          <!-- Draft Items Table + Version History (7 cols) -->
          <div class="lg:col-span-7 space-y-6">
            <div class="rounded-2xl bg-darkCard border border-slate-800 p-5 space-y-3">
              <h3 class="text-sm font-black text-white">أصناف المسودة الحالية (تعديل فوري للأسعار والتوفر)</h3>
              <div id="draft-items-list" class="space-y-2.5"></div>
            </div>

            <!-- Version History & Rollback -->
            <div class="rounded-2xl bg-darkCard border border-slate-800 p-5 space-y-3">
              <h3 class="text-sm font-black text-white flex items-center gap-2">
                <i class="fa-solid fa-clock-rotate-left text-emerald-400"></i> سجل النسخ المنشورة (Rollback)
              </h3>
              <div id="version-history-list" class="space-y-2"></div>
            </div>
          </div>
        </div>
      </div>

    </main>
  </section>

  <!-- =========================================================
       SHARED MODALS FOR CUSTOMER MODE
       ========================================================= -->
  <!-- Slide-Up Cart Drawer -->
  <div id="cart-drawer" class="fixed inset-0 z-50 hidden bg-black/60 backdrop-blur-xs items-end justify-center">
    <div class="slide-up w-full max-w-md bg-cream rounded-t-[30px] max-h-[88vh] flex flex-col overflow-hidden shadow-2xl">
      <div class="px-5 pt-3 pb-3 border-b border-[#E5DACB] bg-white flex items-center justify-between">
        <div>
          <h3 class="text-base font-black text-espresso">سلة الطلب</h3>
          <p id="drawer-table-label" class="text-[11px] text-stone-500">طاولة 04</p>
        </div>
        <button onclick="closeCartDrawer()" class="w-8 h-8 rounded-full bg-cream text-espresso flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <div class="flex-1 overflow-y-auto px-5 py-4 space-y-4">
        <div id="drawer-cart-items" class="space-y-2.5"></div>

        <div class="rounded-2xl bg-white border border-[#E5DACB] p-3.5 space-y-2">
          <label class="text-xs font-extrabold text-espresso block">ملاحظة للمطبخ</label>
          <input id="drawer-kitchen-note" type="text" placeholder="مثال: بدون زيتون، زيادة هريسة..."
            class="w-full rounded-xl bg-cream border border-[#E0D4C3] px-3 py-2 text-xs text-espresso focus:outline-none focus:border-terracotta" />
        </div>

        <div class="rounded-2xl bg-white border border-[#E5DACB] p-3.5 space-y-2.5">
          <div class="flex items-center justify-between">
            <label class="flex items-center gap-2 text-xs font-extrabold text-espresso cursor-pointer">
              <input id="drawer-split-check" type="checkbox" onchange="renderCartDrawer()" class="w-4 h-4 accent-terracotta" />
              <span>تقسيم الحساب</span>
            </label>
            <div id="drawer-split-controls" class="hidden items-center gap-2">
              <button onclick="changeSplit(-1)" class="w-6 h-6 rounded-lg bg-cream border text-xs font-black">-</button>
              <span id="drawer-split-num" class="text-xs font-black text-terracotta">2</span>
              <button onclick="changeSplit(1)" class="w-6 h-6 rounded-lg bg-espresso text-cream text-xs font-black">+</button>
            </div>
          </div>
          <div id="drawer-split-box" class="hidden text-xs font-extrabold text-emerald-700 bg-emerald-50 border border-emerald-200 rounded-xl px-3 py-2 flex justify-between">
            <span>حصة كل شخص:</span>
            <span id="drawer-split-share">0 دج</span>
          </div>
        </div>
      </div>

      <div class="px-5 py-4 bg-white border-t border-[#E5DACB] space-y-3">
        <div class="flex justify-between items-center">
          <span class="text-xs font-bold text-stone-500">المجموع</span>
          <span id="drawer-total-price" class="text-xl font-black text-espresso">0 دج</span>
        </div>
        <button onclick="submitCustomerOrder()" class="w-full py-3.5 rounded-2xl bg-gradient-to-l from-terracotta to-oven text-white font-black text-sm shadow-lg">
          إرسال الطلب للمطبخ
        </button>
      </div>
    </div>
  </div>

  <!-- Gift a Round Modal -->
  <div id="gift-modal" class="fixed inset-0 z-50 hidden bg-black/60 items-center justify-center p-4">
    <div class="slide-up w-full max-w-sm rounded-3xl bg-cream border border-[#E0D4C3] p-5 space-y-4 shadow-2xl">
      <div class="flex items-center justify-between">
        <h3 class="text-sm font-black text-espresso flex items-center gap-2">
          <i class="fa-solid fa-gift text-terracotta"></i> دعوة على الطاولة
        </h3>
        <button onclick="closeGiftModal()" class="text-stone-500"><i class="fa-solid fa-xmark"></i></button>
      </div>
      <div class="space-y-3">
        <div>
          <label class="text-[11px] font-bold text-espresso block mb-1">الطاولة المُهدى إليها</label>
          <select id="gift-target-table" class="w-full rounded-xl bg-white border border-[#E0D4C3] px-3 py-2 text-xs font-bold text-espresso"></select>
        </div>
        <div>
          <label class="text-[11px] font-bold text-espresso block mb-1">اختر الهدية</label>
          <select id="gift-choice" class="w-full rounded-xl bg-white border border-[#E0D4C3] px-3 py-2 text-xs font-bold text-espresso">
            <option value="سلكطو بارد|120">سلكطو بارد — 120 دج</option>
            <option value="عصير ليمون بالنعناع|220">عصير ليمون بالنعناع — 220 دج</option>
            <option value="تيراميسو|350">تيراميسو — 350 دج</option>
          </select>
        </div>
        <input id="gift-note" type="text" placeholder="بصحتكم السهرة يا خويا!" class="w-full rounded-xl bg-white border border-[#E0D4C3] px-3 py-2 text-xs text-espresso" />
      </div>
      <button onclick="sendGiftRound()" class="w-full py-3 rounded-2xl bg-espresso text-cream font-black text-xs">إرسال الدعوة</button>
    </div>
  </div>

  <!-- Story Card Modal -->
  <div id="story-modal" class="fixed inset-0 z-50 hidden bg-black/75 items-center justify-center p-4">
    <div class="slide-up w-full max-w-[330px] flex flex-col gap-3">
      <div class="zellige-bg aspect-[9/15] rounded-[30px] border-2 border-brass/50 p-5 flex flex-col justify-between relative overflow-hidden text-cream shadow-2xl">
        <div class="absolute inset-0 bg-gradient-to-b from-espresso/85 via-espresso/60 to-espresso/95"></div>
        <div class="relative z-10 flex items-center justify-between">
          <span id="story-brand-title" class="text-xs font-black">بيتزا دار الزليج</span>
          <span id="story-table-pill" class="text-[10px] font-bold px-2.5 py-0.5 rounded-full bg-white/15">طاولة 04</span>
        </div>
        <div class="relative z-10 text-center space-y-3 my-auto">
          <div class="text-5xl">🍕🥤</div>
          <div class="rounded-2xl bg-white/10 backdrop-blur-md border border-white/15 p-3.5">
            <p id="story-items-text" class="text-sm font-black">بيتزا مركاز حطب + سلكطو بارد</p>
            <p id="story-total-text" class="hidden text-xs font-black text-amber-300 mt-1"></p>
          </div>
        </div>
        <div class="relative z-10 space-y-2">
          <label class="flex items-center justify-center gap-2 text-[10px] text-amber-100 cursor-pointer">
            <input id="story-show-total" type="checkbox" onchange="updateStoryPreview()" class="accent-amber-500" />
            <span>إظهار المبلغ الكلي</span>
          </label>
          <div class="rounded-xl bg-black/40 px-3 py-2 text-[10px] text-center font-bold text-amber-300">
            مدعوم عبر طاولة برو DZ
          </div>
        </div>
      </div>
      <div class="grid grid-cols-2 gap-2">
        <button onclick="showToast('تم تجهيز فاتورة الستوري للمشاركة!', 'success'); closeStoryModal();" class="py-3 rounded-2xl bg-terracotta text-white font-black text-xs">مشاركة</button>
        <button onclick="closeStoryModal()" class="py-3 rounded-2xl bg-white text-espresso font-black text-xs">إغلاق</button>
      </div>
    </div>
  </div>

  <!-- =========================================================
       APPLICATION STATE & PERSISTENCE (localStorage)
       ========================================================= -->
  <script>
    const STORAGE_KEY = 'tablepro_dz_state_v1';

    const DEFAULT_ITEMS = [
      { id: 'm1', name: 'بيتزا مركاز حطب', category: 'بيتزا حطب', price: 850, desc: 'عجينة مخمرة على الحطب مع مركاز جزائري، فلفل مشوي وموزاريلا.', emoji: '🍕', available: true },
      { id: 'm2', name: 'بيتزا مارجريتا', category: 'بيتزا حطب', price: 650, desc: 'صلصة طماطم طبيعية، موزاريلا، ريحان طازج وزيت زيتون.', emoji: '🍕', available: true },
      { id: 'm3', name: 'سلكطو بارد', category: 'مشروبات', price: 120, desc: 'مشروب غازي جزائري كلاسيكي يُقدّم مثلّجًا.', emoji: '🥤', available: true },
      { id: 'm4', name: 'عصير ليمون بالنعناع', category: 'مشروبات', price: 220, desc: 'ليمون طازج معصور مع أوراق نعناع منعشة.', emoji: '🍋', available: true },
      { id: 'm5', name: 'تيراميسو', category: 'إضافات', price: 350, desc: 'تحلية منزلية كريمية بنكهة القهوة والكاكاو.', emoji: '🍰', available: true },
      { id: 'm6', name: 'هريسة وزيت زيتون حار', category: 'إضافات', price: 100, desc: 'إضافة منزلية حارة لمحبي النكهات القوية.', emoji: '🌶️', available: true },
    ];

    const TABLE_STATUS_META = {
      free:      { label: 'شاغرة',         cls: 'bg-emerald-500/15 text-emerald-300 border-emerald-500/40' },
      waiting:   { label: 'بانتظار الطلب', cls: 'bg-sky-500/15 text-sky-300 border-sky-500/40' },
      preparing: { label: 'قيد التحضير',   cls: 'bg-amber-500/15 text-amber-300 border-amber-500/40' },
      billing:   { label: 'بانتظار الدفع', cls: 'bg-rose-500/15 text-rose-300 border-rose-500/40' },
    };

    function createInitialTables(count = 8) {
      const defaults = ['free', 'preparing', 'free', 'waiting', 'free', 'billing', 'preparing', 'free'];
      return Array.from({ length: count }, (_, i) => ({
        id: i + 1,
        name: `طاولة ${String(i + 1).padStart(2, '0')}`,
        status: defaults[i] || 'free'
      }));
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) return JSON.parse(raw);
      } catch (e) { /* ignore storage errors */ }

      const initialItems = JSON.parse(JSON.stringify(DEFAULT_ITEMS));
      const initialBranding = {
        name: 'بيتزا دار الزليج',
        tagline: 'بيتزا على الحطب • أجواء جزائرية أصيلة',
        tableCount: 8
      };

      return {
        auth: { isOwner: false },
        branding: initialBranding,
        published: {
          version: 1,
          branding: JSON.parse(JSON.stringify(initialBranding)),
          items: initialItems
        },
        draft: {
          dirty: false,
          branding: JSON.parse(JSON.stringify(initialBranding)),
          items: JSON.parse(JSON.stringify(initialItems))
        },
        versions: [
          {
            version: 1,
            timestamp: new Date().toLocaleTimeString('ar-DZ', { hour: '2-digit', minute: '2-digit' }),
            branding: JSON.parse(JSON.stringify(initialBranding)),
            items: JSON.parse(JSON.stringify(initialItems))
          }
        ],
        tables: createInitialTables(8),
        orders: [
          {
            id: 'ORD-101',
            tableNum: 2,
            items: [{ name: 'بيتزا مركاز حطب', qty: 2, price: 850 }, { name: 'سلكطو بارد', qty: 2, price: 120 }],
            total: 1940,
            note: 'زيادة هريسة',
            status: 'preparing',
            time: '20:15'
          }
        ],
        revenueToday: 14800
      };
    }

    let state = loadState();
    let custCategory = 'الكل';
    let custTableNum = 4;
    let cart = {};
    let splitCount = 2;
    let lastCustomerOrder = null;

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) { /* ignore */ }
    }

    const formatDZD = (n) => Number(n || 0).toLocaleString('en-US') + ' دج';

    function showToast(msg, tone = 'dark') {
      const wrap = document.getElementById('toast-container');
      const el = document.createElement('div');
      const map = {
        dark: 'bg-espresso text-cream border border-brass/40',
        success: 'bg-emerald-600 text-white',
        warn: 'bg-terracotta text-white'
      };
      el.className = `pointer-events-auto px-4 py-2.5 rounded-2xl text-xs font-extrabold shadow-2xl flex items-center gap-2 transition-all ${map[tone] || map.dark}`;
      el.innerHTML = `<i class="fa-solid fa-circle-check text-amber-300"></i><span>${msg}</span>`;
      wrap.appendChild(el);
      setTimeout(() => { el.style.opacity = '0'; setTimeout(() => el.remove(), 250); }, 2800);
    }

    // =========================================================
    // NAVIGATION & AUTHENTICATION
    // =========================================================
    function hideAllScreens() {
      document.getElementById('gate-screen').classList.add('hidden');
      document.getElementById('customer-screen').classList.add('hidden');
      document.getElementById('owner-screen').classList.add('hidden');
    }

    function returnToEntryGate() {
      state.auth.isOwner = false;
      saveState();
      hideAllScreens();
      backToGateCards();
      syncGateBranding();
      document.getElementById('gate-screen').classList.remove('hidden');
    }

    function showOwnerLoginForm() {
      document.getElementById('role-cards').classList.add('hidden');
      document.getElementById('owner-login-box').classList.remove('hidden');
    }

    function backToGateCards() {
      document.getElementById('owner-login-box').classList.add('hidden');
      document.getElementById('role-cards').classList.remove('hidden');
    }

    function handleOwnerLogin(e) {
      e.preventDefault();
      const email = document.getElementById('login-email').value.trim();
      const pass = document.getElementById('login-password').value.trim();
      const pin = document.getElementById('login-pin').value.trim();

      const validCreds = (email === 'owner@darzellige.dz' && pass === '123456') || pin === '2026';
      if (!validCreds) {
        showToast('بيانات الدخول غير صحيحة. جرّب البيانات التجريبية.', 'warn');
        return;
      }

      state.auth.isOwner = true;
      saveState();
      hideAllScreens();
      document.getElementById('owner-screen').classList.remove('hidden');
      renderOwnerPortal();
      showToast('مرحبًا بك في بوابة إدارة المطعم', 'success');
    }

    function logoutOwner() {
      returnToEntryGate();
      showToast('تم تسجيل الخروج بنجاح', 'dark');
    }

    function enterCustomerMode() {
      state.auth.isOwner = false;
      saveState();
      hideAllScreens();
      document.getElementById('customer-screen').classList.remove('hidden');
      document.getElementById('cust-menu-view').classList.remove('hidden');
      document.getElementById('cust-tracking-view').classList.add('hidden');
      renderCustomerMode();
    }

    function syncGateBranding() {
      document.getElementById('gate-brand-name').textContent = state.published.branding.name;
      document.getElementById('gate-brand-tagline').textContent = state.published.branding.tagline;
    }

    // =========================================================
    // CUSTOMER MODE RENDERING (STRICTLY ISOLATED)
    // =========================================================
    function renderCustomerMode() {
      const pub = state.published;
      document.getElementById('cust-brand-name').textContent = pub.branding.name;
      document.getElementById('cust-brand-tagline').textContent = pub.branding.tagline;
      document.getElementById('cust-version-badge').textContent = `v${pub.version}`;

      // Table Selector
      const sel = document.getElementById('cust-table-select');
      const count = pub.branding.tableCount || 8;
      sel.innerHTML = Array.from({ length: count }, (_, i) => {
        const num = i + 1;
        return `<option value="${num}" ${num === custTableNum ? 'selected' : ''}>طاولة ${String(num).padStart(2, '0')}</option>`;
      }).join('');

      // Gift Modal Table Options
      const giftSel = document.getElementById('gift-target-table');
      giftSel.innerHTML = Array.from({ length: count }, (_, i) => i + 1)
        .filter(n => n !== custTableNum)
        .map(n => `<option value="${n}">طاولة ${String(n).padStart(2, '0')}</option>`)
        .join('');

      // Menu Items
      const list = document.getElementById('cust-menu-list');
      const items = custCategory === 'الكل'
        ? pub.items
        : pub.items.filter(i => i.category === custCategory);

      list.innerHTML = items.map(item => {
        const qty = cart[item.id] || 0;
        const out = !item.available;
        return `
          <div class="rounded-2xl bg-white border border-[#E5DACB] p-3.5 shadow-sm flex items-center gap-3 ${out ? 'opacity-60' : ''}">
            <div class="w-16 h-16 rounded-2xl bg-cream border border-[#E5DACB] flex items-center justify-center text-3xl shrink-0">${item.emoji || '🍽️'}</div>
            <div class="flex-1 min-w-0">
              <div class="flex items-center justify-between gap-2">
                <h3 class="text-sm font-black text-espresso truncate">${item.name}</h3>
                ${out ? '<span class="text-[10px] font-extrabold px-2 py-0.5 rounded-full bg-rose-100 text-rose-700 shrink-0">نفد</span>' : ''}
              </div>
              <p class="text-[11px] text-stone-500 mt-0.5 line-clamp-2">${item.desc || ''}</p>
              <div class="flex items-center justify-between mt-2.5">
                <span class="text-sm font-black text-terracotta">${formatDZD(item.price)}</span>
                ${out ? '' : (qty === 0 ? `
                  <button onclick="updateCustQty('${item.id}', 1)" class="w-8 h-8 rounded-xl bg-espresso hover:bg-terracotta text-cream flex items-center justify-center text-sm font-black transition">
                    <i class="fa-solid fa-plus"></i>
                  </button>
                ` : `
                  <div class="flex items-center gap-2 bg-cream border border-[#E0D4C3] rounded-xl px-1.5 py-1">
                    <button onclick="updateCustQty('${item.id}', -1)" class="w-6 h-6 rounded-lg bg-white text-espresso text-xs font-black">-</button>
                    <span class="text-xs font-black w-4 text-center">${qty}</span>
                    <button onclick="updateCustQty('${item.id}', 1)" class="w-6 h-6 rounded-lg bg-terracotta text-white text-xs font-black">+</button>
                  </div>
                `)}
              </div>
            </div>
          </div>
        `;
      }).join('');

      updateCustCartBar();
    }

    function setCustCategory(cat) {
      custCategory = cat;
      document.querySelectorAll('.cpill').forEach(b => {
        b.className = 'cpill whitespace-nowrap px-4 py-2 rounded-full text-xs font-bold bg-white text-espresso border border-[#E0D4C3] transition';
      });
      document.getElementById(`cpill-${cat}`).className = 'cpill whitespace-nowrap px-4 py-2 rounded-full text-xs font-extrabold bg-espresso text-cream transition';
      renderCustomerMode();
    }

    function onCustomerTableChange() {
      custTableNum = Number(document.getElementById('cust-table-select').value);
      showToast(`تم تحديد طاولة ${String(custTableNum).padStart(2, '0')}`, 'dark');
    }

    function updateCustQty(id, delta) {
      cart[id] = (cart[id] || 0) + delta;
      if (cart[id] <= 0) delete cart[id];
      renderCustomerMode();
    }

    function getCartDetails() {
      let count = 0, total = 0, items = [];
      Object.entries(cart).forEach(([id, qty]) => {
        const found = state.published.items.find(m => m.id === id);
        if (found && found.available && qty > 0) {
          count += qty;
          total += found.price * qty;
          items.push({ name: found.name, qty, price: found.price, emoji: found.emoji });
        }
      });
      return { count, total, items };
    }

    function updateCustCartBar() {
      const { count, total } = getCartDetails();
      const bar = document.getElementById('cust-cart-bar');
      const menuVisible = !document.getElementById('cust-menu-view').classList.contains('hidden');
      if (count > 0 && menuVisible) {
        bar.classList.remove('hidden');
        document.getElementById('cust-bar-count').textContent = count;
        document.getElementById('cust-bar-total').textContent = formatDZD(total);
      } else {
        bar.classList.add('hidden');
      }
    }

    function openCartDrawer() {
      document.getElementById('cart-drawer').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.add('flex');
      renderCartDrawer();
    }
    function closeCartDrawer() {
      document.getElementById('cart-drawer').classList.add('hidden');
      document.getElementById('cart-drawer').classList.remove('flex');
    }

    function changeSplit(delta) {
      splitCount = Math.max(2, Math.min(12, splitCount + delta));
      renderCartDrawer();
    }

    function renderCartDrawer() {
      const { total, items } = getCartDetails();
      document.getElementById('drawer-table-label').textContent = `طاولة ${String(custTableNum).padStart(2, '0')}`;
      document.getElementById('drawer-total-price').textContent = formatDZD(total);

      document.getElementById('drawer-cart-items').innerHTML = items.map(it => `
        <div class="flex items-center justify-between bg-white border border-[#E5DACB] rounded-2xl p-3">
          <div class="flex items-center gap-2.5">
            <span class="text-2xl">${it.emoji || '🍽️'}</span>
            <div>
              <p class="text-xs font-black text-espresso">${it.name}</p>
              <p class="text-[11px] font-bold text-terracotta">${formatDZD(it.price * it.qty)}</p>
            </div>
          </div>
          <span class="text-xs font-black bg-cream px-2.5 py-1 rounded-lg border">×${it.qty}</span>
        </div>
      `).join('');

      const checked = document.getElementById('drawer-split-check').checked;
      document.getElementById('drawer-split-controls').classList.toggle('hidden', !checked);
      document.getElementById('drawer-split-controls').classList.toggle('flex', checked);
      document.getElementById('drawer-split-box').classList.toggle('hidden', !checked);
      document.getElementById('drawer-split-box').classList.toggle('flex', checked);
      document.getElementById('drawer-split-num').textContent = splitCount;
      document.getElementById('drawer-split-share').textContent = formatDZD(Math.ceil(total / splitCount));
    }

    function submitCustomerOrder() {
      const { count, total, items } = getCartDetails();
      if (!count) return;

      const note = document.getElementById('drawer-kitchen-note').value.trim();
      const newOrder = {
        id: 'ORD-' + Math.floor(100 + Math.random() * 900),
        tableNum: custTableNum,
        items,
        total,
        note,
        status: 'new',
        time: new Date().toLocaleTimeString('ar-DZ', { hour: '2-digit', minute: '2-digit' })
      };

      state.orders.unshift(newOrder);
      const tbl = state.tables.find(t => t.id === custTableNum);
      if (tbl) tbl.status = 'preparing';
      saveState();

      lastCustomerOrder = newOrder;
      cart = {};
      document.getElementById('drawer-kitchen-note').value = '';
      closeCartDrawer();
      renderCustomerMode();

      document.getElementById('cust-menu-view').classList.add('hidden');
      document.getElementById('cust-tracking-view').classList.remove('hidden');
      document.getElementById('cust-cart-bar').classList.add('hidden');
      document.getElementById('track-table-badge').textContent = `طلب طاولة ${String(custTableNum).padStart(2, '0')} مؤكد`;
      showToast('تم إرسال طلبك للمطبخ بنجاح!', 'success');
    }

    function backToCustomerMenu() {
      document.getElementById('cust-tracking-view').classList.add('hidden');
      document.getElementById('cust-menu-view').classList.remove('hidden');
      renderCustomerMode();
    }

    function callWaiter() {
      showToast(`تم استدعاء النادل إلى طاولة ${String(custTableNum).padStart(2, '0')}`, 'dark');
    }

    function openGiftModal() {
      document.getElementById('gift-modal').classList.remove('hidden');
      document.getElementById('gift-modal').classList.add('flex');
    }
    function closeGiftModal() {
      document.getElementById('gift-modal').classList.add('hidden');
      document.getElementById('gift-modal').classList.remove('flex');
    }
    function sendGiftRound() {
      const target = Number(document.getElementById('gift-target-table').value);
      const [name, priceStr] = document.getElementById('gift-choice').value.split('|');
      const note = document.getElementById('gift-note').value.trim();

      state.orders.unshift({
        id: 'GIFT-' + Math.floor(100 + Math.random() * 900),
        tableNum: target,
        items: [{ name: `🎁 ${name}`, qty: 1, price: Number(priceStr) }],
        total: Number(priceStr),
        note: note || `دعوة من طاولة ${String(custTableNum).padStart(2, '0')}`,
        status: 'new',
        time: new Date().toLocaleTimeString('ar-DZ', { hour: '2-digit', minute: '2-digit' })
      });
      saveState();

      document.getElementById('gift-note').value = '';
      closeGiftModal();
      showToast(`تم إرسال «${name}» كدعوة إلى طاولة ${String(target).padStart(2, '0')}!`, 'success');
    }

    function openStoryModal() {
      updateStoryPreview();
      document.getElementById('story-modal').classList.remove('hidden');
      document.getElementById('story-modal').classList.add('flex');
    }
    function closeStoryModal() {
      document.getElementById('story-modal').classList.add('hidden');
      document.getElementById('story-modal').classList.remove('flex');
    }
    function updateStoryPreview() {
      document.getElementById('story-brand-title').textContent = state.published.branding.name;
      document.getElementById('story-table-pill').textContent = `طاولة ${String(custTableNum).padStart(2, '0')}`;
      const srcItems = lastCustomerOrder ? lastCustomerOrder.items : state.published.items.slice(0, 2);
      document.getElementById('story-items-text').textContent = srcItems.map(i => i.name).join(' + ');

      const showTotal = document.getElementById('story-show-total').checked;
      const totalEl = document.getElementById('story-total-text');
      if (showTotal) {
        totalEl.classList.remove('hidden');
        totalEl.textContent = formatDZD(lastCustomerOrder ? lastCustomerOrder.total : 970);
      } else {
        totalEl.classList.add('hidden');
      }
    }

    // =========================================================
    // OWNER MANAGEMENT PORTAL
    // =========================================================
    function switchOwnerTab(tab) {
      document.getElementById('owner-tab-ops').classList.toggle('hidden', tab !== 'ops');
      document.getElementById('owner-tab-editor').classList.toggle('hidden', tab !== 'editor');
      document.getElementById('otab-ops').className = `otab px-4 py-2 rounded-xl text-xs font-extrabold whitespace-nowrap transition ${tab === 'ops' ? 'bg-brass text-espresso' : 'bg-darkCard text-slate-300 border border-slate-700'}`;
      document.getElementById('otab-editor').className = `otab px-4 py-2 rounded-xl text-xs font-extrabold whitespace-nowrap transition ${tab === 'editor' ? 'bg-brass text-espresso' : 'bg-darkCard text-slate-300 border border-slate-700'}`;
      renderOwnerPortal();
    }

    function renderOwnerPortal() {
      const pub = state.published;
      const draft = state.draft;

      document.getElementById('owner-brand-name').textContent = pub.branding.name;
      document.getElementById('owner-version-pill').textContent = `منشور v${pub.version}`;
      document.getElementById('kpi-revenue').textContent = formatDZD(state.revenueToday);
      document.getElementById('kpi-orders').textContent = state.orders.length;
      const occupied = state.tables.filter(t => t.status !== 'free').length;
      document.getElementById('kpi-occupied').textContent = `${occupied} / ${state.tables.length}`;
      document.getElementById('kpi-version').textContent = `v${pub.version}`;

      const badge = document.getElementById('draft-status-badge');
      badge.textContent = draft.dirty ? 'مسودة غير منشورة' : 'متزامن مع الزبون';
      badge.className = draft.dirty
        ? 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-amber-500/20 text-amber-300 border border-amber-500/40'
        : 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/30';

      // Floor Plan (8 tables)
      const statusCycle = ['free', 'waiting', 'preparing', 'billing'];
      document.getElementById('owner-floor-grid').innerHTML = state.tables.slice(0, 8).map(t => {
        const meta = TABLE_STATUS_META[t.status] || TABLE_STATUS_META.free;
        return `
          <button onclick="cycleTableStatus(${t.id})" class="rounded-2xl bg-darkSlate border ${meta.cls} p-3.5 text-right flex flex-col justify-between min-h-[108px] hover:brightness-110 transition">
            <span class="text-sm font-black text-white">${t.name}</span>
            <span class="text-[10px] font-bold px-2 py-0.5 rounded-full border ${meta.cls} w-fit">${meta.label}</span>
            <span class="text-[10px] text-slate-400">تبديل الحالة</span>
          </button>
        `;
      }).join('');

      // Incoming Orders
      const ordersEl = document.getElementById('owner-orders-list');
      if (!state.orders.length) {
        ordersEl.innerHTML = `<p class="text-xs text-slate-500 text-center py-8">لا توجد طلبات واردة حاليًا.</p>`;
      } else {
        ordersEl.innerHTML = state.orders.map(o => `
          <div class="rounded-2xl bg-darkSlate border border-slate-700/80 p-3.5 space-y-2">
            <div class="flex items-center justify-between">
              <span class="text-xs font-black text-white">طاولة ${String(o.tableNum).padStart(2, '0')} • ${o.id}</span>
              <span class="text-[10px] text-slate-400">${o.time}</span>
            </div>
            <ul class="text-xs text-slate-300 space-y-1">
              ${o.items.map(i => `<li class="flex justify-between"><span>• ${i.name} ×${i.qty}</span><span class="text-amber-300 font-bold">${formatDZD(i.price * i.qty)}</span></li>`).join('')}
            </ul>
            ${o.note ? `<p class="text-[11px] text-amber-300/90 bg-amber-500/10 rounded-lg px-2.5 py-1">ملاحظة: ${o.note}</p>` : ''}
            <div class="flex items-center justify-between pt-2 border-t border-slate-800">
              <span class="text-xs font-black text-emerald-400">${formatDZD(o.total)}</span>
              <div class="flex gap-1.5">
                ${o.status !== 'done' ? `
                  <button onclick="advanceOrder('${o.id}', 'preparing')" class="px-2.5 py-1 rounded-lg bg-amber-500/20 text-amber-300 text-[10px] font-bold">تحضير</button>
                  <button onclick="completeOrder('${o.id}')" class="px-2.5 py-1 rounded-lg bg-emerald-500 text-slate-950 text-[10px] font-black">تأكيد الدفع</button>
                ` : `<span class="text-[10px] font-bold text-emerald-400">مكتمل ✓</span>`}
              </div>
            </div>
          </div>
        `).join('');
      }

      // Sync Branding Inputs
      document.getElementById('brand-name-input').value = draft.branding.name;
      document.getElementById('brand-tagline-input').value = draft.branding.tagline;
      document.getElementById('brand-tables-input').value = draft.branding.tableCount;

      // Draft Items Editor
      document.getElementById('draft-items-list').innerHTML = draft.items.map(item => `
        <div class="rounded-xl bg-darkSlate border border-slate-800 p-3 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="flex items-center gap-2.5 min-w-0">
            <span class="text-2xl">${item.emoji || '🍽️'}</span>
            <div class="min-w-0">
              <input type="text" value="${item.name}" onchange="editDraftItem('${item.id}', 'name', this.value)"
                class="bg-transparent text-xs font-black text-white border-b border-transparent focus:border-brass focus:outline-none w-full" />
              <span class="text-[10px] text-slate-400">${item.category}</span>
            </div>
          </div>
          <div class="flex items-center gap-2 shrink-0">
            <input type="number" value="${item.price}" step="10" onchange="editDraftItem('${item.id}', 'price', Number(this.value))"
              class="w-24 rounded-lg bg-darkCard border border-slate-700 px-2 py-1 text-xs font-bold text-amber-300 text-center" />
            <button onclick="toggleDraftAvailability('${item.id}')" class="px-2.5 py-1 rounded-lg text-[10px] font-bold border ${item.available ? 'bg-emerald-500/15 text-emerald-300 border-emerald-500/30' : 'bg-rose-500/15 text-rose-300 border-rose-500/30'}">
              ${item.available ? 'متوفر' : 'نفد'}
            </button>
            <button onclick="deleteDraftItem('${item.id}')" class="w-7 h-7 rounded-lg bg-slate-800 text-rose-400 hover:bg-rose-500 hover:text-white flex items-center justify-center text-xs">
              <i class="fa-solid fa-trash"></i>
            </button>
          </div>
        </div>
      `).join('');

      // Version History
      document.getElementById('version-history-list').innerHTML = state.versions.slice().reverse().map(v => `
        <div class="rounded-xl bg-darkSlate border border-slate-800 px-3.5 py-2.5 flex items-center justify-between text-xs">
          <div>
            <span class="font-black text-white">النسخة v${v.version}</span>
            <span class="text-slate-400 mr-2">${v.timestamp} • ${v.items.length} أصناف</span>
          </div>
          <button onclick="rollbackVersion(${v.version})" class="px-3 py-1 rounded-lg bg-amber-500/15 text-amber-300 border border-amber-500/30 text-[10px] font-bold hover:bg-amber-500 hover:text-slate-950 transition">
            استرجاع (Rollback)
          </button>
        </div>
      `).join('');
    }

    function cycleTableStatus(id) {
      const order = ['free', 'waiting', 'preparing', 'billing'];
      const tbl = state.tables.find(t => t.id === id);
      if (!tbl) return;
      tbl.status = order[(order.indexOf(tbl.status) + 1) % order.length];
      saveState();
      renderOwnerPortal();
    }

    function advanceOrder(id, status) {
      const ord = state.orders.find(o => o.id === id);
      if (!ord) return;
      ord.status = status;
      saveState();
      renderOwnerPortal();
      showToast(`تم تحديث حالة الطلب ${id}`, 'dark');
    }

    function completeOrder(id) {
      const ord = state.orders.find(o => o.id === id);
      if (!ord || ord.status === 'done') return;
      ord.status = 'done';
      state.revenueToday += ord.total;
      const tbl = state.tables.find(t => t.id === ord.tableNum);
      if (tbl) tbl.status = 'free';
      saveState();
      renderOwnerPortal();
      showToast(`تم تأكيد دفع ${formatDZD(ord.total)}`, 'success');
    }

    function clearCompletedOrders() {
      state.orders = state.orders.filter(o => o.status !== 'done');
      saveState();
      renderOwnerPortal();
    }

    function addMenuItemToDraft(e) {
      e.preventDefault();
      const name = document.getElementById('new-item-name').value.trim();
      const category = document.getElementById('new-item-cat').value;
      const price = Number(document.getElementById('new-item-price').value);
      const desc = document.getElementById('new-item-desc').value.trim();
      const emoji = document.getElementById('new-item-emoji').value;
      const available = document.getElementById('new-item-avail').checked;

      state.draft.items.unshift({
        id: 'm-' + Date.now(),
        name, category, price, desc, emoji, available
      });
      state.draft.dirty = true;
      saveState();
      e.target.reset();
      document.getElementById('new-item-avail').checked = true;
      renderOwnerPortal();
      showToast('تمت إضافة الصنف إلى المسودة', 'success');
    }

    function editDraftItem(id, field, val) {
      const item = state.draft.items.find(i => i.id === id);
      if (!item) return;
      item[field] = val;
      state.draft.dirty = true;
      saveState();
      renderOwnerPortal();
    }

    function toggleDraftAvailability(id) {
      const item = state.draft.items.find(i => i.id === id);
      if (!item) return;
      item.available = !item.available;
      state.draft.dirty = true;
      saveState();
      renderOwnerPortal();
    }

    function deleteDraftItem(id) {
      state.draft.items = state.draft.items.filter(i => i.id !== id);
      state.draft.dirty = true;
      saveState();
      renderOwnerPortal();
    }

    function saveBrandingDraft() {
      state.draft.branding.name = document.getElementById('brand-name-input').value.trim() || 'بيتزا دار الزليج';
      state.draft.branding.tagline = document.getElementById('brand-tagline-input').value.trim();
      state.draft.branding.tableCount = Math.max(4, Math.min(30, Number(document.getElementById('brand-tables-input').value) || 8));
      state.draft.dirty = true;
      saveState();
      renderOwnerPortal();
      showToast('تم حفظ هوية المطعم في المسودة', 'dark');
    }

    function saveDraftAction() {
      state.draft.dirty = true;
      saveState();
      renderOwnerPortal();
      showToast('تم حفظ المسودة محليًا', 'dark');
    }

    function publishDraftAction() {
      const nextVer = state.published.version + 1;
      const snapshot = {
        version: nextVer,
        branding: JSON.parse(JSON.stringify(state.draft.branding)),
        items: JSON.parse(JSON.stringify(state.draft.items))
      };

      state.published = snapshot;
      state.draft.dirty = false;
      state.versions.push({
        ...snapshot,
        timestamp: new Date().toLocaleTimeString('ar-DZ', { hour: '2-digit', minute: '2-digit' })
      });

      // Ensure tables array matches tableCount
      const targetCount = snapshot.branding.tableCount || 8;
      while (state.tables.length < targetCount) {
        const n = state.tables.length + 1;
        state.tables.push({ id: n, name: `طاولة ${String(n).padStart(2, '0')}`, status: 'free' });
      }

      saveState();
      renderOwnerPortal();
      showToast(`تم نشر النسخة v${nextVer} وأصبحت متاحة للزبائن فورًا!`, 'success');
    }

    function rollbackVersion(verNum) {
      const found = state.versions.find(v => v.version === verNum);
      if (!found) return;
      state.draft.branding = JSON.parse(JSON.stringify(found.branding));
      state.draft.items = JSON.parse(JSON.stringify(found.items));
      state.draft.dirty = true;
      saveState();
      renderOwnerPortal();
      showToast(`تم استرجاع النسخة v${verNum} إلى المسودة — اضغط نشر لتطبيقها`, 'success');
    }

    // Boot
    window.addEventListener('DOMContentLoaded', () => {
      syncGateBranding();
      if (state.auth && state.auth.isOwner) {
        hideAllScreens();
        document.getElementById('owner-screen').classList.remove('hidden');
        renderOwnerPortal();
      } else {
        hideAllScreens();
        document.getElementById('gate-screen').classList.remove('hidden');
      }
    });
  </script>
</body>
</html>