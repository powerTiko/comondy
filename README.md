<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>بيتزا دار الزليج | Dar Zellige Pizza</title>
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
            zelligeBlue: '#1B4B5A',
            zelligeTeal: '#0F766E',
          }
        }
      }
    }
  </script>

  <style>
    body {
      font-family: 'Cairo', 'Tajawal', sans-serif;
      background-color: #EFE8DE;
      color: #1F1410;
      -webkit-tap-highlight-color: transparent;
    }

    /* Subtle Algerian Zellige Geometric Tile Pattern */
    .zellige-pattern {
      background-color: #1F1410;
      background-image: 
        linear-gradient(30deg, rgba(194, 89, 52, 0.22) 12%, transparent 12.5%, transparent 87%, rgba(194, 89, 52, 0.22) 87.5%, rgba(194, 89, 52, 0.22)),
        linear-gradient(150deg, rgba(194, 89, 52, 0.22) 12%, transparent 12.5%, transparent 87%, rgba(194, 89, 52, 0.22) 87.5%, rgba(194, 89, 52, 0.22)),
        linear-gradient(30deg, rgba(217, 119, 6, 0.16) 12%, transparent 12.5%, transparent 87%, rgba(217, 119, 6, 0.16) 87.5%, rgba(217, 119, 6, 0.16)),
        linear-gradient(150deg, rgba(217, 119, 6, 0.16) 12%, transparent 12.5%, transparent 87%, rgba(217, 119, 6, 0.16) 87.5%, rgba(217, 119, 6, 0.16)),
        linear-gradient(60deg, rgba(27, 75, 90, 0.35) 25%, transparent 25.5%, transparent 75%, rgba(27, 75, 90, 0.35) 75%, rgba(27, 75, 90, 0.35)),
        linear-gradient(60deg, rgba(27, 75, 90, 0.35) 25%, transparent 25.5%, transparent 75%, rgba(27, 75, 90, 0.35) 75%, rgba(27, 75, 90, 0.35));
      background-size: 40px 70px;
      background-position: 0 0, 0 0, 20px 35px, 20px 35px, 0 0, 20px 35px;
    }

    .zellige-border-strip {
      height: 8px;
      background: repeating-linear-gradient(
        90deg,
        #1B4B5A 0px, #1B4B5A 16px,
        #FAF6F0 16px, #FAF6F0 18px,
        #C25934 18px, #C25934 34px,
        #FAF6F0 34px, #FAF6F0 36px,
        #D97706 36px, #D97706 52px,
        #FAF6F0 52px, #FAF6F0 54px
      );
    }

    /* Hide scrollbar on horizontal pills */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    /* Drawer slide-up animation */
    .slide-up {
      animation: slideUp 0.28s cubic-bezier(0.16, 1, 0.3, 1);
    }
    @keyframes slideUp {
      from { transform: translateY(100%); opacity: 0.6; }
      to { transform: translateY(0); opacity: 1; }
    }

    /* Pulse badge */
    @keyframes pulseSoft {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(1.25); }
    }
    .pulse-soft {
      animation: pulseSoft 1.8s infinite ease-in-out;
    }

    /* Oven flame flicker for tracking screen */
    @keyframes flicker {
      0%, 100% { transform: scale(1) rotate(-2deg); opacity: 1; }
      50% { transform: scale(1.1) rotate(2deg); opacity: 0.88; }
    }
    .flame-anim {
      animation: flicker 1.2s infinite ease-in-out;
      display: inline-block;
    }
  </style>
