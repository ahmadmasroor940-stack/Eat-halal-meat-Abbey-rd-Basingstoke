```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
    <title>EAT HALAL MEAT | Quality Meets Freshness - Basingstoke</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800;900&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Cinzel', 'serif'],
                    },
                    colors: {
                        obsidian: {
                            950: '#050505',
                            900: '#0A0A0A',
                            850: '#111111',
                            800: '#181818',
                        },
                        deepred: {
                            950: '#3D0000',
                            900: '#5C0000',
                            800: '#8B0000',
                            700: '#A80000',
                        },
                        gold: {
                            500: '#B8860B',
                            400: '#D4AF37',
                            300: '#F3D06B',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #050505;
            color: #FFFFFF;
            overflow-x: hidden;
        }
        .gold-gradient-text {
            background: linear-gradient(135deg, #F3D06B 0%, #D4AF37 50%, #B8860B 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .gold-gradient-bg {
            background: linear-gradient(135deg, #F3D06B 0%, #D4AF37 55%, #B8860B 100%);
        }
        .deepred-gradient-bg {
            background: linear-gradient(135deg, #A80000 0%, #8B0000 55%, #5C0000 100%);
        }
        .hero-radial {
            background: radial-gradient(circle at top right, rgba(168, 0, 0, 0.35), rgba(5, 5, 5, 0.96) 65%), #050505;
        }
        /* Strict Bounded Logo Containers */
        .logo-box-header {
            width: 52px;
            height: 52px;
            border: 1.5px solid #D4AF37;
            border-radius: 12px;
            background: #080808;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }
        .logo-box-hero {
            width: 104px;
            height: 104px;
            border: 2px solid #D4AF37;
            border-radius: 16px;
            background: #080808;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }
        .logo-box-footer {
            width: 68px;
            height: 68px;
            border: 2px solid #D4AF37;
            border-radius: 14px;
            background: #080808;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }
        .logo-img-fit {
            width: 100%;
            height: 100%;
            object-fit: contain;
            display: block;
        }
        /* Strict Product & Counter Image Containers */
        .product-img-frame {
            height: 140px;
            width: 100%;
            overflow: hidden;
            border-bottom: 1px solid rgba(212, 175, 55, 0.3);
            background-color: #0A0A0A;
            position: relative;
        }
        .product-img-frame img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }
        .counter-img-frame {
            height: 240px;
            width: 100%;
            overflow: hidden;
            border: 2px solid #D4AF37;
            border-radius: 16px;
            background-color: #0A0A0A;
            position: relative;
        }
        .counter-img-frame img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }
        /* Hide scrollbar on horizontal tabs */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-obsidian-950 text-white antialiased selection:bg-deepred-800 selection:text-gold-300">

    <!-- STICKY HEADER -->
    <header class="sticky top-0 z-40 bg-obsidian-950/95 backdrop-blur-md border-b border-gold-400/60 shadow-lg">
        <div class="max-w-7xl mx-auto px-3 sm:px-6 h-20 flex items-center justify-between gap-2">
            <!-- Left: Bounded Logo + Brand -->
            <a href="#top" class="flex items-center gap-2.5 sm:gap-3 min-w-0">
                <div class="logo-box-header shadow-md">
                    <img id="header-logo-img" alt="EAT HALAL MEAT Logo" class="logo-img-fit">
                </div>
                <div class="min-w-0">
                    <div class="font-display font-extrabold text-sm sm:text-lg tracking-wider gold-gradient-text truncate">
                        EAT HALAL MEAT
                    </div>
                    <div class="text-[10px] sm:text-xs text-gold-300/80 font-medium tracking-wide truncate">
                        Quality Meets Freshness
                    </div>
                </div>
            </a>

            <!-- Right: Compact Action Buttons -->
            <div class="flex items-center gap-2 shrink-0">
                <button onclick="openPhotoModal()" class="px-2.5 sm:px-3.5 py-2 rounded-xl border border-gold-400 text-gold-300 hover:bg-gold-400/10 text-xs font-bold flex items-center gap-1.5 transition">
                    <i class="fa-solid fa-camera text-gold-400"></i>
                    <span class="hidden sm:inline">Customize Photos</span>
                    <span class="sm:hidden">Photos</span>
                </button>
                <button onclick="openCartDrawer()" class="px-3 sm:px-4 py-2 rounded-xl deepred-gradient-bg border border-gold-400 text-white hover:brightness-110 text-xs font-extrabold flex items-center gap-1.5 shadow-md transition">
                    <i class="fa-solid fa-basket-shopping text-gold-300"></i>
                    <span class="hidden sm:inline">Order Cart</span>
                    <span id="header-cart-badge" class="px-1.5 py-0.5 rounded-full gold-gradient-bg text-obsidian-950 text-[11px] font-black leading-none">
                        0
                    </span>
                </button>
            </div>
        </div>
    </header>

    <!-- HERO BANNER -->
    <section id="top" class="hero-radial border-b border-gold-400/40 py-8 sm:py-14">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                <!-- Left Column: Brand & CTA -->
                <div class="lg:col-span-7 flex flex-col items-center lg:items-start text-center lg:text-left space-y-5">
                    <div class="flex flex-col sm:flex-row items-center gap-4">
                        <div class="logo-box-hero shadow-2xl">
                            <img id="hero-logo-img" alt="EAT HALAL MEAT Emblem" class="logo-img-fit">
                        </div>
                        <div class="space-y-2">
                            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-deepred-900/80 border border-gold-400/60 text-gold-300 text-xs font-bold tracking-wider uppercase">
                                <i class="fa-solid fa-certificate text-gold-400"></i> 100% Certified Halal Butcher
                            </span>
                            <h1 class="font-display text-2xl sm:text-4xl lg:text-5xl font-black leading-tight gold-gradient-text">
                                Fresh Halal Meat, Cut Daily to Perfection
                            </h1>
                        </div>
                    </div>

                    <p class="text-sm sm:text-base text-white/85 max-w-2xl leading-relaxed">
                        Premium fresh Lamb, Mutton, Goat, Beef, and Poultry prepared hygienically to your exact cut preferences in Basingstoke.
                    </p>

                    <!-- Opening Hours & Address Pills -->
                    <div class="w-full grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                        <div class="p-3 rounded-xl bg-obsidian-900/90 border border-gold-400/50 flex items-center gap-3 text-left">
                            <div class="w-9 h-9 rounded-lg deepred-gradient-bg border border-gold-400 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-clock text-gold-300 text-sm"></i>
                            </div>
                            <div>
                                <div class="text-[11px] uppercase tracking-wider text-gold-300 font-bold">Opening Hours</div>
                                <div class="text-xs sm:text-sm font-extrabold text-white">Open 7 Days: 10:00 AM – 8:00 PM</div>
                            </div>
                        </div>

                        <div class="p-3 rounded-xl bg-obsidian-900/90 border border-gold-400/50 flex items-center gap-3 text-left">
                            <div class="w-9 h-9 rounded-lg deepred-gradient-bg border border-gold-400 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-location-dot text-gold-300 text-sm"></i>
                            </div>
                            <div>
                                <div class="text-[11px] uppercase tracking-wider text-gold-300 font-bold">Shop Location</div>
                                <div class="text-xs font-bold text-white leading-snug">Inside Premiere Shop, 600 Abbey Rd, Basingstoke RG24 9ES</div>
                            </div>
                        </div>
                    </div>

                    <!-- Primary Action Buttons -->
                    <div class="w-full sm:w-auto flex flex-col sm:flex-row items-stretch sm:items-center gap-3 pt-2">
                        <a href="https://wa.me/447311696468?text=Assalamu%20Alaikum%20EAT%20HALAL%20MEAT%2C%20I%20would%20like%20to%20place%20an%20order." target="_blank" rel="noopener noreferrer" class="px-6 py-3.5 rounded-xl gold-gradient-bg text-obsidian-950 font-black text-sm sm:text-base flex items-center justify-center gap-2.5 shadow-xl hover:brightness-110 transition">
                            <i class="fa-brands fa-whatsapp text-xl text-deepred-900"></i>
                            <span>Order on WhatsApp</span>
                        </a>
                        <a href="#price-list" class="px-6 py-3.5 rounded-xl deepred-gradient-bg border border-gold-400 text-gold-300 font-extrabold text-sm sm:text-base flex items-center justify-center gap-2 hover:brightness-110 transition">
                            <i class="fa-solid fa-list-ul"></i>
                            <span>View Full Price List</span>
                        </a>
                    </div>
                </div>

                <!-- Right Column: Fresh Meat Counter Showcase -->
                <div class="lg:col-span-5">
                    <div class="p-4 rounded-2xl bg-obsidian-900 border border-gold-400/60 shadow-2xl space-y-3">
                        <div class="flex items-center justify-between">
                            <span class="font-display font-bold text-sm sm:text-base text-gold-300 flex items-center gap-2">
                                <i class="fa-solid fa-store text-deepred-700"></i> Our Fresh Meat Counter
                            </span>
                            <span class="px-2.5 py-0.5 rounded-full bg-deepred-800 border border-gold-400/60 text-[10px] font-extrabold text-gold-300 uppercase">
                                Daily Fresh
                            </span>
                        </div>
                        <div class="counter-img-frame">
                            <img id="hero-counter-img" alt="EAT HALAL MEAT Fresh Display Counter">
                        </div>
                        <div class="flex items-center justify-between text-xs text-white/80 pt-1">
                            <span><i class="fa-solid fa-phone text-gold-400 mr-1"></i> Tel: <strong class="text-gold-300">07311696468</strong></span>
                            <button onclick="openPhotoModal()" class="text-gold-300 underline font-semibold hover:text-white">
                                Change Counter Photo
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- SPECIAL BUNDLE DEALS SECTION -->
    <section id="special-offers" class="py-10 sm:py-14 bg-obsidian-900 border-b border-gold-400/40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
            <div class="text-center max-w-2xl mx-auto mb-8 space-y-2">
                <span class="inline-block px-3.5 py-1 rounded-full deepred-gradient-bg border border-gold-400 text-gold-300 text-xs font-extrabold uppercase tracking-widest">
                    <i class="fa-solid fa-star mr-1"></i> Value Saver Bundles
                </span>
                <h2 class="font-display text-2xl sm:text-4xl font-black gold-gradient-text">
                    Special Bundle Deals
                </h2>
                <p class="text-xs sm:text-sm text-white/75">
                    Tap any special bundle deal below to add it straight to your WhatsApp order basket.
                </p>
            </div>

            <div id="special-offers-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                <!-- Populated by JavaScript -->
            </div>
        </div>
    </section>

    <!-- COMPLETE INTERACTIVE PRICE LIST SECTION -->
    <section id="price-list" class="py-10 sm:py-16 bg-obsidian-950">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
                <div>
                    <span class="text-xs font-extrabold uppercase tracking-widest text-gold-400">
                        Fresh Daily Cuts & Offal
                    </span>
                    <h2 class="font-display text-2xl sm:text-4xl font-black gold-gradient-text mt-1">
                        Complete Shop Price List
                    </h2>
                </div>
                <div class="relative w-full md:w-72">
                    <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-gold-400 text-xs"></i>
                    <input id="search-input" type="text" oninput="renderPriceList()" placeholder="Search cuts (e.g. Chops, Mince)..." class="w-full pl-9 pr-4 py-2.5 rounded-xl bg-obsidian-900 border border-gold-400/50 focus:border-gold-400 focus:outline-none text-xs sm:text-sm text-white placeholder-white/40">
                </div>
            </div>

            <!-- Category Filter Tabs -->
            <div id="category-tabs" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-4 mb-6 border-b border-gold-400/20">
                <!-- Populated by JavaScript -->
            </div>

            <!-- Product Cards Grid -->
            <div id="products-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4 sm:gap-5">
                <!-- Populated by JavaScript -->
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="bg-obsidian-900 border-t-2 border-gold-400 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-center">
                <!-- Brand & Logo -->
                <div class="flex items-center gap-4">
                    <div class="logo-box-footer shadow-lg">
                        <img id="footer-logo-img" alt="EAT HALAL MEAT Footer Logo" class="logo-img-fit">
                    </div>
                    <div>
                        <h3 class="font-display text-lg sm:text-xl font-black gold-gradient-text">EAT HALAL MEAT</h3>
                        <p class="text-xs text-gold-300 font-semibold">Quality Meets Freshness</p>
                        <p class="text-xs text-white/70 mt-1">100% Fresh Halal Butcher — Basingstoke</p>
                    </div>
                </div>

                <!-- Address & Hours -->
                <div class="space-y-2 text-xs sm:text-sm">
                    <div class="flex items-start gap-2.5">
                        <i class="fa-solid fa-location-dot text-gold-400 mt-1"></i>
                        <span class="text-white/90">Inside Premiere Shop, 600 Abbey Rd, Basingstoke RG24 9ES</span>
                    </div>
                    <div class="flex items-center gap-2.5">
                        <i class="fa-solid fa-clock text-gold-400"></i>
                        <span class="text-gold-300 font-bold">Open 7 Days: 10:00 AM – 8:00 PM</span>
                    </div>
                    <div class="flex items-center gap-2.5">
                        <i class="fa-solid fa-phone text-gold-400"></i>
                        <a href="tel:07311696468" class="text-white font-bold hover:text-gold-300">07311696468</a>
                    </div>
                </div>

                <!-- Direct WhatsApp CTA -->
                <div class="flex flex-col sm:flex-row md:flex-col items-stretch sm:items-center md:items-end gap-3">
                    <a href="https://wa.me/447311696468?text=Assalamu%20Alaikum%20EAT%20HALAL%20MEAT%2C%20I%20want%20to%20order." target="_blank" rel="noopener noreferrer" class="px-5 py-3 rounded-xl gold-gradient-bg text-obsidian-950 font-black text-xs sm:text-sm flex items-center justify-center gap-2 shadow-lg hover:brightness-110 transition">
                        <i class="fa-brands fa-whatsapp text-lg text-deepred-900"></i>
                        <span>WhatsApp Order: 07311696468</span>
                    </a>
                    <span class="text-[11px] text-white/50 text-center md:text-right">
                        &copy; 2026 EAT HALAL MEAT. All Rights Reserved.
                    </span>
                </div>
            </div>
        </div>
    </footer>

    <!-- FLOATING MOBILE WHATSAPP ORDER BAR -->
    <div id="floating-cart-bar" class="fixed bottom-4 left-4 right-4 sm:left-auto sm:right-6 sm:w-80 z-30 hidden">
        <button onclick="openCartDrawer()" class="w-full p-3.5 rounded-2xl deepred-gradient-bg border-2 border-gold-400 shadow-2xl flex items-center justify-between text-white">
            <div class="flex items-center gap-2.5">
                <span id="float-count" class="w-7 h-7 rounded-full gold-gradient-bg text-obsidian-950 font-black text-xs flex items-center justify-center">0</span>
                <div class="text-left">
                    <div class="text-xs font-extrabold text-gold-300">View WhatsApp Order</div>
                    <div id="float-total" class="text-xs font-bold text-white">Est. £0.00</div>
                </div>
            </div>
            <span class="px-3 py-1.5 rounded-xl gold-gradient-bg text-obsidian-950 font-black text-xs">
                Order Now <i class="fa-solid fa-arrow-right ml-1"></i>
            </span>
        </button>
    </div>

    <!-- WHATSAPP ORDER CART DRAWER -->
    <div id="cart-drawer" class="fixed inset-0 z-50 hidden">
        <div onclick="closeCartDrawer()" class="absolute inset-0 bg-obsidian-950/85 backdrop-blur-sm"></div>
        <div class="absolute right-0 top-0 bottom-0 w-full max-w-md bg-obsidian-900 border-l-2 border-gold-400 flex flex-col shadow-2xl">
            <!-- Drawer Header -->
            <div class="p-4 sm:p-5 deepred-gradient-bg border-b border-gold-400 flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                    <i class="fa-brands fa-whatsapp text-2xl text-gold-300"></i>
                    <div>
                        <h3 class="font-display font-black text-base sm:text-lg text-white">Your WhatsApp Order</h3>
                        <p class="text-[11px] text-gold-300">Send directly to EAT HALAL MEAT (07311696468)</p>
                    </div>
                </div>
                <button onclick="closeCartDrawer()" class="w-9 h-9 rounded-xl bg-obsidian-950/60 border border-gold-400/60 text-gold-300 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <!-- Cart Items List -->
            <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3">
                <!-- Populated by JavaScript -->
            </div>

            <!-- Drawer Footer -->
            <div class="p-4 sm:p-5 bg-obsidian-950 border-t border-gold-400/60 space-y-3">
                <div class="flex items-center justify-between text-sm">
                    <span class="text-white/80 font-semibold">Estimated Total:</span>
                    <span id="cart-total-price" class="font-display text-xl font-black text-gold-300">£0.00</span>
                </div>
                <input id="customer-note" type="text" placeholder="Optional note (e.g. curry cut, skinless, collection time)..." class="w-full px-3.5 py-2.5 rounded-xl bg-obsidian-900 border border-gold-400/50 text-xs text-white placeholder-white/40 focus:outline-none focus:border-gold-400">
                <div class="grid grid-cols-3 gap-2">
                    <button onclick="clearCart()" class="col-span-1 py-3 rounded-xl border border-deepred-700 text-white/80 hover:bg-deepred-900 text-xs font-bold">
                        Clear
                    </button>
                    <button onclick="sendWhatsAppOrder()" class="col-span-2 py-3 rounded-xl gold-gradient-bg text-obsidian-950 font-black text-xs sm:text-sm flex items-center justify-center gap-2 shadow-lg hover:brightness-110">
                        <i class="fa-brands fa-whatsapp text-lg text-deepred-900"></i>
                        <span>Send Order on WhatsApp</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- PHOTO & LOGO CUSTOMIZER MODAL -->
    <div id="photo-modal" class="fixed inset-0 z-50 hidden">
        <div onclick="closePhotoModal()" class="absolute inset-0 bg-obsidian-950/90 backdrop-blur-sm"></div>
        <div class="relative z-10 max-w-4xl mx-auto my-3 sm:my-6 bg-obsidian-900 border-2 border-gold-400 rounded-2xl flex flex-col max-h-[92vh] shadow-2xl overflow-hidden">
            <!-- Modal Header -->
            <div class="p-4 sm:p-5 deepred-gradient-bg border-b border-gold-400 flex items-center justify-between gap-3">
                <div>
                    <h3 class="font-display font-black text-base sm:text-xl text-gold-300">
                        <i class="fa-solid fa-images mr-1.5"></i> Shop Logo & Product Photos
                    </h3>
                    <p class="text-xs text-white/90 mt-0.5">
                        Upload your real logo, counter photo, and meat photos—then download your complete standalone website.
                    </p>
                </div>
                <button onclick="closePhotoModal()" class="w-9 h-9 rounded-xl bg-obsidian-950/70 border border-gold-400 text-gold-300 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <!-- Export Banner -->
            <div class="p-4 bg-obsidian-850 border-b border-gold-400/40 flex flex-col sm:flex-row items-center justify-between gap-3">
                <div class="text-xs text-white/85 space-y-0.5 text-center sm:text-left">
                    <div class="font-extrabold text-gold-300">Save Your Website Permanently With All Photos:</div>
                    <div>Photos auto-compress & save in your browser. Click the gold button to export an <code class="text-gold-300">index.html</code> file containing every photo inside.</div>
                </div>
                <button onclick="downloadStandaloneWebsite()" class="w-full sm:w-auto px-4 py-3 rounded-xl gold-gradient-bg text-obsidian-950 font-black text-xs sm:text-sm flex items-center justify-center gap-2 shrink-0 shadow-lg hover:brightness-110">
                    <i class="fa-solid fa-download text-deepred-900"></i>
                    <span>Download Website with All Photos</span>
                </button>
            </div>

            <!-- Scrollable Upload List -->
            <div id="photo-modal-body" class="flex-1 overflow-y-auto p-4 sm:p-5 space-y-6">
                <!-- Populated by JavaScript -->
            </div>

            <!-- Modal Footer -->
            <div class="p-4 bg-obsidian-950 border-t border-gold-400/50 flex flex-wrap items-center justify-between gap-2">
                <button onclick="resetAllPhotos()" class="px-3.5 py-2 rounded-xl border border-deepred-700 text-white/80 hover:bg-deepred-900 text-xs font-bold">
                    Reset All Photos
                </button>
                <div class="flex items-center gap-2">
                    <button onclick="closePhotoModal()" class="px-4 py-2 rounded-xl border border-gold-400 text-gold-300 text-xs font-bold">
                        Done & View Site
                    </button>
                    <button onclick="downloadStandaloneWebsite()" class="px-4 py-2 rounded-xl gold-gradient-bg text-obsidian-950 text-xs font-black">
                        Download HTML
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- TOAST NOTIFICATION -->
    <div id="toast-box" class="fixed top-24 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-opacity duration-300">
        <div class="px-4 py-2.5 rounded-xl deepred-gradient-bg border border-gold-400 text-white text-xs sm:text-sm font-extrabold shadow-2xl flex items-center gap-2">
            <i class="fa-solid fa-circle-check text-gold-300"></i>
            <span id="toast-text">Saved!</span>
        </div>
    </div>

    <!-- BAKED STANDALONE PHOTOS DICTIONARY -->
    <script id="baked-photos-data" type="application/json">{}</script>

    <script>
        // =========================================================================
        // 1. CATALOG DATA (EXACT ITEMS, PRICES & SPECIAL OFFERS)
        // =========================================================================
        const CATEGORIES = ['All', 'Lamb', 'Mutton', 'Goat', 'Beef & Offal', 'Poultry'];

        const PRODUCTS = [
            // LAMB
            { id: 'lamb-leg', category: 'Lamb', name: 'Lamb Leg', price: 13.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'lamb-shoulder', category: 'Lamb', name: 'Lamb Shoulder', price: 13.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'lamb-chops', category: 'Lamb', name: 'Lamb Chops', price: 13.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'lamb-rib', category: 'Lamb', name: 'Lamb Rib', price: 7.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'lamb-mince', category: 'Lamb', name: 'Lamb Mince', price: 11.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'lamb-mix', category: 'Lamb', name: 'Lamb Mix', price: 12.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'lamb-neck', category: 'Lamb', name: 'Lamb Neck', price: 11.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'lamb-boneless', category: 'Lamb', name: 'Lamb Boneless', price: 20.99, unit: 'per kg', deal: null, dealPrice: null },

            // MUTTON
            { id: 'mutton-leg', category: 'Mutton', name: 'Mutton Leg', price: 12.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'mutton-shoulder', category: 'Mutton', name: 'Mutton Shoulder', price: 12.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'mutton-chops', category: 'Mutton', name: 'Mutton Chops', price: 10.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'mutton-rib', category: 'Mutton', name: 'Mutton Rib', price: 6.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'mutton-mince', category: 'Mutton', name: 'Mutton Mince', price: 10.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'mutton-mix', category: 'Mutton', name: 'Mutton Mix', price: 10.99, unit: 'per kg', deal: '2kg for £18', dealPrice: 18.00 },
            { id: 'mutton-neck', category: 'Mutton', name: 'Mutton Neck', price: 9.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'mutton-boneless', category: 'Mutton', name: 'Mutton Boneless', price: 18.99, unit: 'per kg', deal: null, dealPrice: null },

            // GOAT
            { id: 'goat-leg', category: 'Goat', name: 'Goat Leg', price: 15.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'goat-shoulder', category: 'Goat', name: 'Goat Shoulder', price: 15.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'goat-chops', category: 'Goat', name: 'Goat Chops', price: 13.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'goat-rib', category: 'Goat', name: 'Goat Rib', price: 10.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'goat-mix', category: 'Goat', name: 'Goat Mix', price: 13.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'goat-neck', category: 'Goat', name: 'Goat Neck', price: 13.99, unit: 'per kg', deal: null, dealPrice: null },

            // BEEF & OFFAL
            { id: 'lamb-stomach', category: 'Beef & Offal', name: 'Lamb Stomach', price: 3.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'lamb-liver', category: 'Beef & Offal', name: 'Lamb Liver', price: 5.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'lamb-heart', category: 'Beef & Offal', name: 'Lamb Heart', price: 5.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'cow-feet', category: 'Beef & Offal', name: 'Cow Feet', price: 3.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'oxtail', category: 'Beef & Offal', name: 'Oxtail', price: 12.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'cow-trap', category: 'Beef & Offal', name: 'Cow Trap', price: 5.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'beef-boneless', category: 'Beef & Offal', name: 'Beef Boneless', price: 12.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'beef-mince', category: 'Beef & Offal', name: 'Beef Mince', price: 12.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'beef-with-bone', category: 'Beef & Offal', name: 'Beef with Bone', price: 10.99, unit: 'per kg', deal: '2kg for £18', dealPrice: 18.00 },

            // POULTRY
            { id: 'medium-chicken', category: 'Poultry', name: 'Medium Chicken', price: 5.99, unit: 'each', deal: '3 for £16', dealPrice: 16.00 },
            { id: 'chicken-leg', category: 'Poultry', name: 'Chicken Leg', price: 5.99, unit: 'per kg', deal: '5kg for £14', dealPrice: 14.00 },
            { id: 'chicken-mid-wing', category: 'Poultry', name: 'Chicken Mid Wing', price: 4.99, unit: 'per kg', deal: '3kg for £12', dealPrice: 12.00 },
            { id: 'chicken-boneless', category: 'Poultry', name: 'Chicken Boneless', price: 6.99, unit: 'per kg', deal: '5kg for £24.99', dealPrice: 24.99 },
            { id: 'marinated-chicken', category: 'Poultry', name: 'Marinated Chicken', price: 6.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'hard-chicken', category: 'Poultry', name: 'Hard Chicken', price: 4.99, unit: 'each', deal: '3 for £12', dealPrice: 12.00 },
            { id: 'smoked-chicken', category: 'Poultry', name: 'Smoked Chicken', price: 7.99, unit: 'each', deal: '3 for £15', dealPrice: 15.00 },
            { id: 'chicken-liver', category: 'Poultry', name: 'Chicken Liver', price: 6.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'chicken-heart', category: 'Poultry', name: 'Chicken Heart', price: 6.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'chicken-gizzard', category: 'Poultry', name: 'Chicken Gizzard', price: 6.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'chicken-feet', category: 'Poultry', name: 'Chicken Feet', price: 6.99, unit: 'per kg', deal: null, dealPrice: null },
            { id: 'smoked-turkey', category: 'Poultry', name: 'Smoked Turkey', price: 7.99, unit: 'per kg', deal: null, dealPrice: null }
        ];

        // =========================================================================
        // 2. RED, GOLD & OBSIDIAN BLACK SVG FALLBACK GENERATORS
        // =========================================================================
        function createDefaultLogoSVG() {
            const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200">
                <rect width="200" height="200" fill="#080808"/>
                <circle cx="100" cy="82" r="54" fill="none" stroke="#D4AF37" stroke-width="2" stroke-dasharray="4 4"/>
                <path d="M55 112 L135 66 L152 94 L72 136 Z" fill="#A80000" stroke="#F3D06B" stroke-width="2"/>
                <rect x="34" y="114" width="34" height="14" rx="6" transform="rotate(-29 34 114)" fill="#8B0000" stroke="#D4AF37" stroke-width="2"/>
                <circle cx="136" cy="82" r="4" fill="#080808"/>
                <text x="100" y="164" text-anchor="middle" fill="#F3D06B" font-family="sans-serif" font-weight="900" font-size="16" letter-spacing="1">EAT HALAL MEAT</text>
                <text x="100" y="180" text-anchor="middle" fill="#D4AF37" font-family="sans-serif" font-weight="600" font-size="9" letter-spacing="1.5">QUALITY MEETS FRESHNESS</text>
            </svg>`;
            return 'data:image/svg+xml;utf8,' + encodeURIComponent(svg);
        }

        function createDefaultCounterSVG() {
            const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 300">
                <defs>
                    <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
                        <stop offset="0%" stop-color="#181818"/>
                        <stop offset="50%" stop-color="#3D0000"/>
                        <stop offset="100%" stop-color="#080808"/>
                    </linearGradient>
                </defs>
                <rect width="600" height="300" fill="url(#bg)"/>
                <rect x="40" y="55" width="520" height="190" rx="18" fill="#0A0A0A" stroke="#D4AF37" stroke-width="2.5"/>
                <line x1="40" y1="120" x2="560" y2="120" stroke="#D4AF37" stroke-width="1.5" stroke-opacity="0.5"/>
                <rect x="70" y="140" width="100" height="75" rx="10" fill="#8B0000" stroke="#F3D06B" stroke-width="1.5"/>
                <rect x="190" y="140" width="100" height="75" rx="10" fill="#A80000" stroke="#F3D06B" stroke-width="1.5"/>
                <rect x="310" y="140" width="100" height="75" rx="10" fill="#8B0000" stroke="#F3D06B" stroke-width="1.5"/>
                <rect x="430" y="140" width="100" height="75" rx="10" fill="#A80000" stroke="#F3D06B" stroke-width="1.5"/>
                <text x="300" y="95" text-anchor="middle" fill="#F3D06B" font-family="serif" font-weight="800" font-size="22" letter-spacing="2">EAT HALAL MEAT COUNTER</text>
                <text x="300" y="232" text-anchor="middle" fill="#D4AF37" font-family="sans-serif" font-weight="700" font-size="12" letter-spacing="2">FRESH HALAL LAMB • MUTTON • GOAT • BEEF • POULTRY</text>
            </svg>`;
            return 'data:image/svg+xml;utf8,' + encodeURIComponent(svg);
        }

        function createProductFallbackSVG(title, category) {
            const safeTitle = title.replace(/&/g, '&amp;');
            const safeCat = category.replace(/&/g, '&amp;');
            const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 220">
                <defs>
                    <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
                        <stop offset="0%" stop-color="#2B0000"/>
                        <stop offset="55%" stop-color="#6E0000"/>
                        <stop offset="100%" stop-color="#0A0A0A"/>
                    </linearGradient>
                </defs>
                <rect width="400" height="220" fill="url(#g)"/>
                <circle cx="200" cy="86" r="36" fill="#080808" stroke="#D4AF37" stroke-width="2"/>
                <path d="M180 96 L216 74 L224 88 L188 108 Z" fill="#A80000" stroke="#F3D06B" stroke-width="1.5"/>
                <text x="200" y="148" text-anchor="middle" fill="#F3D06B" font-family="sans-serif" font-weight="800" font-size="17">${safeTitle}</text>
                <text x="200" y="170" text-anchor="middle" fill="#D4AF37" font-family="sans-serif" font-weight="600" font-size="11" letter-spacing="2">${safeCat.toUpperCase()} • FRESH HALAL</text>
            </svg>`;
            return 'data:image/svg+xml;utf8,' + encodeURIComponent(svg);
        }

        // =========================================================================
        // 3. INDEXEDDB + BAKED HTML PHOTO STORAGE ENGINE
        // =========================================================================
        const DB_NAME = 'EatHalalMeatDB';
        const STORE_NAME = 'shopPhotos';
        let savedPhotos = {};

        // Hydrate immediately from baked JSON if present
        (function hydrateBakedPhotos() {
            try {
                const el = document.getElementById('baked-photos-data');
                if (el && el.textContent.trim()) {
                    const parsed = JSON.parse(el.textContent.trim());
                    if (parsed && typeof parsed === 'object') {
                        savedPhotos = { ...parsed };
                    }
                }
            } catch (e) {}
        })();

        function openDB() {
            return new Promise((resolve, reject) => {
                if (!window.indexedDB) return reject(new Error('No IndexedDB'));
                const req = indexedDB.open(DB_NAME, 1);
                req.onupgradeneeded = (e) => {
                    const db = e.target.result;
                    if (!db.objectStoreNames.contains(STORE_NAME)) {
                        db.createObjectStore(STORE_NAME);
                    }
                };
                req.onsuccess = (e) => resolve(e.target.result);
                req.onerror = (e) => reject(e.target.error);
            });
        }

        async function loadPhotosFromDB() {
            try {
                const db = await openDB();
                return await new Promise((resolve) => {
                    const tx = db.transaction(STORE_NAME, 'readonly');
                    const store = tx.objectStore(STORE_NAME);
                    const req = store.openCursor();
                    const result = {};
                    req.onsuccess = (e) => {
                        const cursor = e.target.result;
                        if (cursor) {
                            result[cursor.key] = cursor.value;
                            cursor.continue();
                        } else {
                            resolve(result);
                        }
                    };
                    req.onerror = () => resolve({});
                });
            } catch (e) {
                return {};
            }
        }

        async function savePhotoToDB(key, dataUrl) {
            try {
                const db = await openDB();
                await new Promise((resolve) => {
                    const tx = db.transaction(STORE_NAME, 'readwrite');
                    tx.objectStore(STORE_NAME).put(dataUrl, key);
                    tx.oncomplete = () => resolve();
                    tx.onerror = () => resolve();
                });
            } catch (e) {}
        }

        async function deletePhotoFromDB(key) {
            try {
                const db = await openDB();
                await new Promise((resolve) => {
                    const tx = db.transaction(STORE_NAME, 'readwrite');
                    tx.objectStore(STORE_NAME).delete(key);
                    tx.oncomplete = () => resolve();
                });
            } catch (e) {}
        }

        async function clearAllPhotosInDB() {
            try {
                const db = await openDB();
                await new Promise((resolve) => {
                    const tx = db.transaction(STORE_NAME, 'readwrite');
                    tx.objectStore(STORE_NAME).clear();
                    tx.oncomplete = () => resolve();
                });
            } catch (e) {}
        }

        // Compress image via Canvas (max 600px, JPEG 0.78 / PNG for logo)
        function handlePhotoSelect(event, key) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = async function() {
                    const canvas = document.createElement('canvas');
                    const maxDim = key === 'logo' ? 400 : 600;
                    let w = img.width;
                    let h = img.height;

                    if (w > maxDim || h > maxDim) {
                        if (w > h) {
                            h = Math.round((h * maxDim) / w);
                            w = maxDim;
                        } else {
                            w = Math.round((w * maxDim) / h);
                            h = maxDim;
                        }
                    }

                    canvas.width = w;
                    canvas.height = h;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, w, h);

                    const compressed = key === 'logo'
                        ? canvas.toDataURL('image/png')
                        : canvas.toDataURL('image/jpeg', 0.78);

                    savedPhotos[key] = compressed;
                    await savePhotoToDB(key, compressed);

                    refreshAllImages();
                    renderPhotoModalBody();
                    showToast('Photo saved! Click "Download Website with All Photos" when done.');
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        async function removeSinglePhoto(key) {
            delete savedPhotos[key];
            await deletePhotoFromDB(key);
            refreshAllImages();
            renderPhotoModalBody();
            showToast('Photo reset to default.');
        }

        async function resetAllPhotos() {
            savedPhotos = {};
            await clearAllPhotosInDB();
            const bakedEl = document.getElementById('baked-photos-data');
            if (bakedEl) bakedEl.textContent = '{}';
            refreshAllImages();
            renderPhotoModalBody();
            showToast('All photos reset.');
        }

        function downloadStandaloneWebsite() {
            try {
                const clone = document.documentElement.cloneNode(true);
                const modal = clone.querySelector('#photo-modal');
                if (modal) modal.classList.add('hidden');
                const drawer = clone.querySelector('#cart-drawer');
                if (drawer) drawer.classList.add('hidden');

                const bakedScript = clone.querySelector('#baked-photos-data');
                if (bakedScript) {
                    bakedScript.textContent = JSON.stringify(savedPhotos);
                }

                const htmlContent = '<!DOCTYPE html>\n' + clone.outerHTML;
                const blob = new Blob([htmlContent], { type: 'text/html;charset=utf-8' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = 'index.html';
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                URL.revokeObjectURL(url);

                const count = Object.keys(savedPhotos).length;
                showToast(`Downloaded index.html with ${count} embedded photo(s)!`);
            } catch (err) {
                showToast('Could not export file. Please try again.');
            }
        }

        // =========================================================================
        // 4. UI RENDERING (OFFERS, PRICE LIST, LOGO & COUNTER)
        // =========================================================================
        let activeCategory = 'All';
        let cart = [];

        function getLogoSrc() {
            return savedPhotos['logo'] || createDefaultLogoSVG();
        }

        function getCounterSrc() {
            return savedPhotos['counter'] || createDefaultCounterSVG();
        }

        function getProductSrc(product) {
            return savedPhotos[product.id] || createProductFallbackSVG(product.name, product.category);
        }

        function refreshAllImages() {
            const logoSrc = getLogoSrc();
            ['header-logo-img', 'hero-logo-img', 'footer-logo-img'].forEach(id => {
                const el = document.getElementById(id);
                if (el) el.src = logoSrc;
            });

            const counterEl = document.getElementById('hero-counter-img');
            if (counterEl) counterEl.src = getCounterSrc();

            renderSpecialOffers();
            renderPriceList();
        }

        function renderSpecialOffers() {
            const container = document.getElementById('special-offers-grid');
            if (!container) return;

            const offerProducts = PRODUCTS.filter(p => p.deal !== null);
            container.innerHTML = offerProducts.map(p => `
                <div class="rounded-2xl bg-obsidian-950 border-2 border-gold-400 overflow-hidden shadow-xl flex flex-col justify-between">
                    <div>
                        <div class="product-img-frame">
                            <img src="${getProductSrc(p)}" alt="${p.name}">
                            <span class="absolute top-2.5 left-2.5 px-2.5 py-1 rounded-lg gold-gradient-bg text-obsidian-950 text-[10px] font-black uppercase tracking-wider shadow">
                                SPECIAL OFFER
                            </span>
                        </div>
                        <div class="p-4 space-y-2">
                            <div class="text-[11px] font-bold uppercase tracking-wider text-gold-400">${p.category}</div>
                            <h3 class="font-display text-base font-extrabold text-white">${p.name}</h3>
                            <div class="flex items-baseline justify-between pt-1">
                                <span class="text-xs text-white/70">Single: <strong class="text-white">£${p.price.toFixed(2)}</strong></span>
                                <span class="px-2.5 py-1 rounded-lg deepred-gradient-bg border border-gold-400 text-gold-300 text-xs font-black">
                                    ${p.deal}
                                </span>
                            </div>
                        </div>
                    </div>
                    <div class="px-4 pb-4 grid grid-cols-2 gap-2">
                        <button onclick="addToCart('${p.id}', false)" class="py-2 px-2 rounded-xl bg-obsidian-900 border border-gold-400/60 text-gold-300 hover:bg-obsidian-800 text-[11px] font-bold transition">
                            + 1 (£${p.price.toFixed(2)})
                        </button>
                        <button onclick="addToCart('${p.id}', true)" class="py-2 px-2 rounded-xl gold-gradient-bg text-obsidian-950 hover:brightness-110 text-[11px] font-black transition">
                            + Bundle Deal
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function renderCategoryTabs() {
            const container = document.getElementById('category-tabs');
            if (!container) return;

            container.innerHTML = CATEGORIES.map(cat => {
                const isActive = cat === activeCategory;
                const cls = isActive
                    ? 'gold-gradient-bg text-obsidian-950 font-black border-gold-300'
                    : 'bg-obsidian-900 text-gold-300 border-gold-400/40 hover:border-gold-400 font-bold';
                return `
                    <button onclick="selectCategory('${cat}')" class="px-4 py-2 rounded-xl border text-xs sm:text-sm whitespace-nowrap transition ${cls}">
                        ${cat}
                    </button>
                `;
            }).join('');
        }

        function selectCategory(cat) {
            activeCategory = cat;
            renderCategoryTabs();
            renderPriceList();
        }

        function renderPriceList() {
            const grid = document.getElementById('products-grid');
            const searchInput = document.getElementById('search-input');
            if (!grid) return;

            const query = searchInput ? searchInput.value.trim().toLowerCase() : '';
            const filtered = PRODUCTS.filter(p => {
                const matchesCat = activeCategory === 'All' || p.category === activeCategory;
                const matchesQuery = !query || p.name.toLowerCase().includes(query) || p.category.toLowerCase().includes(query);
                return matchesCat && matchesQuery;
            });

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full py-12 text-center rounded-2xl bg-obsidian-900 border border-gold-400/40">
                        <p class="text-sm text-gold-300 font-bold">No matching meat cuts found.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(p => `
                <div class="rounded-2xl bg-obsidian-900 border border-gold-400/50 hover:border-gold-400 overflow-hidden shadow-lg flex flex-col justify-between transition">
                    <div>
                        <div class="product-img-frame">
                            <img src="${getProductSrc(p)}" alt="${p.name}">
                            <span class="absolute top-2 left-2 px-2 py-0.5 rounded-md bg-obsidian-950/85 border border-gold-400/60 text-gold-300 text-[10px] font-bold">
                                ${p.category}
                            </span>
                            ${p.deal ? `
                                <span class="absolute bottom-2 right-2 px-2.5 py-0.5 rounded-md gold-gradient-bg text-obsidian-950 text-[10px] font-black shadow">
                                    ${p.deal}
                                </span>
                            ` : ''}
                        </div>
                        <div class="p-4">
                            <div class="flex items-start justify-between gap-2">
                                <h3 class="font-bold text-sm sm:text-base text-white leading-snug">${p.name}</h3>
                                <div class="text-right shrink-0">
                                    <div class="font-display text-base sm:text-lg font-black text-gold-300">£${p.price.toFixed(2)}</div>
                                    <div class="text-[10px] text-white/60">${p.unit}</div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="px-4 pb-4 space-y-2">
                        <button onclick="addToCart('${p.id}', false)" class="w-full py-2.5 px-3 rounded-xl deepred-gradient-bg border border-gold-400/80 hover:brightness-110 text-white text-xs font-extrabold flex items-center justify-center gap-1.5 transition">
                            <i class="fa-solid fa-plus text-gold-300"></i>
                            <span>Add to WhatsApp Order</span>
                        </button>
                        ${p.deal ? `
                            <button onclick="addToCart('${p.id}', true)" class="w-full py-2 px-3 rounded-xl gold-gradient-bg hover:brightness-110 text-obsidian-950 text-xs font-black flex items-center justify-center gap-1.5 transition">
                                <i class="fa-solid fa-tag text-deepred-900"></i>
                                <span>Add Offer: ${p.deal}</span>
                            </button>
                        ` : ''}
                    </div>
                </div>
            `).join('');
        }

        // =========================================================================
        // 5. WHATSAPP ORDER CART LOGIC
        // =========================================================================
        function addToCart(productId, isBundle) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;

            const key = isBundle ? `${productId}-bundle` : productId;
            const label = isBundle ? `${product.name} (${product.deal})` : `${product.name} (${product.unit})`;
            const unitPrice = isBundle && product.dealPrice ? product.dealPrice : product.price;

            const existing = cart.find(item => item.key === key);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ key, label, unitPrice, qty: 1 });
            }

            updateCartUI();
            showToast(`Added: ${label}`);
        }

        function changeCartQty(key, delta) {
            const idx = cart.findIndex(i => i.key === key);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function clearCart() {
            cart = [];
            updateCartUI();
        }

        function updateCartUI() {
            const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalCost = cart.reduce((sum, item) => sum + item.qty * item.unitPrice, 0);

            const badge = document.getElementById('header-cart-badge');
            if (badge) badge.textContent = totalItems;

            const floatBar = document.getElementById('floating-cart-bar');
            const floatCount = document.getElementById('float-count');
            const floatTotal = document.getElementById('float-total');
            if (floatBar) {
                if (totalItems > 0) {
                    floatBar.classList.remove('hidden');
                    if (floatCount) floatCount.textContent = totalItems;
                    if (floatTotal) floatTotal.textContent = `Est. £${totalCost.toFixed(2)}`;
                } else {
                    floatBar.classList.add('hidden');
                }
            }

            const totalPriceEl = document.getElementById('cart-total-price');
            if (totalPriceEl) totalPriceEl.textContent = `£${totalCost.toFixed(2)}`;

            const listEl = document.getElementById('cart-items-container');
            if (!listEl) return;

            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="py-12 text-center space-y-2">
                        <i class="fa-solid fa-basket-shopping text-3xl text-gold-400/50"></i>
                        <p class="text-sm font-bold text-gold-300">Your order basket is empty</p>
                        <p class="text-xs text-white/60">Tap "+ Add to WhatsApp Order" on any item to build your list.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="p-3 rounded-xl bg-obsidian-950 border border-gold-400/40 flex items-center justify-between gap-3">
                    <div class="min-w-0">
                        <div class="text-xs sm:text-sm font-bold text-white truncate">${item.label}</div>
                        <div class="text-xs text-gold-300 font-extrabold">£${(item.unitPrice * item.qty).toFixed(2)}</div>
                    </div>
                    <div class="flex items-center gap-2 shrink-0">
                        <button onclick="changeCartQty('${item.key}', -1)" class="w-7 h-7 rounded-lg bg-obsidian-900 border border-gold-400/60 text-gold-300 font-black text-xs">-</button>
                        <span class="text-xs font-black w-5 text-center">${item.qty}</span>
                        <button onclick="changeCartQty('${item.key}', 1)" class="w-7 h-7 rounded-lg deepred-gradient-bg border border-gold-400 text-white font-black text-xs">+</button>
                    </div>
                </div>
            `).join('');
        }

        function sendWhatsAppOrder() {
            if (cart.length === 0) {
                showToast('Please add at least one item to your order first.');
                return;
            }
            const noteEl = document.getElementById('customer-note');
            const note = noteEl ? noteEl.value.trim() : '';
            const totalCost = cart.reduce((sum, item) => sum + item.qty * item.unitPrice, 0);

            let lines = [
                'Assalamu Alaikum EAT HALAL MEAT,',
                'I would like to place the following order:',
                ''
            ];
            cart.forEach((item, idx) => {
                lines.push(`${idx + 1}. ${item.label} x ${item.qty} = £${(item.unitPrice * item.qty).toFixed(2)}`);
            });
            lines.push('');
            lines.push(`Estimated Total: £${totalCost.toFixed(2)}`);
            if (note) {
                lines.push(`Cut / Order Note: ${note}`);
            }

            const message = encodeURIComponent(lines.join('\n'));
            window.open(`https://wa.me/447311696468?text=${message}`, '_blank', 'noopener,noreferrer');
        }

        function openCartDrawer() {
            const el = document.getElementById('cart-drawer');
            if (el) el.classList.remove('hidden');
        }

        function closeCartDrawer() {
            const el = document.getElementById('cart-drawer');
            if (el) el.classList.add('hidden');
        }

        // =========================================================================
        // 6. PHOTO CUSTOMIZER MODAL RENDERING
        // =========================================================================
        function openPhotoModal() {
            renderPhotoModalBody();
            const el = document.getElementById('photo-modal');
            if (el) el.classList.remove('hidden');
        }

        function closePhotoModal() {
            const el = document.getElementById('photo-modal');
            if (el) el.classList.add('hidden');
        }

        function renderPhotoModalBody() {
            const body = document.getElementById('photo-modal-body');
            if (!body) return;

            let html = `
                <div>
                    <h4 class="font-display text-sm font-black text-gold-300 uppercase tracking-wider mb-3">
                        1. Brand Logo & Shop Counter
                    </h4>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        ${renderPhotoUploadRow('logo', 'Official Shop Logo', getLogoSrc(), Boolean(savedPhotos['logo']))}
                        ${renderPhotoUploadRow('counter', 'Fresh Meat Counter Photo', getCounterSrc(), Boolean(savedPhotos['counter']))}
                    </div>
                </div>
            `;

            const groups = ['Lamb', 'Mutton', 'Goat', 'Beef & Offal', 'Poultry'];
            groups.forEach((group, index) => {
                const items = PRODUCTS.filter(p => p.category === group);
                html += `
                    <div>
                        <h4 class="font-display text-sm font-black text-gold-300 uppercase tracking-wider mb-3">
                            ${index + 2}. ${group} Cuts (${items.length})
                        </h4>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            ${items.map(p => renderPhotoUploadRow(p.id, `${p.name} (£${p.price.toFixed(2)})`, getProductSrc(p), Boolean(savedPhotos[p.id]))).join('')}
                        </div>
                    </div>
                `;
            });

            body.innerHTML = html;
        }

        function renderPhotoUploadRow(key, label, previewSrc, isCustom) {
            return `
                <div class="p-3 rounded-xl bg-obsidian-950 border ${isCustom ? 'border-gold-400' : 'border-gold-400/30'} flex items-center justify-between gap-3">
                    <div class="flex items-center gap-3 min-w-0">
                        <div class="w-12 h-12 rounded-lg border border-gold-400/60 bg-obsidian-900 overflow-hidden shrink-0">
                            <img src="${previewSrc}" alt="${label}" class="w-full h-full ${key === 'logo' ? 'object-contain' : 'object-cover'}">
                        </div>
                        <div class="min-w-0">
                            <div class="text-xs font-bold text-white truncate">${label}</div>
                            <div class="text-[10px] ${isCustom ? 'text-gold-300 font-bold' : 'text-white/50'}">
                                ${isCustom ? 'Custom photo saved' : 'Default graphic'}
                            </div>
                        </div>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <label class="cursor-pointer px-2.5 py-1.5 rounded-lg deepred-gradient-bg border border-gold-400 text-gold-300 text-[11px] font-extrabold hover:brightness-110">
                            Select
                            <input type="file" accept="image/*" class="hidden" onchange="handlePhotoSelect(event, '${key}')">
                        </label>
                        ${isCustom ? `
                            <button onclick="removeSinglePhoto('${key}')" title="Reset" class="w-7 h-7 rounded-lg bg-obsidian-900 border border-deepred-700 text-white/80 text-xs flex items-center justify-center">
                                <i class="fa-solid fa-trash-can"></i>
                            </button>
                        ` : ''}
                    </div>
                </div>
            `;
        }

        let toastTimer = null;
        function showToast(msg) {
            const box = document.getElementById('toast-box');
            const text = document.getElementById('toast-text');
            if (!box || !text) return;

            text.textContent = msg;
            box.classList.remove('opacity-0');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.add('opacity-0');
            }, 2600);
        }

        // =========================================================================
        // 7. INITIALIZATION
        // =========================================================================
        window.addEventListener('DOMContentLoaded', async () => {
            renderCategoryTabs();
            refreshAllImages();
            updateCartUI();

            const dbPhotos = await loadPhotosFromDB();
            if (Object.keys(dbPhotos).length > 0) {
                savedPhotos = { ...savedPhotos, ...dbPhotos };
                refreshAllImages();
            } else if (Object.keys(savedPhotos).length > 0) {
                for (const [k, v] of Object.entries(savedPhotos)) {
                    await savePhotoToDB(k, v);
                }
            }
        });
    </script>
</body>
</html>
```
