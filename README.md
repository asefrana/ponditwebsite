
pondit_innovative_software_solutions_for_business_optimization.html
100%
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PONDIT | Innovative Software Solutions for Business Optimization</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            navy: {
              950: '#070D19',
              900: '#0F172A',
              800: '#1E293B',
              700: '#334155',
            },
            brand: {
              50: '#EFF6FF',
              100: '#DBEAFE',
              200: '#BFDBFE',
              500: '#3B82F6',
              600: '#2563EB',
              700: '#1D4ED8',
              800: '#1E40AF',
            }
          }
        }
      }
    };
  </script>
  <style>
    /* Subtle architectural dot grid matching technical diagrams */
    .tech-grid-bg {
      background-image: radial-gradient(#CBD5E1 1px, transparent 1px);
      background-size: 24px 24px;
    }
    .tech-grid-dark {
      background-image: radial-gradient(rgba(148, 163, 184, 0.16) 1px, transparent 1px);
      background-size: 24px 24px;
    }
    /* Custom scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #F8FAFC;
    }
    ::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }
    /* Tab transition */
    .tab-panel {
      animation: fadeSlideUp 0.35s cubic-bezier(0.16, 1, 0.3, 1);
    }
    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
  </style>
</head>
<body class="bg-white text-slate-800 font-sans antialiased selection:bg-brand-600 selection:text-white">

  <!-- ==================== 1. STICKY NAVIGATION BAR ==================== -->
  <header id="navbar" class="sticky top-0 z-50 w-full bg-white/90 backdrop-blur-md border-b border-slate-200/80 transition-shadow duration-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-18 py-3.5">
        <!-- Brand Logo -->
        <a href="#top" class="flex items-center gap-3 group focus:outline-none">
          <div class="w-10 h-10 rounded-xl bg-navy-900 flex items-center justify-center text-white shadow-sm group-hover:bg-brand-600 transition-colors">
            <!-- Geometric Node/Circuit PONDIT Mark -->
            <svg class="w-6 h-6" viewBox="0 0 28 28" fill="none" xmlns="http://www.w3.org/2000/svg">
              <rect x="4" y="4" width="8" height="8" rx="2" stroke="currentColor" stroke-width="2.2"/>
              <rect x="16" y="4" width="8" height="8" rx="2" fill="#3B82F6"/>
              <rect x="4" y="16" width="8" height="8" rx="2" fill="currentColor"/>
              <path d="M16 20H24M20 16V24" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"/>
            </svg>
          </div>
          <div class="flex flex-col">
            <span class="text-xl font-extrabold tracking-tight text-navy-900 leading-none">PONDIT</span>
            <span class="text-[10px] font-semibold uppercase tracking-widest text-slate-500 mt-0.5">Business Optimization</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-brand-600 transition-colors">About</a>
          <a href="#solutions" class="text-sm font-medium text-slate-600 hover:text-brand-600 transition-colors">Solutions</a>
          <a href="#clients" class="text-sm font-medium text-slate-600 hover:text-brand-600 transition-colors">Clients</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-brand-600 transition-colors">Contact</a>
        </nav>

        <!-- Desktop CTA & Mobile Menu Toggle -->
        <div class="flex items-center gap-3">
          <button
            type="button"
            onclick="openDemoModal('General Consultation')"
            class="inline-flex items-center gap-2 px-4 py-2.5 sm:px-5 rounded-xl bg-brand-600 hover:bg-brand-700 active:scale-[0.99] text-white text-sm font-semibold shadow-sm shadow-brand-600/20 transition-all cursor-pointer">
            <span>Request a Demo</span>
            <svg class="w-4 h-4 hidden sm:inline" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
            </svg>
          </button>

          <!-- Mobile Hamburger Button -->
          <button
            id="mobile-menu-btn"
            type="button"
            aria-label="Toggle Menu"
            class="md:hidden p-2.5 rounded-xl border border-slate-200 text-slate-700 hover:bg-slate-50 focus:outline-none">
            <svg id="menu-icon-open" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
            </svg>
            <svg id="menu-icon-close" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div id="mobile-menu" class="hidden md:hidden pb-4 pt-2 border-t border-slate-100 space-y-1">
        <a href="#about" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-sm font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-600">About PONDIT</a>
        <a href="#solutions" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-sm font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-600">Our Solutions</a>
        <a href="#clients" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-sm font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-600">Our Clients</a>
        <a href="#contact" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-sm font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-600">Contact & Commitment</a>
      </div>
    </div>
  </header>

  <!-- ==================== 2. HERO SECTION ==================== -->
  <section id="top" class="relative overflow-hidden bg-gradient-to-b from-slate-50 via-white to-white tech-grid-bg border-b border-slate-200/70">
    <!-- Decorative Soft Blue Glow -->
    <div class="pointer-events-none absolute -top-28 right-0 w-[520px] h-[520px] rounded-full bg-brand-500/10 blur-3xl"></div>
    <div class="pointer-events-none absolute bottom-0 -left-24 w-[420px] h-[420px] rounded-full bg-slate-900/5 blur-3xl"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20 lg:py-24 relative">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-10 items-center">

        <!-- Hero Copy -->
        <div class="lg:col-span-6 space-y-6">
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-brand-50 border border-brand-200 text-brand-700 text-xs font-semibold tracking-wide">
            <span class="w-2 h-2 rounded-full bg-brand-600 animate-pulse"></span>
            Enterprise Digital Transformation
          </div>

          <h1 class="text-3xl sm:text-5xl lg:text-[3.25rem] font-extrabold text-navy-900 tracking-tight leading-[1.12]">
            Innovative Software Solutions for <span class="text-brand-600">Business Optimization</span>
          </h1>

          <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
            PONDIT is a software development company dedicated to providing innovative and efficient solutions for businesses seeking to optimize their operations. We specialize in <strong class="font-semibold text-navy-900">paperless office solutions</strong>, <strong class="font-semibold text-navy-900">production tracking systems</strong>, and <strong class="font-semibold text-navy-900">service monitoring tools</strong>, empowering our clients to enhance productivity, reduce costs, and improve overall performance. Our commitment to cutting-edge technology and client satisfaction drives us to deliver tailored solutions that meet the unique needs of each organization we serve.
          </p>

          <!-- Hero Action Buttons -->
          <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3.5 pt-2">
            <button
              type="button"
              onclick="openDemoModal('Full Platform Demo')"
              class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-navy-900 hover:bg-brand-600 text-white font-semibold text-sm sm:text-base shadow-lg shadow-navy-900/15 transition-all cursor-pointer">
              <span>Request a Demo</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17 8l4 4m0 0l-4 4m4-4H3"/>
              </svg>
            </button>
            <a
              href="#solutions"
              class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white hover:bg-slate-50 text-navy-900 border border-slate-300 font-semibold text-sm sm:text-base transition-colors">
              <span>Explore Solutions</span>
            </a>
          </div>

          <!-- Core Pillars Quick Bar -->
          <div class="pt-4 grid grid-cols-3 gap-3 border-t border-slate-200/80">
            <div>
              <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Pillar 01</p>
              <p class="text-sm font-bold text-navy-900 mt-0.5">Paperless Office</p>
            </div>
            <div>
              <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Pillar 02</p>
              <p class="text-sm font-bold text-navy-900 mt-0.5">Production Tracking</p>
            </div>
            <div>
              <p class="text-xs font-semibold uppercase tracking-wider text-slate-400">Pillar 03</p>
              <p class="text-sm font-bold text-navy-900 mt-0.5">Service Monitoring</p>
            </div>
          </div>
        </div>

        <!-- Hero Interactive Operations Console & Technical Motif -->
        <div class="lg:col-span-6">
          <div class="relative bg-navy-900 rounded-2xl p-5 sm:p-6 shadow-2xl border border-slate-800 text-white">
            <!-- Window Top Bar -->
            <div class="flex items-center justify-between pb-4 mb-5 border-b border-slate-800">
              <div class="flex items-center gap-2">
                <span class="w-3 h-3 rounded-full bg-rose-500/80"></span>
                <span class="w-3 h-3 rounded-full bg-amber-400/80"></span>
                <span class="w-3 h-3 rounded-full bg-emerald-400/80"></span>
                <span class="ml-2 text-xs font-mono text-slate-400">pondit-enterprise-suite.v4</span>
              </div>
              <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-emerald-500/15 text-emerald-300 text-[11px] font-medium">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
                Systems Operational
              </span>
            </div>

            <!-- Interactive Pillar Switcher inside Hero Preview -->
            <div class="grid grid-cols-3 gap-2 mb-5">
              <button type="button" onclick="setHeroPreview('paperless')" id="hero-tab-paperless" class="hero-preview-btn px-3 py-2 rounded-xl text-xs font-semibold bg-brand-600 text-white transition-all text-center cursor-pointer">
                Paperless DMS
              </button>
              <button type="button" onclick="setHeroPreview('production')" id="hero-tab-production" class="hero-preview-btn px-3 py-2 rounded-xl text-xs font-semibold bg-slate-800 text-slate-300 hover:bg-slate-700 transition-all text-center cursor-pointer">
                Production Line
              </button>
              <button type="button" onclick="setHeroPreview('monitoring')" id="hero-tab-monitoring" class="hero-preview-btn px-3 py-2 rounded-xl text-xs font-semibold bg-slate-800 text-slate-300 hover:bg-slate-700 transition-all text-center cursor-pointer">
                Service Uptime
              </button>
            </div>

            <!-- Dynamic Preview Viewport -->
            <div id="hero-preview-content" class="bg-slate-950/80 rounded-xl p-4 sm:p-5 border border-slate-800/90 space-y-4">
              <!-- Populated by JS on load & click -->
            </div>

            <!-- Vector Line-Art Technical Schematic Footer Motif (Echoing Presentation Art) -->
            <div class="mt-5 pt-4 border-t border-slate-800/80 flex items-center justify-between text-xs text-slate-400">
              <div class="flex items-center gap-2.5">
                <svg class="w-7 h-7 text-brand-400 shrink-0" viewBox="0 0 36 36" fill="none">
                  <rect x="3" y="8" width="12" height="10" rx="2" stroke="currentColor" stroke-width="1.8"/>
                  <path d="M15 13H21M21 13V7H31V19H21V13Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
                  <circle cx="9" cy="25" r="2.5" stroke="currentColor" stroke-width="1.8"/>
                  <path d="M11.5 25H26V19" stroke="currentColor" stroke-width="1.8"/>
                </svg>
                <span>Unified Workflow, Telemetry &amp; Analytics Engine</span>
              </div>
              <span class="font-mono text-[11px] text-brand-400">ISO-READY</span>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ==================== 3. ABOUT PONDIT, MISSION, VISION & CORE VALUES ==================== -->
  <section id="about" class="py-20 sm:py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

      <!-- Section Header + Technical Line-Art Illustration -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center mb-16">
        <div class="lg:col-span-7 space-y-5">
          <span class="inline-block text-xs font-bold uppercase tracking-widest text-brand-600">About PONDIT</span>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-900 tracking-tight">
            Transforming Business Operations Through Purpose-Built Software
          </h2>
          <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
            PONDIT was founded with a vision to transform the way businesses operate by leveraging the power of software. Recognizing the growing need for streamlined processes and data-driven decision-making, we set out to develop solutions that address key challenges in areas such as <span class="text-navy-900 font-medium">document management</span>, <span class="text-navy-900 font-medium">production efficiency</span>, and <span class="text-navy-900 font-medium">service quality</span>.
          </p>
          <p class="text-base text-slate-600 leading-relaxed">
            Our team comprises experienced software developers, project managers, and business analysts who are passionate about creating impactful solutions. We pride ourselves on our collaborative approach, working closely with our clients to understand their specific requirements and deliver solutions that exceed their expectations.
          </p>
        </div>

        <!-- Clean Technical Line-Art Illustration Card (Inspired by Page 2 Diagram) -->
        <div class="lg:col-span-5">
          <div class="rounded-2xl bg-slate-50 border border-slate-200 p-6 sm:p-8 relative overflow-hidden">
            <svg class="w-full h-auto max-h-56 mx-auto text-navy-900" viewBox="0 0 400 220" fill="none" xmlns="http://www.w3.org/2000/svg">
              <!-- Cloud & Data Stream -->
              <path d="M78 72C65 72 56 62 56 50C56 39 64 30 75 29C79 18 90 11 103 11C119 11 132 23 133 39C143 41 150 49 150 60C150 71 141 72 130 72H78Z" stroke="#0F172A" stroke-width="2.5" fill="#EFF6FF"/>
              <path d="M95 72V98H140" stroke="#2563EB" stroke-width="2.2" stroke-dasharray="4 4"/>
              <!-- Server Unit Left -->
              <rect x="34" y="122" width="76" height="68" rx="8" fill="white" stroke="#0F172A" stroke-width="2.5"/>
              <rect x="46" y="136" width="52" height="18" rx="4" fill="#0F172A"/>
              <circle cx="56" cy="145" r="2.5" fill="#3B82F6"/>
              <circle cx="66" cy="145" r="2.5" fill="#3B82F6"/>
              <circle cx="76" cy="145" r="2.5" fill="#3B82F6"/>
              <line x1="46" y1="168" x2="98" y2="168" stroke="#0F172A" stroke-width="2"/>
              <line x1="46" y1="177" x2="80" y2="177" stroke="#64748B" stroke-width="2"/>
              <!-- Central Workstation Monitor -->
              <rect x="138" y="92" width="124" height="84" rx="10" fill="white" stroke="#0F172A" stroke-width="2.5"/>
              <rect x="148" y="102" width="104" height="64" rx="5" fill="#0F172A"/>
              <!-- Analytics Chart Inside Monitor -->
              <polyline points="160,152 178,136 196,142 216,118 238,124" fill="none" stroke="#3B82F6" stroke-width="2.8" stroke-linecap="round" stroke-linejoin="round"/>
              <circle cx="216" cy="118" r="3.5" fill="#60A5FA"/>
              <path d="M182 176L174 192H226L218 176" stroke="#0F172A" stroke-width="2.5" fill="white"/>
              <!-- Innovation Idea Bulb Top Right -->
              <circle cx="298" cy="48" r="18" fill="#EFF6FF" stroke="#2563EB" stroke-width="2.5"/>
              <path d="M291 64H305M293 69H303" stroke="#0F172A" stroke-width="2.2" stroke-linecap="round"/>
              <line x1="298" y1="20" x2="298" y2="25" stroke="#2563EB" stroke-width="2.2" stroke-linecap="round"/>
              <line x1="322" y1="32" x2="318" y2="36" stroke="#2563EB" stroke-width="2.2" stroke-linecap="round"/>
              <line x1="274" y1="32" x2="278" y2="36" stroke="#2563EB" stroke-width="2.2" stroke-linecap="round"/>
              <!-- Telemetry Rack Right -->
              <rect x="290" y="114" width="76" height="76" rx="8" fill="white" stroke="#0F172A" stroke-width="2.5"/>
              <circle cx="314" cy="144" r="11" stroke="#2563EB" stroke-width="2.2"/>
              <path d="M314 144V138M314 144L319 147" stroke="#0F172A" stroke-width="2" stroke-linecap="round"/>
              <circle cx="344" cy="144" r="8" stroke="#0F172A" stroke-width="2"/>
              <line x1="302" y1="170" x2="354" y2="170" stroke="#0F172A" stroke-width="2"/>
              <!-- Base Ground Line -->
              <line x1="18" y1="192" x2="382" y2="192" stroke="#0F172A" stroke-width="2.5" stroke-linecap="round"/>
            </svg>
            <p class="text-center text-xs font-medium text-slate-500 mt-3">
              Connected Systems Architecture: Document Management, Production &amp; Service Telemetry
            </p>
          </div>
        </div>
      </div>

      <!-- Mission & Vision Cards -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6 lg:gap-8 mb-16">
        <!-- Mission Card -->
        <div class="rounded-2xl bg-navy-900 text-white p-7 sm:p-9 relative overflow-hidden shadow-lg">
          <div class="absolute top-0 right-0 w-36 h-36 bg-brand-600/20 rounded-bl-full"></div>
          <div class="w-12 h-12 rounded-xl bg-brand-600/20 border border-brand-500/30 flex items-center justify-center text-brand-400 mb-5">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z"/>
            </svg>
          </div>
          <h3 class="text-xl sm:text-2xl font-bold mb-3">Our Mission</h3>
          <p class="text-slate-300 leading-relaxed text-sm sm:text-base">
            Our mission is to empower businesses with innovative software solutions that drive efficiency, reduce costs, and improve overall performance. We are committed to providing exceptional service and building long-term partnerships with our clients.
          </p>
        </div>

        <!-- Vision Card -->
        <div class="rounded-2xl bg-slate-50 border border-slate-200 p-7 sm:p-9 relative overflow-hidden">
          <div class="absolute top-0 right-0 w-36 h-36 bg-brand-100/60 rounded-bl-full"></div>
          <div class="w-12 h-12 rounded-xl bg-brand-600 text-white flex items-center justify-center mb-5 shadow-sm">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
              <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/>
            </svg>
          </div>
          <h3 class="text-xl sm:text-2xl font-bold text-navy-900 mb-3">Our Vision</h3>
          <p class="text-slate-600 leading-relaxed text-sm sm:text-base">
            Our vision is to be a leading provider of software solutions for paperless office, production tracking, and service monitoring, recognized for our innovation, quality, and commitment to client success.
          </p>
        </div>
      </div>

      <!-- 5 Core Values -->
      <div>
        <div class="flex flex-col sm:flex-row sm:items-end justify-between mb-8 gap-2">
          <div>
            <span class="text-xs font-bold uppercase tracking-widest text-brand-600">What Guides Us</span>
            <h3 class="text-2xl sm:text-3xl font-extrabold text-navy-900 mt-1">Our Core Values</h3>
          </div>
          <p class="text-sm text-slate-500">Five foundational principles behind every deployment</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-5">
          <!-- Value 1 -->
          <div class="group rounded-2xl border border-slate-200 bg-white p-6 hover:border-brand-500 hover:shadow-lg transition-all">
            <div class="w-9 h-9 rounded-lg bg-brand-50 text-brand-600 font-extrabold text-sm flex items-center justify-center mb-4 group-hover:bg-brand-600 group-hover:text-white transition-colors">
              1
            </div>
            <h4 class="text-lg font-bold text-navy-900 mb-2">Innovation</h4>
            <p class="text-sm text-slate-600 leading-relaxed">
              We are constantly exploring new technologies and approaches to develop cutting-edge solutions that address emerging business challenges.
            </p>
          </div>

          <!-- Value 2 -->
          <div class="group rounded-2xl border border-slate-200 bg-white p-6 hover:border-brand-500 hover:shadow-lg transition-all">
            <div class="w-9 h-9 rounded-lg bg-brand-50 text-brand-600 font-extrabold text-sm flex items-center justify-center mb-4 group-hover:bg-brand-600 group-hover:text-white transition-colors">
              2
            </div>
            <h4 class="text-lg font-bold text-navy-900 mb-2">Quality</h4>
            <p class="text-sm text-slate-600 leading-relaxed">
              We are committed to delivering high-quality software that meets the highest standards of performance, reliability, and user experience.
            </p>
          </div>

          <!-- Value 3 -->
          <div class="group rounded-2xl border border-slate-200 bg-white p-6 hover:border-brand-500 hover:shadow-lg transition-all">
            <div class="w-9 h-9 rounded-lg bg-brand-50 text-brand-600 font-extrabold text-sm flex items-center justify-center mb-4 group-hover:bg-brand-600 group-hover:text-white transition-colors">
              3
            </div>
            <h4 class="text-lg font-bold text-navy-900 mb-2">Client Focus</h4>
            <p class="text-sm text-slate-600 leading-relaxed">
              We prioritize our clients' needs and work closely with them to ensure their satisfaction and business success.
            </p>
          </div>

          <!-- Value 4 -->
          <div class="group rounded-2xl border border-slate-200 bg-white p-6 hover:border-brand-500 hover:shadow-lg transition-all">
            <div class="w-9 h-9 rounded-lg bg-brand-50 text-brand-600 font-extrabold text-sm flex items-center justify-center mb-4 group-hover:bg-brand-600 group-hover:text-white transition-colors">
              4
            </div>
            <h4 class="text-lg font-bold text-navy-900 mb-2">Collaboration</h4>
            <p class="text-sm text-slate-600 leading-relaxed">
              We foster a collaborative environment where teamwork and open communication are valued both internally and with our clients.
            </p>
          </div>

          <!-- Value 5 -->
          <div class="group rounded-2xl border border-slate-200 bg-white p-6 hover:border-brand-500 hover:shadow-lg transition-all sm:col-span-2 lg:col-span-1">
            <div class="w-9 h-9 rounded-lg bg-brand-50 text-brand-600 font-extrabold text-sm flex items-center justify-center mb-4 group-hover:bg-brand-600 group-hover:text-white transition-colors">
              5
            </div>
            <h4 class="text-lg font-bold text-navy-900 mb-2">Integrity</h4>
            <p class="text-sm text-slate-600 leading-relaxed">
              We conduct our business with honesty, transparency, and ethical principles in all our interactions and operations.
            </p>
          </div>
        </div>
      </div>

    </div>
  </section>

  <!-- ==================== 4. OUR SOLUTIONS (INTERACTIVE SHOWCASE) ==================== -->
  <section id="solutions" class="py-20 sm:py-24 bg-slate-50 border-y border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

      <!-- Section Heading -->
      <div class="max-w-3xl mx-auto text-center mb-12">
        <span class="inline-block text-xs font-bold uppercase tracking-widest text-brand-600">Our Solutions</span>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-900 mt-2 tracking-tight">
          Enterprise Software Suite for Digital Transformation
        </h2>
        <p class="text-base sm:text-lg text-slate-600 mt-4 leading-relaxed">
          PONDIT offers a comprehensive suite of software solutions designed to address key challenges in various industries. Our core offerings are tailored to meet the specific needs of businesses looking to optimize their operations and drive digital transformation.
        </p>
      </div>

      <!-- Interactive Solution Tabs -->
      <div class="flex flex-wrap justify-center gap-3 mb-10" role="tablist" aria-label="PONDIT Software Solutions">
        <button
          type="button"
          role="tab"
          aria-selected="true"
          id="tab-btn-paperless"
          onclick="switchSolutionTab('paperless')"
          class="solution-tab-btn inline-flex items-center gap-2.5 px-5 py-3.5 rounded-xl text-sm font-bold bg-navy-900 text-white shadow-md transition-all cursor-pointer">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
          </svg>
          <span>Paperless Office Solution</span>
        </button>

        <button
          type="button"
          role="tab"
          aria-selected="false"
          id="tab-btn-production"
          onclick="switchSolutionTab('production')"
          class="solution-tab-btn inline-flex items-center gap-2.5 px-5 py-3.5 rounded-xl text-sm font-bold bg-white text-slate-700 border border-slate-200 hover:border-brand-400 hover:text-brand-600 transition-all cursor-pointer">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"/>
          </svg>
          <span>Production Tracking System</span>
        </button>

        <button
          type="button"
          role="tab"
          aria-selected="false"
          id="tab-btn-monitoring"
          onclick="switchSolutionTab('monitoring')"
          class="solution-tab-btn inline-flex items-center gap-2.5 px-5 py-3.5 rounded-xl text-sm font-bold bg-white text-slate-700 border border-slate-200 hover:border-brand-400 hover:text-brand-600 transition-all cursor-pointer">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
          </svg>
          <span>Service Monitoring Tools</span>
        </button>
      </div>

      <!-- ===== PANEL 1: PAPERLESS OFFICE SOLUTION ===== -->
      <div id="panel-paperless" class="solution-panel tab-panel bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-10 lg:p-12">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6 pb-8 mb-8 border-b border-slate-100">
          <div>
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-brand-50 text-brand-700 text-xs font-bold mb-3">
              Solution 01 &bull; Digital Document Ecosystem
            </span>
            <h3 class="text-2xl sm:text-3xl font-extrabold text-navy-900">Paperless Office Solution</h3>
            <p class="text-slate-600 mt-2 max-w-2xl">
              Digitize, organize, route, and secure enterprise documentation end-to-end while eliminating physical storage overhead and manual bottlenecks.
            </p>
          </div>
          <button
            type="button"
            onclick="openDemoModal('Paperless Office Solution')"
            class="self-start lg:self-center shrink-0 inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold transition-colors cursor-pointer">
            <span>Demo Paperless Office</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
            </svg>
          </button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10">
          <!-- Key Features (Left 7 cols) -->
          <div class="lg:col-span-7 space-y-5">
            <h4 class="text-lg font-bold text-navy-900 flex items-center gap-2">
              <span class="w-2 h-6 rounded-full bg-brand-600"></span>
              Key Features
            </h4>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80">
                <h5 class="font-bold text-navy-900 text-sm mb-1.5">Document Scanning and Digitization</h5>
                <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                  Convert paper documents into digital formats for easy storage and retrieval with OCR capabilities for searchable text.
                </p>
              </div>

              <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80">
                <h5 class="font-bold text-navy-900 text-sm mb-1.5">Document Management System (DMS)</h5>
                <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                  A centralized repository for storing, organizing, and managing digital documents with version control and metadata tagging.
                </p>
              </div>

              <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80">
                <h5 class="font-bold text-navy-900 text-sm mb-1.5">Workflow Automation</h5>
                <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                  Automate document routing, approval processes, and other tasks to improve efficiency and reduce manual intervention.
                </p>
              </div>

              <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80">
                <h5 class="font-bold text-navy-900 text-sm mb-1.5">Electronic Signatures</h5>
                <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                  Securely sign documents electronically, eliminating the need for physical signatures while maintaining legal compliance.
                </p>
              </div>

              <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 sm:col-span-2">
                <h5 class="font-bold text-navy-900 text-sm mb-1.5">Access Control and Security</h5>
                <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                  Control access to sensitive documents and ensure data security with encryption, audit trails, and permission-based access.
                </p>
              </div>
            </div>
          </div>

          <!-- Benefits & Business Impact (Right 5 cols) -->
          <div class="lg:col-span-5 space-y-5">
            <h4 class="text-lg font-bold text-navy-900 flex items-center gap-2">
              <span class="w-2 h-6 rounded-full bg-emerald-500"></span>
              Benefits &amp; Business Impact
            </h4>

            <!-- Highlighted KPI Metric Callouts -->
            <div class="grid grid-cols-2 gap-3.5">
              <div class="rounded-2xl bg-navy-900 text-white p-4">
                <div class="text-2xl sm:text-3xl font-extrabold text-brand-400">Up to 80%</div>
                <p class="text-xs text-slate-300 mt-1 leading-snug">Reduced paper consumption and storage costs</p>
              </div>
              <div class="rounded-2xl bg-brand-600 text-white p-4">
                <div class="text-2xl sm:text-3xl font-extrabold">30% Saved</div>
                <p class="text-xs text-brand-100 mt-1 leading-snug">Staff time saved via faster retrieval &amp; accessibility</p>
              </div>
            </div>

            <!-- Complete Benefits & Business Impact Checklist -->
            <ul class="space-y-2.5 bg-slate-50 rounded-2xl p-5 border border-slate-200/80 text-sm text-slate-700">
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-600 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                <span>Reduced paper consumption and storage costs by up to 80%</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-600 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                <span>Improved document accessibility and retrieval, saving 30% of staff time</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-600 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                <span>Streamlined workflows and increased efficiency across departments</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-600 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                <span>Enhanced security and compliance with regulatory requirements</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-600 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                <span>Environmentally friendly practices reducing carbon footprint</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-600 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                <span>Improved collaboration through shared access to documents</span>
              </li>
              <li class="flex items-start gap-2.5">
                <svg class="w-5 h-5 text-emerald-600 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                <span>Disaster recovery through secure digital backups</span>
              </li>
            </ul>
          </div>
        </div>
      </div>

      <!-- ===== PANEL 2: PRODUCTION TRACKING SYSTEM ===== -->
      <div id="panel-production" class="solution-panel tab-panel hidden bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-10 lg:p-12">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6 pb-8 mb-8 border-b border-slate-100">
          <div>
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-brand-50 text-brand-700 text-xs font-bold mb-3">
              Solution 02 &bull; Smart Manufacturing Intelligence
            </span>
            <h3 class="text-2xl sm:text-3xl font-extrabold text-navy-900">Production Tracking System</h3>
            <p class="text-slate-600 mt-2 max-w-3xl leading-relaxed">
              Our production tracking system provides real-time visibility into the manufacturing process, enabling businesses to optimize production efficiency and reduce waste. This comprehensive solution integrates seamlessly with existing systems to provide end-to-end visibility across the production lifecycle.
            </p>
          </div>
          <button
            type="button"
            onclick="openDemoModal('Production Tracking System')"
            class="self-start lg:self-center shrink-0 inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold transition-colors cursor-pointer">
            <span>Demo Production Tracking</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
            </svg>
          </button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
          <!-- Left: Assembly Line Diagram & Operational Context -->
          <div class="lg:col-span-5 space-y-5">
            <div class="rounded-2xl bg-slate-50 border border-slate-200 p-6">
              <!-- Assembly Conveyor Line-Art Vector (Echoing Page 4 Diagram) -->
              <svg class="w-full h-auto max-h-44 mx-auto" viewBox="0 0 360 150" fill="none" xmlns="http://www.w3.org/2000/svg">
                <!-- Overhead Sensor Gantries -->
                <line x1="70" y1="8" x2="70" y2="48" stroke="#0F172A" stroke-width="2"/>
                <rect x="58" y="48" width="24" height="16" rx="3" fill="#0F172A"/>
                <line x1="180" y1="8" x2="180" y2="48" stroke="#0F172A" stroke-width="2"/>
                <rect x="168" y="48" width="24" height="16" rx="3" fill="#2563EB"/>
                <line x1="290" y1="8" x2="290" y2="48" stroke="#0F172A" stroke-width="2"/>
                <rect x="278" y="48" width="24" height="16" rx="3" fill="#0F172A"/>
                <!-- Items on Conveyor -->
                <rect x="52" y="76" width="36" height="22" rx="4" fill="white" stroke="#0F172A" stroke-width="2.2"/>
                <rect x="162" y="76" width="36" height="22" rx="4" fill="#DBEAFE" stroke="#2563EB" stroke-width="2.2"/>
                <rect x="272" y="76" width="36" height="22" rx="4" fill="white" stroke="#0F172A" stroke-width="2.2"/>
                <!-- Conveyor Belt -->
                <rect x="24" y="102" width="312" height="14" rx="7" fill="#0F172A"/>
                <circle cx="42" cy="109" r="3" fill="#60A5FA"/>
                <circle cx="110" cy="109" r="3" fill="#60A5FA"/>
                <circle cx="180" cy="109" r="3" fill="#60A5FA"/>
                <circle cx="250" cy="109" r="3" fill="#60A5FA"/>
                <circle cx="318" cy="109" r="3" fill="#60A5FA"/>
                <!-- Support Legs -->
                <line x1="56" y1="116" x2="56" y2="142" stroke="#0F172A" stroke-width="3"/>
                <line x1="304" y1="116" x2="304" y2="142" stroke="#0F172A" stroke-width="3"/>
              </svg>
              <p class="text-sm text-slate-600 mt-4 leading-relaxed">
                Designed for manufacturing environments of all sizes, our system adapts to your specific production workflows and requirements. By capturing data at every stage of production, it enables managers to make informed decisions quickly and proactively address issues before they impact deadlines or quality.
              </p>
            </div>
          </div>

          <!-- Right: 4 Key Features and Benefits -->
          <div class="lg:col-span-7">
            <h4 class="text-lg font-bold text-navy-900 flex items-center gap-2 mb-5">
              <span class="w-2 h-6 rounded-full bg-brand-600"></span>
              Key Features and Benefits
            </h4>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand-400 transition-colors">
                <div class="w-10 h-10 rounded-xl bg-brand-600 text-white flex items-center justify-center mb-3">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"/>
                  </svg>
                </div>
                <h5 class="font-bold text-navy-900 mb-1.5">Real-Time Monitoring</h5>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Track production progress, identify bottlenecks, and monitor key performance indicators (KPIs) with customizable dashboards that provide instant visibility into production status.
                </p>
              </div>

              <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand-400 transition-colors">
                <div class="w-10 h-10 rounded-xl bg-navy-900 text-white flex items-center justify-center mb-3">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/>
                  </svg>
                </div>
                <h5 class="font-bold text-navy-900 mb-1.5">Inventory Management</h5>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Manage raw materials, work-in-progress, and finished goods inventory with automated alerts for low stock levels and optimized reordering processes.
                </p>
              </div>

              <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand-400 transition-colors">
                <div class="w-10 h-10 rounded-xl bg-emerald-600 text-white flex items-center justify-center mb-3">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                  </svg>
                </div>
                <h5 class="font-bold text-navy-900 mb-1.5">Quality Control</h5>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Monitor product quality and identify defects early in the production process through integrated quality checks and statistical process control methods.
                </p>
              </div>

              <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand-400 transition-colors">
                <div class="w-10 h-10 rounded-xl bg-indigo-600 text-white flex items-center justify-center mb-3">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M11 3.055A9.001 9.001 0 1020.945 13H11V3.055z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" d="M20.488 9H15V3.512A9.025 9.025 0 0120.488 9z"/>
                  </svg>
                </div>
                <h5 class="font-bold text-navy-900 mb-1.5">Reporting &amp; Analytics</h5>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Generate detailed reports on production performance, identify trends, and make data-driven decisions with customizable analytics tools and visualization capabilities.
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- ===== PANEL 3: SERVICE MONITORING TOOLS ===== -->
      <div id="panel-monitoring" class="solution-panel tab-panel hidden bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-10 lg:p-12">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6 pb-8 mb-8 border-b border-slate-100">
          <div>
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-brand-50 text-brand-700 text-xs font-bold mb-3">
              Solution 03 &bull; Mission-Critical Operational Reliability
            </span>
            <h3 class="text-2xl sm:text-3xl font-extrabold text-navy-900">Service Monitoring Tools</h3>
            <p class="text-slate-600 mt-2 max-w-3xl leading-relaxed">
              Ensure continuous availability and service quality across mission-critical operations. Designed for multi-site enterprises and defense infrastructure, our service monitoring tools provide real-time health visibility, automated alerting, and SLA tracking.
            </p>
          </div>
          <button
            type="button"
            onclick="openDemoModal('Service Monitoring Tools')"
            class="self-start lg:self-center shrink-0 inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold transition-colors cursor-pointer">
            <span>Demo Service Monitoring</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
            </svg>
          </button>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5">
          <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/80">
            <div class="w-10 h-10 rounded-xl bg-navy-900 text-brand-400 flex items-center justify-center mb-3.5 font-bold text-sm">24/7</div>
            <h5 class="font-bold text-navy-900 mb-1.5">Critical System Uptime</h5>
            <p class="text-sm text-slate-600 leading-relaxed">
              Continuous heartbeat telemetry across distributed facilities and air bases to maintain uninterrupted operational readiness.
            </p>
          </div>

          <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/80">
            <div class="w-10 h-10 rounded-xl bg-brand-600 text-white flex items-center justify-center mb-3.5">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"/>
              </svg>
            </div>
            <h5 class="font-bold text-navy-900 mb-1.5">Proactive Incident Alerts</h5>
            <p class="text-sm text-slate-600 leading-relaxed">
              Instant anomaly detection and automated escalation workflows allow technical teams to resolve service degradations before downtime occurs.
            </p>
          </div>

          <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/80">
            <div class="w-10 h-10 rounded-xl bg-emerald-600 text-white flex items-center justify-center mb-3.5">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
              </svg>
            </div>
            <h5 class="font-bold text-navy-900 mb-1.5">Service Quality &amp; SLA Logs</h5>
            <p class="text-sm text-slate-600 leading-relaxed">
              Comprehensive audit trails, response-time metrics, and compliance reporting tailored to strict institutional standards.
            </p>
          </div>

          <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200/80">
            <div class="w-10 h-10 rounded-xl bg-indigo-600 text-white flex items-center justify-center mb-3.5">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 5a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H5a1 1 0 01-1-1V5zM4 13a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H5a1 1 0 01-1-1v-6zM16 13a1 1 0 011-1h2a1 1 0 011 1v6a1 1 0 01-1 1h-2a1 1 0 01-1-1v-6z"/>
              </svg>
            </div>
            <h5 class="font-bold text-navy-900 mb-1.5">Multi-Site Command View</h5>
            <p class="text-sm text-slate-600 leading-relaxed">
              Unified operational dashboards aggregating health telemetry across regional branches, facilities, and field units.
            </p>
          </div>
        </div>
      </div>

    </div>
  </section>

  <!-- ==================== 5. OUR CLIENTS & PROVEN IMPACT ==================== -->
  <section id="clients" class="py-20 sm:py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

      <!-- Section Header -->
      <div class="max-w-3xl mb-14">
        <span class="inline-block text-xs font-bold uppercase tracking-widest text-brand-600">Our Clients</span>
        <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-900 mt-2 tracking-tight">
          Proven Track Record Across Critical Sectors
        </h2>
        <p class="text-base sm:text-lg text-slate-600 mt-4 leading-relaxed">
          PONDIT has built a strong track record of delivering successful software solutions across various industries. Our diverse client portfolio demonstrates our ability to address unique challenges in different sectors and create tailored solutions that drive significant business improvements.
        </p>
      </div>

      <!-- 4 Sector Case Cards -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6 lg:gap-8">

        <!-- Card 1: Bangladesh Air Force -->
        <div class="group rounded-2xl border border-slate-200 bg-white p-7 sm:p-8 hover:border-brand-500 hover:shadow-xl transition-all flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-4 mb-5">
              <div class="w-12 h-12 rounded-xl bg-navy-900 text-white flex items-center justify-center shadow-sm">
                <!-- Defense / Aviation Emblem Icon -->
                <svg class="w-6 h-6 text-brand-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"/>
                </svg>
              </div>
              <span class="px-3 py-1 rounded-full bg-slate-100 text-slate-700 text-xs font-semibold">Defense &amp; Aviation</span>
            </div>
            <h3 class="text-xl sm:text-2xl font-bold text-navy-900 mb-3">Bangladesh Air Force</h3>
            <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
              Implemented a comprehensive document management and service monitoring system to enhance operational efficiency and maintain critical system uptime across multiple air bases.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-slate-100 flex flex-wrap items-center gap-2 text-xs font-semibold text-brand-700">
            <span class="px-2.5 py-1 rounded-lg bg-brand-50">Document Management</span>
            <span class="px-2.5 py-1 rounded-lg bg-brand-50">Service Monitoring</span>
            <span class="px-2.5 py-1 rounded-lg bg-brand-50">Multi-Base Uptime</span>
          </div>
        </div>

        <!-- Card 2: RMG Sector -->
        <div class="group rounded-2xl border border-slate-200 bg-white p-7 sm:p-8 hover:border-brand-500 hover:shadow-xl transition-all flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-4 mb-5">
              <div class="w-12 h-12 rounded-xl bg-brand-600 text-white flex items-center justify-center shadow-sm">
                <!-- Manufacturing / Industrial Icon -->
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"/>
                </svg>
              </div>
              <span class="px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 text-xs font-semibold">Manufacturing</span>
            </div>
            <h3 class="text-xl sm:text-2xl font-bold text-navy-900 mb-3">RMG Sector</h3>
            <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
              Deployed production tracking systems for multiple ready-made garment manufacturers, improving production efficiency by <strong class="text-navy-900 font-bold">40%</strong> and reducing waste by <strong class="text-navy-900 font-bold">35%</strong> while ensuring quality control compliance.
            </p>
          </div>
          <!-- Visual Impact Metrics -->
          <div class="mt-6 pt-4 border-t border-slate-100 grid grid-cols-2 gap-3">
            <div class="rounded-xl bg-slate-50 px-3.5 py-2.5 border border-slate-200/70">
              <span class="text-lg font-extrabold text-brand-600">+40%</span>
              <span class="block text-xs text-slate-600 font-medium">Production Efficiency</span>
            </div>
            <div class="rounded-xl bg-slate-50 px-3.5 py-2.5 border border-slate-200/70">
              <span class="text-lg font-extrabold text-emerald-600">-35%</span>
              <span class="block text-xs text-slate-600 font-medium">Waste Reduction</span>
            </div>
          </div>
        </div>

        <!-- Card 3: Healthcare -->
        <div class="group rounded-2xl border border-slate-200 bg-white p-7 sm:p-8 hover:border-brand-500 hover:shadow-xl transition-all flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-4 mb-5">
              <div class="w-12 h-12 rounded-xl bg-emerald-600 text-white flex items-center justify-center shadow-sm">
                <!-- Healthcare Cross / Pulse Icon -->
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/>
                </svg>
              </div>
              <span class="px-3 py-1 rounded-full bg-slate-100 text-slate-700 text-xs font-semibold">Hospitals &amp; Clinics</span>
            </div>
            <h3 class="text-xl sm:text-2xl font-bold text-navy-900 mb-3">Healthcare</h3>
            <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
              Delivered paperless office solutions for hospitals and clinics, streamlining patient record management, reducing administrative costs, and improving care coordination through secure document sharing.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-slate-100 flex flex-wrap items-center gap-2 text-xs font-semibold text-emerald-700">
            <span class="px-2.5 py-1 rounded-lg bg-emerald-50">Patient Record Digitization</span>
            <span class="px-2.5 py-1 rounded-lg bg-emerald-50">Secure Sharing</span>
          </div>
        </div>

        <!-- Card 4: Education -->
        <div class="group rounded-2xl border border-slate-200 bg-white p-7 sm:p-8 hover:border-brand-500 hover:shadow-xl transition-all flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-4 mb-5">
              <div class="w-12 h-12 rounded-xl bg-indigo-600 text-white flex items-center justify-center shadow-sm">
                <!-- Academic / Education Icon -->
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path d="M12 14l9-5-9-5-9 5 9 5z"/>
                  <path d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z"/>
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5zm0 0l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14zm-4 6v-7.5l4-2.222"/>
                </svg>
              </div>
              <span class="px-3 py-1 rounded-full bg-slate-100 text-slate-700 text-xs font-semibold">Academic Institutions</span>
            </div>
            <h3 class="text-xl sm:text-2xl font-bold text-navy-900 mb-3">Education</h3>
            <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
              Implemented document management systems for educational institutions, enhancing administrative efficiency and improving student record management while ensuring regulatory compliance.
            </p>
          </div>
          <div class="mt-6 pt-4 border-t border-slate-100 flex flex-wrap items-center gap-2 text-xs font-semibold text-indigo-700">
            <span class="px-2.5 py-1 rounded-lg bg-indigo-50">Student Records</span>
            <span class="px-2.5 py-1 rounded-lg bg-indigo-50">Regulatory Compliance</span>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ==================== 6. CONTACT US, REQUEST A DEMO & OUR COMMITMENT ==================== -->
  <section id="contact" class="py-20 sm:py-24 bg-slate-50 border-t border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

      <!-- Our Commitment Banner -->
      <div class="rounded-3xl bg-navy-900 tech-grid-dark text-white p-7 sm:p-10 lg:p-12 mb-16 shadow-xl border border-slate-800 relative overflow-hidden">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
          <div class="lg:col-span-8 space-y-4">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-brand-600/20 border border-brand-500/30 text-brand-300 text-xs font-bold uppercase tracking-wider">
              Our Commitment
            </span>
            <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight">
              Dedicated End-to-End Partnership for Your Success
            </h2>
            <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
              At PONDIT, we are committed to your success. We don't just provide software—we deliver comprehensive solutions that include <strong class="text-white font-semibold">implementation support, training, and ongoing maintenance</strong> to ensure you get the maximum value from your investment. Our dedicated support team is always available to address any questions or issues you may encounter.
            </p>
            <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
              We look forward to partnering with you on your digital transformation journey and helping your business achieve new levels of efficiency, productivity, and success.
            </p>
          </div>
          <div class="lg:col-span-4 grid grid-cols-1 sm:grid-cols-3 lg:grid-cols-1 gap-3">
            <div class="flex items-center gap-3 bg-slate-800/80 border border-slate-700/80 rounded-xl p-3.5">
              <div class="w-9 h-9 rounded-lg bg-brand-600 flex items-center justify-center shrink-0">
                <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
              </div>
              <span class="text-sm font-semibold">Implementation Support</span>
            </div>
            <div class="flex items-center gap-3 bg-slate-800/80 border border-slate-700/80 rounded-xl p-3.5">
              <div class="w-9 h-9 rounded-lg bg-brand-600 flex items-center justify-center shrink-0">
                <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/></svg>
              </div>
              <span class="text-sm font-semibold">Comprehensive Training</span>
            </div>
            <div class="flex items-center gap-3 bg-slate-800/80 border border-slate-700/80 rounded-xl p-3.5">
              <div class="w-9 h-9 rounded-lg bg-brand-600 flex items-center justify-center shrink-0">
                <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M18.364 5.636l-3.536 3.536m0 5.656l3.536 3.536M9.172 9.172L5.636 5.636m3.536 9.192l-3.536 3.536M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-5 0a4 4 0 11-8 0 4 4 0 018 0z"/></svg>
              </div>
              <span class="text-sm font-semibold">Ongoing Maintenance</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Contact & Request a Demo Split Layout -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-start">

        <!-- Left Column: Contact Us Details & Request a Demo Info Callout -->
        <div class="lg:col-span-5 space-y-6">
          <div>
            <span class="inline-block text-xs font-bold uppercase tracking-widest text-brand-600">Contact Us</span>
            <h2 class="text-3xl font-extrabold text-navy-900 mt-1.5 tracking-tight">Get in Touch</h2>
            <p class="text-slate-600 text-sm sm:text-base mt-3 leading-relaxed">
              We would be delighted to discuss your software needs and how PONDIT can help you achieve your business goals. Our consultants are ready to provide personalized advice on which solutions would best address your specific challenges and opportunities.
            </p>
            <p class="text-slate-600 text-sm sm:text-base mt-3 leading-relaxed">
              Whether you're interested in streamlining your document management processes, optimizing your production efficiency, or ensuring the reliability of your critical services, our team is here to help. We offer comprehensive consultations, demonstrations, and proof-of-concept implementations to help you make informed decisions about your digital transformation journey.
            </p>
          </div>

          <!-- Request a Demo Callout Box (Inspired by Page 6 Blue Info Card) -->
          <div class="rounded-2xl bg-brand-50 border border-brand-200 p-6 space-y-2.5">
            <div class="flex items-center gap-2.5 text-brand-700 font-bold text-lg">
              <svg class="w-6 h-6 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
              </svg>
              <span>Request a Demo</span>
            </div>
            <p class="text-sm text-slate-700 leading-relaxed">
              Schedule a personalized demonstration of our solutions to see how they can address your specific business challenges.
            </p>
            <p class="text-sm text-slate-700 leading-relaxed">
              Contact our sales team to arrange a convenient time for your organization.
            </p>
          </div>

          <!-- Direct Contact Cards -->
          <div class="space-y-3">
            <!-- Email -->
            <div class="flex items-center justify-between p-4 rounded-2xl bg-white border border-slate-200">
              <div class="flex items-center gap-3.5">
                <div class="w-10 h-10 rounded-xl bg-brand-50 text-brand-600 flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                  </svg>
                </div>
                <div>
                  <span class="block text-xs font-semibold uppercase tracking-wider text-slate-400">Email</span>
                  <a href="mailto:info@pondit.com" class="text-sm sm:text-base font-bold text-navy-900 hover:text-brand-600 transition-colors">info@pondit.com</a>
                </div>
              </div>
              <button type="button" onclick="copyText('info@pondit.com', this)" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 transition-colors cursor-pointer">
                Copy
              </button>
            </div>

            <!-- Phone -->
            <div class="flex items-center justify-between p-4 rounded-2xl bg-white border border-slate-200">
              <div class="flex items-center gap-3.5">
                <div class="w-10 h-10 rounded-xl bg-brand-50 text-brand-600 flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                  </svg>
                </div>
                <div>
                  <span class="block text-xs font-semibold uppercase tracking-wider text-slate-400">Phone</span>
                  <a href="tel:+8801841801180" class="text-sm sm:text-base font-bold text-navy-900 hover:text-brand-600 transition-colors">+8801841801180</a>
                </div>
              </div>
              <button type="button" onclick="copyText('+8801841801180', this)" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 transition-colors cursor-pointer">
                Copy
              </button>
            </div>

            <!-- Website -->
            <div class="flex items-center justify-between p-4 rounded-2xl bg-white border border-slate-200">
              <div class="flex items-center gap-3.5">
                <div class="w-10 h-10 rounded-xl bg-brand-50 text-brand-600 flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"/>
                  </svg>
                </div>
                <div>
                  <span class="block text-xs font-semibold uppercase tracking-wider text-slate-400">Website</span>
                  <a href="https://www.pondit.com" target="_blank" rel="noopener noreferrer" class="text-sm sm:text-base font-bold text-navy-900 hover:text-brand-600 transition-colors">www.pondit.com</a>
                </div>
              </div>
              <span class="text-xs font-semibold text-slate-400">Official</span>
            </div>
          </div>
        </div>

        <!-- Right Column: Interactive Request a Demo Form -->
        <div class="lg:col-span-7">
          <div id="demo-form-card" class="rounded-3xl bg-white border border-slate-200 shadow-lg p-6 sm:p-10">
            <div class="mb-6">
              <h3 class="text-2xl font-extrabold text-navy-900">Schedule a Personalized Demonstration</h3>
              <p class="text-sm text-slate-500 mt-1">
                Complete the form below to book a tailored walkthrough or proof-of-concept consultation with our team.
              </p>
            </div>

            <!-- Form Container -->
            <form id="inline-demo-form" onsubmit="handleDemoSubmit(event, 'inline')" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="inline-name" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Full Name *</label>
                  <input type="text" id="inline-name" required placeholder="e.g., Tanvir Ahmed"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm text-navy-900 focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-brand-500" />
                </div>
                <div>
                  <label for="inline-org" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Organization *</label>
                  <input type="text" id="inline-org" required placeholder="Company or Institution Name"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm text-navy-900 focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-brand-500" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="inline-email" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Work Email *</label>
                  <input type="email" id="inline-email" required placeholder="you@organization.com"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm text-navy-900 focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-brand-500" />
                </div>
                <div>
                  <label for="inline-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Phone Number *</label>
                  <input type="tel" id="inline-phone" required placeholder="+880 1XXX-XXXXXX"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm text-navy-900 focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-brand-500" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="inline-solution" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Solution of Interest *</label>
                  <select id="inline-solution" required
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm text-navy-900 bg-white focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-brand-500">
                    <option value="Paperless Office Solution">Paperless Office Solution</option>
                    <option value="Production Tracking System">Production Tracking System</option>
                    <option value="Service Monitoring Tools">Service Monitoring Tools</option>
                    <option value="Full Suite / Custom Consultation">Full Suite / Custom Consultation</option>
                  </select>
                </div>
                <div>
                  <label for="inline-datetime" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Preferred Date &amp; Time</label>
                  <input type="datetime-local" id="inline-datetime"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm text-navy-900 focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-brand-500" />
                </div>
              </div>

              <div>
                <label for="inline-message" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Project Scope or Business Challenges</label>
                <textarea id="inline-message" rows="3" placeholder="Tell us about your team size, workflows, or specific operational goals..."
                  class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm text-navy-900 focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-brand-500"></textarea>
              </div>

              <button type="submit"
                class="w-full py-3.5 px-6 rounded-xl bg-brand-600 hover:bg-brand-700 text-white font-bold text-sm sm:text-base shadow-lg shadow-brand-600/20 transition-all cursor-pointer">
                Submit Demo Request
              </button>
            </form>

            <!-- Instant Confirmation State (Hidden initially) -->
            <div id="inline-demo-confirmation" class="hidden py-8 text-center space-y-4">
              <div class="w-16 h-16 rounded-2xl bg-emerald-100 text-emerald-600 flex items-center justify-center mx-auto">
                <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
                </svg>
              </div>
              <h4 class="text-2xl font-extrabold text-navy-900">Demo Request Confirmed</h4>
              <p id="inline-confirmation-text" class="text-sm sm:text-base text-slate-600 max-w-md mx-auto leading-relaxed">
                Thank you! Our consultants have received your request and will reach out shortly to finalize your personalized demonstration.
              </p>
              <div class="pt-2">
                <button type="button" onclick="resetDemoForm('inline')" class="px-5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-navy-900 text-sm font-semibold transition-colors cursor-pointer">
                  Schedule Another Session
                </button>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ==================== 7. CORPORATE FOOTER ==================== -->
  <footer class="bg-navy-950 text-slate-400 border-t border-slate-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-10 pb-10 border-b border-slate-800/90">

        <!-- Brand & Summary -->
        <div class="lg:col-span-5 space-y-4">
          <a href="#top" class="inline-flex items-center gap-3">
            <div class="w-9 h-9 rounded-xl bg-brand-600 flex items-center justify-center text-white">
              <svg class="w-5 h-5" viewBox="0 0 28 28" fill="none">
                <rect x="4" y="4" width="8" height="8" rx="2" stroke="currentColor" stroke-width="2.2"/>
                <rect x="16" y="4" width="8" height="8" rx="2" fill="white"/>
                <rect x="4" y="16" width="8" height="8" rx="2" fill="currentColor"/>
                <path d="M16 20H24M20 16V24" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"/>
              </svg>
            </div>
            <span class="text-xl font-extrabold text-white tracking-tight">PONDIT</span>
          </a>
          <p class="text-sm text-slate-400 leading-relaxed max-w-sm">
            Innovative Software Solutions for Business Optimization. Empowering organizations through Paperless Office Solutions, Production Tracking Systems, and Service Monitoring Tools.
          </p>
        </div>

        <!-- Quick Links -->
        <div class="lg:col-span-3 space-y-3">
          <h4 class="text-xs font-bold uppercase tracking-widest text-white">Navigation</h4>
          <ul class="space-y-2.5 text-sm">
            <li><a href="#about" class="hover:text-white transition-colors">About PONDIT</a></li>
            <li><a href="#solutions" class="hover:text-white transition-colors">Our Solutions</a></li>
            <li><a href="#clients" class="hover:text-white transition-colors">Clients &amp; Sectors</a></li>
            <li><a href="#contact" class="hover:text-white transition-colors">Contact &amp; Commitment</a></li>
          </ul>
        </div>

        <!-- Direct Contact -->
        <div class="lg:col-span-4 space-y-3">
          <h4 class="text-xs font-bold uppercase tracking-widest text-white">Contact Details</h4>
          <ul class="space-y-2.5 text-sm">
            <li class="flex items-center gap-2.5">
              <span class="text-slate-500">Email:</span>
              <a href="mailto:info@pondit.com" class="text-slate-200 hover:text-brand-400 transition-colors">info@pondit.com</a>
            </li>
            <li class="flex items-center gap-2.5">
              <span class="text-slate-500">Phone:</span>
              <a href="tel:+8801841801180" class="text-slate-200 hover:text-brand-400 transition-colors">+8801841801180</a>
            </li>
            <li class="flex items-center gap-2.5">
              <span class="text-slate-500">Website:</span>
              <a href="https://www.pondit.com" target="_blank" rel="noopener noreferrer" class="text-slate-200 hover:text-brand-400 transition-colors">www.pondit.com</a>
            </li>
          </ul>
        </div>

      </div>

      <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
        <p>&copy; <span id="current-year"></span> PONDIT. All rights reserved.</p>
        <p>Paperless Office &bull; Production Tracking &bull; Service Monitoring</p>
      </div>
    </div>
  </footer>

  <!-- ==================== INTERACTIVE DEMO BOOKING MODAL ==================== -->
  <div id="demo-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-navy-950/70 backdrop-blur-sm" role="dialog" aria-modal="true" aria-labelledby="modal-title">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl border border-slate-200 relative animate-[fadeSlideUp_0.25s_ease-out]">
      <button type="button" onclick="closeDemoModal()" aria-label="Close modal" class="absolute top-5 right-5 w-9 h-9 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center transition-colors cursor-pointer">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>

      <div id="modal-form-wrapper">
        <span class="inline-block px-3 py-1 rounded-full bg-brand-50 text-brand-700 text-xs font-bold mb-2">Personalized Walkthrough</span>
        <h3 id="modal-title" class="text-2xl font-extrabold text-navy-900">Request a Demo</h3>
        <p class="text-sm text-slate-500 mt-1 mb-5">
          Arrange a convenient time with our sales and solutions team.
        </p>

        <form id="modal-demo-form" onsubmit="handleDemoSubmit(event, 'modal')" class="space-y-3.5">
          <div>
            <label for="modal-name" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1">Full Name *</label>
            <input type="text" id="modal-name" required placeholder="Your Name"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500" />
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
            <div>
              <label for="modal-org" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1">Organization *</label>
              <input type="text" id="modal-org" required placeholder="Company Name"
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500" />
            </div>
            <div>
              <label for="modal-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1">Phone *</label>
              <input type="tel" id="modal-phone" required placeholder="+880 1XXX-XXXXXX"
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500" />
            </div>
          </div>
          <div>
            <label for="modal-email" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1">Work Email *</label>
            <input type="email" id="modal-email" required placeholder="name@company.com"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500" />
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
            <div>
              <label for="modal-solution" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1">Solution *</label>
              <select id="modal-solution" required
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-500">
                <option value="Paperless Office Solution">Paperless Office Solution</option>
                <option value="Production Tracking System">Production Tracking System</option>
                <option value="Service Monitoring Tools">Service Monitoring Tools</option>
                <option value="Full Platform Demo">Full Platform Demo</option>
                <option value="General Consultation">General Consultation</option>
              </select>
            </div>
            <div>
              <label for="modal-datetime" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1">Preferred Time</label>
              <input type="datetime-local" id="modal-datetime"
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500" />
            </div>
          </div>
          <div>
            <label for="modal-message" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1">Notes</label>
            <textarea id="modal-message" rows="2" placeholder="Specific requirements or questions..."
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500"></textarea>
          </div>
          <button type="submit" class="w-full py-3 rounded-xl bg-brand-600 hover:bg-brand-700 text-white font-bold text-sm shadow-md transition-colors cursor-pointer">
            Confirm Demo Request
          </button>
        </form>
      </div>

      <!-- Modal Confirmation View -->
      <div id="modal-demo-confirmation" class="hidden py-6 text-center space-y-4">
        <div class="w-14 h-14 rounded-2xl bg-emerald-100 text-emerald-600 flex items-center justify-center mx-auto">
          <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
          </svg>
        </div>
        <h4 class="text-xl font-extrabold text-navy-900">Your Demo is Requested!</h4>
        <p id="modal-confirmation-text" class="text-sm text-slate-600 leading-relaxed"></p>
        <button type="button" onclick="closeDemoModal()" class="px-6 py-2.5 rounded-xl bg-navy-900 text-white text-sm font-semibold hover:bg-brand-600 transition-colors cursor-pointer">
          Done
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT INTERACTIVITY ==================== -->
  <script>
    // Set current copyright year
    document.getElementById('current-year').textContent = new Date().getFullYear();

    // Mobile Menu Toggle
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    const menuIconOpen = document.getElementById('menu-icon-open');
    const menuIconClose = document.getElementById('menu-icon-close');

    mobileMenuBtn.addEventListener('click', () => {
      const isHidden = mobileMenu.classList.contains('hidden');
      mobileMenu.classList.toggle('hidden', !isHidden);
      menuIconOpen.classList.toggle('hidden', isHidden);
      menuIconClose.classList.toggle('hidden', !isHidden);
    });

    document.querySelectorAll('.mobile-nav-link').forEach(link => {
      link.addEventListener('click', () => {
        mobileMenu.classList.add('hidden');
        menuIconOpen.classList.remove('hidden');
        menuIconClose.classList.add('hidden');
      });
    });

    // Hero Interactive Dashboard Preview Data
    const heroPreviewData = {
      paperless: {
        badge: 'Paperless Office Solution',
        stat1Label: 'Paper & Storage Cost',
        stat1Value: '-80%',
        stat1Color: 'text-emerald-400',
        stat2Label: 'Staff Retrieval Time',
        stat2Value: '30% Saved',
        stat2Color: 'text-brand-400',
        items: [
          { name: 'OCR Document Digitization & Searchable Indexing', status: 'Active' },
          { name: 'Automated Approval Routing & e-Signature Compliance', status: 'Verified' },
          { name: 'Encrypted DMS Repository & Audit Trails', status: 'Protected' }
        ]
      },
      production: {
        badge: 'Production Tracking System',
        stat1Label: 'RMG Line Efficiency',
        stat1Value: '+40%',
        stat1Color: 'text-brand-400',
        stat2Label: 'Material Waste',
        stat2Value: '-35%',
        stat2Color: 'text-emerald-400',
        items: [
          { name: 'Real-Time Bottleneck & KPI Line Telemetry', status: 'Live' },
          { name: 'Raw Material, WIP & Finished Goods Alerts', status: 'Synced' },
          { name: 'Statistical Process Control (SPC) Quality Gate', status: 'Passed' }
        ]
      },
      monitoring: {
        badge: 'Service Monitoring Tools',
        stat1Label: 'Critical System Uptime',
        stat1Value: '99.98%',
        stat1Color: 'text-emerald-400',
        stat2Label: 'Multi-Site Telemetry',
        stat2Value: '24/7 Live',
        stat2Color: 'text-brand-400',
        items: [
          { name: 'Multi-Base Infrastructure & Node Health Checks', status: 'Online' },
          { name: 'Automated Anomaly Escalation & SLA Tracking', status: 'Armed' },
          { name: 'Continuous Service Quality Audit Logs', status: 'Healthy' }
        ]
      }
    };

    function setHeroPreview(key) {
      const data = heroPreviewData[key];
      const container = document.getElementById('hero-preview-content');

      // Update button active styles
      ['paperless', 'production', 'monitoring'].forEach(tab => {
        const btn = document.getElementById('hero-tab-' + tab);
        if (tab === key) {
          btn.className = 'hero-preview-btn px-3 py-2 rounded-xl text-xs font-semibold bg-brand-600 text-white transition-all text-center cursor-pointer';
        } else {
          btn.className = 'hero-preview-btn px-3 py-2 rounded-xl text-xs font-semibold bg-slate-800 text-slate-300 hover:bg-slate-700 transition-all text-center cursor-pointer';
        }
      });

      container.innerHTML = `
        <div class="flex items-center justify-between">
          <span class="text-xs font-bold uppercase tracking-wider text-brand-400">${data.badge}</span>
          <span class="text-[11px] text-slate-400">Real-Time Module</span>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div class="rounded-xl bg-slate-900 border border-slate-800 p-3.5">
            <span class="text-[11px] text-slate-400 block">${data.stat1Label}</span>
            <span class="text-xl sm:text-2xl font-extrabold ${data.stat1Color} mt-0.5 block">${data.stat1Value}</span>
          </div>
          <div class="rounded-xl bg-slate-900 border border-slate-800 p-3.5">
            <span class="text-[11px] text-slate-400 block">${data.stat2Label}</span>
            <span class="text-xl sm:text-2xl font-extrabold ${data.stat2Color} mt-0.5 block">${data.stat2Value}</span>
          </div>
        </div>
        <div class="space-y-2 pt-1">
          ${data.items.map(item => `
            <div class="flex items-center justify-between text-xs bg-slate-900/90 border border-slate-800/80 rounded-lg px-3 py-2.5">
              <span class="text-slate-200 font-medium pr-2">${item.name}</span>
              <span class="shrink-0 px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300 font-semibold">${item.status}</span>
            </div>
          `).join('')}
        </div>
      `;
    }

    // Initialize Hero Preview on page load
    setHeroPreview('paperless');

    // Interactive Solutions Tab Switcher
    function switchSolutionTab(tabKey) {
      const keys = ['paperless', 'production', 'monitoring'];

      keys.forEach(k => {
        const btn = document.getElementById('tab-btn-' + k);
        const panel = document.getElementById('panel-' + k);

        if (k === tabKey) {
          btn.setAttribute('aria-selected', 'true');
          btn.className = 'solution-tab-btn inline-flex items-center gap-2.5 px-5 py-3.5 rounded-xl text-sm font-bold bg-navy-900 text-white shadow-md transition-all cursor-pointer';
          panel.classList.remove('hidden');
        } else {
          btn.setAttribute('aria-selected', 'false');
          btn.className = 'solution-tab-btn inline-flex items-center gap-2.5 px-5 py-3.5 rounded-xl text-sm font-bold bg-white text-slate-700 border border-slate-200 hover:border-brand-400 hover:text-brand-600 transition-all cursor-pointer';
          panel.classList.add('hidden');
        }
      });
    }

    // Demo Modal Controls
    const demoModal = document.getElementById('demo-modal');

    function openDemoModal(preselectedSolution) {
      const select = document.getElementById('modal-solution');
      if (preselectedSolution && select) {
        for (let i = 0; i < select.options.length; i++) {
          if (select.options[i].value === preselectedSolution) {
            select.selectedIndex = i;
            break;
          }
        }
      }
      resetDemoForm('modal');
      demoModal.classList.remove('hidden');
      demoModal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function closeDemoModal() {
      demoModal.classList.add('hidden');
      demoModal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    // Close modal when clicking backdrop or pressing Escape
    demoModal.addEventListener('click', (e) => {
      if (e.target === demoModal) closeDemoModal();
    });
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && !demoModal.classList.contains('hidden')) {
        closeDemoModal();
      }
    });

    // Form Submission Handler (Inline & Modal)
    function handleDemoSubmit(event, source) {
      event.preventDefault();
      const name = document.getElementById(`${source}-name`).value.trim();
      const org = document.getElementById(`${source}-org`).value.trim();
      const email = document.getElementById(`${source}-email`).value.trim();
      const solution = document.getElementById(`${source}-solution`).value;

      const summary = `Thank you, ${name} (${org}). Our sales and solutions team will contact you at ${email} shortly to arrange your personalized demonstration of ${solution}.`;

      if (source === 'inline') {
        document.getElementById('inline-demo-form').classList.add('hidden');
        document.getElementById('inline-confirmation-text').textContent = summary;
        document.getElementById('inline-demo-confirmation').classList.remove('hidden');
      } else {
        document.getElementById('modal-form-wrapper').classList.add('hidden');
        document.getElementById('modal-confirmation-text').textContent = summary;
        document.getElementById('modal-demo-confirmation').classList.remove('hidden');
      }
    }

    function resetDemoForm(source) {
      if (source === 'inline') {
        document.getElementById('inline-demo-form').reset();
        document.getElementById('inline-demo-form').classList.remove('hidden');
        document.getElementById('inline-demo-confirmation').classList.add('hidden');
      } else {
        document.getElementById('modal-form-wrapper').classList.remove('hidden');
        document.getElementById('modal-demo-confirmation').classList.add('hidden');
      }
    }

    // Clipboard Copy Helper
    function copyText(text, btnEl) {
      const tempInput = document.createElement('input');
      tempInput.value = text;
      document.body.appendChild(tempInput);
      tempInput.select();
      try {
        document.execCommand('copy');
        const original = btnEl.textContent;
        btnEl.textContent = 'Copied!';
        btnEl.classList.add('bg-emerald-100', 'text-emerald-700');
        setTimeout(() => {
          btnEl.textContent = original;
          btnEl.classList.remove('bg-emerald-100', 'text-emerald-700');
        }, 1800);
      } catch (err) {
        // Fallback silently
      }
      document.body.removeChild(tempInput);
    }
  </script>
</body>
</html>
Displaying pondit_innovative_software_solutions_for_business_optimization.html.