</head>
<body class="min-h-screen flex justify-center items-start py-0 sm:py-6">

  <!-- Toast Container (No alert()) -->
  <div id="toast-container" class="fixed top-5 left-1/2 -translate-x-1/2 z-[120] flex flex-col gap-2 items-center pointer-events-none w-full max-w-[380px] px-4"></div>

  <!-- Mobile-First App Container -->
  <div class="w-full max-w-md min-h-screen sm:min-h-[844px] bg-cream sm:rounded-[34px] sm:shadow-2xl sm:border border-[#DFD4C4] overflow-hidden flex flex-col relative pb-28">

    <!-- Top Zellige Decorative Strip -->
    <div class="zellige-border-strip shrink-0"></div>

    <!-- Header -->
    <header class="sticky top-0 z-30 bg-cream/95 backdrop-blur-md border-b border-[#E5DACB] px-4 py-3 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-terracotta to-amber-700 text-cream flex items-center justify-center shadow-md shadow-terracotta/25 text-lg font-bold shrink-0">
          <i class="fa-solid fa-fire"></i>
        </div>
        <div>
          <h1 class="text-base font-black text-espresso leading-tight">بيتزا دار الزليج</h1>
          <p class="text-[11px] font-bold text-zelligeBlue flex items-center gap-1.5 mt-0.5">
            <span class="w-2 h-2 rounded-full bg-emerald-500 pulse-soft inline-block"></span>
            <span>مفتوح الآن • طاولة 04</span>
          </p>
        </div>
      </div>

      <!-- Quick Story Card Header Trigger -->
      <button onclick="openStoryModal()" class="px-3 py-1.5 rounded-xl bg-espresso text-cream text-[11px] font-bold flex items-center gap-1.5 shadow-sm hover:bg-terracotta transition active:scale-95">
        <i class="fa-brands fa-instagram text-amber-400"></i>
        <span>بطاقة الستوري</span>
      </button>
    </header>

    <!-- Main Scrollable Body -->
    <main class="flex-1">

      <!-- =====================================
           VIEW A: MENU (Default Customer View)
           ===================================== -->
      <div id="menu-view" class="space-y-4">

        <!-- Hero Banner (Wood-Fired Pizza & Selecto Vibes) -->
        <div class="px-4 pt-4">
          <div class="zellige-pattern rounded-3xl p-5 text-cream relative overflow-hidden shadow-lg">
            <div class="absolute inset-0 bg-gradient-to-l from-espresso/90 via-espresso/70 to-transparent"></div>
            <div class="relative z-10 flex items-center justify-between gap-3">
              <div class="space-y-1.5">
                <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-oven/25 border border-oven/50 text-amber-300 text-[10px] font-bold">
                  <i class="fa-solid fa-fire-flame-curved"></i> مخبوزة على الحطب
                </span>
                <h2 class="text-xl font-black leading-snug">
                  بيتزا نابوليتان<br />بلمسة جزائرية أصيلة
                </h2>
                <p class="text-[11px] text-amber-100/90 leading-relaxed">
                  عجينة طازجة، فرن حطب، وسيليكتو بارد يبرد القلب.
                </p>
              </div>
              <div class="text-5xl shrink-0 drop-shadow-xl select-none">
                🍕
              </div>
            </div>
          </div>
        </div>

        <!-- Viral Quick Actions Row -->
        <div class="px-4 grid grid-cols-2 gap-2.5">
          <button onclick="openGiftModal()" class="p-3 rounded-2xl bg-white border border-[#E5DACB] shadow-sm flex items-center gap-2.5 text-right hover:border-terracotta transition active:scale-[0.98]">
            <div class="w-9 h-9 rounded-xl bg-amber-100 text-terracotta flex items-center justify-center shrink-0">
              <i class="fa-solid fa-gift"></i>
            </div>
            <div>
              <p class="text-xs font-extrabold text-espresso">أهدي لطاولة أخرى</p>
              <p class="text-[10px] text-stone-500">ابعث سيليكتو أو تحلية</p>
            </div>
          </button>

          <button onclick="openStoryModal()" class="p-3 rounded-2xl bg-white border border-[#E5DACB] shadow-sm flex items-center gap-2.5 text-right hover:border-zelligeBlue transition active:scale-[0.98]">
            <div class="w-9 h-9 rounded-xl bg-teal-50 text-zelligeBlue flex items-center justify-center shrink-0">
              <i class="fa-solid fa-camera-retro"></i>
            </div>
            <div>
              <p class="text-xs font-extrabold text-espresso">بطاقة الستوري</p>
              <p class="text-[10px] text-stone-500">شارك سهرة طاولتك</p>
            </div>
          </button>
        </div>

        <!-- Sticky Category Pills -->
        <div class="sticky top-[68px] z-20 bg-cream/95 backdrop-blur-sm py-2.5 border-b border-[#EAE0D2]/70">
          <div class="flex items-center gap-2 overflow-x-auto no-scrollbar px-4">
            <button onclick="setCategory('all')" id="cat-all" class="cat-pill whitespace-nowrap px-4 py-2 rounded-full text-xs font-extrabold bg-espresso text-cream shadow-sm transition">
              الكل
            </button>
            <button onclick="setCategory('pizza')" id="cat-pizza" class="cat-pill whitespace-nowrap px-4 py-2 rounded-full text-xs font-bold bg-white text-espresso border border-[#E0D4C3] transition">
              بيتزا الحطب
            </button>
            <button onclick="setCategory('drinks')" id="cat-drinks" class="cat-pill whitespace-nowrap px-4 py-2 rounded-full text-xs font-bold bg-white text-espresso border border-[#E0D4C3] transition">
              مشروبات
            </button>
            <button onclick="setCategory('sides')" id="cat-sides" class="cat-pill whitespace-nowrap px-4 py-2 rounded-full text-xs font-bold bg-white text-espresso border border-[#E0D4C3] transition">
              مقبلات وإضافات
            </button>
            <button onclick="setCategory('desserts')" id="cat-desserts" class="cat-pill whitespace-nowrap px-4 py-2 rounded-full text-xs font-bold bg-white text-espresso border border-[#E0D4C3] transition">
              تحلية
            </button>
          </div>
        </div>

        <!-- Menu Items List -->
        <div id="menu-list" class="px-4 space-y-3 pb-4">
          <!-- Rendered by JS -->
        </div>

        <!-- Subtle Footer -->
        <footer class="px-4 pt-4 pb-6 border-t border-[#E5DACB] mx-4 mt-4 flex items-center justify-between gap-3">
          <div>
            <p class="text-[11px] font-extrabold text-espresso">طاولة برو • TablePro DZ</p>
            <p class="text-[10px] text-stone-500">قائمة رقمية ذكية — طاولة 04</p>
          </div>
          <button onclick="callWaiter()" class="px-3.5 py-2 rounded-xl bg-white border border-terracotta/40 text-terracotta text-xs font-extrabold flex items-center gap-1.5 shadow-sm hover:bg-terracotta hover:text-white transition active:scale-95">
            <i class="fa-solid fa-bell-concierge"></i>
            <span>استدعاء النادل</span>
          </button>
        </footer>
      </div>

      <!-- =====================================
           VIEW B: LIVE ORDER TRACKING
           ===================================== -->
      <div id="tracking-view" class="hidden px-4 py-6 space-y-5">
        <div class="rounded-3xl bg-white border border-[#E5DACB] p-6 text-center shadow-sm space-y-4">
          <div class="w-16 h-16 mx-auto rounded-2xl bg-amber-100 text-terracotta flex items-center justify-center text-3xl shadow-inner">
            <span id="tracking-icon" class="flame-anim">🔥</span>
          </div>
          <div>
            <span class="inline-block px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 text-[11px] font-extrabold border border-emerald-200 mb-2">
              طلب طاولة 04 مؤكد
            </span>
            <h2 id="tracking-title" class="text-xl font-black text-espresso">تم استلام طلبك بنجاح!</h2>
            <p id="tracking-subtitle" class="text-xs text-stone-500 mt-1">بدأ الشيف بتحضير عجينتك الطازجة أمام فرن الحطب.</p>
          </div>

          <!-- Progress Steps -->
          <div class="pt-4 space-y-4 text-right">
            <!-- Step 1 -->
            <div class="flex items-center gap-3">
              <div id="step-1-dot" class="w-8 h-8 rounded-full bg-emerald-500 text-white flex items-center justify-center text-xs font-bold shrink-0 shadow-sm">
                <i class="fa-solid fa-check"></i>
              </div>
              <div class="flex-1 border-b border-stone-100 pb-2">
                <p class="text-sm font-extrabold text-espresso">تم الاستلام</p>
                <p class="text-[11px] text-stone-500">وصل الطلب مباشرة للمطبخ</p>
              </div>
            </div>

            <!-- Step 2 -->
            <div class="flex items-center gap-3">
              <div id="step-2-dot" class="w-8 h-8 rounded-full bg-amber-100 text-terracotta border-2 border-terracotta flex items-center justify-center text-xs font-bold shrink-0">
                <i class="fa-solid fa-fire-burner"></i>
              </div>
              <div class="flex-1 border-b border-stone-100 pb-2">
                <p class="text-sm font-extrabold text-espresso">قيد التحضير في الفرن</p>
                <p class="text-[11px] text-stone-500">تُخبز الآن على الحطب (8–12 دقيقة)</p>
              </div>
            </div>

            <!-- Step 3 -->
            <div class="flex items-center gap-3">
              <div id="step-3-dot" class="w-8 h-8 rounded-full bg-stone-100 text-stone-400 flex items-center justify-center text-xs font-bold shrink-0">
                <i class="fa-solid fa-utensils"></i>
              </div>
              <div class="flex-1">
                <p class="text-sm font-extrabold text-espresso">جاهز للتقديم</p>
                <p class="text-[11px] text-stone-500">سيُقدم ساخنًا إلى طاولة 04</p>
              </div>
            </div>
          </div>

          <div class="pt-3 flex flex-col gap-2.5">
            <button onclick="openStoryModal()" class="w-full py-3 rounded-2xl bg-espresso text-cream font-extrabold text-xs flex items-center justify-center gap-2 shadow-md hover:bg-terracotta transition">
              <i class="fa-brands fa-instagram text-amber-400"></i>
              <span>أنشئ بطاقة الستوري لطلبك</span>
            </button>
            <button onclick="backToMenu()" class="w-full py-2.5 rounded-2xl bg-cream border border-[#E0D4C3] text-espresso font-bold text-xs hover:bg-white transition">
              العودة إلى القائمة لطلب إضافي
            </button>
          </div>
        </div>
      </div>

    </main>

    <!-- =====================================
         FLOATING CART BAR
         ===================================== -->
    <div id="floating-cart-bar" class="fixed bottom-4 left-1/2 -translate-x-1/2 w-[calc(100%-24px)] max-w-[424px] z-40 hidden">
      <button onclick="openCartDrawer()" class="w-full rounded-2xl bg-espresso text-cream px-4 py-3.5 shadow-2xl shadow-espresso/40 flex items-center justify-between border border-amber-500/30 active:scale-[0.98] transition">
        <div class="flex items-center gap-3">
          <div id="bar-count" class="w-8 h-8 rounded-xl bg-terracotta text-white font-black text-sm flex items-center justify-center shadow-inner">0</div>
          <div class="text-right">
            <p class="text-xs font-extrabold leading-tight">عرض السلة</p>
            <p class="text-[10px] text-amber-200/80">اضغط لتأكيد الطلب أو التقسيم</p>
          </div>
        </div>
        <div class="flex items-center gap-2">
          <span id="bar-total" class="text-base font-black text-amber-400">0 دج</span>
          <i class="fa-solid fa-chevron-left text-xs text-stone-400"></i>
        </div>
      </button>
    </div>

    <!-- =====================================
         SLIDE-UP CART DRAWER
         ===================================== -->
    <div id="cart-drawer-overlay" class="fixed inset-0 z-50 hidden bg-black/55 backdrop-blur-xs items-end justify-center">
      <div class="slide-up w-full max-w-md bg-cream rounded-t-[30px] max-h-[88vh] flex flex-col overflow-hidden shadow-2xl border-t border-[#E0D4C3]">
        
        <!-- Handle & Header -->
        <div class="px-5 pt-3 pb-3 border-b border-[#E5DACB] bg-white">
          <div class="w-10 h-1.5 bg-stone-300 rounded-full mx-auto mb-3"></div>
          <div class="flex items-center justify-between">
            <div>
              <h3 class="text-base font-black text-espresso">سلة طاولة 04</h3>
              <p class="text-[11px] text-stone-500">راجع طلبك قبل إرساله إلى فرن الحطب</p>
            </div>
            <button onclick="closeCartDrawer()" class="w-8 h-8 rounded-full bg-cream text-espresso flex items-center justify-center hover:bg-stone-200 transition">
              <i class="fa-solid fa-xmark"></i>
            </button>
          </div>
        </div>

        <!-- Cart Items + Notes + Split Bill -->
        <div class="flex-1 overflow-y-auto px-5 py-4 space-y-4">
          <div id="drawer-items-list" class="space-y-2.5">
            <!-- Rendered by JS -->
          </div>

          <!-- Kitchen Note -->
          <div class="rounded-2xl bg-white border border-[#E5DACB] p-3.5 space-y-2">
            <label for="kitchen-note" class="text-xs font-extrabold text-espresso flex items-center gap-1.5">
              <i class="fa-regular fa-note-sticky text-terracotta"></i>
              ملاحظة للمطبخ (اختياري)
            </label>
            <input id="kitchen-note" type="text" placeholder="مثال: بدون زيتون، زيادة هريسة، طبخ زيادة..."
              class="w-full rounded-xl bg-cream border border-[#E0D4C3] px-3 py-2 text-xs text-espresso placeholder:text-stone-400 focus:outline-none focus:border-terracotta" />
          </div>

          <!-- Split Bill Toggle -->
          <div class="rounded-2xl bg-white border border-[#E5DACB] p-3.5 space-y-3">
            <div class="flex items-center justify-between">
              <label class="flex items-center gap-2 cursor-pointer select-none">
                <input id="split-toggle" type="checkbox" onchange="updateCartUI()" class="w-4 h-4 accent-terracotta rounded" />
                <span class="text-xs font-extrabold text-espresso">تقسيم الحساب (Split Bill)</span>
              </label>
              <div id="split-controls" class="hidden items-center gap-2 bg-cream rounded-xl px-2 py-1 border border-[#E0D4C3]">
                <button onclick="changeSplit(-1)" class="w-6 h-6 rounded-lg bg-white text-espresso font-bold text-xs shadow-sm">-</button>
                <span id="split-people" class="text-xs font-black text-terracotta w-4 text-center">2</span>
                <button onclick="changeSplit(1)" class="w-6 h-6 rounded-lg bg-espresso text-cream font-bold text-xs shadow-sm">+</button>
                <span class="text-[10px] text-stone-500 font-bold">أشخاص</span>
              </div>
            </div>
            <div id="split-result" class="hidden rounded-xl bg-emerald-50 border border-emerald-200 px-3 py-2 text-xs font-extrabold text-emerald-800 flex items-center justify-between">
              <span>حصة كل شخص:</span>
              <span id="split-amount">0 دج</span>
            </div>
          </div>
        </div>

        <!-- Drawer Footer CTA -->
        <div class="px-5 py-4 bg-white border-t border-[#E5DACB] space-y-3">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold text-stone-500">المجموع الكلي</span>
            <span id="drawer-total" class="text-xl font-black text-espresso">0 دج</span>
          </div>
          <button onclick="confirmOrder()" class="w-full py-3.5 rounded-2xl bg-gradient-to-l from-terracotta to-amber-700 text-white font-black text-sm flex items-center justify-center gap-2 shadow-lg shadow-terracotta/25 active:scale-[0.98] transition">
            <i class="fa-solid fa-fire"></i>
            <span>تأكيد الطلب وإرساله للفرن</span>
          </button>
        </div>
      </div>
    </div>

    <!-- =====================================
         GIFT A ROUND MODAL (أهدي لطاولة أخرى)
         ===================================== -->
    <div id="gift-modal" class="fixed inset-0 z-50 hidden bg-black/60 backdrop-blur-xs items-center justify-center p-4">
      <div class="slide-up w-full max-w-sm rounded-3xl bg-cream border border-[#E0D4C3] p-5 space-y-4 shadow-2xl">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2.5">
            <div class="w-10 h-10 rounded-xl bg-amber-100 text-terracotta flex items-center justify-center text-lg">
              <i class="fa-solid fa-gift"></i>
            </div>
            <div>
              <h3 class="text-sm font-black text-espresso">أهدي لطاولة أخرى</h3>
              <p class="text-[11px] text-stone-500">ابعث سيليكتو أو تحلية كضيافة</p>
            </div>
          </div>
          <button onclick="closeGiftModal()" class="w-8 h-8 rounded-full bg-white text-stone-500 flex items-center justify-center">
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>

        <div class="space-y-3">
          <div>
            <label class="text-[11px] font-extrabold text-espresso block mb-1">اختر رقم الطاولة</label>
            <select id="gift-table" class="w-full rounded-xl bg-white border border-[#E0D4C3] px-3 py-2.5 text-xs font-bold text-espresso focus:outline-none focus:border-terracotta">
              <option value="01">طاولة 01</option>
              <option value="02">طاولة 02</option>
              <option value="03">طاولة 03</option>
              <option value="05">طاولة 05</option>
              <option value="06">طاولة 06</option>
              <option value="07">طاولة 07</option>
              <option value="08">طاولة 08</option>
              <option value="09">طاولة 09</option>
              <option value="10">طاولة 10</option>
              <option value="11">طاولة 11</option>
              <option value="12">طاولة 12</option>
            </select>
          </div>
          <div>
            <label class="text-[11px] font-extrabold text-espresso block mb-1">اختر الهدية</label>
            <select id="gift-item" class="w-full rounded-xl bg-white border border-[#E0D4C3] px-3 py-2.5 text-xs font-bold text-espresso focus:outline-none focus:border-terracotta">
              <option value="سيليكتو زجاج بارد — 120 دج">سيليكتو زجاج بارد — 120 دج</option>
              <option value="حمود بوعلام ليمون — 120 دج">حمود بوعلام ليمون — 120 دج</option>
              <option value="تارت الليمون / تيراميسو — 350 دج">تارت الليمون / تيراميسو — 350 دج</option>
            </select>
          </div>
          <div>
            <label class="text-[11px] font-extrabold text-espresso block mb-1">رسالة ودية (اختياري)</label>
            <input id="gift-msg" type="text" placeholder="بصحتكم السهرة يا خويا!" class="w-full rounded-xl bg-white border border-[#E0D4C3] px-3 py-2.5 text-xs text-espresso focus:outline-none focus:border-terracotta" />
          </div>
        </div>

        <button onclick="sendGift()" class="w-full py-3 rounded-2xl bg-espresso text-cream font-black text-xs flex items-center justify-center gap-2 hover:bg-terracotta transition">
          <i class="fa-solid fa-paper-plane text-amber-400"></i>
          <span>إرسال الهدية الآن</span>
        </button>
      </div>
    </div>

    <!-- =====================================
         VIRAL STORY CARD MODAL (بطاقة الستوري)
         ===================================== -->
    <div id="story-modal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-sm items-center justify-center p-4">
      <div class="slide-up w-full max-w-[330px] flex flex-col gap-3">
        
        <!-- 9:16 Vertical Card -->
        <div class="zellige-pattern w-full aspect-[9/15] rounded-[30px] border-2 border-amber-500/40 p-5 flex flex-col justify-between relative overflow-hidden shadow-2xl text-cream">
          <div class="absolute inset-0 bg-gradient-to-b from-espresso/85 via-espresso/60 to-espresso/95"></div>

          <!-- Top -->
          <div class="relative z-10 flex items-center justify-between">
            <div class="flex items-center gap-2">
              <div class="w-8 h-8 rounded-xl bg-terracotta flex items-center justify-center text-white text-sm">
                <i class="fa-solid fa-fire"></i>
              </div>
              <div>
                <p class="text-xs font-black leading-none">بيتزا دار الزليج</p>
                <p class="text-[9px] text-amber-300 mt-0.5">Dar Zellige Pizza</p>
              </div>
            </div>
            <span class="px-2.5 py-1 rounded-full bg-white/10 backdrop-blur-md text-[10px] font-bold border border-white/15">
              طاولة 04
            </span>
          </div>

          <!-- Center -->
          <div class="relative z-10 text-center space-y-3 my-auto">
            <p class="text-[10px] tracking-widest uppercase text-amber-300 font-bold">
              ✦ سهرة الحطب الليلة ✦
            </p>
            <div class="text-5xl">🍕🥤</div>
            <div class="rounded-2xl bg-white/10 backdrop-blur-md border border-white/15 p-3.5 space-y-1.5">
              <p id="story-vibe-title" class="text-sm font-black text-white">بيتزا مرقاز بالحطب + سيليكتو</p>
              <p id="story-vibe-sub" class="text-[10px] text-amber-100/85">الأجواء، الزليج، والطعم الأصيل</p>
              <p id="story-price-tag" class="hidden text-xs font-black text-amber-300 pt-1"></p>
            </div>
          </div>

          <!-- Footer -->
          <div class="relative z-10 space-y-2.5">
            <label class="flex items-center justify-center gap-2 text-[10px] text-amber-100/90 cursor-pointer select-none">
              <input id="story-show-total" type="checkbox" onchange="updateStoryCard()" class="w-3.5 h-3.5 accent-amber-500 rounded" />
              <span>إظهار المبلغ الكلي على البطاقة</span>
            </label>
            <div class="rounded-xl bg-black/40 border border-white/10 px-3 py-2 flex items-center justify-between">
              <span class="text-[10px] font-bold text-stone-200">مدعوم عبر <span class="text-amber-400">طاولة برو DZ</span></span>
              <span class="text-[10px] font-bold text-emerald-400">امسح وجرّب</span>
            </div>
          </div>
        </div>

        <!-- Modal Controls -->
        <div class="grid grid-cols-2 gap-2.5">
          <button onclick="saveStoryCard()" class="py-3 rounded-2xl bg-terracotta text-white font-black text-xs flex items-center justify-center gap-1.5 shadow-lg">
            <i class="fa-solid fa-share-nodes"></i>
            <span>حفظ / مشاركة</span>
          </button>
          <button onclick="closeStoryModal()" class="py-3 rounded-2xl bg-white text-espresso font-black text-xs">
            إغلاق
          </button>
        </div>
      </div>
    </div>

  </div>

  <!-- Application JavaScript -->
  <script>
    // =====================================
    // MENU DATA (Dar Zellige Pizza - DZD)
    // =====================================
    const menuData = [
      {
        id: 'p1', category: 'pizza', popular: true,
        name: 'بيتزا مرقاز بالحطب', sub: 'Merguez Wood-Fired Pizza',
        desc: 'صلصة طماطم طازجة، مرقاز متبّل، فلفل مشوي وزيتون أسود.',
        price: 850, emoji: '🍕', bg: 'bg-orange-50'
      },
      {
        id: 'p2', category: 'pizza', popular: false,
        name: 'بيتزا مارغريتا نابولي', sub: 'Margherita',
        desc: 'صلصة سان مارزانو، موزاريلا ذائبة، ريحان طازج وزيت زيتون.',
        price: 600, emoji: '🍅', bg: 'bg-red-50'
      },
      {
        id: 'p3', category: 'pizza', popular: false,
        name: 'بيتزا 4 فصول', sub: 'Quatre Saisons',
        desc: 'موزاريلا، فطر، فلفل، خرشوف، تونة وزيتون بلدي.',
        price: 900, emoji: '🧀', bg: 'bg-amber-50'
      },
      {
        id: 'p4', category: 'pizza', popular: false,
        name: 'بيتزا تون بالزيتون', sub: 'Thon & Olives',
        desc: 'تونة بالزيت، بصل مكرمل خفيف، زيتون أسود وكبر.',
        price: 750, emoji: '🐟', bg: 'bg-sky-50'
      },
      {
        id: 'd1', category: 'drinks', popular: true,
        name: 'سيليكتو زجاج بارد', sub: 'Selecto',
        desc: 'قارورة زجاجية كلاسيكية تُقدّم مثلّجة مع شريحة ليمون.',
        price: 120, emoji: '🥤', bg: 'bg-stone-100'
      },
      {
        id: 'd2', category: 'drinks', popular: false,
        name: 'حمود بوعلام ليمون', sub: 'Hamoud Boualem',
        desc: 'الليمونادة الجزائرية الأصيلة باردة ومنعشة.',
        price: 120, emoji: '🍋', bg: 'bg-yellow-50'
      },
      {
        id: 's1', category: 'sides', popular: false,
        name: 'هريسة منزلية حارة', sub: 'Harissa Maison',
        desc: 'محضّرة يوميًا بالفلفل الأحمر والثوم والتوابل.',
        price: 100, emoji: '🌶️', bg: 'bg-rose-50'
      },
      {
        id: 's2', category: 'sides', popular: false,
        name: 'زيت زيتون حار', sub: 'Huile Piquante',
        desc: 'زيت زيتون بكر منقوع بالفلفل الحار والأعشاب.',
        price: 80, emoji: '🫙', bg: 'bg-lime-50'
      },
      {
        id: 'ds1', category: 'desserts', popular: true,
        name: 'تارت الليمون / تيراميسو', sub: 'Tiramisu Maison',
        desc: 'تحلية منزلية كريمية خفيفة مثالية بعد بيتزا الحطب.',
        price: 350, emoji: '🍰', bg: 'bg-amber-50'
      }
    ];

    let activeCategory = 'all';
    let cart = {}; // { id: qty }
    let splitPeople = 2;
    let lastOrderTotal = 0;
    let trackingTimer = null;

    const formatDZD = (n) => Number(n || 0).toLocaleString('en-US') + ' دج';

    // =====================================
    // TOAST NOTIFICATION (No alert())
    // =====================================
    function showToast(msg, tone = 'dark') {
      const box = document.getElementById('toast-container');
      const el = document.createElement('div');
      const styles = {
        dark: 'bg-espresso text-cream border border-amber-500/30',
        success: 'bg-emerald-600 text-white',
        warn: 'bg-terracotta text-white'
      };
      el.className = `pointer-events-auto px-4 py-2.5 rounded-2xl text-xs font-extrabold shadow-xl flex items-center gap-2 transition-all duration-300 ${styles[tone] || styles.dark}`;
      el.innerHTML = `<i class="fa-solid fa-circle-check text-amber-300"></i><span>${msg}</span>`;
      box.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transform = 'translateY(-8px)';
        setTimeout(() => el.remove(), 260);
      }, 2800);
    }

    // =====================================
    // RENDER MENU & CATEGORIES
    // =====================================
    function setCategory(cat) {
      activeCategory = cat;
      document.querySelectorAll('.cat-pill').forEach(btn => {
        btn.className = 'cat-pill whitespace-nowrap px-4 py-2 rounded-full text-xs font-bold bg-white text-espresso border border-[#E0D4C3] transition';
      });
      document.getElementById(`cat-${cat}`).className = 'cat-pill whitespace-nowrap px-4 py-2 rounded-full text-xs font-extrabold bg-espresso text-cream shadow-sm transition';
      renderMenu();
    }

    function renderMenu() {
      const list = document.getElementById('menu-list');
      const filtered = activeCategory === 'all'
        ? menuData
        : menuData.filter(item => item.category === activeCategory);

      list.innerHTML = filtered.map(item => {
        const qty = cart[item.id] || 0;
        return `
          <div class="rounded-2xl bg-white border border-[#E5DACB] p-3.5 shadow-sm flex items-center gap-3 transition hover:border-terracotta/40">
            <!-- Visual Placeholder -->
            <div class="w-16 h-16 rounded-2xl ${item.bg} border border-black/5 flex items-center justify-center text-3xl shrink-0 select-none">
              ${item.emoji}
            </div>

            <!-- Content -->
            <div class="flex-1 min-w-0">
              <div class="flex items-center gap-1.5 flex-wrap">
                <h3 class="text-sm font-black text-espresso truncate">${item.name}</h3>
                ${item.popular ? `<span class="px-1.5 py-0.5 rounded-md bg-amber-100 text-terracotta text-[9px] font-black">الأكثر طلباً</span>` : ''}
              </div>
              <p class="text-[10px] font-bold text-zelligeBlue/80 mt-0.5">${item.sub}</p>
              <p class="text-[11px] text-stone-500 mt-1 line-clamp-2 leading-snug">${item.desc}</p>
              
              <div class="flex items-center justify-between mt-2.5">
                <span class="text-sm font-black text-terracotta">${formatDZD(item.price)}</span>
                
                ${qty === 0 ? `
                  <button onclick="updateQty('${item.id}', 1)" class="w-8 h-8 rounded-xl bg-espresso hover:bg-terracotta text-cream flex items-center justify-center text-sm font-black shadow-sm transition active:scale-90" aria-label="إضافة">
                    <i class="fa-solid fa-plus"></i>
                  </button>
                ` : `
                  <div class="flex items-center gap-2 bg-cream border border-[#E0D4C3] rounded-xl px-1.5 py-1">
                    <button onclick="updateQty('${item.id}', -1)" class="w-6 h-6 rounded-lg bg-white text-espresso text-xs font-black shadow-sm">-</button>
                    <span class="text-xs font-black text-espresso w-4 text-center">${qty}</span>
                    <button onclick="updateQty('${item.id}', 1)" class="w-6 h-6 rounded-lg bg-terracotta text-white text-xs font-black shadow-sm">+</button>
                  </div>
                `}
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    // =====================================
    // CART LOGIC & UI
    // =====================================
    function getCartStats() {
      let count = 0;
      let total = 0;
      const items = [];
      Object.entries(cart).forEach(([id, qty]) => {
        const found = menuData.find(m => m.id === id);
        if (found && qty > 0) {
          count += qty;
          total += found.price * qty;
          items.push({ ...found, qty });
        }
      });
      return { count, total, items };
    }

    function updateQty(id, delta) {
      cart[id] = (cart[id] || 0) + delta;
      if (cart[id] <= 0) delete cart[id];
      renderMenu();
      updateCartUI();
    }

    function changeSplit(delta) {
      splitPeople = Math.max(2, Math.min(10, splitPeople + delta));
      document.getElementById('split-people').textContent = splitPeople;
      updateCartUI();
    }

    function updateCartUI() {
      const { count, total, items } = getCartStats();
      const bar = document.getElementById('floating-cart-bar');

      if (count > 0 && !document.getElementById('menu-view').classList.contains('hidden')) {
        bar.classList.remove('hidden');
      } else {
        bar.classList.add('hidden');
      }

      document.getElementById('bar-count').textContent = count;
      document.getElementById('bar-total').textContent = formatDZD(total);
      document.getElementById('drawer-total').textContent = formatDZD(total);

      // Drawer Items List
      const list = document.getElementById('drawer-items-list');
      if (!items.length) {
        list.innerHTML = `<p class="text-center text-xs text-stone-400 py-6">السلة فارغة حاليًا.</p>`;
      } else {
        list.innerHTML = items.map(it => `
          <div class="flex items-center justify-between gap-3 bg-white border border-[#E5DACB] rounded-2xl p-3">
            <div class="flex items-center gap-2.5 min-w-0">
              <span class="text-2xl">${it.emoji}</span>
              <div class="min-w-0">
                <p class="text-xs font-black text-espresso truncate">${it.name}</p>
                <p class="text-[11px] font-bold text-terracotta">${formatDZD(it.price * it.qty)}</p>
              </div>
            </div>
            <div class="flex items-center gap-2 bg-cream border border-[#E0D4C3] rounded-xl px-1.5 py-1 shrink-0">
              <button onclick="updateQty('${it.id}', -1)" class="w-6 h-6 rounded-lg bg-white text-espresso text-xs font-black">-</button>
              <span class="text-xs font-black w-4 text-center">${it.qty}</span>
              <button onclick="updateQty('${it.id}', 1)" class="w-6 h-6 rounded-lg bg-espresso text-cream text-xs font-black">+</button>
            </div>
          </div>
        `).join('');
      }

      // Split Bill
      const isSplit = document.getElementById('split-toggle').checked;
      const controls = document.getElementById('split-controls');
      const result = document.getElementById('split-result');
      if (isSplit) {
        controls.classList.remove('hidden');
        controls.classList.add('flex');
        result.classList.remove('hidden');
        result.classList.add('flex');
        document.getElementById('split-amount').textContent = formatDZD(Math.ceil(total / splitPeople));
      } else {
        controls.classList.add('hidden');
        controls.classList.remove('flex');
        result.classList.add('hidden');
        result.classList.remove('flex');
      }

      updateStoryCard();
    }

    function openCartDrawer() {
      document.getElementById('cart-drawer-overlay').classList.remove('hidden');
      document.getElementById('cart-drawer-overlay').classList.add('flex');
      updateCartUI();
    }
    function closeCartDrawer() {
      document.getElementById('cart-drawer-overlay').classList.add('hidden');
      document.getElementById('cart-drawer-overlay').classList.remove('flex');
    }

    // =====================================
    // ORDER CONFIRMATION & LIVE TRACKING
    // =====================================
    function confirmOrder() {
      const { count, total } = getCartStats();
      if (!count) {
        showToast('أضف صنفًا واحدًا على الأقل أولاً', 'warn');
        return;
      }

      lastOrderTotal = total;
      closeCartDrawer();
      cart = {};
      document.getElementById('kitchen-note').value = '';
      renderMenu();
      updateCartUI();

      // Switch to Tracking View
      document.getElementById('menu-view').classList.add('hidden');
      document.getElementById('floating-cart-bar').classList.add('hidden');
      document.getElementById('tracking-view').classList.remove('hidden');
      window.scrollTo({ top: 0, behavior: 'smooth' });

      // Reset Steps
      const dot2 = document.getElementById('step-2-dot');
      const dot3 = document.getElementById('step-3-dot');
      document.getElementById('tracking-icon').textContent = '🔥';
      document.getElementById('tracking-title').textContent = 'تم استلام طلبك بنجاح!';
      document.getElementById('tracking-subtitle').textContent = 'بدأ الشيف بتحضير عجينتك الطازجة أمام فرن الحطب.';
      dot2.className = 'w-8 h-8 rounded-full bg-amber-100 text-terracotta border-2 border-terracotta flex items-center justify-center text-xs font-bold shrink-0';
      dot2.innerHTML = '<i class="fa-solid fa-fire-burner"></i>';
      dot3.className = 'w-8 h-8 rounded-full bg-stone-100 text-stone-400 flex items-center justify-center text-xs font-bold shrink-0';
      dot3.innerHTML = '<i class="fa-solid fa-utensils"></i>';

      showToast('تم إرسال طلب طاولة 04 إلى فرن الحطب!', 'success');

      // Animated status progression demo
      if (trackingTimer) clearTimeout(trackingTimer);
      trackingTimer = setTimeout(() => {
        document.getElementById('tracking-title').textContent = 'طلبك قيد التحضير في الفرن!';
        document.getElementById('tracking-subtitle').textContent = 'رائحة البيتزا الطازجة على الحطب في طريقها إليك.';
        dot2.className = 'w-8 h-8 rounded-full bg-emerald-500 text-white flex items-center justify-center text-xs font-bold shrink-0 shadow-sm';
        dot2.innerHTML = '<i class="fa-solid fa-check"></i>';
        dot3.className = 'w-8 h-8 rounded-full bg-amber-100 text-terracotta border-2 border-terracotta flex items-center justify-center text-xs font-bold shrink-0';

        trackingTimer = setTimeout(() => {
          document.getElementById('tracking-icon').textContent = '🍕';
          document.getElementById('tracking-title').textContent = 'طلبك جاهز للتقديم! بصحتك';
          document.getElementById('tracking-subtitle').textContent = 'النادل في طريقه إلى طاولة 04 الآن.';
          dot3.className = 'w-8 h-8 rounded-full bg-emerald-500 text-white flex items-center justify-center text-xs font-bold shrink-0 shadow-sm';
          dot3.innerHTML = '<i class="fa-solid fa-check"></i>';
          showToast('طلبك جاهز للتقديم على طاولة 04!', 'success');
        }, 4500);
      }, 3500);
    }

    function backToMenu() {
      document.getElementById('tracking-view').classList.add('hidden');
      document.getElementById('menu-view').classList.remove('hidden');
      updateCartUI();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // =====================================
    // GIFT A ROUND MODAL
    // =====================================
    function openGiftModal() {
      document.getElementById('gift-modal').classList.remove('hidden');
      document.getElementById('gift-modal').classList.add('flex');
    }
    function closeGiftModal() {
      document.getElementById('gift-modal').classList.add('hidden');
      document.getElementById('gift-modal').classList.remove('flex');
    }
    function sendGift() {
      const tableNum = document.getElementById('gift-table').value;
      const item = document.getElementById('gift-item').value.split('—')[0].trim();
      document.getElementById('gift-msg').value = '';
      closeGiftModal();
      showToast(`تم إرسال «${item}» كهدية إلى طاولة ${tableNum} 🎁`, 'success');
    }

    // =====================================
    // STORY CARD MODAL
    // =====================================
    function openStoryModal() {
      updateStoryCard();
      document.getElementById('story-modal').classList.remove('hidden');
      document.getElementById('story-modal').classList.add('flex');
    }
    function closeStoryModal() {
      document.getElementById('story-modal').classList.add('hidden');
      document.getElementById('story-modal').classList.remove('flex');
    }
    function updateStoryCard() {
      const { items, total } = getCartStats();
      const titleEl = document.getElementById('story-vibe-title');
      const priceEl = document.getElementById('story-price-tag');
      const showTotal = document.getElementById('story-show-total').checked;

      if (items.length > 0) {
        const names = items.slice(0, 2).map(i => i.name).join(' + ');
        titleEl.textContent = names;
      } else {
        titleEl.textContent = 'بيتزا مرقاز بالحطب + سيليكتو';
      }

      const displayTotal = total > 0 ? total : (lastOrderTotal > 0 ? lastOrderTotal : 970);
      if (showTotal) {
        priceEl.classList.remove('hidden');
        priceEl.textContent = `المجموع: ${formatDZD(displayTotal)}`;
      } else {
        priceEl.classList.add('hidden');
      }
    }
    function saveStoryCard() {
      showToast('تم تجهيز بطاقة الستوري للمشاركة بنجاح!', 'success');
      closeStoryModal();
    }

    // =====================================
    // CALL WAITER
    // =====================================
    function callWaiter() {
      showToast('تم استدعاء النادل لطاولة 04 — قادم إليك حالا!', 'dark');
    }

    // Init
    window.addEventListener('DOMContentLoaded', () => {
      renderMenu();
      updateCartUI();
    });
  </script>
</body>
</html>