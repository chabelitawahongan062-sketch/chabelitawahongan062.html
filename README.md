<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Chabelita Swita Wahongan — Personal Profile</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Playfair Display & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            serif: ['"Playfair Display"', 'serif'],
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
          },
          colors: {
            cream: {
              50: '#FFFDFB',
              100: '#FDF6F2',
              200: '#F9EAE3',
              300: '#F2D5C8',
            },
            rosewarm: {
              400: '#E28C8C',
              500: '#D16D6A',
              600: '#B85451',
              700: '#8E3B39',
            },
            cocoa: {
              700: '#5C433B',
              800: '#422E28',
              900: '#2D1E1A',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Custom subtle animations and glassmorphism */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-8px); }
    }
    .animate-float {
      animation: floatSlow 5s ease-in-out infinite;
    }
    .glass-card {
      background: rgba(255, 253, 251, 0.78);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
    }
    .editable-highlight {
      outline: 2px dashed #D16D6A;
      outline-offset: 4px;
      border-radius: 0.5rem;
      background-color: rgba(249, 234, 227, 0.45);
      transition: all 0.2s ease;
    }
  </style>
</head>
<body class="bg-cream-100 text-cocoa-900 font-sans antialiased selection:bg-rosewarm-400 selection:text-white relative overflow-x-hidden">

  <!-- Decorative Warm Ambient Blobs -->
  <div class="fixed top-[-10%] left-[-10%] w-96 h-96 bg-rosewarm-400/20 rounded-full blur-3xl pointer-events-none -z-10"></div>
  <div class="fixed bottom-[10%] right-[-5%] w-[28rem] h-[28rem] bg-amber-300/20 rounded-full blur-3xl pointer-events-none -z-10"></div>

  <!-- Toast Notification (Replacement for alert) -->
  <div id="toast" class="fixed bottom-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-all duration-300 transform translate-y-4">
    <div class="bg-cocoa-900 text-cream-50 px-5 py-3 rounded-full shadow-xl flex items-center gap-2.5 text-sm font-medium border border-rosewarm-400/30">
      <i data-lucide="sparkles" class="w-4 h-4 text-rosewarm-400"></i>
      <span id="toast-message">Pesan tersimpan!</span>
    </div>
  </div>

  <!-- Navigation Bar -->
  <header class="sticky top-0 z-40 glass-card border-b border-cream-300/60">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
      <a href="#beranda" class="font-serif text-xl sm:text-2xl font-bold tracking-tight text-cocoa-900 flex items-center gap-2">
        <span class="w-2.5 h-2.5 rounded-full bg-rosewarm-500 inline-block"></span>
        <span>Chabelita<span class="text-rosewarm-500">.</span></span>
      </a>

      <!-- Desktop Menu -->
      <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-cocoa-700">
        <a href="#beranda" class="hover:text-rosewarm-600 transition-colors">Beranda</a>
        <a href="#tentang" class="hover:text-rosewarm-600 transition-colors">Tentang Saya</a>
        <a href="#minat" class="hover:text-rosewarm-600 transition-colors">Minat & Hobi</a>
        <a href="#galeri" class="hover:text-rosewarm-600 transition-colors">Momen</a>
        <a href="#kontak" class="px-4 py-2 rounded-full bg-rosewarm-500 text-white hover:bg-rosewarm-600 transition-all shadow-sm">Sapa Saya</a>
      </nav>

      <!-- Mobile Menu Button -->
      <button id="mobile-menu-btn" aria-label="Buka Menu" class="md:hidden p-2.5 rounded-xl bg-cream-200/80 text-cocoa-800 hover:bg-cream-300 transition-colors">
        <i data-lucide="menu" class="w-5 h-5"></i>
      </button>
    </div>

    <!-- Mobile Dropdown Navigation -->
    <div id="mobile-menu" class="hidden md:hidden bg-cream-50 border-b border-cream-300 px-4 pt-2 pb-5 space-y-2 shadow-lg">
      <a href="#beranda" class="mobile-link block px-4 py-2.5 rounded-xl text-cocoa-800 font-medium hover:bg-cream-200">Beranda</a>
      <a href="#tentang" class="mobile-link block px-4 py-2.5 rounded-xl text-cocoa-800 font-medium hover:bg-cream-200">Tentang Saya</a>
      <a href="#minat" class="mobile-link block px-4 py-2.5 rounded-xl text-cocoa-800 font-medium hover:bg-cream-200">Minat & Hobi</a>
      <a href="#galeri" class="mobile-link block px-4 py-2.5 rounded-xl text-cocoa-800 font-medium hover:bg-cream-200">Momen</a>
      <a href="#kontak" class="mobile-link block px-4 py-2.5 rounded-xl bg-rosewarm-500 text-white font-medium text-center mt-2">Sapa Saya</a>
    </div>
  </header>

  <!-- Main Content -->
  <main>
    <!-- 1. HERO / BERANDA SECTION (Foto Utama di Halaman Depan) -->
    <section id="beranda" class="pt-10 pb-16 sm:pt-16 sm:pb-24 px-4 sm:px-6 lg:px-8 max-w-6xl mx-auto">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
        
        <!-- Left/Top: Framed Portrait Photo (Halaman Depan) -->
        <div class="lg:col-span-5 order-1 lg:order-2 flex justify-center">
          <div class="relative w-full max-w-[330px] sm:max-w-[370px] animate-float">
            <!-- Decorative Offset Frame -->
            <div class="absolute -inset-3 bg-gradient-to-tr from-rosewarm-400/40 via-amber-200/50 to-cream-300 rounded-[2rem] rotate-3"></div>
            <div class="relative bg-cream-50 p-3 rounded-[2rem] shadow-2xl border border-cream-200">
              <div class="relative aspect-[3/4] w-full overflow-hidden rounded-[1.5rem] bg-cream-200">
                <img
                  id="hero-photo"
                  src="IMG-20261201-WA0000(1).jpg"
                  onerror="this.onerror=null; this.src='https://placehold.co/600x800/F2D5C8/5C433B?text=Chabelita+Swita+Wahongan';"
                  alt="Foto Profil Chabelita Swita Wahongan"
                  class="w-full h-full object-cover object-center transition-transform duration-700 hover:scale-105"
                />
                <!-- Subtle Warm Golden Overlay -->
                <div class="absolute inset-0 bg-gradient-to-t from-cocoa-900/35 via-transparent to-transparent pointer-events-none"></div>
                <div class="absolute bottom-3 left-3 right-3 glass-card px-4 py-2.5 rounded-2xl border border-white/50 flex items-center justify-between">
                  <div>
                    <p class="text-[11px] uppercase tracking-wider text-rosewarm-600 font-semibold">Halo, Selamat Datang</p>
                    <p class="text-xs font-medium text-cocoa-900">Noongan, Sulawesi Utara</p>
                  </div>
                  <span class="w-8 h-8 rounded-full bg-rosewarm-500/15 text-rosewarm-600 flex items-center justify-center">
                    <i data-lucide="sun" class="w-4 h-4"></i>
                  </span>
                </div>
              </div>
            </div>

            <!-- Floating Sparkle Badge -->
            <div class="hidden sm:flex absolute -left-6 top-10 glass-card px-4 py-2.5 rounded-2xl shadow-lg border border-cream-300 items-center gap-2.5">
              <span class="w-8 h-8 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center">
                <i data-lucide="sparkles" class="w-4 h-4"></i>
              </span>
              <div>
                <p class="text-xs font-bold text-cocoa-900">29 Nov 2007</p>
                <p class="text-[11px] text-cocoa-700">Sagittarius ✨</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Right/Bottom: Greeting, Name & Birth Info -->
        <div class="lg:col-span-7 order-2 lg:order-1 text-center lg:text-left space-y-6">
          <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-cream-200/90 border border-cream-300 text-rosewarm-700 text-xs sm:text-sm font-semibold">
            <i data-lucide="map-pin" class="w-4 h-4 text-rosewarm-500"></i>
            <span data-editable="birth-badge">Noongan, 29 November 2007</span>
          </div>

          <div class="space-y-3">
            <p class="text-sm sm:text-base uppercase tracking-[0.2em] text-rosewarm-600 font-semibold">
              Personal Profile
            </p>
            <h1 data-editable="hero-name" class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold text-cocoa-900 leading-[1.15]">
              Chabelita Swita <span class="italic font-medium text-rosewarm-600">Wahongan</span>
            </h1>
          </div>

          <p data-editable="hero-tagline" class="text-base sm:text-lg text-cocoa-700 max-w-xl mx-auto lg:mx-0 leading-relaxed">
            Selamat datang di ruang pribadi saya. Seseorang yang mencintai kehangatan senja, cerita-cerita sederhana, dan langkah kecil menuju impian besar dari Noongan.
          </p>

          <!-- Action Buttons -->
          <div class="flex flex-wrap items-center justify-center lg:justify-start gap-3.5 pt-2">
            <a href="#tentang" class="px-6 py-3.5 rounded-full bg-rosewarm-500 hover:bg-rosewarm-600 text-white font-semibold text-sm sm:text-base shadow-lg shadow-rosewarm-500/25 transition-all flex items-center gap-2">
              <span>Kenali Saya Lebih Dekat</span>
              <i data-lucide="arrow-down-right" class="w-4 h-4"></i>
            </a>
            <button id="wave-btn" type="button" class="px-6 py-3.5 rounded-full bg-cream-50 hover:bg-cream-200 text-cocoa-900 border border-cream-300 font-semibold text-sm sm:text-base transition-all flex items-center gap-2">
              <span>Kirim Sapaan</span>
              <span class="text-lg">👋</span>
            </button>
          </div>

          <!-- Quick Highlights -->
          <div class="grid grid-cols-3 gap-3 sm:gap-6 pt-6 border-t border-cream-300/80 max-w-lg mx-auto lg:mx-0">
            <div>
              <p class="text-xs text-cocoa-700">Tempat Lahir</p>
              <p class="font-serif font-bold text-base sm:text-lg text-cocoa-900">Noongan</p>
            </div>
            <div>
              <p class="text-xs text-cocoa-700">Tanggal Lahir</p>
              <p class="font-serif font-bold text-base sm:text-lg text-cocoa-900">29 Nov 2007</p>
            </div>
            <div>
              <p class="text-xs text-cocoa-700">Domisili</p>
              <p class="font-serif font-bold text-base sm:text-lg text-cocoa-900">Sulawesi Utara</p>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- 2. TENTANG SAYA & BIODATA SECTION -->
    <section id="tentang" class="py-16 sm:py-24 px-4 sm:px-6 lg:px-8 max-w-6xl mx-auto">
      <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
        <span class="text-xs font-bold uppercase tracking-widest text-rosewarm-600">Tentang Saya</span>
        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-cocoa-900">Cerita Singkat & Biodata</h2>
        <p class="text-sm sm:text-base text-cocoa-700">Mengenal lebih dekat latar belakang, kepribadian, dan hal-hal yang membuat hari-hari saya bermakna.</p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
        <!-- Personal Story Card -->
        <div class="lg:col-span-7 glass-card rounded-3xl p-6 sm:p-9 border border-cream-300 shadow-sm flex flex-col justify-between">
          <div class="space-y-5">
            <div class="w-12 h-12 rounded-2xl bg-rosewarm-500/15 text-rosewarm-600 flex items-center justify-center">
              <i data-lucide="heart" class="w-6 h-6"></i>
            </div>
            <h3 class="font-serif text-2xl font-bold text-cocoa-900">Halo! Saya Chabelita 🌸</h3>
            <p data-editable="about-p1" class="text-cocoa-700 leading-relaxed text-sm sm:text-base">
              Saya <strong>Chabelita Swita Wahongan</strong>, lahir di <strong>Noongan pada tanggal 29 November 2007</strong>. Tumbuh di lingkungan yang sejuk dan penuh kehangatan di tanah Minahasa mengajarkan saya untuk selalu menghargai kebersamaan, ketulusan, dan keindahan hal-hal sederhana di sekitar.
            </p>
            <p data-editable="about-p2" class="text-cocoa-700 leading-relaxed text-sm sm:text-base">
              Saya pribadi yang ramah, senang belajar hal-hal baru, dan suka mengabadikan momen-momen hangat—terutama saat cahaya matahari sore (*golden hour*) mulai turun. Website ini saya buat sebagai tempat kecil untuk berbagi cerita, minat, serta terhubung dengan teman-teman baru.
            </p>
          </div>

          <div class="mt-8 pt-6 border-t border-cream-200 flex flex-wrap items-center justify-between gap-4">
            <p data-editable="quote" class="font-serif italic text-rosewarm-700 text-sm sm:text-base">
              “Bersinar dengan cara yang lembut, tumbuh dengan hati yang hangat.”
            </p>
          </div>
        </div>

        <!-- Structured Biodata Card -->
        <div class="lg:col-span-5 bg-cream-50 rounded-3xl p-6 sm:p-9 border border-cream-300 shadow-sm flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-6">
              <h3 class="font-serif text-2xl font-bold text-cocoa-900">Biodata Diri</h3>
              <span class="px-3 py-1 rounded-full bg-cream-200 text-rosewarm-700 text-xs font-semibold">Profil Resmi</span>
            </div>

            <ul class="space-y-4">
              <li class="p-3.5 rounded-2xl bg-cream-100/80 border border-cream-200 flex items-start gap-3.5">
                <div class="w-9 h-9 rounded-xl bg-white text-rosewarm-500 flex items-center justify-center shrink-0 shadow-xs">
                  <i data-lucide="user" class="w-4 h-4"></i>
                </div>
                <div>
                  <p class="text-xs text-cocoa-700">Nama Lengkap</p>
                  <p data-editable="bio-name" class="font-semibold text-cocoa-900 text-sm sm:text-base">Chabelita Swita Wahongan</p>
                </div>
              </li>

              <li class="p-3.5 rounded-2xl bg-cream-100/80 border border-cream-200 flex items-start gap-3.5">
                <div class="w-9 h-9 rounded-xl bg-white text-rosewarm-500 flex items-center justify-center shrink-0 shadow-xs">
                  <i data-lucide="map-pin" class="w-4 h-4"></i>
                </div>
                <div>
                  <p class="text-xs text-cocoa-700">Tempat Lahir</p>
                  <p data-editable="bio-place" class="font-semibold text-cocoa-900 text-sm sm:text-base">Noongan</p>
                </div>
              </li>

              <li class="p-3.5 rounded-2xl bg-cream-100/80 border border-cream-200 flex items-start gap-3.5">
                <div class="w-9 h-9 rounded-xl bg-white text-rosewarm-500 flex items-center justify-center shrink-0 shadow-xs">
                  <i data-lucide="calendar" class="w-4 h-4"></i>
                </div>
                <div>
                  <p class="text-xs text-cocoa-700">Tanggal Lahir</p>
                  <p data-editable="bio-date" class="font-semibold text-cocoa-900 text-sm sm:text-base">29 November 2007</p>
                </div>
              </li>

              <li class="p-3.5 rounded-2xl bg-cream-100/80 border border-cream-200 flex items-start gap-3.5">
                <div class="w-9 h-9 rounded-xl bg-white text-rosewarm-500 flex items-center justify-center shrink-0 shadow-xs">
                  <i data-lucide="compass" class="w-4 h-4"></i>
                </div>
                <div>
                  <p class="text-xs text-cocoa-700">Asal Daerah</p>
                  <p data-editable="bio-origin" class="font-semibold text-cocoa-900 text-sm sm:text-base">Noongan, Minahasa, Sulawesi Utara</p>
                </div>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. MINAT & HOBI SECTION -->
    <section id="minat" class="py-16 sm:py-24 px-4 sm:px-6 lg:px-8 max-w-6xl mx-auto">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between mb-12 gap-4">
        <div class="space-y-2">
          <span class="text-xs font-bold uppercase tracking-widest text-rosewarm-600">Hal yang Saya Sukai</span>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-cocoa-900">Minat & Hobi</h2>
        </div>
        <p class="text-sm text-cocoa-700 max-w-md">Beberapa aktivitas favorit yang selalu berhasil membuat suasana hati terasa lebih baik.</p>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <!-- Hobby Card 1 -->
        <div class="group bg-cream-50 rounded-3xl p-6 border border-cream-300 hover:border-rosewarm-400 hover:-translate-y-1 transition-all duration-300 shadow-xs">
          <div class="w-12 h-12 rounded-2xl bg-amber-100 text-amber-600 flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
            <i data-lucide="camera" class="w-6 h-6"></i>
          </div>
          <h3 data-editable="hobby-1-title" class="font-serif text-xl font-bold text-cocoa-900 mb-2">Fotografi & Golden Hour</h3>
          <p data-editable="hobby-1-desc" class="text-sm text-cocoa-700 leading-relaxed">
            Mengabadikan momen candid dengan pencahayaan matahari sore yang hangat dan estetik.
          </p>
        </div>

        <!-- Hobby Card 2 -->
        <div class="group bg-cream-50 rounded-3xl p-6 border border-cream-300 hover:border-rosewarm-400 hover:-translate-y-1 transition-all duration-300 shadow-xs">
          <div class="w-12 h-12 rounded-2xl bg-rosewarm-400/20 text-rosewarm-600 flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
            <i data-lucide="music" class="w-6 h-6"></i>
          </div>
          <h3 data-editable="hobby-2-title" class="font-serif text-xl font-bold text-cocoa-900 mb-2">Mendengarkan Musik</h3>
          <p data-editable="hobby-2-desc" class="text-sm text-cocoa-700 leading-relaxed">
            Menemani waktu santai dan perjalanan dengan playlist lagu akustik maupun pop favorit.
          </p>
        </div>

        <!-- Hobby Card 3 -->
        <div class="group bg-cream-50 rounded-3xl p-6 border border-cream-300 hover:border-rosewarm-400 hover:-translate-y-1 transition-all duration-300 shadow-xs">
          <div class="w-12 h-12 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
            <i data-lucide="trees" class="w-6 h-6"></i>
          </div>
          <h3 data-editable="hobby-3-title" class="font-serif text-xl font-bold text-cocoa-900 mb-2">Eksplorasi Alam</h3>
          <p data-editable="hobby-3-desc" class="text-sm text-cocoa-700 leading-relaxed">
            Menikmati udara segar dataran tinggi Minahasa dan tempat-tempat baru yang menenangkan.
          </p>
        </div>

        <!-- Hobby Card 4 -->
        <div class="group bg-cream-50 rounded-3xl p-6 border border-cream-300 hover:border-rosewarm-400 hover:-translate-y-1 transition-all duration-300 shadow-xs">
          <div class="w-12 h-12 rounded-2xl bg-purple-100 text-purple-600 flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
            <i data-lucide="sparkles" class="w-6 h-6"></i>
          </div>
          <h3 data-editable="hobby-4-title" class="font-serif text-xl font-bold text-cocoa-900 mb-2">Gaya & Kreativitas</h3>
          <p data-editable="hobby-4-desc" class="text-sm text-cocoa-700 leading-relaxed">
            Mengekspresikan diri lewat padu padan warna lembut, jurnal harian, dan hal-hal kreatif.
          </p>
        </div>
      </div>
    </section>

    <!-- 4. GALERI & MOMEN SECTION -->
    <section id="galeri" class="py-16 sm:py-24 px-4 sm:px-6 lg:px-8 max-w-6xl mx-auto">
      <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
        <span class="text-xs font-bold uppercase tracking-widest text-rosewarm-600">Galeri</span>
        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-cocoa-900">Potret & Momen</h2>
        <p class="text-sm sm:text-base text-cocoa-700">Bingkai kecil dari cerita dan suasana hari-hari saya.</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-center">
        <!-- Polaroid 1 (Main Uploaded Photo) -->
        <div class="bg-white p-4 pb-6 rounded-3xl shadow-md border border-cream-200 -rotate-1 hover:rotate-0 transition-transform duration-300">
          <div class="aspect-[4/5] rounded-2xl overflow-hidden bg-cream-200 mb-4">
            <img
              src="IMG-20261201-WA0000(1).jpg"
              onerror="this.onerror=null; this.src='https://placehold.co/500x625/F2D5C8/5C433B?text=Golden+Hour';"
              alt="Potret Chabelita saat Golden Hour"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="px-2 flex items-center justify-between">
            <div>
              <p data-editable="moment-1-title" class="font-serif font-bold text-cocoa-900">Sore di Noongan</p>
              <p data-editable="moment-1-sub" class="text-xs text-cocoa-700">Cahaya senja yang hangat ✨</p>
            </div>
            <i data-lucide="heart" class="w-4 h-4 text-rosewarm-500 fill-rosewarm-500"></i>
          </div>
        </div>

        <!-- Polaroid 2 (Aesthetic Quote / Story Card) -->
        <div class="bg-gradient-to-br from-rosewarm-500 to-rosewarm-700 text-cream-50 p-8 rounded-3xl shadow-lg flex flex-col justify-between min-h-[340px]">
          <div class="w-10 h-10 rounded-full bg-white/15 flex items-center justify-center">
            <i data-lucide="quote" class="w-5 h-5 text-cream-100"></i>
          </div>
          <div class="my-6 space-y-3">
            <p data-editable="moment-quote" class="font-serif text-2xl leading-snug italic">
              “Setiap hari punya cahayanya sendiri—tinggal bagaimana kita memilih untuk menikmatinya.”
            </p>
            <p class="text-xs uppercase tracking-widest text-cream-200">— Chabelita S. Wahongan</p>
          </div>
          <div class="pt-4 border-t border-white/15 flex items-center justify-between text-xs text-cream-200">
            <span>29 November 2007</span>
            <span>Noongan, Sulut</span>
          </div>
        </div>

        <!-- Polaroid 3 (Moodboard Card) -->
        <div class="bg-white p-4 pb-6 rounded-3xl shadow-md border border-cream-200 rotate-1 hover:rotate-0 transition-transform duration-300">
          <div class="aspect-[4/5] rounded-2xl overflow-hidden bg-gradient-to-tr from-cream-200 via-rosewarm-400/25 to-amber-100 p-6 flex flex-col justify-between mb-4">
            <div class="flex justify-between items-center">
              <span class="px-3 py-1 rounded-full bg-white/80 text-cocoa-800 text-xs font-semibold">Vibes</span>
              <span class="text-xl">🌷</span>
            </div>
            <div class="space-y-2">
              <p class="font-serif text-2xl font-bold text-cocoa-900">Warm & Grateful</p>
              <p class="text-xs text-cocoa-700 leading-relaxed">
                Menyukai nuansa pastel hangat, obrolan ringan bersama orang terdekat, dan selalu bersyukur setiap hari.
              </p>
            </div>
            <div class="flex gap-2">
              <span class="w-6 h-6 rounded-full bg-[#D16D6A] border-2 border-white shadow-xs" title="Soft Rose"></span>
              <span class="w-6 h-6 rounded-full bg-[#F2D5C8] border-2 border-white shadow-xs" title="Warm Blush"></span>
              <span class="w-6 h-6 rounded-full bg-[#E5B887] border-2 border-white shadow-xs" title="Golden Hour"></span>
            </div>
          </div>
          <div class="px-2 flex items-center justify-between">
            <div>
              <p data-editable="moment-3-title" class="font-serif font-bold text-cocoa-900">Palet Favorit</p>
              <p data-editable="moment-3-sub" class="text-xs text-cocoa-700">Golden Hour & Soft Pink</p>
            </div>
            <i data-lucide="sparkles" class="w-4 h-4 text-amber-500"></i>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. KONTAK & BUKU TAMU SECTION -->
    <section id="kontak" class="py-16 sm:py-24 px-4 sm:px-6 lg:px-8 max-w-6xl mx-auto">
      <div class="glass-card rounded-[2rem] p-6 sm:p-10 lg:p-12 border border-cream-300 shadow-sm">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-start">
          
          <!-- Contact Info & Socials -->
          <div class="lg:col-span-5 space-y-6">
            <div class="space-y-2">
              <span class="text-xs font-bold uppercase tracking-widest text-rosewarm-600">Terhubung</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-cocoa-900">Mari Berteman!</h2>
              <p class="text-sm sm:text-base text-cocoa-700 leading-relaxed">
                Ingin menyapa atau bertukar cerita? Jangan ragu untuk meninggalkan pesan singkat atau terhubung lewat media sosial saya.
              </p>
            </div>

            <div class="space-y-3">
              <div class="p-4 rounded-2xl bg-cream-50 border border-cream-200 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-rosewarm-500/15 text-rosewarm-600 flex items-center justify-center">
                    <i data-lucide="instagram" class="w-5 h-5"></i>
                  </div>
                  <div>
                    <p class="text-xs text-cocoa-700">Instagram</p>
                    <p data-editable="social-ig" class="font-semibold text-sm text-cocoa-900">@chabelita.wahongan</p>
                  </div>
                </div>
                <button type="button" onclick="copyText('social-ig')" class="p-2.5 rounded-xl bg-cream-200/70 hover:bg-cream-300 text-cocoa-800 transition-colors" title="Salin Username">
                  <i data-lucide="copy" class="w-4 h-4"></i>
                </button>
              </div>

              <div class="p-4 rounded-2xl bg-cream-50 border border-cream-200 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-rosewarm-500/15 text-rosewarm-600 flex items-center justify-center">
                    <i data-lucide="music-2" class="w-5 h-5"></i>
                  </div>
                  <div>
                    <p class="text-xs text-cocoa-700">TikTok</p>
                    <p data-editable="social-tiktok" class="font-semibold text-sm text-cocoa-900">@chabelitaswita</p>
                  </div>
                </div>
                <button type="button" onclick="copyText('social-tiktok')" class="p-2.5 rounded-xl bg-cream-200/70 hover:bg-cream-300 text-cocoa-800 transition-colors" title="Salin Username">
                  <i data-lucide="copy" class="w-4 h-4"></i>
                </button>
              </div>

              <div class="p-4 rounded-2xl bg-cream-50 border border-cream-200 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-rosewarm-500/15 text-rosewarm-600 flex items-center justify-center">
                    <i data-lucide="map-pin" class="w-5 h-5"></i>
                  </div>
                  <div>
                    <p class="text-xs text-cocoa-700">Lokasi</p>
                    <p class="font-semibold text-sm text-cocoa-900">Noongan, Sulawesi Utara</p>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Interactive Message / Guestbook -->
          <div class="lg:col-span-7 bg-cream-50 rounded-3xl p-6 sm:p-8 border border-cream-200">
            <h3 class="font-serif text-xl font-bold text-cocoa-900 mb-4">Kirim Pesan untuk Chabelita</h3>
            <form id="guestbook-form" class="space-y-4">
              <div>
                <label for="sender-name" class="block text-xs font-semibold text-cocoa-800 mb-1.5">Nama Kamu</label>
                <input
                  type="text"
                  id="sender-name"
                  required
                  placeholder="Tulis nama kamu di sini..."
                  class="w-full px-4 py-3 rounded-2xl bg-white border border-cream-300 text-sm text-cocoa-900 focus:outline-none focus:border-rosewarm-500 transition-colors"
                />
              </div>
              <div>
                <label for="sender-message" class="block text-xs font-semibold text-cocoa-800 mb-1.5">Pesan / Sapaan</label>
                <textarea
                  id="sender-message"
                  rows="3"
                  required
                  placeholder="Tulis sapaan hangat atau pesan singkat..."
                  class="w-full px-4 py-3 rounded-2xl bg-white border border-cream-300 text-sm text-cocoa-900 focus:outline-none focus:border-rosewarm-500 transition-colors resize-none"
                ></textarea>
              </div>
              <button type="submit" class="w-full sm:w-auto px-6 py-3 rounded-full bg-rosewarm-500 hover:bg-rosewarm-600 text-white font-semibold text-sm shadow-md transition-all flex items-center justify-center gap-2">
                <span>Kirim Sapaan</span>
                <i data-lucide="send" class="w-4 h-4"></i>
              </button>
            </form>

            <!-- Recent Messages List -->
            <div class="mt-6 pt-5 border-t border-cream-200">
              <p class="text-xs font-semibold text-cocoa-700 mb-3">Catatan Sapaan Terbaru:</p>
              <div id="messages-list" class="space-y-2.5 max-h-44 overflow-y-auto pr-1">
                <div class="p-3 rounded-2xl bg-cream-100/90 border border-cream-200 text-xs">
                  <div class="flex justify-between font-semibold text-cocoa-900 mb-1">
                    <span>Sahabat dari Manado</span>
                    <span class="text-rosewarm-600">✨</span>
                  </div>
                  <p class="text-cocoa-700">Halo Chabelita! Sukses selalu ya, website profilnya cantik banget!</p>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="border-t border-cream-300/80 py-8 px-4 text-center text-xs sm:text-sm text-cocoa-700">
    <p class="font-serif text-base font-semibold text-cocoa-900 mb-1">Chabelita Swita Wahongan</p>
    <p>Lahir di Noongan, 29 November 2007 • Dibuat dengan penuh kehangatan 🌸</p>
  </footer>

  <!-- Floating Edit Profile Toggle Button (So Chabelita can easily customize texts directly) -->
  <button
    id="edit-mode-btn"
    type="button"
    class="fixed bottom-5 right-5 z-50 px-4 py-3 rounded-full bg-cocoa-900 hover:bg-cocoa-800 text-cream-50 text-xs sm:text-sm font-semibold shadow-xl flex items-center gap-2 border border-rosewarm-400/40 transition-all"
    title="Klik untuk mengedit teks profil secara langsung"
  >
    <i data-lucide="edit-3" class="w-4 h-4 text-rosewarm-400"></i>
    <span id="edit-mode-label">Edit Profil</span>
  </button>

  <script>
    // Initialize Lucide Icons
    lucide.createIcons();

    // Helper: Show Toast Notification
    function showToast(message) {
      const toast = document.getElementById('toast');
      const toastMsg = document.getElementById('toast-message');
      toastMsg.textContent = message;
      toast.classList.remove('opacity-0', 'translate-y-4');
      toast.classList.add('opacity-100', 'translate-y-0');

      clearTimeout(window.toastTimeout);
      window.toastTimeout = setTimeout(() => {
        toast.classList.remove('opacity-100', 'translate-y-0');
        toast.classList.add('opacity-0', 'translate-y-4');
      }, 3000);
    }

    // Mobile Menu Toggle
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });

    document.querySelectorAll('.mobile-link').forEach(link => {
      link.addEventListener('click', () => {
        mobileMenu.classList.add('hidden');
      });
    });

    // Interactive "Kirim Sapaan" Wave Button in Hero
    const waveBtn = document.getElementById('wave-btn');
    waveBtn.addEventListener('click', () => {
      showToast('Halo kembali! Terima kasih sudah berkunjung ke profil Chabelita 🌸');
    });

    // Copy Username to Clipboard (using document.execCommand fallback for iframe safety)
    function copyText(editableKey) {
      const el = document.querySelector(`[data-editable="${editableKey}"]`);
      if (!el) return;
      const textToCopy = el.textContent.trim();

      const tempInput = document.createElement('textarea');
      tempInput.value = textToCopy;
      document.body.appendChild(tempInput);
      tempInput.select();
      try {
        document.execCommand('copy');
        showToast(`Disalin: ${textToCopy}`);
      } catch (err) {
        showToast('Gagal menyalin teks.');
      }
      document.body.removeChild(tempInput);
    }

    // Guestbook Form Handler
    const guestbookForm = document.getElementById('guestbook-form');
    const messagesList = document.getElementById('messages-list');

    guestbookForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const nameInput = document.getElementById('sender-name');
      const msgInput = document.getElementById('sender-message');

      const name = nameInput.value.trim();
      const message = msgInput.value.trim();

      if (!name || !message) return;

      const item = document.createElement('div');
      item.className = 'p-3 rounded-2xl bg-cream-100/90 border border-cream-200 text-xs transition-all';
      item.innerHTML = `
        <div class="flex justify-between font-semibold text-cocoa-900 mb-1">
          <span>${escapeHTML(name)}</span>
          <span class="text-rosewarm-600">Baru saja</span>
        </div>
        <p class="text-cocoa-700">${escapeHTML(message)}</p>
      `;

      messagesList.prepend(item);
      nameInput.value = '';
      msgInput.value = '';
      showToast(`Terima kasih ${name}, sapaanmu sudah terkirim! 💌`);
    });

    function escapeHTML(str) {
      return str.replace(/[&<>"']/g, (tag) => ({
        '&': '&amp;',
        '<': '&lt;',
        '>': '&gt;',
        '"': '&quot;',
        "'": '&#39;'
      }[tag]));
    }

    // Toggleable Live "Edit Profil" Mode (saved in localStorage)
    let isEditing = false;
    const editBtn = document.getElementById('edit-mode-btn');
    const editLabel = document.getElementById('edit-mode-label');
    const editableElements = document.querySelectorAll('[data-editable]');

    // Load saved edits from localStorage if available
    window.addEventListener('DOMContentLoaded', () => {
      try {
        const savedData = JSON.parse(localStorage.getItem('chabelita_profile_data') || '{}');
        editableElements.forEach(el => {
          const key = el.getAttribute('data-editable');
          if (savedData[key]) {
            el.textContent = savedData[key];
          }
        });
      } catch (e) {
        // Ignore storage errors in restricted environments
      }
    });

    editBtn.addEventListener('click', () => {
      isEditing = !isEditing;

      if (isEditing) {
        editLabel.textContent = 'Simpan Perubahan';
        editBtn.classList.remove('bg-cocoa-900');
        editBtn.classList.add('bg-rosewarm-600');
        editableElements.forEach(el => {
          el.setAttribute('contenteditable', 'true');
          el.classList.add('editable-highlight');
        });
        showToast('Mode Edit aktif! Klik teks mana saja untuk mengubahnya.');
      } else {
        editLabel.textContent = 'Edit Profil';
        editBtn.classList.remove('bg-rosewarm-600');
        editBtn.classList.add('bg-cocoa-900');
        const dataToSave = {};
        editableElements.forEach(el => {
          el.removeAttribute('contenteditable');
          el.classList.remove('editable-highlight');
          const key = el.getAttribute('data-editable');
          dataToSave[key] = el.textContent.trim();
        });
        try {
          localStorage.setItem('chabelita_profile_data', JSON.stringify(dataToSave));
        } catch (e) {}
        showToast('Perubahan profil berhasil disimpan! ✨');
      }
    });
  </script>
</body>
</html>
```
