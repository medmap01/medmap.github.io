# medmap.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NC MedFinder | North Carolina Interactive County Medicine Locator</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome for Medical & UI Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        medical: {
                            50: '#f0fdfa',
                            100: '#ccfbf1',
                            500: '#14b8a6',
                            600: '#0d9488',
                            700: '#0f766e',
                            900: '#134e4a',
                        },
                        wakeblue: {
                            50: '#eff6ff',
                            600: '#1d4ed8',
                            800: '#1e40af',
                            900: '#1e3a8a',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }

        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Crisp SVG Map Interactions & Zero-Jitter Pin Styling */
        #wakeSvgCanvas {
            touch-action: none;
            user-select: none;
            cursor: grab;
        }
        #wakeSvgCanvas:active {
            cursor: grabbing;
        }

        .county-poly {
            cursor: pointer;
            transition: fill 0.22s ease, stroke 0.22s ease, stroke-width 0.22s ease, opacity 0.22s ease;
        }
        .county-poly:hover {
            filter: brightness(0.98);
        }

        .pharmacy-pin-group {
            cursor: pointer;
        }
        .pharmacy-pin-visual {
            transition: transform 0.18s cubic-bezier(0.34, 1.56, 0.64, 1);
            pointer-events: none;
        }
        .pharmacy-pin-group:hover .pharmacy-pin-visual,
        .pharmacy-pin-group.is-selected .pharmacy-pin-visual {
            transform: scale(1.24);
        }
        .pharmacy-pin-group * {
            pointer-events: none;
        }
        .pharmacy-pin-group .pin-hit-target {
            pointer-events: all;
        }

        @keyframes svgPulse {
            0% { r: 10; opacity: 0.72; }
            75% { r: 24; opacity: 0; }
            100% { r: 24; opacity: 0; }
        }
        .pin-pulse-circle {
            animation: svgPulse 2.1s infinite ease-out;
            pointer-events: none;
        }

        .halo-label {
            paint-order: stroke fill;
            stroke: rgba(255, 255, 255, 0.92);
            stroke-width: 2.8px;
            stroke-linejoin: round;
            stroke-linecap: round;
            pointer-events: none;
        }
        .halo-label-strong {
            paint-order: stroke fill;
            stroke: rgba(255, 255, 255, 0.96);
            stroke-width: 3.4px;
            stroke-linejoin: round;
            stroke-linecap: round;
            pointer-events: none;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased flex flex-col h-screen overflow-hidden">

    <!-- Top Navigation & Search Header -->
    <header class="bg-white border-b border-slate-200 z-30 shrink-0 shadow-xs">
        <div class="max-w-full mx-auto px-4 py-2.5 flex flex-wrap items-center justify-between gap-3">
            <!-- Brand Logo -->
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-medical-600 to-wakeblue-800 flex items-center justify-center text-white shadow-md">
                    <i class="fa-solid fa-staff-snake text-lg"></i>
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <h1 class="text-lg font-extrabold tracking-tight text-slate-900">NC MedFinder</h1>
                        <span class="hidden sm:inline-flex items-center px-2 py-0.5 rounded-full text-[11px] font-semibold bg-wakeblue-50 text-wakeblue-800 border border-blue-200">
                            North Carolina • All 100 Counties
                        </span>
                    </div>
                    <p class="text-xs text-slate-500 hidden sm:block">Live prescription & OTC pharmacy inventory across all 100 North Carolina counties</p>
                </div>
            </div>

            <!-- Medication Search Input with Autocomplete -->
            <div class="relative flex-1 max-w-xl order-3 md:order-2 w-full md:w-auto">
                <div class="relative flex items-center">
                    <i class="fa-solid fa-magnifying-glass absolute left-3.5 text-slate-400 text-sm"></i>
                    <input 
                        type="text" 
                        id="medSearchInput" 
                        autocomplete="off"
                        placeholder="Search medicine (e.g., Amoxicillin 500mg, Albuterol, EpiPen, Ibuprofen 800mg)..." 
                        class="w-full pl-10 pr-24 py-2.5 bg-slate-100 hover:bg-slate-200/70 focus:bg-white border border-slate-200 focus:border-medical-600 rounded-xl text-sm font-medium text-slate-900 placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-medical-500/20 transition-all"
                    >
                    <button 
                        id="clearSearchBtn" 
                        class="hidden absolute right-20 text-slate-400 hover:text-slate-600 p-1.5"
                        title="Clear search"
                    >
                        <i class="fa-solid fa-xmark"></i>
                    </button>
                    <span class="absolute right-3 text-[10px] font-bold text-medical-700 bg-medical-50 px-2 py-0.5 rounded-md border border-medical-200">
                        NC-LIVE
                    </span>
                </div>

                <!-- Autocomplete Dropdown -->
                <div id="autocompleteDropdown" class="hidden absolute left-0 right-0 mt-1.5 bg-white rounded-xl shadow-xl border border-slate-200 overflow-hidden z-50 max-h-80 overflow-y-auto">
                </div>
            </div>

            <!-- Right Location / Hub Action -->
            <div class="flex items-center gap-2 order-2 md:order-3">
                <button onclick="selectCounty('Wake')" class="flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-medical-50 hover:bg-medical-100 text-medical-800 border border-medical-200 transition-colors" title="Switch to Wake County">
                    <i class="fa-solid fa-location-crosshairs text-medical-600"></i>
                    <span class="hidden lg:inline">Wake Co.</span>
                </button>
                <button onclick="selectCounty('Johnston')" class="flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-teal-50 hover:bg-teal-100 text-teal-800 border border-teal-200 transition-colors" title="Switch to Johnston County">
                    <i class="fa-solid fa-map-pin text-teal-600"></i>
                    <span class="hidden lg:inline">Johnston Co.</span>
                </button>
                <button onclick="selectCounty('ALL')" class="flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-wakeblue-50 hover:bg-blue-100 text-wakeblue-800 border border-blue-200 transition-colors" title="View all 100 North Carolina Counties">
                    <i class="fa-solid fa-map text-wakeblue-600"></i>
                    <span>All 100 NC</span>
                </button>
            </div>
        </div>

        <!-- Secondary Bar: Medication Quick-Pills -->
        <div class="bg-slate-50/90 border-t border-slate-200/80 px-4 py-2 flex items-center gap-1.5 overflow-x-auto no-scrollbar">
            <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400 shrink-0 mr-1">
                <i class="fa-solid fa-pills text-medical-600 mr-1"></i>Medications:
            </span>
            <div id="medChipsContainer" class="flex items-center gap-1.5"></div>
        </div>
    </header>

    <!-- Main Split Workspace: Pharmacy List (Left) + County Switcher & High-Detail NC Map (Right) -->
    <main class="flex-1 flex flex-col md:flex-row overflow-hidden relative">
        
        <!-- Left Sidebar: Active Medication, Filters & Pharmacy Results -->
        <aside class="w-full md:w-[410px] lg:w-[450px] bg-white border-r border-slate-200 flex flex-col h-[48%] md:h-full z-20 shrink-0 shadow-lg md:shadow-none">
            
            <!-- Active Medication Summary Banner -->
            <div id="activeMedBanner" class="p-3.5 bg-gradient-to-r from-wakeblue-900 to-medical-900 text-white shrink-0"></div>

            <!-- Filter Bar -->
            <div class="p-3 bg-slate-50 border-b border-slate-200 space-y-2.5 shrink-0">
                <!-- Toggle Pills -->
                <div class="flex flex-wrap items-center gap-1.5">
                    <button id="filterInStock" onclick="toggleQuickFilter('inStock')" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold border transition-all flex items-center gap-1.5 bg-white text-slate-700 border-slate-200 hover:border-emerald-400">
                        <span class="w-2 h-2 rounded-full bg-emerald-500"></span> In Stock Only
                    </button>
                    <button id="filter24Hr" onclick="toggleQuickFilter('is24Hr')" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold border transition-all flex items-center gap-1.5 bg-white text-slate-700 border-slate-200 hover:border-blue-400">
                        <i class="fa-regular fa-clock text-blue-600"></i> 24-Hour
                    </button>
                    <button id="filterDriveThru" onclick="toggleQuickFilter('driveThru')" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold border transition-all flex items-center gap-1.5 bg-white text-slate-700 border-slate-200 hover:border-teal-400">
                        <i class="fa-solid fa-car text-teal-600"></i> Drive-Thru
                    </button>
                </div>

                <!-- Dropdowns: County, Town/City, Chain, Sort -->
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-slate-400 mb-0.5">NC County (100)</label>
                        <select id="countyFilter" onchange="handleCountyDropdownChange()" class="w-full text-xs font-semibold bg-white border border-slate-200 rounded-lg px-2 py-1.5 text-slate-800 focus:outline-none focus:border-medical-600">
                            <option value="ALL">All 100 Counties</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-slate-400 mb-0.5">Town / City</label>
                        <select id="cityFilter" onchange="applyFilters()" class="w-full text-xs font-medium bg-white border border-slate-200 rounded-lg px-2 py-1.5 text-slate-700 focus:outline-none focus:border-medical-600">
                            <option value="ALL">All Towns</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-slate-400 mb-0.5">Chain</label>
                        <select id="chainFilter" onchange="applyFilters()" class="w-full text-xs font-medium bg-white border border-slate-200 rounded-lg px-2 py-1.5 text-slate-700 focus:outline-none focus:border-medical-600">
                            <option value="ALL">All Chains</option>
                            <option value="CVS">CVS Pharmacy</option>
                            <option value="Walgreens">Walgreens</option>
                            <option value="Harris Teeter">Harris Teeter</option>
                            <option value="Publix">Publix</option>
                            <option value="Walmart">Walmart</option>
                            <option value="Food Lion">Food Lion Rx</option>
                            <option value="WakeMed">WakeMed Rx</option>
                            <option value="Independent">Independent NC</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-slate-400 mb-0.5">Sort By</label>
                        <select id="sortFilter" onchange="applyFilters()" class="w-full text-xs font-medium bg-white border border-slate-200 rounded-lg px-2 py-1.5 text-slate-700 focus:outline-none focus:border-medical-600">
                            <option value="stock">Best Stock</option>
                            <option value="distance">Distance</option>
                            <option value="price">Lowest Coupon</option>
                        </select>
                    </div>
                </div>
            </div>

            <!-- Results Count Header -->
            <div class="px-3.5 py-2 bg-white border-b border-slate-100 flex items-center justify-between text-xs text-slate-500 shrink-0">
                <span id="resultsCountText" class="font-semibold text-slate-700">Showing pharmacies</span>
                <div class="flex items-center gap-2.5 text-[11px]">
                    <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-emerald-500"></span>In Stock</span>
                    <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-amber-500"></span>Low</span>
                    <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-rose-500"></span>Out</span>
                </div>
            </div>

            <!-- Scrollable Pharmacy Cards -->
            <div id="pharmacyListContainer" class="flex-1 overflow-y-auto p-3 space-y-2.5 bg-slate-50/70"></div>
        </aside>

        <!-- Right Column: Prominent County Switcher Bar + High-Detail Vector Map Viewport -->
        <div class="flex-1 flex flex-col h-[52%] md:h-full overflow-hidden">
            
            <!-- Dedicated High-Visibility County Switcher Bar -->
            <div class="bg-white border-b border-slate-200 px-3 py-2 flex items-center gap-2 z-20 shrink-0 shadow-2xs">
                <span class="text-[11px] font-extrabold uppercase tracking-wider text-slate-500 shrink-0 flex items-center gap-1.5">
                    <i class="fa-solid fa-layer-group text-medical-600"></i>
                    <span>Switch County:</span>
                </span>
                <div id="countySwitcherBar" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar py-0.5"></div>
            </div>

            <!-- Map Viewport -->
            <section id="mapContainer" class="flex-1 relative bg-[#dce7f0] overflow-hidden">
                
                <!-- High-Detail 100-County North Carolina Geographic Vector Cartography (1200 x 620 Projected Grid) -->
                <svg id="wakeSvgCanvas" viewBox="620 110 215 190" preserveAspectRatio="xMidYMid meet" class="w-full h-full block">
                    <defs>
                        <!-- State Relief Drop Shadow -->
                        <filter id="ncDropShadow" x="-5%" y="-5%" width="110%" height="110%">
                            <feDropShadow dx="0" dy="4" stdDeviation="5" flood-color="#0f172a" flood-opacity="0.16"/>
                        </filter>

                        <!-- Subtle Topographic Terrain Grid -->
                        <pattern id="topoGrid" width="32" height="32" patternUnits="userSpaceOnUse">
                            <path d="M 32 0 L 0 0 0 32" fill="none" stroke="#94a3b8" stroke-width="0.25" opacity="0.35"/>
                        </pattern>

                        <!-- Hydrography Water Gradient -->
                        <linearGradient id="waterGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                            <stop offset="0%" stop-color="#bae6fd"/>
                            <stop offset="100%" stop-color="#7dd3fc"/>
                        </linearGradient>

                        <!-- Active County Highlight Gradient -->
                        <linearGradient id="activeCountyGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                            <stop offset="0%" stop-color="#ffffff"/>
                            <stop offset="100%" stop-color="#ccfbf1"/>
                        </linearGradient>

                        <!-- State Park & National Forest Fill -->
                        <linearGradient id="parkGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                            <stop offset="0%" stop-color="#dcfce7"/>
                            <stop offset="100%" stop-color="#bbf7d0"/>
                        </linearGradient>
                    </defs>

                    <!-- Atlantic Ocean & Coastal Sounds Backdrop -->
                    <rect x="-500" y="-300" width="2400" height="1400" fill="#dbeafe"/>
                    <g opacity="0.78" pointer-events="none" font-family="Inter, sans-serif">
                        <text x="1045" y="455" fill="#0284c7" font-size="13" font-weight="800" letter-spacing="3.5" transform="rotate(-38, 1045, 455)">ATLANTIC OCEAN</text>
                        <text x="1072" y="242" fill="#0369a1" font-size="7.5" font-weight="700" font-style="italic">Pamlico Sound</text>
                        <text x="1084" y="138" fill="#0369a1" font-size="6.8" font-weight="700" font-style="italic">Albemarle Sound</text>
                    </g>

                    <!-- True Geographic North Carolina State Silhouette Backdrop -->
                    <g id="ncStateSilhouetteGroup" filter="url(#ncDropShadow)"></g>

                    <!-- Regional Geographic Zone Labels -->
                    <g pointer-events="none" opacity="0.42" font-family="Inter, sans-serif" font-weight="800" font-size="7.5" letter-spacing="2.2">
                        <text x="175" y="245" fill="#475569">BLUE RIDGE MOUNTAINS</text>
                        <text x="455" y="132" fill="#475569">PIEDMONT TRIAD</text>
                        <text x="900" y="318" fill="#475569">COASTAL PLAIN</text>
                    </g>

                    <!-- ALL 100 INTERACTIVE NORTH CAROLINA COUNTY POLYGONS (Generated Precisely from Real NC Coordinates) -->
                    <g id="ncCountiesLayer"></g>

                    <!-- CARTOGRAPHIC DETAIL LAYER 1: NATIONAL FORESTS, STATE PARKS & URBAN CORES -->
                    <g pointer-events="none">
                        <!-- Pisgah & Nantahala National Forests (Western NC) -->
                        <ellipse cx="145" cy="292" rx="34" ry="16" fill="url(#parkGrad)" opacity="0.55" transform="rotate(-22, 145, 292)"/>
                        <ellipse cx="255" cy="215" rx="28" ry="14" fill="url(#parkGrad)" opacity="0.55" transform="rotate(-25, 255, 215)"/>
                        <!-- Uwharrie National Forest (Montgomery / Randolph) -->
                        <ellipse cx="552" cy="238" rx="14" ry="18" fill="url(#parkGrad)" opacity="0.6"/>
                        <!-- Croatan National Forest (Carteret / Craven) -->
                        <ellipse cx="966" cy="316" rx="18" ry="12" fill="url(#parkGrad)" opacity="0.65"/>
                        <!-- Umstead State Park (Wake) & Clemmons Forest (Johnston) -->
                        <ellipse cx="688" cy="186" rx="7" ry="5" fill="url(#parkGrad)" opacity="0.8"/>
                        <ellipse cx="738" cy="234" rx="6" ry="4.5" fill="url(#parkGrad)" opacity="0.8"/>

                        <!-- Major NC Urban Built-Up Footprints -->
                        <g fill="#cbd5e1" opacity="0.45">
                            <ellipse cx="718" cy="196" rx="16" ry="12"/> <!-- Raleigh / Wake -->
                            <ellipse cx="689" cy="202" rx="11" ry="9"/>  <!-- Cary / Apex -->
                            <ellipse cx="746" cy="222" rx="9" ry="7"/>   <!-- Clayton -->
                            <ellipse cx="764" cy="240" rx="8" ry="7"/>   <!-- Smithfield -->
                            <ellipse cx="662" cy="166" rx="11" ry="9"/>  <!-- Durham -->
                            <ellipse cx="634" cy="172" rx="8" ry="6"/>   <!-- Chapel Hill -->
                            <ellipse cx="545" cy="148" rx="14" ry="10"/> <!-- Greensboro -->
                            <ellipse cx="496" cy="146" rx="12" ry="9"/>  <!-- Winston-Salem -->
                            <ellipse cx="445" cy="268" rx="16" ry="14"/> <!-- Charlotte -->
                            <ellipse cx="684" cy="322" rx="13" ry="10"/> <!-- Fayetteville -->
                            <ellipse cx="834" cy="436" rx="9" ry="11"/>  <!-- Wilmington -->
                            <ellipse cx="234" cy="234" rx="11" ry="9"/>  <!-- Asheville -->
                            <ellipse cx="894" cy="212" rx="10" ry="8"/>  <!-- Greenville -->
                        </g>
                    </g>

                    <!-- CARTOGRAPHIC DETAIL LAYER 2: RIVERS, LAKES & SOUNDS -->
                    <g pointer-events="none">
                        <!-- Neuse River (Falls Lake -> Raleigh -> Clayton -> Smithfield -> Goldsboro -> New Bern -> Pamlico) -->
                        <path d="M 688,164 Q 724,192 746,222 Q 772,248 818,266 Q 875,288 948,302" fill="none" stroke="#38bdf8" stroke-width="1.3" stroke-linecap="round" opacity="0.8"/>
                        <!-- Cape Fear River (Jordan Lake -> Lillington -> Fayetteville -> Elizabethtown -> Wilmington) -->
                        <path d="M 646,214 Q 674,274 686,324 Q 748,386 832,456" fill="none" stroke="#38bdf8" stroke-width="1.3" stroke-linecap="round" opacity="0.8"/>
                        <!-- Yadkin / Pee Dee River -->
                        <path d="M 455,126 Q 486,184 522,244 Q 558,296 588,334" fill="none" stroke="#38bdf8" stroke-width="1.2" stroke-linecap="round" opacity="0.72"/>
                        <!-- Roanoke River -->
                        <path d="M 762,102 Q 838,132 912,158 Q 958,172 994,178" fill="none" stroke="#38bdf8" stroke-width="1.2" stroke-linecap="round" opacity="0.72"/>

                        <!-- Major NC Lakes -->
                        <!-- Falls Lake -->
                        <path d="M 672,162 Q 694,166 712,175 Q 700,180 682,171 Z" fill="url(#waterGrad)" stroke="#0284c7" stroke-width="0.5"/>
                        <text x="692" y="160" fill="#0369a1" font-size="3.8" font-weight="800" font-style="italic" class="halo-label">Falls Lake</text>
                        <!-- Jordan Lake -->
                        <path d="M 644,198 Q 651,210 645,222 Q 639,211 644,198 Z" fill="url(#waterGrad)" stroke="#0284c7" stroke-width="0.5"/>
                        <text x="631" y="213" fill="#0369a1" font-size="3.6" font-weight="800" font-style="italic" class="halo-label">Jordan Lake</text>
                        <!-- Lake Norman -->
                        <path d="M 432,216 Q 441,230 435,244 Q 427,231 432,216 Z" fill="url(#waterGrad)" stroke="#0284c7" stroke-width="0.5"/>
                        <text x="416" y="229" fill="#0369a1" font-size="3.8" font-weight="800" font-style="italic" class="halo-label">Lake Norman</text>
                        <!-- High Rock Lake -->
                        <ellipse cx="508" cy="196" rx="6" ry="2.4" fill="url(#waterGrad)" stroke="#0284c7" stroke-width="0.45" transform="rotate(28, 508, 196)"/>
                        <!-- Kerr Lake / Lake Gaston (VA Border) -->
                        <ellipse cx="732" cy="100" rx="14" ry="2.6" fill="url(#waterGrad)" stroke="#0284c7" stroke-width="0.45"/>
                        <text x="732" y="96" fill="#0369a1" font-size="3.6" font-weight="800" font-style="italic" class="halo-label">Kerr Lake</text>
                        <!-- Lake Mattamuskeet (Hyde County) -->
                        <ellipse cx="1058" cy="218" rx="9" ry="3.2" fill="url(#waterGrad)" stroke="#0284c7" stroke-width="0.45"/>
                        <text x="1058" y="213" fill="#0369a1" font-size="3.5" font-weight="800" font-style="italic" class="halo-label">L. Mattamuskeet</text>
                    </g>

                    <!-- CARTOGRAPHIC DETAIL LAYER 3: NORTH CAROLINA INTERSTATE & US HIGHWAY NETWORK -->
                    <g fill="none" stroke-linecap="round" stroke-linejoin="round" pointer-events="none">
                        <!-- US-64 (Manteo -> Plymouth -> Williamston -> Tarboro -> Rocky Mount -> Raleigh -> Asheboro -> Lexington) -->
                        <path d="M 1132,168 L 1002,174 L 928,176 L 836,174 L 718,196 L 615,204 L 548,204 L 502,188" stroke="#64748b" stroke-width="1.1"/>
                        <!-- US-70 (Raleigh -> Garner -> Clayton -> Smithfield -> Goldsboro -> Kinston -> New Bern -> Morehead City) -->
                        <path d="M 718,196 L 746,222 L 764,240 L 814,254 L 876,272 L 936,296 L 992,332" stroke="#64748b" stroke-width="1.15"/>
                        <!-- US-74 (Asheville -> Shelby -> Charlotte -> Monroe -> Rockingham -> Lumberton -> Wilmington) -->
                        <path d="M 234,234 L 352,272 L 445,268 L 484,296 L 578,312 L 664,358 L 834,436" stroke="#64748b" stroke-width="1.1"/>
                        <!-- US-1 (Henderson -> Wake Forest -> Raleigh -> Sanford -> Southern Pines -> Rockingham) -->
                        <path d="M 736,120 L 722,162 L 716,196 L 636,246 L 602,282 L 578,312" stroke="#64748b" stroke-width="1.05"/>

                        <!-- Interstate Casings -->
                        <g stroke="#7c2d12" stroke-width="2.4" opacity="0.5">
                            <!-- I-40 -->
                            <path d="M 188,204 L 234,234 L 312,216 L 382,200 L 448,162 L 496,146 L 545,148 L 606,156 L 662,166 L 718,196 L 758,236 L 788,284 L 812,354 L 834,436"/>
                            <!-- I-85 -->
                            <path d="M 358,286 L 445,268 L 486,232 L 516,192 L 545,148 L 606,156 L 662,162 L 712,126 L 748,100"/>
                            <!-- I-95 -->
                            <path d="M 852,100 L 836,154 L 818,204 L 774,236 L 732,274 L 684,322 L 648,368 L 626,396"/>
                            <!-- I-77 -->
                            <path d="M 442,102 L 446,162 L 442,218 L 445,268 L 444,302"/>
                            <!-- I-26 -->
                            <path d="M 212,188 L 234,234 L 246,274"/>
                        </g>

                        <!-- Interstate Colored Cores -->
                        <!-- I-40 (Tennessee Line -> Asheville -> Hickory -> Winston-Salem -> Greensboro -> Durham -> Raleigh -> Benson -> Wilmington) -->
                        <path d="M 188,204 L 234,234 L 312,216 L 382,200 L 448,162 L 496,146 L 545,148 L 606,156 L 662,166 L 718,196 L 758,236 L 788,284 L 812,354 L 834,436" stroke="#f97316" stroke-width="1.55"/>
                        <!-- I-85 (SC Line -> Gastonia -> Charlotte -> Concord -> Salisbury -> Greensboro -> Durham -> Henderson -> VA Line) -->
                        <path d="M 358,286 L 445,268 L 486,232 L 516,192 L 545,148 L 606,156 L 662,162 L 712,126 L 748,100" stroke="#3b82f6" stroke-width="1.55"/>
                        <!-- I-95 (VA Line -> Roanoke Rapids -> Rocky Mount -> Wilson -> Selma/Smithfield/Benson -> Fayetteville -> Lumberton -> SC Line) -->
                        <path d="M 852,100 L 836,154 L 818,204 L 774,236 L 732,274 L 684,322 L 648,368 L 626,396" stroke="#ef4444" stroke-width="1.55"/>
                        <!-- I-77 (VA Line -> Elkin -> Statesville -> Mooresville -> Charlotte -> SC Line) -->
                        <path d="M 442,102 L 446,162 L 442,218 L 445,268 L 444,302" stroke="#2563eb" stroke-width="1.45"/>
                        <!-- I-26 (TN Line -> Mars Hill -> Asheville -> Hendersonville -> SC Line) -->
                        <path d="M 212,188 L 234,234 L 246,274" stroke="#8b5cf6" stroke-width="1.45"/>
                        <!-- Raleigh I-440 Beltline & I-540 Outer Loop -->
                        <ellipse cx="716" cy="195" rx="10" ry="7" stroke="#dc2626" stroke-width="1.2"/>
                        <path d="M 684,210 Q 684,174 718,172 Q 748,178 750,204" stroke="#2563eb" stroke-width="1.2"/>
                    </g>

                    <!-- CARTOGRAPHIC DETAIL LAYER 4: HIGHWAY SHIELDS & MAJOR AIRPORTS -->
                    <g font-family="Inter, sans-serif" font-size="4.6" font-weight="800" text-anchor="middle" pointer-events="none">
                        <!-- I-40 Shields -->
                        <g transform="translate(345, 208)">
                            <rect x="-7.5" y="-4" width="15" height="8" rx="2" fill="#1d4ed8" stroke="#ffffff" stroke-width="0.6"/>
                            <text y="1.6" fill="#ffffff">I-40</text>
                        </g>
                        <g transform="translate(634, 161)">
                            <rect x="-7.5" y="-4" width="15" height="8" rx="2" fill="#1d4ed8" stroke="#ffffff" stroke-width="0.6"/>
                            <text y="1.6" fill="#ffffff">I-40</text>
                        </g>
                        <g transform="translate(798, 316)">
                            <rect x="-7.5" y="-4" width="15" height="8" rx="2" fill="#1d4ed8" stroke="#ffffff" stroke-width="0.6"/>
                            <text y="1.6" fill="#ffffff">I-40</text>
                        </g>
                        <!-- I-95 Shields -->
                        <g transform="translate(780, 232)">
                            <rect x="-7.5" y="-4" width="15" height="8" rx="2" fill="#dc2626" stroke="#ffffff" stroke-width="0.6"/>
                            <text y="1.6" fill="#ffffff">I-95</text>
                        </g>
                        <g transform="translate(836, 152)">
                            <rect x="-7.5" y="-4" width="15" height="8" rx="2" fill="#dc2626" stroke="#ffffff" stroke-width="0.6"/>
                            <text y="1.6" fill="#ffffff">I-95</text>
                        </g>
                        <!-- I-85 & I-77 Shields -->
                        <g transform="translate(498, 214)">
                            <rect x="-7.5" y="-4" width="15" height="8" rx="2" fill="#2563eb" stroke="#ffffff" stroke-width="0.6"/>
                            <text y="1.6" fill="#ffffff">I-85</text>
                        </g>
                        <g transform="translate(444, 190)">
                            <rect x="-7.5" y="-4" width="15" height="8" rx="2" fill="#2563eb" stroke="#ffffff" stroke-width="0.6"/>
                            <text y="1.6" fill="#ffffff">I-77</text>
                        </g>

                        <!-- RDU & CLT Airports -->
                        <g transform="translate(684, 182)">
                            <circle cx="0" cy="0" r="3.6" fill="#e0f2fe" stroke="#0284c7" stroke-width="0.6"/>
                            <text x="0" y="1.5" fill="#0369a1" font-size="4.4">✈</text>
                            <text x="0" y="7.5" fill="#0369a1" font-size="4" font-weight="800" class="halo-label">RDU</text>
                        </g>
                        <g transform="translate(432, 272)">
                            <circle cx="0" cy="0" r="3.6" fill="#e0f2fe" stroke="#0284c7" stroke-width="0.6"/>
                            <text x="0" y="1.5" fill="#0369a1" font-size="4.4">✈</text>
                            <text x="0" y="7.5" fill="#0369a1" font-size="4" font-weight="800" class="halo-label">CLT</text>
                        </g>
                    </g>

                    <!-- All 100 County Name Labels Layer -->
                    <g id="countyWatermarks" font-family="Inter, sans-serif" font-weight="800" text-anchor="middle" pointer-events="none"></g>

                    <!-- Interactive City & Town Labels Layer -->
                    <g id="municipalityLabelsLayer"></g>

                    <!-- Interactive Pharmacy Pins Layer -->
                    <g id="pharmacyPinsLayer"></g>
                </svg>

                <!-- Floating Top-Left Active County Breadcrumb HUD -->
                <div class="absolute top-3 left-3 z-20 bg-white/95 backdrop-blur-md px-3.5 py-2 rounded-xl shadow-md border border-slate-200/90 flex items-center gap-3">
                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 animate-pulse shrink-0"></span>
                    <div>
                        <div class="text-xs font-extrabold text-slate-900" id="mapHeaderTitle">Viewing: Wake County, NC</div>
                        <div class="text-[11px] text-slate-500" id="mapHeaderSubtitle">Click any of the 100 NC counties on the map or use the County Switcher bar above</div>
                    </div>
                    <button id="hudResetAllBtn" onclick="selectCounty('ALL')" class="ml-1 px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] font-bold transition-colors shrink-0">
                        All 100 NC
                    </button>
                </div>

                <!-- Floating Top-Right Map Zoom & Reset Controls -->
                <div class="absolute top-3 right-3 z-20 flex flex-col gap-1.5">
                    <button onclick="zoomMap(0.75)" class="w-9 h-9 bg-white/95 hover:bg-white text-slate-800 rounded-xl shadow-md border border-slate-200 flex items-center justify-center font-bold text-sm transition-all" title="Zoom In">
                        <i class="fa-solid fa-plus"></i>
                    </button>
                    <button onclick="zoomMap(1.33)" class="w-9 h-9 bg-white/95 hover:bg-white text-slate-800 rounded-xl shadow-md border border-slate-200 flex items-center justify-center font-bold text-sm transition-all" title="Zoom Out">
                        <i class="fa-solid fa-minus"></i>
                    </button>
                    <button onclick="resetCurrentCountyView()" class="px-3 h-9 bg-white/95 hover:bg-white text-wakeblue-800 rounded-xl shadow-md border border-slate-200 flex items-center justify-center gap-1.5 font-bold text-xs transition-all" title="Re-center Active County">
                        <i class="fa-solid fa-expand"></i>
                        <span class="hidden sm:inline">Fit</span>
                    </button>
                </div>

                <!-- Floating Bottom-Left Live Stock Legend -->
                <div class="hidden sm:block absolute bottom-4 left-4 z-20 bg-white/95 backdrop-blur-md p-3 rounded-xl shadow-lg border border-slate-200/90 max-w-xs">
                    <div class="text-[10px] font-extrabold uppercase tracking-wider text-slate-400 mb-1.5" id="legendCountyLabel">Wake County Live Stock</div>
                    <div class="space-y-1.5 text-xs">
                        <div class="flex items-center justify-between gap-5">
                            <span class="flex items-center gap-2 font-medium text-slate-700">
                                <span class="w-3 h-3 rounded-full bg-emerald-500 ring-2 ring-emerald-200"></span> In Stock (4+ units)
                            </span>
                            <span id="legendInStockCount" class="font-bold text-emerald-700 bg-emerald-50 px-1.5 py-0.5 rounded">0</span>
                        </div>
                        <div class="flex items-center justify-between gap-5">
                            <span class="flex items-center gap-2 font-medium text-slate-700">
                                <span class="w-3 h-3 rounded-full bg-amber-500 ring-2 ring-amber-200"></span> Low Stock (1–3 units)
                            </span>
                            <span id="legendLowStockCount" class="font-bold text-amber-700 bg-amber-50 px-1.5 py-0.5 rounded">0</span>
                        </div>
                        <div class="flex items-center justify-between gap-5">
                            <span class="flex items-center gap-2 font-medium text-slate-700">
                                <span class="w-3 h-3 rounded-full bg-rose-500 ring-2 ring-rose-200"></span> Out of Stock (0)
                            </span>
                            <span id="legendOutStockCount" class="font-bold text-rose-700 bg-rose-50 px-1.5 py-0.5 rounded">0</span>
                        </div>
                    </div>
                </div>

                <!-- Floating Hover Tooltip for SVG Map Pins -->
                <div id="svgHoverTooltip" class="hidden fixed z-40 pointer-events-none bg-slate-900/95 text-white px-3 py-2 rounded-xl shadow-xl text-xs max-w-[240px] border border-slate-700">
                </div>
            </section>
        </div>

        <!-- Slide-Over Pharmacy Detail & 4-Hour Rx Hold Drawer -->
        <div id="detailsDrawerBackdrop" onclick="closeDetailsDrawer()" class="hidden fixed inset-0 bg-slate-900/40 backdrop-blur-xs z-40 transition-opacity"></div>
        
        <div id="detailsDrawer" class="fixed top-0 right-0 bottom-0 w-full max-w-lg bg-white shadow-2xl z-50 transform translate-x-full transition-transform duration-300 ease-out flex flex-col border-l border-slate-200">
            <div class="p-4 bg-slate-50 border-b border-slate-200 flex items-center justify-between shrink-0">
                <div class="flex items-center gap-2.5">
                    <span id="drawerChainBadge" class="px-2.5 py-1 rounded-lg text-xs font-bold uppercase tracking-wide bg-wakeblue-900 text-white">CVS</span>
                    <span class="text-xs font-medium text-slate-500">NC Pharmacy Verification</span>
                </div>
                <button onclick="closeDetailsDrawer()" class="w-8 h-8 rounded-lg bg-white border border-slate-200 hover:bg-slate-100 flex items-center justify-center text-slate-600 transition-colors">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <div id="drawerBody" class="flex-1 overflow-y-auto p-5 space-y-5"></div>
        </div>

    </main>

    <!-- Toast Notifications -->
    <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <script>
        // =========================================================================
        // 1. MEDICATIONS, ALL 100 NC COUNTIES (ALAMANCE -> YANCEY), PROJECTION & PHARMACIES
        // =========================================================================

        const MEDICATIONS = [
            {
                id: 'amoxicillin',
                name: 'Amoxicillin 500mg',
                brand: 'Amoxil',
                dosage: '500mg Oral Capsule (30 ct)',
                category: 'Antibiotic • Rx Required',
                baseCashPrice: 28.50,
                baseCouponPrice: 9.40,
                counterNote: 'Main Rx Dispensary • Refrigerated liquid also stocked',
                description: 'Broad-spectrum penicillin antibiotic used to treat strep throat, ear infections, sinusitis, and bacterial pneumonia.'
            },
            {
                id: 'albuterol',
                name: 'Albuterol Inhaler (HFA)',
                brand: 'ProAir HFA / Ventolin',
                dosage: '90 mcg/actuation Inhaler (8.5g)',
                category: 'Respiratory • Rx Required',
                baseCashPrice: 74.00,
                baseCouponPrice: 24.80,
                counterNote: 'Fast-Track Inhaler Bay B • Generic & brand available',
                description: 'Fast-acting bronchodilator rescue inhaler used to prevent and treat acute bronchospasm and asthma symptoms.'
            },
            {
                id: 'insulin-glargine',
                name: 'Insulin Glargine',
                brand: 'Lantus / Basaglar SoloStar',
                dosage: '100 units/mL (5 Pens x 3mL)',
                category: 'Diabetes Care • Rx Required',
                baseCashPrice: 145.00,
                baseCouponPrice: 35.00,
                counterNote: 'Cold-Chain Rx Vault #2 • Includes pen needle consult',
                description: 'Long-acting basal insulin analog used once daily to manage blood glucose in Type 1 and Type 2 diabetes.'
            },
            {
                id: 'epipen',
                name: 'EpiPen 2-Pak',
                brand: 'Epinephrine Auto-Injector',
                dosage: '0.3 mg/0.3 mL (2 Auto-Injectors)',
                category: 'Emergency Allergy • Rx Required',
                baseCashPrice: 340.00,
                baseCouponPrice: 112.50,
                counterNote: 'Priority Emergency Shelf • 18+ month expiration guaranteed',
                description: 'Emergency life-saving epinephrine injection for severe allergic reactions (anaphylaxis).'
            },
            {
                id: 'ibuprofen-800',
                name: 'Ibuprofen 800mg',
                brand: 'Motrin Rx',
                dosage: '800mg Oral Tablet (30 ct)',
                category: 'Anti-Inflammatory • Rx Required',
                baseCashPrice: 21.00,
                baseCouponPrice: 5.80,
                counterNote: 'Standard Rx Bay A • 90-day supply eligible',
                description: 'Prescription-strength nonsteroidal anti-inflammatory drug (NSAID) for acute pain and inflammation.'
            },
            {
                id: 'lisinopril',
                name: 'Lisinopril 10mg',
                brand: 'Prinivil / Zestril',
                dosage: '10mg Oral Tablet (30 ct)',
                category: 'Cardiovascular • Rx Required',
                baseCashPrice: 19.50,
                baseCouponPrice: 4.50,
                counterNote: '90-Day Supply Eligible • Standard Rx Bay A',
                description: 'ACE inhibitor prescribed to treat hypertension (high blood pressure) and support heart health.'
            },
            {
                id: 'atorvastatin',
                name: 'Atorvastatin 20mg',
                brand: 'Lipitor',
                dosage: '20mg Oral Tablet (30 ct)',
                category: 'Cholesterol • Rx Required',
                baseCashPrice: 32.00,
                baseCouponPrice: 7.90,
                counterNote: '90-Day Supply Eligible • Standard Rx Bay A',
                description: 'Statin medication prescribed to lower LDL cholesterol and triglycerides and reduce cardiovascular risk.'
            },
            {
                id: 'childrens-tylenol',
                name: "Children's Tylenol",
                brand: 'Acetaminophen Suspension',
                dosage: '160 mg/5 mL Liquid (4 fl oz)',
                category: 'Pediatric Fever/Pain • OTC',
                baseCashPrice: 12.99,
                baseCouponPrice: 10.49,
                counterNote: 'Aisle 4 (Pediatric Care) + Behind Rx Counter',
                description: 'Over-the-counter dye-free pediatric fever reducer and pain reliever for children ages 2–11 years.'
            },
            {
                id: 'tamiflu',
                name: 'Tamiflu (Oseltamivir)',
                brand: 'Oseltamivir Phosphate',
                dosage: '75mg Oral Capsule (10 ct)',
                category: 'Antiviral • Rx Required',
                baseCashPrice: 98.00,
                baseCouponPrice: 29.60,
                counterNote: 'Seasonal Antiviral Bay • Same-day fill priority',
                description: 'Neuraminidase inhibitor antiviral used to treat acute Influenza A & B within 48 hours of symptom onset.'
            }
        ];

        // Geographic Projection: Longitude [-84.40, -75.40] & Latitude [33.80, 36.60] -> SVG [1200 x 560]
        // Aspect-ratio corrected at NC mid-latitude cos(35.5°) = 0.8141
        function projectNC(lon, lat) {
            const x = 60 + ((lon - (-84.35)) / ((-75.45) - (-84.35))) * 1080;
            const y = 98 + ((36.59 - lat) / (36.59 - 33.82)) * 412;
            return { x: Math.round(x * 10) / 10, y: Math.round(y * 10) / 10 };
        }

        // True Geographic North Carolina State Boundary Polygon (Mainland + Outer Banks Barrier Islands)
        const NC_MAINLAND_GEO = [
            // Far West Cherokee / Murphy tip -> TN Mountain Crest
            [-84.32, 34.99], [-84.29, 35.15], [-84.12, 35.29], [-83.95, 35.46], [-83.68, 35.56],
            [-83.48, 35.56], [-83.25, 35.72], [-83.02, 35.79], [-82.92, 35.98], [-82.62, 36.04],
            [-82.42, 36.11], [-82.22, 36.15], [-82.06, 36.11], [-81.92, 36.28], [-81.72, 36.35],
            [-81.68, 36.59],
            // Straight Northern Border with Virginia (36.54°N - 36.59°N)
            [-81.12, 36.58], [-80.45, 36.56], [-79.75, 36.55], [-79.02, 36.55], [-78.35, 36.55],
            [-77.65, 36.55], [-76.92, 36.55], [-76.35, 36.55], [-75.86, 36.55],
            // Currituck / Albemarle Peninsula & Sound Indentation
            [-75.88, 36.22], [-75.78, 36.04], [-76.02, 36.02], [-76.28, 36.06], [-76.58, 36.01],
            [-76.72, 35.95], [-76.35, 35.93], [-75.95, 35.92], [-75.76, 35.82],
            // Pamlico Peninsula (Dare Mainland / Hyde / Pamlico) & Pamlico Sound
            [-75.75, 35.55], [-75.98, 35.38], [-76.35, 35.34], [-76.52, 35.22], [-76.72, 35.25],
            [-76.98, 35.12], [-76.62, 35.04], [-76.42, 34.96],
            // Cape Lookout -> Bogue Banks -> Topsail -> Cape Fear -> Brunswick Coast
            [-76.54, 34.62], [-76.82, 34.68], [-77.18, 34.64], [-77.48, 34.48], [-77.78, 34.22],
            [-77.94, 33.86], [-78.02, 33.88], [-78.25, 33.91], [-78.54, 33.85],
            // Southern Border with South Carolina & Georgia
            [-78.72, 34.04], [-79.05, 34.28], [-79.42, 34.48], [-79.68, 34.80], [-80.02, 34.81],
            [-80.42, 34.81], [-80.78, 34.82], [-80.79, 35.00], [-80.94, 35.10], [-81.04, 35.15],
            [-81.72, 35.18], [-82.22, 35.20], [-82.42, 35.15], [-82.78, 35.06], [-83.11, 35.00],
            [-83.62, 34.99], [-84.32, 34.99]
        ];

        // Outer Banks Barrier Islands (Currituck Banks, Bodie Island, Hatteras Island, Ocracoke, Portsmouth)
        const NC_OBX_ISLANDS_GEO = [
            [[-75.84, 36.54], [-75.76, 36.25], [-75.64, 36.02], [-75.56, 35.82], [-75.59, 35.81], [-75.68, 36.02], [-75.79, 36.25], [-75.86, 36.54]],
            [[-75.55, 35.77], [-75.46, 35.55], [-75.47, 35.25], [-75.68, 35.20], [-75.70, 35.23], [-75.52, 35.28], [-75.50, 35.55], [-75.58, 35.76]],
            [[-75.74, 35.18], [-75.98, 35.06], [-76.02, 35.08], [-75.77, 35.20]],
            [[-76.06, 35.03], [-76.34, 34.82], [-76.37, 34.84], [-76.09, 35.05]]
        ];

        // Complete Registry of ALL 100 North Carolina Counties (Alphabetical: Alamance -> Yancey)
        // Each entry holds true county seat, real geographic centroid [lon, lat], quick-pill priority, and local pharmacies
        const ALL_100_NC_COUNTIES_RAW = [
            { name: 'Alamance', seat: 'Graham', lon: -79.40, lat: 36.04, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #03542 (Burlington)', chain: 'CVS', city: 'Burlington', addr: '2344 S Church St, Burlington, NC 27215', phone: '(336) 227-7442', is24Hr: true, driveThru: true },
                { name: 'Cone Health Alamance Outpatient Rx', chain: 'Independent', city: 'Graham', addr: '1240 Huffman Mill Rd, Burlington, NC 27215', phone: '(336) 538-7000', is24Hr: false, driveThru: false }
            ]},
            { name: 'Alexander', seat: 'Taylorsville', lon: -81.18, lat: 35.92, quick: false, pharmacies: [
                { name: 'Walgreens #11892 (Taylorsville)', chain: 'Walgreens', city: 'Taylorsville', addr: '215 NC-16 S, Taylorsville, NC 28681', phone: '(828) 632-8520', is24Hr: false, driveThru: true }
            ]},
            { name: 'Alleghany', seat: 'Sparta', lon: -81.13, lat: 36.49, quick: false, pharmacies: [
                { name: 'Halsey Drug Company (Sparta)', chain: 'Independent', city: 'Sparta', addr: '55 S Main St, Sparta, NC 28675', phone: '(336) 372-5599', is24Hr: false, driveThru: true }
            ]},
            { name: 'Anson', seat: 'Wadesboro', lon: -80.10, lat: 34.97, quick: false, pharmacies: [
                { name: 'CVS Pharmacy #07541 (Wadesboro)', chain: 'CVS', city: 'Wadesboro', addr: '1156 E Caswell St, Wadesboro, NC 28170', phone: '(704) 694-2165', is24Hr: false, driveThru: true }
            ]},
            { name: 'Ashe', seat: 'Jefferson', lon: -81.50, lat: 36.43, quick: false, pharmacies: [
                { name: 'Walgreens #10415 (West Jefferson)', chain: 'Walgreens', city: 'West Jefferson', addr: '749 E Main St, Jefferson, NC 28640', phone: '(336) 246-2790', is24Hr: false, driveThru: true }
            ]},
            { name: 'Avery', seat: 'Newland', lon: -81.92, lat: 36.10, quick: false, pharmacies: [
                { name: 'Avery Pharmacy & Health Care', chain: 'Independent', city: 'Newland', addr: '436 Hospital Dr, Linville, NC 28646', phone: '(828) 737-7476', is24Hr: false, driveThru: true }
            ]},
            { name: 'Beaufort', seat: 'Washington', lon: -76.84, lat: 35.49, quick: false, pharmacies: [
                { name: 'Walgreens #07812 (Washington)', chain: 'Walgreens', city: 'Washington', addr: '625 E 12th St, Washington, NC 27889', phone: '(252) 940-1529', is24Hr: false, driveThru: true }
            ]},
            { name: 'Bertie', seat: 'Windsor', lon: -76.97, lat: 36.07, quick: false, pharmacies: [
                { name: 'Pittman’s Pharmacy (Windsor)', chain: 'Independent', city: 'Windsor', addr: '305 W Granville St, Windsor, NC 27983', phone: '(252) 794-3431', is24Hr: false, driveThru: true }
            ]},
            { name: 'Bladen', seat: 'Elizabethtown', lon: -78.56, lat: 34.61, quick: false, pharmacies: [
                { name: 'Anderson Drug Store (Elizabethtown)', chain: 'Independent', city: 'Elizabethtown', addr: '206 S Poplar St, Elizabethtown, NC 28337', phone: '(910) 862-8411', is24Hr: false, driveThru: true }
            ]},
            { name: 'Brunswick', seat: 'Bolivia', lon: -78.23, lat: 34.04, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #05589 (Shallotte)', chain: 'CVS', city: 'Shallotte', addr: '4553 Main St, Shallotte, NC 28470', phone: '(910) 754-9351', is24Hr: true, driveThru: true },
                { name: 'Publix Pharmacy at Brunswick Forest', chain: 'Publix', city: 'Leland', addr: '1120 E Cutlar Crossing, Leland, NC 28451', phone: '(910) 371-5480', is24Hr: false, driveThru: true }
            ]},
            { name: 'Buncombe', seat: 'Asheville', lon: -82.53, lat: 35.61, quick: true, pharmacies: [
                { name: 'Mission Hospital Outpatient Rx (Asheville)', chain: 'Independent', city: 'Asheville', addr: '509 Biltmore Ave, Asheville, NC 28801', phone: '(828) 213-1111', is24Hr: true, driveThru: false },
                { name: 'Ingles / Publix Pharmacy (South Asheville)', chain: 'Publix', city: 'Asheville', addr: '1830 Hendersonville Rd, Asheville, NC 28803', phone: '(828) 274-6290', is24Hr: false, driveThru: true }
            ]},
            { name: 'Burke', seat: 'Morganton', lon: -81.70, lat: 35.75, quick: false, pharmacies: [
                { name: 'Walgreens #07398 (Morganton)', chain: 'Walgreens', city: 'Morganton', addr: '901 E Union St, Morganton, NC 28655', phone: '(828) 433-4620', is24Hr: false, driveThru: true }
            ]},
            { name: 'Cabarrus', seat: 'Concord', lon: -80.55, lat: 35.39, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #05582 (Concord Pkwy)', chain: 'CVS', city: 'Concord', addr: '5225 Concord Pkwy S, Concord, NC 28027', phone: '(704) 786-3192', is24Hr: true, driveThru: true },
                { name: 'Publix Pharmacy at Harrisburg', chain: 'Publix', city: 'Harrisburg', addr: '4055 Harris Square Dr, Harrisburg, NC 28075', phone: '(704) 455-1208', is24Hr: false, driveThru: true }
            ]},
            { name: 'Caldwell', seat: 'Lenoir', lon: -81.55, lat: 35.95, quick: false, pharmacies: [
                { name: 'CVS Pharmacy #03819 (Lenoir)', chain: 'CVS', city: 'Lenoir', addr: '875 Blowing Rock Blvd, Lenoir, NC 28645', phone: '(828) 754-2421', is24Hr: false, driveThru: true }
            ]},
            { name: 'Camden', seat: 'Camden', lon: -76.16, lat: 36.34, quick: false, pharmacies: [
                { name: 'Camden Pharmacy & Health', chain: 'Independent', city: 'Camden', addr: '126 NC-343 N, Camden, NC 27921', phone: '(252) 338-1122', is24Hr: false, driveThru: true }
            ]},
            { name: 'Carteret', seat: 'Beaufort', lon: -76.55, lat: 34.82, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #04412 (Morehead City)', chain: 'CVS', city: 'Morehead City', addr: '5008 Arendell St, Morehead City, NC 28557', phone: '(252) 726-0777', is24Hr: false, driveThru: true },
                { name: 'Realos Drug Store (Beaufort)', chain: 'Independent', city: 'Beaufort', addr: '1404 Live Oak St, Beaufort, NC 28516', phone: '(252) 728-3344', is24Hr: false, driveThru: true }
            ]},
            { name: 'Caswell', seat: 'Yanceyville', lon: -79.33, lat: 36.39, quick: false, pharmacies: [
                { name: 'Yanceyville Drug Company', chain: 'Independent', city: 'Yanceyville', addr: '106 Court Square, Yanceyville, NC 27379', phone: '(336) 694-9323', is24Hr: false, driveThru: true }
            ]},
            { name: 'Catawba', seat: 'Newton', lon: -81.21, lat: 35.66, quick: true, pharmacies: [
                { name: 'Walgreens #07554 (Hickory)', chain: 'Walgreens', city: 'Hickory', addr: '2427 N Center St, Hickory, NC 28601', phone: '(828) 324-7121', is24Hr: true, driveThru: true },
                { name: 'Walmart Pharmacy #0945 (Newton)', chain: 'Walmart', city: 'Newton', addr: '1818 Northwest Blvd, Newton, NC 28658', phone: '(828) 464-4800', is24Hr: false, driveThru: false }
            ]},
            { name: 'Chatham', seat: 'Pittsboro', lon: -79.25, lat: 35.70, quick: true, pharmacies: [
                { name: 'Walgreens #12485 (Pittsboro)', chain: 'Walgreens', city: 'Pittsboro', addr: '321 East St, Pittsboro, NC 27312', phone: '(919) 542-1661', is24Hr: false, driveThru: true },
                { name: 'Walmart Pharmacy #2845 (Siler City)', chain: 'Walmart', city: 'Siler City', addr: '14215 US-64 W, Siler City, NC 27344', phone: '(919) 663-6001', is24Hr: false, driveThru: false }
            ]},
            { name: 'Cherokee', seat: 'Murphy', lon: -84.06, lat: 35.13, quick: false, pharmacies: [
                { name: 'Walgreens #10984 (Murphy)', chain: 'Walgreens', city: 'Murphy', addr: '1400 US-64, Murphy, NC 28906', phone: '(828) 837-5215', is24Hr: false, driveThru: true }
            ]},
            { name: 'Chowan', seat: 'Edenton', lon: -76.60, lat: 36.13, quick: false, pharmacies: [
                { name: 'Blount Mutual Drugs (Edenton)', chain: 'Independent', city: 'Edenton', addr: '323 S Broad St, Edenton, NC 27932', phone: '(252) 482-2127', is24Hr: false, driveThru: true }
            ]},
            { name: 'Clay', seat: 'Hayesville', lon: -83.75, lat: 35.06, quick: false, pharmacies: [
                { name: 'Hayesville Pharmacy & Compounding', chain: 'Independent', city: 'Hayesville', addr: '266 Hwy 64 W, Hayesville, NC 28904', phone: '(828) 389-6341', is24Hr: false, driveThru: true }
            ]},
            { name: 'Cleveland', seat: 'Shelby', lon: -81.55, lat: 35.33, quick: false, pharmacies: [
                { name: 'CVS Pharmacy #03854 (Shelby)', chain: 'CVS', city: 'Shelby', addr: '300 E Grover St, Shelby, NC 28150', phone: '(704) 482-4429', is24Hr: true, driveThru: true }
            ]},
            { name: 'Columbus', seat: 'Whiteville', lon: -78.65, lat: 34.26, quick: false, pharmacies: [
                { name: 'Guiton’s Drug Store (Whiteville)', chain: 'Independent', city: 'Whiteville', addr: '801 S Madison St, Whiteville, NC 28472', phone: '(910) 642-4188', is24Hr: false, driveThru: true }
            ]},
            { name: 'Craven', seat: 'New Bern', lon: -77.08, lat: 35.12, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #03871 (New Bern)', chain: 'CVS', city: 'New Bern', addr: '3311 Dr M.L.K. Jr Blvd, New Bern, NC 28562', phone: '(252) 638-2600', is24Hr: true, driveThru: true },
                { name: 'Harris Teeter Pharmacy #284 (New Bern)', chain: 'Harris Teeter', city: 'New Bern', addr: '2031 S Glenburnie Rd, New Bern, NC 28562', phone: '(252) 633-4210', is24Hr: false, driveThru: true }
            ]},
            { name: 'Cumberland', seat: 'Fayetteville', lon: -78.83, lat: 35.05, quick: true, pharmacies: [
                { name: 'Walgreens #07319 (Ramsey St Fayetteville)', chain: 'Walgreens', city: 'Fayetteville', addr: '3300 Ramsey St, Fayetteville, NC 28301', phone: '(910) 822-4810', is24Hr: true, driveThru: true },
                { name: 'Harris Teeter Pharmacy #231 (Fayetteville)', chain: 'Harris Teeter', city: 'Fayetteville', addr: '3050 Traemoor Village Dr, Fayetteville, NC 28306', phone: '(910) 425-0920', is24Hr: false, driveThru: true }
            ]},
            { name: 'Currituck', seat: 'Currituck', lon: -75.94, lat: 36.37, quick: false, pharmacies: [
                { name: 'Moyock Pharmacy & Wellness', chain: 'Independent', city: 'Moyock', addr: '534 Caratoke Hwy, Moyock, NC 27958', phone: '(252) 435-6600', is24Hr: false, driveThru: true }
            ]},
            { name: 'Dare', seat: 'Manteo', lon: -75.68, lat: 35.85, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #05528 (Nags Head OBX)', chain: 'CVS', city: 'Nags Head', addr: '1101 S Croatan Hwy, Kill Devil Hills, NC 27948', phone: '(252) 441-3633', is24Hr: false, driveThru: true },
                { name: 'Island Pharmacy (Manteo)', chain: 'Independent', city: 'Manteo', addr: '210 S Hwy 64, Manteo, NC 27954', phone: '(252) 473-5801', is24Hr: false, driveThru: true }
            ]},
            { name: 'Davidson', seat: 'Lexington', lon: -80.21, lat: 35.79, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #04215 (Lexington)', chain: 'CVS', city: 'Lexington', addr: '309 E Center St, Lexington, NC 27292', phone: '(336) 249-2901', is24Hr: true, driveThru: true }
            ]},
            { name: 'Davie', seat: 'Mocksville', lon: -80.54, lat: 35.93, quick: false, pharmacies: [
                { name: 'Walgreens #10631 (Mocksville)', chain: 'Walgreens', city: 'Mocksville', addr: '901 Yadkinville Rd, Mocksville, NC 27028', phone: '(336) 751-2499', is24Hr: false, driveThru: true }
            ]},
            { name: 'Duplin', seat: 'Kenansville', lon: -77.93, lat: 34.93, quick: false, pharmacies: [
                { name: 'Kenansville Pharmacy & Medical', chain: 'Independent', city: 'Kenansville', addr: '134 Liberty Square, Kenansville, NC 28349', phone: '(910) 296-0675', is24Hr: false, driveThru: true }
            ]},
            { name: 'Durham', seat: 'Durham', lon: -78.88, lat: 36.03, quick: true, pharmacies: [
                { name: 'Duke Outpatient Pharmacy (Durham)', chain: 'Independent', city: 'Durham', addr: '40 Duke Medicine Cir, Durham, NC 27710', phone: '(919) 684-2908', is24Hr: false, driveThru: false },
                { name: 'CVS Pharmacy #02711 (N Roxboro St)', chain: 'CVS', city: 'Durham', addr: '3573 N Roxboro St, Durham, NC 27704', phone: '(919) 471-1534', is24Hr: true, driveThru: true },
                { name: 'Walgreens #11204 (Southpoint Durham)', chain: 'Walgreens', city: 'Durham', addr: '6405 Fayetteville Rd, Durham, NC 27713', phone: '(919) 544-6430', is24Hr: false, driveThru: true }
            ]},
            { name: 'Edgecombe', seat: 'Tarboro', lon: -77.60, lat: 35.91, quick: false, pharmacies: [
                { name: 'Walgreens #11412 (Tarboro)', chain: 'Walgreens', city: 'Tarboro', addr: '1519 N Main St, Tarboro, NC 27886', phone: '(252) 824-0342', is24Hr: false, driveThru: true }
            ]},
            { name: 'Forsyth', seat: 'Winston-Salem', lon: -80.26, lat: 36.13, quick: true, pharmacies: [
                { name: 'Atrium Wake Forest Baptist Outpatient Rx', chain: 'Independent', city: 'Winston-Salem', addr: '1 Medical Center Blvd, Winston-Salem, NC 27157', phone: '(336) 716-3363', is24Hr: true, driveThru: false },
                { name: 'Publix Pharmacy at Miller St (Winston-Salem)', chain: 'Publix', city: 'Winston-Salem', addr: '34 Miller St, Winston-Salem, NC 27104', phone: '(336) 724-3711', is24Hr: false, driveThru: true }
            ]},
            { name: 'Franklin', seat: 'Louisburg', lon: -78.29, lat: 36.08, quick: false, pharmacies: [
                { name: 'CVS Pharmacy #07314 (Louisburg)', chain: 'CVS', city: 'Louisburg', addr: '102 N Bickett Blvd, Louisburg, NC 27549', phone: '(919) 496-6111', is24Hr: false, driveThru: true },
                { name: 'Walgreens #15120 (Youngsville)', chain: 'Walgreens', city: 'Youngsville', addr: '1170 US-1, Youngsville, NC 27596', phone: '(919) 556-9410', is24Hr: false, driveThru: true }
            ]},
            { name: 'Gaston', seat: 'Gastonia', lon: -81.18, lat: 35.29, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #03849 (Gastonia)', chain: 'CVS', city: 'Gastonia', addr: '1850 W Franklin Blvd, Gastonia, NC 28052', phone: '(704) 867-3541', is24Hr: true, driveThru: true }
            ]},
            { name: 'Gates', seat: 'Gatesville', lon: -76.70, lat: 36.44, quick: false, pharmacies: [
                { name: 'Gatesville Pharmacy', chain: 'Independent', city: 'Gatesville', addr: '504 Main St, Gatesville, NC 27938', phone: '(252) 357-1800', is24Hr: false, driveThru: true }
            ]},
            { name: 'Graham', seat: 'Robbinsville', lon: -83.83, lat: 35.35, quick: false, pharmacies: [
                { name: 'Tallulah Pharmacy (Robbinsville)', chain: 'Independent', city: 'Robbinsville', addr: '409 Tallulah Rd, Robbinsville, NC 28771', phone: '(828) 479-4039', is24Hr: false, driveThru: true }
            ]},
            { name: 'Granville', seat: 'Oxford', lon: -78.65, lat: 36.30, quick: false, pharmacies: [
                { name: 'Walmart Pharmacy #1665 (Oxford)', chain: 'Walmart', city: 'Oxford', addr: '1015 Lewis St, Oxford, NC 27565', phone: '(919) 693-2995', is24Hr: false, driveThru: false }
            ]},
            { name: 'Greene', seat: 'Snow Hill', lon: -77.67, lat: 35.48, quick: false, pharmacies: [
                { name: 'Snow Hill Pharmacy', chain: 'Independent', city: 'Snow Hill', addr: '306 Kingold Blvd, Snow Hill, NC 28580', phone: '(252) 747-3456', is24Hr: false, driveThru: true }
            ]},
            { name: 'Guilford', seat: 'Greensboro', lon: -79.79, lat: 36.08, quick: true, pharmacies: [
                { name: 'Cone Health Outpatient Rx (Greensboro)', chain: 'Independent', city: 'Greensboro', addr: '1200 N Elm St, Greensboro, NC 27401', phone: '(336) 832-7275', is24Hr: false, driveThru: false },
                { name: 'Walgreens #04871 (Battleground Ave)', chain: 'Walgreens', city: 'Greensboro', addr: '1600 Battleground Ave, Greensboro, NC 27408', phone: '(336) 275-9471', is24Hr: true, driveThru: true },
                { name: 'Harris Teeter Pharmacy #215 (High Point)', chain: 'Harris Teeter', city: 'High Point', addr: '265 Eastchester Dr, High Point, NC 27262', phone: '(336) 869-5747', is24Hr: false, driveThru: true }
            ]},
            { name: 'Halifax', seat: 'Halifax', lon: -77.65, lat: 36.26, quick: false, pharmacies: [
                { name: 'CVS Pharmacy #05541 (Roanoke Rapids)', chain: 'CVS', city: 'Roanoke Rapids', addr: '1124 E 10th St, Roanoke Rapids, NC 27870', phone: '(252) 537-7011', is24Hr: false, driveThru: true }
            ]},
            { name: 'Harnett', seat: 'Lillington', lon: -78.87, lat: 35.37, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #04418 (Dunn)', chain: 'CVS', city: 'Dunn', addr: '1000 W Cumberland St, Dunn, NC 28334', phone: '(910) 892-7116', is24Hr: false, driveThru: true },
                { name: 'Angier Family Pharmacy', chain: 'Independent', city: 'Angier', addr: '50 E Depot St, Angier, NC 27501', phone: '(919) 639-2910', is24Hr: false, driveThru: true }
            ]},
            { name: 'Haywood', seat: 'Waynesville', lon: -82.98, lat: 35.55, quick: false, pharmacies: [
                { name: 'Publix Pharmacy at Waynesville', chain: 'Publix', city: 'Waynesville', addr: '124 Frazier St, Waynesville, NC 28786', phone: '(828) 452-1210', is24Hr: false, driveThru: true }
            ]},
            { name: 'Henderson', seat: 'Hendersonville', lon: -82.48, lat: 35.33, quick: false, pharmacies: [
                { name: 'Walgreens #07419 (Hendersonville)', chain: 'Walgreens', city: 'Hendersonville', addr: '601 Spartanburg Hwy, Hendersonville, NC 28792', phone: '(828) 693-8115', is24Hr: true, driveThru: true }
            ]},
            { name: 'Hertford', seat: 'Winton', lon: -76.98, lat: 36.36, quick: false, pharmacies: [
                { name: 'Mizelle’s Discount Drug (Ahoskie)', chain: 'Independent', city: 'Ahoskie', addr: '925 E Memorial Dr, Ahoskie, NC 27910', phone: '(252) 332-3444', is24Hr: false, driveThru: true }
            ]},
            { name: 'Hoke', seat: 'Raeford', lon: -79.23, lat: 35.02, quick: false, pharmacies: [
                { name: 'Howell Drug Company (Raeford)', chain: 'Independent', city: 'Raeford', addr: '311 Teal Dr, Raeford, NC 28376', phone: '(910) 875-3365', is24Hr: false, driveThru: true }
            ]},
            { name: 'Hyde', seat: 'Swan Quarter', lon: -76.15, lat: 35.42, quick: false, pharmacies: [
                { name: 'Hyde County Health Pharmacy (Swan Quarter)', chain: 'Independent', city: 'Swan Quarter', addr: '115 Mattamuskeet Rd, Swan Quarter, NC 27885', phone: '(252) 926-4399', is24Hr: false, driveThru: false }
            ]},
            { name: 'Iredell', seat: 'Statesville', lon: -80.87, lat: 35.80, quick: true, pharmacies: [
                { name: 'Publix Pharmacy at Mooresville', chain: 'Publix', city: 'Mooresville', addr: '631 Brawley School Rd, Mooresville, NC 28117', phone: '(704) 660-6810', is24Hr: false, driveThru: true },
                { name: 'CVS Pharmacy #03831 (Statesville)', chain: 'CVS', city: 'Statesville', addr: '215 N Center St, Statesville, NC 28677', phone: '(704) 872-6591', is24Hr: true, driveThru: true }
            ]},
            { name: 'Jackson', seat: 'Sylva', lon: -83.14, lat: 35.29, quick: false, pharmacies: [
                { name: 'Eastgate Pharmacy (Sylva)', chain: 'Independent', city: 'Sylva', addr: '93 Eastgate Dr, Sylva, NC 28779', phone: '(828) 586-4605', is24Hr: false, driveThru: true }
            ]},
            { name: 'Johnston', seat: 'Smithfield', lon: -78.36, lat: 35.51, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #05519 (US-70 Clayton)', chain: 'CVS', city: 'Clayton', addr: '11911 US-70 Bus Hwy W, Clayton, NC 27520', phone: '(919) 553-2101', is24Hr: true, driveThru: true },
                { name: 'Publix Pharmacy at Flowers Plantation', chain: 'Publix', city: 'Clayton', addr: '2630 NC-42 E, Clayton, NC 27527', phone: '(919) 359-2140', is24Hr: false, driveThru: true },
                { name: 'Walgreens #11820 (NC-42 Cleveland)', chain: 'Walgreens', city: 'Clayton', addr: '5835 NC-42 W, Garner/Cleveland, NC 27529', phone: '(919) 773-9650', is24Hr: false, driveThru: true },
                { name: 'Walmart Pharmacy #1321 (Smithfield)', chain: 'Walmart', city: 'Smithfield', addr: '1299 N Brightleaf Blvd, Smithfield, NC 27577', phone: '(919) 989-6655', is24Hr: false, driveThru: false },
                { name: 'UNC Health Johnston Outpatient Rx', chain: 'Independent', city: 'Smithfield', addr: '509 N Brightleaf Blvd, Smithfield, NC 27577', phone: '(919) 938-7386', is24Hr: false, driveThru: false },
                { name: 'Walgreens #09644 (Pollock St Selma)', chain: 'Walgreens', city: 'Selma', addr: '102 S Pollock St, Selma, NC 27576', phone: '(919) 965-6110', is24Hr: true, driveThru: true },
                { name: 'Eastern Carolina Medical Pharmacy (Benson)', chain: 'Independent', city: 'Benson', addr: '1003 W Main St, Benson, NC 27504', phone: '(919) 207-1180', is24Hr: false, driveThru: true },
                { name: 'Four Oaks Drug Company', chain: 'Independent', city: 'Four Oaks', addr: '6018 US-301 S, Four Oaks, NC 27524', phone: '(919) 963-2321', is24Hr: false, driveThru: true },
                { name: 'Kenly Drug Co. & Compounding', chain: 'Independent', city: 'Kenly', addr: '205 E 2nd St, Kenly, NC 27542', phone: '(919) 284-2311', is24Hr: false, driveThru: true }
            ]},
            { name: 'Jones', seat: 'Trenton', lon: -77.35, lat: 35.02, quick: false, pharmacies: [
                { name: 'Realos Drug Store (Trenton)', chain: 'Independent', city: 'Trenton', addr: '155 W Jones St, Trenton, NC 28585', phone: '(252) 448-2901', is24Hr: false, driveThru: true }
            ]},
            { name: 'Lee', seat: 'Sanford', lon: -79.17, lat: 35.47, quick: false, pharmacies: [
                { name: 'Walgreens #07612 (Sanford)', chain: 'Walgreens', city: 'Sanford', addr: '828 Spring Ln, Sanford, NC 27330', phone: '(919) 774-6610', is24Hr: true, driveThru: true }
            ]},
            { name: 'Lenoir', seat: 'Kinston', lon: -77.64, lat: 35.24, quick: false, pharmacies: [
                { name: 'Walgreens #07912 (Kinston)', chain: 'Walgreens', city: 'Kinston', addr: '2201 N Herritage St, Kinston, NC 28501', phone: '(252) 522-4150', is24Hr: false, driveThru: true }
            ]},
            { name: 'Lincoln', seat: 'Lincolnton', lon: -81.22, lat: 35.48, quick: false, pharmacies: [
                { name: 'Sentry Drug Center (Lincolnton)', chain: 'Independent', city: 'Lincolnton', addr: '2622 E Main St, Lincolnton, NC 28092', phone: '(704) 735-2551', is24Hr: false, driveThru: true }
            ]},
            { name: 'Macon', seat: 'Franklin', lon: -83.42, lat: 35.15, quick: false, pharmacies: [
                { name: 'Walgreens #10945 (Franklin)', chain: 'Walgreens', city: 'Franklin', addr: '194 Macon Plaza Dr, Franklin, NC 28734', phone: '(828) 369-3744', is24Hr: false, driveThru: true }
            ]},
            { name: 'Madison', seat: 'Marshall', lon: -82.71, lat: 35.85, quick: false, pharmacies: [
                { name: 'Madison Pharmacy & Gifts (Marshall)', chain: 'Independent', city: 'Marshall', addr: '4401 US-25/70, Marshall, NC 28753', phone: '(828) 649-1632', is24Hr: false, driveThru: true }
            ]},
            { name: 'Martin', seat: 'Williamston', lon: -77.17, lat: 35.84, quick: false, pharmacies: [
                { name: 'Walgreens #12104 (Williamston)', chain: 'Walgreens', city: 'Williamston', addr: '1014 Washington St, Williamston, NC 27892', phone: '(252) 792-2269', is24Hr: false, driveThru: true }
            ]},
            { name: 'McDowell', seat: 'Marion', lon: -82.05, lat: 35.68, quick: false, pharmacies: [
                { name: 'Marion Pharmacy & Compounding', chain: 'Independent', city: 'Marion', addr: '232 S Main St, Marion, NC 28752', phone: '(828) 652-4661', is24Hr: false, driveThru: true }
            ]},
            { name: 'Mecklenburg', seat: 'Charlotte', lon: -80.83, lat: 35.24, quick: true, pharmacies: [
                { name: 'Atrium Carolinas Medical Center Pharmacy', chain: 'Independent', city: 'Charlotte', addr: '1000 Blythe Blvd, Charlotte, NC 28203', phone: '(704) 355-3500', is24Hr: true, driveThru: false },
                { name: 'Harris Teeter Pharmacy #148 (South End)', chain: 'Harris Teeter', city: 'Charlotte', addr: '2720 South Blvd, Charlotte, NC 28209', phone: '(704) 525-2104', is24Hr: false, driveThru: true },
                { name: 'Publix Pharmacy at Huntersville', chain: 'Publix', city: 'Huntersville', addr: '9815 Rose Commons Dr, Huntersville, NC 28078', phone: '(704) 948-5510', is24Hr: false, driveThru: true }
            ]},
            { name: 'Mitchell', seat: 'Bakersville', lon: -82.16, lat: 36.01, quick: false, pharmacies: [
                { name: 'Hospital Drive Pharmacy (Spruce Pine)', chain: 'Independent', city: 'Spruce Pine', addr: '409 Altapass Hwy, Spruce Pine, NC 28777', phone: '(828) 765-2025', is24Hr: false, driveThru: true }
            ]},
            { name: 'Montgomery', seat: 'Troy', lon: -79.90, lat: 35.33, quick: false, pharmacies: [
                { name: 'Standard Drug (Troy)', chain: 'Independent', city: 'Troy', addr: '522 Allen St, Troy, NC 27371', phone: '(910) 571-5610', is24Hr: false, driveThru: true }
            ]},
            { name: 'Moore', seat: 'Carthage', lon: -79.48, lat: 35.31, quick: true, pharmacies: [
                { name: 'FirstHealth Outpatient Pharmacy (Pinehurst)', chain: 'Independent', city: 'Pinehurst', addr: '155 Memorial Dr, Pinehurst, NC 28374', phone: '(910) 715-4250', is24Hr: false, driveThru: false },
                { name: 'Harris Teeter Pharmacy #262 (Southern Pines)', chain: 'Harris Teeter', city: 'Southern Pines', addr: '305 Pinecrest Plaza, Southern Pines, NC 28387', phone: '(910) 695-1904', is24Hr: false, driveThru: true }
            ]},
            { name: 'Nash', seat: 'Nashville', lon: -77.98, lat: 35.97, quick: false, pharmacies: [
                { name: 'CVS Pharmacy #03890 (Rocky Mount)', chain: 'CVS', city: 'Rocky Mount', addr: '2605 Sunset Ave, Rocky Mount, NC 27804', phone: '(252) 443-6033', is24Hr: true, driveThru: true },
                { name: 'Walmart Pharmacy #1197 (Nashville)', chain: 'Walmart', city: 'Nashville', addr: '1205 Eastern Ave, Nashville, NC 27856', phone: '(252) 459-0040', is24Hr: false, driveThru: false }
            ]},
            { name: 'New Hanover', seat: 'Wilmington', lon: -77.87, lat: 34.18, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #04115 (Oleander Dr Wilmington)', chain: 'CVS', city: 'Wilmington', addr: '4600 Oleander Dr, Wilmington, NC 28403', phone: '(910) 392-1921', is24Hr: true, driveThru: true },
                { name: 'Novant NHRMC Outpatient Rx (Wilmington)', chain: 'Independent', city: 'Wilmington', addr: '2131 S 17th St, Wilmington, NC 28401', phone: '(910) 667-2280', is24Hr: false, driveThru: false }
            ]},
            { name: 'Northampton', seat: 'Jackson', lon: -77.40, lat: 36.42, quick: false, pharmacies: [
                { name: 'Futrell Pharmacy of Jackson', chain: 'Independent', city: 'Jackson', addr: '119 W Jefferson St, Jackson, NC 27845', phone: '(252) 534-6001', is24Hr: false, driveThru: true }
            ]},
            { name: 'Onslow', seat: 'Jacksonville', lon: -77.43, lat: 34.73, quick: true, pharmacies: [
                { name: 'Walgreens #07492 (Jacksonville)', chain: 'Walgreens', city: 'Jacksonville', addr: '1250 Western Blvd, Jacksonville, NC 28546', phone: '(910) 938-1812', is24Hr: true, driveThru: true }
            ]},
            { name: 'Orange', seat: 'Hillsborough', lon: -79.12, lat: 36.06, quick: true, pharmacies: [
                { name: 'UNC Shared Services Pharmacy (Chapel Hill)', chain: 'Independent', city: 'Chapel Hill', addr: '101 Manning Dr, Chapel Hill, NC 27514', phone: '(984) 974-2374', is24Hr: false, driveThru: false },
                { name: 'CVS Pharmacy #04321 (Franklin St)', chain: 'CVS', city: 'Chapel Hill', addr: '137 E Franklin St, Chapel Hill, NC 27514', phone: '(919) 942-5125', is24Hr: true, driveThru: false },
                { name: 'Walgreens #09812 (Hillsborough)', chain: 'Walgreens', city: 'Hillsborough', addr: '200 S Churton St, Hillsborough, NC 27278', phone: '(919) 732-8145', is24Hr: false, driveThru: true }
            ]},
            { name: 'Pamlico', seat: 'Bayboro', lon: -76.67, lat: 35.15, quick: false, pharmacies: [
                { name: 'Bayboro Pharmacy & Home Health', chain: 'Independent', city: 'Bayboro', addr: '702 Main St, Bayboro, NC 28515', phone: '(252) 745-5588', is24Hr: false, driveThru: true }
            ]},
            { name: 'Pasquotank', seat: 'Elizabeth City', lon: -76.25, lat: 36.27, quick: false, pharmacies: [
                { name: 'Walgreens #09681 (Elizabeth City)', chain: 'Walgreens', city: 'Elizabeth City', addr: '1601 W Ehringhaus St, Elizabeth City, NC 27909', phone: '(252) 338-1155', is24Hr: false, driveThru: true }
            ]},
            { name: 'Pender', seat: 'Burgaw', lon: -77.89, lat: 34.51, quick: false, pharmacies: [
                { name: 'Dees Drug Store (Burgaw)', chain: 'Independent', city: 'Burgaw', addr: '111 S Wright St, Burgaw, NC 28425', phone: '(910) 259-2142', is24Hr: false, driveThru: true }
            ]},
            { name: 'Perquimans', seat: 'Hertford', lon: -76.45, lat: 36.18, quick: false, pharmacies: [
                { name: 'Woodard’s Pharmacy (Hertford)', chain: 'Independent', city: 'Hertford', addr: '101 N Church St, Hertford, NC 27944', phone: '(252) 426-5527', is24Hr: false, driveThru: true }
            ]},
            { name: 'Person', seat: 'Roxboro', lon: -78.97, lat: 36.39, quick: false, pharmacies: [
                { name: 'CVS Pharmacy #05591 (Roxboro)', chain: 'CVS', city: 'Roxboro', addr: '901 N Madison Blvd, Roxboro, NC 27573', phone: '(336) 599-8394', is24Hr: false, driveThru: true }
            ]},
            { name: 'Pitt', seat: 'Greenville', lon: -77.37, lat: 35.59, quick: true, pharmacies: [
                { name: 'ECU Health Outpatient Pharmacy (Greenville)', chain: 'Independent', city: 'Greenville', addr: '2100 Stantonsburg Rd, Greenville, NC 27834', phone: '(252) 847-4181', is24Hr: true, driveThru: false },
                { name: 'Publix Pharmacy at Greenville', chain: 'Publix', city: 'Greenville', addr: '705 Greenville Blvd SE, Greenville, NC 27858', phone: '(252) 756-6210', is24Hr: false, driveThru: true }
            ]},
            { name: 'Polk', seat: 'Columbus', lon: -82.17, lat: 35.28, quick: false, pharmacies: [
                { name: 'Foothills Pharmacy (Columbus)', chain: 'Independent', city: 'Columbus', addr: '80 Shuford Rd, Columbus, NC 28722', phone: '(828) 894-6112', is24Hr: false, driveThru: true }
            ]},
            { name: 'Randolph', seat: 'Asheboro', lon: -79.80, lat: 35.71, quick: false, pharmacies: [
                { name: 'CVS Pharmacy #03861 (Asheboro)', chain: 'CVS', city: 'Asheboro', addr: '1107 E Dixie Dr, Asheboro, NC 27203', phone: '(336) 625-0900', is24Hr: true, driveThru: true }
            ]},
            { name: 'Richmond', seat: 'Rockingham', lon: -79.75, lat: 35.00, quick: false, pharmacies: [
                { name: 'Medical Center Pharmacy (Rockingham)', chain: 'Independent', city: 'Rockingham', addr: '805 S Long Dr, Rockingham, NC 28379', phone: '(910) 997-4471', is24Hr: false, driveThru: true }
            ]},
            { name: 'Robeson', seat: 'Lumberton', lon: -79.10, lat: 34.64, quick: false, pharmacies: [
                { name: 'Walgreens #07814 (Lumberton)', chain: 'Walgreens', city: 'Lumberton', addr: '3003 Fayetteville Rd, Lumberton, NC 28358', phone: '(910) 739-7511', is24Hr: true, driveThru: true }
            ]},
            { name: 'Rockingham', seat: 'Wentworth', lon: -79.77, lat: 36.39, quick: false, pharmacies: [
                { name: 'CVS Pharmacy #03879 (Reidsville)', chain: 'CVS', city: 'Reidsville', addr: '1607 Freeway Dr, Reidsville, NC 27320', phone: '(336) 342-4741', is24Hr: false, driveThru: true }
            ]},
            { name: 'Rowan', seat: 'Salisbury', lon: -80.52, lat: 35.64, quick: false, pharmacies: [
                { name: 'Walgreens #07432 (Salisbury)', chain: 'Walgreens', city: 'Salisbury', addr: '1505 E Innes St, Salisbury, NC 28146', phone: '(704) 637-6864', is24Hr: true, driveThru: true }
            ]},
            { name: 'Rutherford', seat: 'Rutherfordton', lon: -81.92, lat: 35.40, quick: false, pharmacies: [
                { name: 'Medicine Box Pharmacy (Rutherfordton)', chain: 'Independent', city: 'Rutherfordton', addr: '200 Charlotte Rd, Rutherfordton, NC 28139', phone: '(828) 287-7117', is24Hr: false, driveThru: true }
            ]},
            { name: 'Sampson', seat: 'Clinton', lon: -78.37, lat: 34.99, quick: false, pharmacies: [
                { name: 'Walgreens #10618 (Clinton)', chain: 'Walgreens', city: 'Clinton', addr: '601 College St, Clinton, NC 28328', phone: '(910) 592-1538', is24Hr: false, driveThru: true }
            ]},
            { name: 'Scotland', seat: 'Laurinburg', lon: -79.48, lat: 34.84, quick: false, pharmacies: [
                { name: 'Community Drug (Laurinburg)', chain: 'Independent', city: 'Laurinburg', addr: '1028 Atkinson St, Laurinburg, NC 28352', phone: '(910) 276-6061', is24Hr: false, driveThru: true }
            ]},
            { name: 'Stanly', seat: 'Albemarle', lon: -80.25, lat: 35.31, quick: false, pharmacies: [
                { name: 'Walgreens #10421 (Albemarle)', chain: 'Walgreens', city: 'Albemarle', addr: '840 NC-24/27 Bypass E, Albemarle, NC 28001', phone: '(704) 982-9179', is24Hr: false, driveThru: true }
            ]},
            { name: 'Stokes', seat: 'Danbury', lon: -80.24, lat: 36.40, quick: false, pharmacies: [
                { name: 'Stokes Pharmacy (King)', chain: 'Independent', city: 'King', addr: '607 S Main St, King, NC 27021', phone: '(336) 983-3118', is24Hr: false, driveThru: true }
            ]},
            { name: 'Surry', seat: 'Dobson', lon: -80.69, lat: 36.41, quick: false, pharmacies: [
                { name: 'Walgreens #09711 (Mount Airy)', chain: 'Walgreens', city: 'Mount Airy', addr: '2069 Rockford St, Mount Airy, NC 27030', phone: '(336) 789-2160', is24Hr: false, driveThru: true }
            ]},
            { name: 'Swain', seat: 'Bryson City', lon: -83.48, lat: 35.48, quick: false, pharmacies: [
                { name: 'Bryson City Pharmacy', chain: 'Independent', city: 'Bryson City', addr: '200 Hwy 19 S, Bryson City, NC 28713', phone: '(828) 488-1705', is24Hr: false, driveThru: true }
            ]},
            { name: 'Transylvania', seat: 'Brevard', lon: -82.80, lat: 35.20, quick: false, pharmacies: [
                { name: 'Walgreens #10498 (Brevard)', chain: 'Walgreens', city: 'Brevard', addr: '360 N Broad St, Brevard, NC 28712', phone: '(828) 877-8600', is24Hr: false, driveThru: true }
            ]},
            { name: 'Tyrrell', seat: 'Columbia', lon: -76.17, lat: 35.87, quick: false, pharmacies: [
                { name: 'Columbia Pharmacy', chain: 'Independent', city: 'Columbia', addr: '214 Main St, Columbia, NC 27925', phone: '(252) 796-2421', is24Hr: false, driveThru: true }
            ]},
            { name: 'Union', seat: 'Monroe', lon: -80.53, lat: 34.99, quick: true, pharmacies: [
                { name: 'Publix Pharmacy at Wesley Chapel', chain: 'Publix', city: 'Waxhaw', addr: '6461 Weddington Rd, Wesley Chapel, NC 28104', phone: '(704) 243-2041', is24Hr: false, driveThru: true },
                { name: 'CVS Pharmacy #05571 (Monroe)', chain: 'CVS', city: 'Monroe', addr: '2501 W Roosevelt Blvd, Monroe, NC 28110', phone: '(704) 283-8506', is24Hr: true, driveThru: true }
            ]},
            { name: 'Vance', seat: 'Henderson', lon: -78.41, lat: 36.36, quick: false, pharmacies: [
                { name: 'Walgreens #07839 (Henderson)', chain: 'Walgreens', city: 'Henderson', addr: '201 Dabney Dr, Henderson, NC 27536', phone: '(252) 438-2191', is24Hr: false, driveThru: true }
            ]},
            { name: 'Wake', seat: 'Raleigh', lon: -78.65, lat: 35.79, quick: true, pharmacies: [
                { name: 'Walgreens #07412 (New Bern Ave)', chain: 'Walgreens', city: 'East Raleigh', addr: '3205 New Bern Ave, Raleigh, NC 27610', phone: '(919) 231-6144', is24Hr: true, driveThru: true, lon: -78.59, lat: 35.78 },
                { name: 'WakeMed Outpatient Pharmacy', chain: 'WakeMed', city: 'East Raleigh', addr: '3000 New Bern Ave, Raleigh, NC 27610', phone: '(919) 350-8195', is24Hr: false, driveThru: false, lon: -78.60, lat: 35.77 },
                { name: 'CVS Pharmacy #05814 (Poole Rd)', chain: 'CVS', city: 'East Raleigh', addr: '4309 New Bern Ave, Raleigh, NC 27610', phone: '(919) 231-2850', is24Hr: false, driveThru: true, lon: -78.55, lat: 35.79 },
                { name: 'Person Street Pharmacy', chain: 'Independent', city: 'Raleigh', addr: '702 N Person St, Raleigh, NC 27604', phone: '(919) 832-6432', is24Hr: false, driveThru: false, lon: -78.63, lat: 35.79 },
                { name: 'CVS Pharmacy #04192 (Hillsborough St)', chain: 'CVS', city: 'Raleigh', addr: '3051 Hillsborough St, Raleigh, NC 27607', phone: '(919) 833-5521', is24Hr: true, driveThru: true, lon: -78.68, lat: 35.79 },
                { name: 'Harris Teeter Pharmacy #021 (North Hills)', chain: 'Harris Teeter', city: 'Raleigh', addr: '4221 Six Forks Rd, Raleigh, NC 27609', phone: '(919) 787-1216', is24Hr: false, driveThru: false, lon: -78.64, lat: 35.84 },
                { name: 'Walmart Pharmacy #4484 (Brier Creek)', chain: 'Walmart', city: 'Raleigh', addr: '10050 Glenwood Ave, Raleigh, NC 27617', phone: '(919) 596-6821', is24Hr: false, driveThru: false, lon: -78.79, lat: 35.91 },
                { name: 'CVS Pharmacy #03842 (Kildaire Farm)', chain: 'CVS', city: 'Cary', addr: '101 Kildaire Farm Rd, Cary, NC 27511', phone: '(919) 467-0211', is24Hr: true, driveThru: true, lon: -78.78, lat: 35.78 },
                { name: 'Publix Pharmacy at Bradford (Cary)', chain: 'Publix', city: 'Cary', addr: '3480 Kildaire Farm Rd, Cary, NC 27518', phone: '(919) 303-4029', is24Hr: false, driveThru: true, lon: -78.79, lat: 35.73 },
                { name: 'Walgreens #10941 (Davis Dr)', chain: 'Walgreens', city: 'Morrisville', addr: '3601 Davis Dr, Morrisville, NC 27560', phone: '(919) 468-6880', is24Hr: false, driveThru: true, lon: -78.83, lat: 35.83 },
                { name: 'Publix Pharmacy at Bella Casa', chain: 'Publix', city: 'Apex', addr: '1441 Kelly Rd, Apex, NC 27502', phone: '(919) 303-5112', is24Hr: false, driveThru: true, lon: -78.88, lat: 35.73 },
                { name: 'CVS Pharmacy #07592 (Wake Forest)', chain: 'CVS', city: 'Wake Forest', addr: '245 Roosevelt Ave E, Wake Forest, NC 27587', phone: '(919) 556-1900', is24Hr: true, driveThru: true, lon: -78.51, lat: 35.98 },
                { name: 'CVS Pharmacy #08941 (Rolesville)', chain: 'CVS', city: 'Rolesville', addr: '402 S Main St, Rolesville, NC 27571', phone: '(919) 554-0925', is24Hr: false, driveThru: true, lon: -78.46, lat: 35.92 },
                { name: 'Walmart Pharmacy #1816 (Knightdale)', chain: 'Walmart', city: 'Knightdale', addr: '7106 Knightdale Blvd, Knightdale, NC 27545', phone: '(919) 217-0670', is24Hr: false, driveThru: false, lon: -78.48, lat: 35.79 },
                { name: 'Publix Pharmacy at Wendell Falls', chain: 'Publix', city: 'Wendell', addr: '2257 Wendell Falls Pkwy, Wendell, NC 27591', phone: '(919) 365-4190', is24Hr: false, driveThru: true, lon: -78.39, lat: 35.78 },
                { name: 'Walgreens #09412 (Zebulon)', chain: 'Walgreens', city: 'Zebulon', addr: '101 N Arendell Ave, Zebulon, NC 27597', phone: '(919) 269-6481', is24Hr: false, driveThru: true, lon: -78.31, lat: 35.82 },
                { name: 'Walgreens #07885 (Timber Dr Garner)', chain: 'Walgreens', city: 'Garner', addr: '1116 Timber Dr, Garner, NC 27529', phone: '(919) 772-9120', is24Hr: true, driveThru: true, lon: -78.62, lat: 35.69 },
                { name: 'Harris Teeter Pharmacy #314 (Holly Springs)', chain: 'Harris Teeter', city: 'Holly Springs', addr: '5277 Sunset Lake Rd, Holly Springs, NC 27540', phone: '(919) 363-4902', is24Hr: false, driveThru: true, lon: -78.83, lat: 35.66 },
                { name: 'Realos Drug Store (Fuquay-Varina)', chain: 'Independent', city: 'Fuquay-Varina', addr: '1802 N Main St, Fuquay-Varina, NC 27526', phone: '(919) 552-1126', is24Hr: false, driveThru: true, lon: -78.79, lat: 35.60 }
            ]},
            { name: 'Warren', seat: 'Warrenton', lon: -78.11, lat: 36.40, quick: false, pharmacies: [
                { name: 'Futrell Pharmacy of Warrenton', chain: 'Independent', city: 'Warrenton', addr: '115 S Main St, Warrenton, NC 27589', phone: '(252) 257-3316', is24Hr: false, driveThru: true }
            ]},
            { name: 'Washington', seat: 'Plymouth', lon: -76.57, lat: 35.84, quick: false, pharmacies: [
                { name: 'Roanoke River Pharmacy (Plymouth)', chain: 'Independent', city: 'Plymouth', addr: '718 US-64 W, Plymouth, NC 27962', phone: '(252) 793-2161', is24Hr: false, driveThru: true }
            ]},
            { name: 'Watauga', seat: 'Boone', lon: -81.70, lat: 36.23, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #05548 (Boone)', chain: 'CVS', city: 'Boone', addr: '2147 Blowing Rock Rd, Boone, NC 28607', phone: '(828) 264-2435', is24Hr: false, driveThru: true },
                { name: 'Boone Drug at Deerfield', chain: 'Independent', city: 'Boone', addr: '345 Deerfield Rd, Boone, NC 28607', phone: '(828) 264-3055', is24Hr: false, driveThru: true }
            ]},
            { name: 'Wayne', seat: 'Goldsboro', lon: -78.00, lat: 35.36, quick: true, pharmacies: [
                { name: 'CVS Pharmacy #03895 (Goldsboro)', chain: 'CVS', city: 'Goldsboro', addr: '2701 E Ash St, Goldsboro, NC 27534', phone: '(919) 778-8011', is24Hr: true, driveThru: true }
            ]},
            { name: 'Wilkes', seat: 'Wilkesboro', lon: -81.16, lat: 36.20, quick: false, pharmacies: [
                { name: 'Walgreens #07841 (North Wilkesboro)', chain: 'Walgreens', city: 'North Wilkesboro', addr: '1395 W D St, North Wilkesboro, NC 28659', phone: '(336) 667-0421', is24Hr: false, driveThru: true }
            ]},
            { name: 'Wilson', seat: 'Wilson', lon: -77.92, lat: 35.70, quick: false, pharmacies: [
                { name: 'Walgreens #06980 (Wilson)', chain: 'Walgreens', city: 'Wilson', addr: '2653 Ward Blvd, Wilson, NC 27893', phone: '(252) 291-4685', is24Hr: true, driveThru: true }
            ]},
            { name: 'Yadkin', seat: 'Yadkinville', lon: -80.66, lat: 36.16, quick: false, pharmacies: [
                { name: 'Yadkin Valley Pharmacy (Yadkinville)', chain: 'Independent', city: 'Yadkinville', addr: '925 W Main St, Yadkinville, NC 27055', phone: '(336) 679-8844', is24Hr: false, driveThru: true }
            ]},
            { name: 'Yancey', seat: 'Burnsville', lon: -82.31, lat: 35.90, quick: false, pharmacies: [
                { name: 'Prescription Pad of Burnsville', chain: 'Independent', city: 'Burnsville', addr: '730 E Main St, Burnsville, NC 28714', phone: '(828) 682-7300', is24Hr: false, driveThru: true }
            ]}
        ];

        // =========================================================================
        // 1B. PLANAR VORONOI CLIPPER: SUBDIVIDES TRUE NC STATE POLYGON INTO ALL 100 COUNTIES
        // =========================================================================

        function clipPolygonByHalfPlane(poly, p1, p2) {
            // Keeps points on the p1 side of the perpendicular bisector between p1 and p2
            const mx = (p1.x + p2.x) * 0.5;
            const my = (p1.y + p2.y) * 0.5;
            const nx = p1.x - p2.x;
            const ny = p1.y - p2.y;
            const out = [];
            for (let i = 0; i < poly.length; i++) {
                const a = poly[i];
                const b = poly[(i + 1) % poly.length];
                const da = (a.x - mx) * nx + (a.y - my) * ny;
                const db = (b.x - mx) * nx + (b.y - my) * ny;
                if (da >= 0) out.push(a);
                if ((da >= 0 && db < 0) || (da < 0 && db >= 0)) {
                    const t = da / (da - db);
                    out.push({ x: a.x + t * (b.x - a.x), y: a.y + t * (b.y - a.y) });
                }
            }
            return out;
        }

        const NC_MAINLAND_PTS = NC_MAINLAND_GEO.map(([lon, lat]) => projectNC(lon, lat));
        const NC_OBX_PTS = NC_OBX_ISLANDS_GEO.map(ring => ring.map(([lon, lat]) => projectNC(lon, lat)));

        const NC_COUNTIES = {
            'ALL': { label: 'All 100 Counties', short: 'All 100 NC', vb: { x: 45, y: 80, w: 1110, h: 455 }, ref: projectNC(-78.65, 35.79), quickPill: true }
        };

        const NC_PHARMACIES = [];
        const COUNTY_POLYGONS = [];
        const PHARMACISTS_POOL = [
            'Dr. Elena Rostova, PharmD', 'Dr. Marcus Vance, PharmD', 'Dr. Jordan Hayes, PharmD',
            'Dr. David Miller, PharmD', 'Dr. Sarah Jenkins, PharmD', 'Dr. Hannah Cho, PharmD',
            'Dr. Patrick O’Connor, PharmD', 'Dr. Nolan Pierce, PharmD', 'Dr. Brianna Foster, PharmD',
            'Dr. Camille Deschamps, PharmD', 'Dr. Sierra Vance, PharmD', 'Dr. Natalie Brooks, PharmD'
        ];

        // Project all 100 counties, compute their exact clipped Voronoi cells inside NC, and populate pharmacies
        const PROJECTED_100 = ALL_100_NC_COUNTIES_RAW.map(c => ({
            ...c,
            pt: projectNC(c.lon, c.lat)
        }));

        PROJECTED_100.forEach((county, idx) => {
            // Start with true NC mainland boundary and clip against all other 99 NC counties
            let cell = NC_MAINLAND_PTS.slice();
            for (let j = 0; j < PROJECTED_100.length; j++) {
                if (idx === j) continue;
                const other = PROJECTED_100[j];
                // Bounding distance optimization
                if (Math.hypot(county.pt.x - other.pt.x, county.pt.y - other.pt.y) > 220) continue;
                cell = clipPolygonByHalfPlane(cell, county.pt, other.pt);
                if (cell.length < 3) break;
            }

            // Compute polygon bounding box so camera framing fits any county cleanly
            let minX = county.pt.x - 24, maxX = county.pt.x + 24;
            let minY = county.pt.y - 20, maxY = county.pt.y + 20;
            if (cell.length >= 3) {
                minX = Math.min(...cell.map(p => p.x));
                maxX = Math.max(...cell.map(p => p.x));
                minY = Math.min(...cell.map(p => p.y));
                maxY = Math.max(...cell.map(p => p.y));
            }
            const padX = Math.max(26, (maxX - minX) * 0.65);
            const padY = Math.max(22, (maxY - minY) * 0.65);

            NC_COUNTIES[county.name] = {
                label: `${county.name} County`,
                short: `${county.name} Co.`,
                seat: county.seat,
                vb: {
                    x: Math.round((minX - padX) * 10) / 10,
                    y: Math.round((minY - padY) * 10) / 10,
                    w: Math.round(((maxX - minX) + padX * 2) * 10) / 10,
                    h: Math.round(((maxY - minY) + padY * 2) * 10) / 10
                },
                ref: county.pt,
                quickPill: county.quick
            };

            COUNTY_POLYGONS.push({
                name: county.name,
                center: county.pt,
                points: cell
            });

            // Register each county's pharmacies on the projected NC coordinate grid
            county.pharmacies.forEach((ph, pIdx) => {
                const offsetAngle = (pIdx * 2.1) + (idx * 0.7);
                const offsetRadius = county.pharmacies.length > 1 ? 3.5 + (pIdx % 3) * 2.2 : 0;
                const pos = (ph.lon !== undefined && ph.lat !== undefined)
                    ? projectNC(ph.lon, ph.lat)
                    : {
                        x: Math.round((county.pt.x + Math.cos(offsetAngle) * offsetRadius) * 10) / 10,
                        y: Math.round((county.pt.y + Math.sin(offsetAngle) * offsetRadius) * 10) / 10
                    };

                NC_PHARMACIES.push({
                    id: `nc-${idx}-${pIdx}`,
                    name: ph.name,
                    chain: ph.chain,
                    county: county.name,
                    city: ph.city,
                    address: ph.addr,
                    phone: ph.phone,
                    x: pos.x,
                    y: pos.y,
                    hours: ph.is24Hr ? 'Open 24 Hours' : '8:00 AM – 9:00 PM',
                    is24Hr: ph.is24Hr,
                    driveThru: ph.driveThru,
                    pharmacist: PHARMACISTS_POOL[(idx + pIdx) % PHARMACISTS_POOL.length],
                    lastUpdated: `${((idx + pIdx) % 7) + 2} mins ago`
                });
            });
        });

        // Set Wake County initial framing accurately from projected NC coordinates
        NC_COUNTIES['Wake'].vb = { x: 645, y: 125, w: 145, h: 125 };
        NC_COUNTIES['Johnston'].vb = { x: 695, y: 175, w: 135, h: 118 };

        // =========================================================================
        // 2. APPLICATION STATE & SMOOTH VIEWBOX CAMERA CONTROLLER
        // =========================================================================

        const state = {
            selectedMed: MEDICATIONS[0],
            selectedPharmacyId: null,
            hoveredPharmacyId: null,
            activeCounty: 'Wake', // Default starts cleanly on Wake County; 1-click switch to Johnston or any NC county
            referencePoint: { x: 812, y: 364 },
            filters: {
                inStock: false,
                is24Hr: false,
                driveThru: false,
                chain: 'ALL',
                city: 'ALL',
                sort: 'stock'
            },
            reservations: {},
            viewBox: { ...NC_COUNTIES['Wake'].vb },
            animFrameId: null
        };

        function getInventoryForPharmacy(pharmacy, medication) {
            const str = `${pharmacy.id}-${medication.id}`;
            let hash = 0;
            for (let i = 0; i < str.length; i++) {
                hash = ((hash << 5) - hash) + str.charCodeAt(i);
                hash |= 0;
            }
            const absHash = Math.abs(hash);

            const mod = absHash % 100;
            let baseQty = 0;
            if (mod < 12) {
                baseQty = 0;
            } else if (mod < 32) {
                baseQty = (absHash % 3) + 1;
            } else {
                baseQty = (absHash % 38) + 6;
            }

            const holdCount = state.reservations[str] ? 1 : 0;
            const qty = Math.max(0, baseQty - holdCount);

            let status = 'in_stock';
            if (qty === 0) status = 'out_of_stock';
            else if (qty <= 3) status = 'low_stock';

            const chainMultipliers = {
                'Walmart': 0.85,
                'WakeMed': 0.88,
                'Publix': 0.92,
                'Harris Teeter': 0.96,
                'Independent': 0.94,
                'CVS': 1.05,
                'Walgreens': 1.04
            };
            const mult = chainMultipliers[pharmacy.chain] || 1.0;
            const variance = ((absHash % 13) - 6) / 100;

            const cashPrice = Math.max(5.00, medication.baseCashPrice * mult * (1 + variance));
            const couponPrice = Math.max(3.50, medication.baseCouponPrice * mult * (1 + variance));

            // Realistic North Carolina miles (~2.05 projected SVG units = 1 mile on 1200x560 NC grid)
            const dx = pharmacy.x - state.referencePoint.x;
            const dy = pharmacy.y - state.referencePoint.y;
            const distMiles = Math.max(0.2, Math.round((Math.sqrt(dx * dx + dy * dy) / 2.05) * 10) / 10);

            return {
                status,
                qty,
                cashPrice: cashPrice.toFixed(2),
                couponPrice: couponPrice.toFixed(2),
                distance: distMiles
            };
        }

        // =========================================================================
        // 3. INITIALIZATION & GLITCH-FREE VIEWBOX PAN/ZOOM
        // =========================================================================

        window.addEventListener('DOMContentLoaded', () => {
            renderTrueNCMapGeometry();
            populateAll100CountyDropdown();
            renderMedChips();
            renderCountySwitcherBar();
            renderSvgMunicipalityLabels();
            setupSearchAutocomplete();
            setupViewBoxPanAndZoom();
            updateActiveMedBanner();
            selectCounty('Wake', false);
        });

        function renderTrueNCMapGeometry() {
            const silhouetteGroup = document.getElementById('ncStateSilhouetteGroup');
            const countiesLayer = document.getElementById('ncCountiesLayer');
            const watermarksLayer = document.getElementById('countyWatermarks');

            const mainlandStr = NC_MAINLAND_PTS.map(p => `${p.x},${p.y}`).join(' ');
            const obxHtml = NC_OBX_PTS.map(ring => {
                const pts = ring.map(p => `${p.x},${p.y}`).join(' ');
                return `<polygon points="${pts}" fill="#f8fafc" stroke="#0284c7" stroke-width="0.9" stroke-linejoin="round"/>`;
            }).join('');

            silhouetteGroup.innerHTML = `
                <polygon points="${mainlandStr}" fill="#eef2f6" stroke="#64748b" stroke-width="1.8" stroke-linejoin="round"/>
                <polygon points="${mainlandStr}" fill="url(#topoGrid)" pointer-events="none"/>
                ${obxHtml}
            `;

            // Render all 100 interactive county polygons
            countiesLayer.innerHTML = COUNTY_POLYGONS.map(c => {
                if (c.points.length < 3) return '';
                const pts = c.points.map(p => `${p.x.toFixed(1)},${p.y.toFixed(1)}`).join(' ');
                return `<polygon id="poly-${c.name}" data-county="${c.name}" onclick="selectCountyFromMap(event, '${c.name}')" class="county-poly" points="${pts}" fill="#f8fafc" stroke="#94a3b8" stroke-width="0.9" stroke-linejoin="round"/>`;
            }).join('');

            // Render crisp labels for all 100 counties
            watermarksLayer.innerHTML = COUNTY_POLYGONS.map(c => {
                const isHighlight = c.name === 'Wake' || c.name === 'Johnston';
                return `<text id="watermark-${c.name}" x="${c.center.x}" y="${c.center.y - 2.2}" fill="${isHighlight ? '#0f766e' : '#64748b'}" font-size="${isHighlight ? '4.8' : '3.6'}" letter-spacing="0.4" class="halo-label">${c.name.toUpperCase()}</text>`;
            }).join('');
        }

        function populateAll100CountyDropdown() {
            const select = document.getElementById('countyFilter');
            const sortedNames = ALL_100_NC_COUNTIES_RAW.map(c => c.name).sort();
            select.innerHTML = `<option value="ALL">All 100 Counties (${NC_PHARMACIES.length})</option>` +
                sortedNames.map(name => {
                    const count = NC_PHARMACIES.filter(p => p.county === name).length;
                    return `<option value="${name}" ${name === 'Wake' ? 'selected' : ''}>${name} County (${count})</option>`;
                }).join('');
        }

        function applyViewBox() {
            const svg = document.getElementById('wakeSvgCanvas');
            const vb = state.viewBox;
            svg.setAttribute('viewBox', `${vb.x.toFixed(2)} ${vb.y.toFixed(2)} ${vb.w.toFixed(2)} ${vb.h.toFixed(2)}`);
        }

        function animateViewBoxTo(target, duration = 380) {
            if (state.animFrameId) {
                cancelAnimationFrame(state.animFrameId);
            }
            const start = { ...state.viewBox };
            const startTime = performance.now();

            function step(now) {
                const elapsed = now - startTime;
                const t = Math.min(1, elapsed / duration);
                const ease = 1 - Math.pow(1 - t, 3);

                state.viewBox.x = start.x + (target.x - start.x) * ease;
                state.viewBox.y = start.y + (target.y - start.y) * ease;
                state.viewBox.w = start.w + (target.w - start.w) * ease;
                state.viewBox.h = start.h + (target.h - start.h) * ease;
                applyViewBox();

                if (t < 1) {
                    state.animFrameId = requestAnimationFrame(step);
                } else {
                    state.animFrameId = null;
                }
            }
            state.animFrameId = requestAnimationFrame(step);
        }

        function setupViewBoxPanAndZoom() {
            const svg = document.getElementById('wakeSvgCanvas');
            let isPointerDown = false;
            let hasDragged = false;
            let startClientX = 0;
            let startClientY = 0;
            let startVBX = 0;
            let startVBY = 0;

            svg.addEventListener('mousedown', (e) => {
                if (e.button !== 0) return;
                if (state.animFrameId) cancelAnimationFrame(state.animFrameId);
                isPointerDown = true;
                hasDragged = false;
                startClientX = e.clientX;
                startClientY = e.clientY;
                startVBX = state.viewBox.x;
                startVBY = state.viewBox.y;
            });

            window.addEventListener('mousemove', (e) => {
                if (!isPointerDown) return;
                const dxPx = e.clientX - startClientX;
                const dyPx = e.clientY - startClientY;

                if (!hasDragged && Math.hypot(dxPx, dyPx) < 6) return;
                hasDragged = true;

                const rect = svg.getBoundingClientRect();
                const scaleX = state.viewBox.w / rect.width;
                const scaleY = state.viewBox.h / rect.height;

                state.viewBox.x = startVBX - dxPx * scaleX;
                state.viewBox.y = startVBY - dyPx * scaleY;
                applyViewBox();
            });

            window.addEventListener('mouseup', () => {
                isPointerDown = false;
                setTimeout(() => { hasDragged = false; }, 35);
            });

            svg.addEventListener('touchstart', (e) => {
                if (e.touches.length === 1) {
                    if (state.animFrameId) cancelAnimationFrame(state.animFrameId);
                    isPointerDown = true;
                    hasDragged = false;
                    startClientX = e.touches[0].clientX;
                    startClientY = e.touches[0].clientY;
                    startVBX = state.viewBox.x;
                    startVBY = state.viewBox.y;
                }
            }, { passive: true });

            svg.addEventListener('touchmove', (e) => {
                if (!isPointerDown || e.touches.length !== 1) return;
                const dxPx = e.touches[0].clientX - startClientX;
                const dyPx = e.touches[0].clientY - startClientY;
                if (!hasDragged && Math.hypot(dxPx, dyPx) < 6) return;
                hasDragged = true;

                const rect = svg.getBoundingClientRect();
                const scaleX = state.viewBox.w / rect.width;
                const scaleY = state.viewBox.h / rect.height;

                state.viewBox.x = startVBX - dxPx * scaleX;
                state.viewBox.y = startVBY - dyPx * scaleY;
                applyViewBox();
            }, { passive: true });

            svg.addEventListener('touchend', () => {
                isPointerDown = false;
                setTimeout(() => { hasDragged = false; }, 35);
            });

            svg.addEventListener('wheel', (e) => {
                e.preventDefault();
                if (state.animFrameId) cancelAnimationFrame(state.animFrameId);

                const zoomFactor = e.deltaY < 0 ? 0.84 : 1.19;
                const newW = Math.min(1250, Math.max(70, state.viewBox.w * zoomFactor));
                const newH = Math.min(820, Math.max(50, state.viewBox.h * zoomFactor));

                const rect = svg.getBoundingClientRect();
                const relX = (e.clientX - rect.left) / rect.width;
                const relY = (e.clientY - rect.top) / rect.height;

                const cursorSvgX = state.viewBox.x + relX * state.viewBox.w;
                const cursorSvgY = state.viewBox.y + relY * state.viewBox.h;

                state.viewBox.w = newW;
                state.viewBox.h = newH;
                state.viewBox.x = cursorSvgX - relX * newW;
                state.viewBox.y = cursorSvgY - relY * newH;
                applyViewBox();
                renderSvgPharmacyPins(getFilteredPharmacies());
            }, { passive: false });

            svg._wasDragged = () => hasDragged;
        }

        function zoomMap(factor) {
            const newW = Math.min(1250, Math.max(70, state.viewBox.w * factor));
            const newH = Math.min(820, Math.max(50, state.viewBox.h * factor));
            const cx = state.viewBox.x + state.viewBox.w / 2;
            const cy = state.viewBox.y + state.viewBox.h / 2;

            animateViewBoxTo({
                x: cx - newW / 2,
                y: cy - newH / 2,
                w: newW,
                h: newH
            }, 220);
        }

        function resetCurrentCountyView() {
            const cfg = NC_COUNTIES[state.activeCounty] || NC_COUNTIES['ALL'];
            animateViewBoxTo({ ...cfg.vb });
        }

        // =========================================================================
        // 4. SEAMLESS COUNTY SWITCHING (BAR + MAP POLYGONS + SIDEBAR DROPDOWN)
        // =========================================================================

        function renderCountySwitcherBar() {
            const container = document.getElementById('countySwitcherBar');
            const quickKeys = Object.keys(NC_COUNTIES).filter(k => NC_COUNTIES[k].quickPill || k === state.activeCounty);

            container.innerHTML = quickKeys.map(key => {
                const cfg = NC_COUNTIES[key];
                const count = key === 'ALL' 
                    ? NC_PHARMACIES.length 
                    : NC_PHARMACIES.filter(p => p.county === key).length;
                const isActive = state.activeCounty === key;

                return `
                    <button 
                        data-county-pill="${key}"
                        onclick="selectCounty('${key}')"
                        class="county-pill px-2.5 py-1 rounded-lg text-xs font-bold whitespace-nowrap transition-all border flex items-center gap-1.5 ${
                            isActive
                            ? 'bg-medical-600 text-white border-medical-600 shadow-xs'
                            : 'bg-slate-50 text-slate-700 border-slate-200 hover:border-medical-400 hover:bg-medical-50/60'
                        }"
                    >
                        <span>${cfg.short}</span>
                        <span class="text-[10px] px-1.5 py-0.2 rounded-full ${isActive ? 'bg-white/20 text-white' : 'bg-slate-200/80 text-slate-600'}">${count}</span>
                    </button>
                `;
            }).join('');
        }

        function selectCounty(countyKey, animate = true) {
            const cfg = NC_COUNTIES[countyKey] || NC_COUNTIES['ALL'];
            state.activeCounty = countyKey;
            state.referencePoint = { ...cfg.ref };
            state.filters.city = 'ALL';

            // Sync sidebar County dropdown
            const countySelect = document.getElementById('countyFilter');
            if (countySelect) countySelect.value = countyKey;

            // Populate Town/City dropdown for the active county
            populateCityDropdownForCounty(countyKey);

            // Update County Switcher bar pills & scroll active pill into view
            renderCountySwitcherBar();
            const activePill = document.querySelector(`[data-county-pill="${countyKey}"]`);
            if (activePill) {
                activePill.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' });
            }

            // Highlight selected county polygon & dim others subtly
            highlightSelectedCountyPolygon(countyKey);

            // Smoothly animate camera viewBox to frame the county
            if (animate) {
                animateViewBoxTo({ ...cfg.vb });
            } else {
                state.viewBox = { ...cfg.vb };
                applyViewBox();
            }

            // Refresh list, pins, and HUD labels
            refreshAllViews();
        }

        function handleCountyDropdownChange() {
            const val = document.getElementById('countyFilter').value;
            selectCounty(val, true);
        }

        function selectCountyFromMap(e, countyName) {
            const svg = document.getElementById('wakeSvgCanvas');
            if (svg._wasDragged && svg._wasDragged()) return;
            e.stopPropagation();
            selectCounty(countyName, true);
        }

        function populateCityDropdownForCounty(countyKey) {
            const citySelect = document.getElementById('cityFilter');
            const matching = countyKey === 'ALL' 
                ? NC_PHARMACIES 
                : NC_PHARMACIES.filter(p => p.county === countyKey);

            const cities = [...new Set(matching.map(p => p.city))].sort();
            citySelect.innerHTML = `<option value="ALL">All Towns (${cities.length})</option>` +
                cities.map(c => `<option value="${c}">${c}</option>`).join('');
        }

        function highlightSelectedCountyPolygon(countyKey) {
            document.querySelectorAll('.county-poly').forEach(poly => {
                const name = poly.getAttribute('data-county');
                if (countyKey === 'ALL') {
                    poly.setAttribute('fill', name === 'Wake' || name === 'Johnston' ? '#ffffff' : '#f8fafc');
                    poly.setAttribute('stroke', name === 'Wake' ? '#0d9488' : '#94a3b8');
                    poly.setAttribute('stroke-width', name === 'Wake' ? '1.4' : '0.85');
                    poly.setAttribute('opacity', '1');
                } else if (name === countyKey) {
                    poly.setAttribute('fill', 'url(#activeCountyGrad)');
                    poly.setAttribute('stroke', '#0d9488');
                    poly.setAttribute('stroke-width', '1.8');
                    poly.setAttribute('opacity', '1');
                } else {
                    poly.setAttribute('fill', '#f1f5f9');
                    poly.setAttribute('stroke', '#cbd5e1');
                    poly.setAttribute('stroke-width', '0.75');
                    poly.setAttribute('opacity', '0.76');
                }
            });
        }

        // =========================================================================
        // 5. RENDER CARTOGRAPHIC CITY LABELS & ZERO-GLITCH PINS
        // =========================================================================

        function renderSvgMunicipalityLabels() {
            const layer = document.getElementById('municipalityLabelsLayer');
            const majorCities = [
                { name: 'Raleigh', lon: -78.64, lat: 35.78, major: true },
                { name: 'Cary', lon: -78.78, lat: 35.79, major: false },
                { name: 'Wake Forest', lon: -78.51, lat: 35.98, major: false },
                { name: 'Apex', lon: -78.85, lat: 35.73, major: false },
                { name: 'Garner', lon: -78.61, lat: 35.70, major: false },
                { name: 'Fuquay-Varina', lon: -78.80, lat: 35.59, major: false },
                { name: 'Knightdale', lon: -78.48, lat: 35.79, major: false },
                { name: 'Wendell', lon: -78.37, lat: 35.78, major: false },
                { name: 'Zebulon', lon: -78.31, lat: 35.82, major: false },
                { name: 'Clayton', lon: -78.46, lat: 35.65, major: true },
                { name: 'Smithfield', lon: -78.34, lat: 35.51, major: true },
                { name: 'Selma', lon: -78.28, lat: 35.54, major: false },
                { name: 'Benson', lon: -78.55, lat: 35.38, major: false },
                { name: 'Durham', lon: -78.90, lat: 35.99, major: true },
                { name: 'Chapel Hill', lon: -79.05, lat: 35.91, major: false },
                { name: 'Greensboro', lon: -79.79, lat: 36.07, major: true },
                { name: 'Winston-Salem', lon: -80.24, lat: 36.10, major: true },
                { name: 'Charlotte', lon: -80.84, lat: 35.23, major: true },
                { name: 'Fayetteville', lon: -78.88, lat: 35.05, major: true },
                { name: 'Wilmington', lon: -77.94, lat: 34.21, major: true },
                { name: 'Asheville', lon: -82.55, lat: 35.59, major: true },
                { name: 'Greenville', lon: -77.37, lat: 35.61, major: true },
                { name: 'Boone', lon: -81.67, lat: 36.22, major: false },
                { name: 'Nags Head', lon: -75.62, lat: 35.96, major: false }
            ];

            layer.innerHTML = majorCities.map(c => {
                const pt = projectNC(c.lon, c.lat);
                const fontSize = c.major ? 4.4 : 3.5;
                return `
                    <g transform="translate(${pt.x}, ${pt.y + 3.2})" pointer-events="none">
                        <circle cx="0" cy="-2.5" r="${c.major ? 1.1 : 0.75}" fill="${c.major ? '#0f172a' : '#475569'}"/>
                        <text x="0" y="1.8" fill="${c.major ? '#0f172a' : '#334155'}" font-size="${fontSize}" font-weight="${c.major ? '800' : '600'}" text-anchor="middle" class="${c.major ? 'halo-label-strong' : 'halo-label'}">${c.name}</text>
                    </g>
                `;
            }).join('');
        }

        function renderSvgPharmacyPins(pharmacies) {
            const layer = document.getElementById('pharmacyPinsLayer');

            const sortedForZIndex = [...pharmacies].sort((a, b) => {
                const aTop = (a.id === state.selectedPharmacyId || a.id === state.hoveredPharmacyId) ? 10 : 0;
                const bTop = (b.id === state.selectedPharmacyId || b.id === state.hoveredPharmacyId) ? 10 : 0;
                if (aTop !== bTop) return aTop - bTop;

                const rank = { out_of_stock: 1, low_stock: 2, in_stock: 3 };
                return (rank[a.inventory.status] || 1) - (rank[b.inventory.status] || 1);
            });

            // Adaptive pin scale tuned to the 100-county projected NC map
            const zoomScale = Math.min(0.68, Math.max(0.28, state.viewBox.w / 360));

            layer.innerHTML = sortedForZIndex.map(p => {
                const isSelected = state.selectedPharmacyId === p.id;
                const colorMap = {
                    in_stock: { fill: '#10b981', stroke: '#065f46', pulse: '#34d399' },
                    low_stock: { fill: '#f59e0b', stroke: '#92400e', pulse: '#fbbf24' },
                    out_of_stock: { fill: '#ef4444', stroke: '#991b1b', pulse: '#f87171' }
                };
                const colors = colorMap[p.inventory.status] || colorMap.in_stock;

                return `
                    <g 
                        class="pharmacy-pin-group ${isSelected ? 'is-selected' : ''}" 
                        transform="translate(${p.x}, ${p.y}) scale(${zoomScale.toFixed(3)})"
                        onclick="handleSvgPinClick(event, '${p.id}')"
                        onmouseenter="handlePinMouseEnter(event, '${p.id}')"
                        onmouseleave="handlePinMouseLeave()"
                    >
                        <circle cx="0" cy="-16" r="20" fill="transparent" class="pin-hit-target"/>

                        <g class="pharmacy-pin-visual">
                            ${p.inventory.status === 'in_stock' ? `<circle cx="0" cy="-18" r="10" fill="${colors.pulse}" class="pin-pulse-circle"/>` : ''}
                            ${isSelected ? `<circle cx="0" cy="-18" r="21" fill="none" stroke="#0d9488" stroke-width="2.5" stroke-dasharray="4,2"/>` : ''}
                            
                            <path 
                                d="M 0,0 C -8.5,-11 -13,-17 -13,-24 A 13,13 0 1,1 13,-24 C 13,-17 8.5,-11 0,0 Z" 
                                fill="${colors.fill}" 
                                stroke="#ffffff" 
                                stroke-width="2.2"
                            />
                            <circle cx="0" cy="-24" r="8.8" fill="#ffffff"/>
                            <text x="0" y="-20.8" fill="${colors.stroke}" font-size="9" font-weight="800" text-anchor="middle">
                                ${p.inventory.qty}
                            </text>
                        </g>
                    </g>
                `;
            }).join('');
        }

        function handleSvgPinClick(e, pharmacyId) {
            const svg = document.getElementById('wakeSvgCanvas');
            if (svg._wasDragged && svg._wasDragged()) return;
            e.stopPropagation();

            state.selectedPharmacyId = pharmacyId;
            refreshAllViews();
            highlightSidebarCard(pharmacyId);
            openDetailsDrawer(pharmacyId);
        }

        function handlePinMouseEnter(e, pharmacyId) {
            state.hoveredPharmacyId = pharmacyId;
            const p = NC_PHARMACIES.find(item => item.id === pharmacyId);
            if (!p) return;
            const inv = getInventoryForPharmacy(p, state.selectedMed);
            const tooltip = document.getElementById('svgHoverTooltip');

            const statusLabel = inv.status === 'in_stock' 
                ? `<span class="text-emerald-400 font-bold">In Stock (${inv.qty} units)</span>`
                : inv.status === 'low_stock'
                ? `<span class="text-amber-400 font-bold">Low Stock (${inv.qty} left)</span>`
                : `<span class="text-rose-400 font-bold">Out of Stock</span>`;

            tooltip.innerHTML = `
                <div class="font-bold text-white leading-snug">${p.name}</div>
                <div class="text-[11px] text-slate-300 mt-0.5">${p.city}, ${p.county} Co. • ${p.hours}</div>
                <div class="mt-1.5 pt-1.5 border-t border-slate-700 flex items-center justify-between gap-3">
                    ${statusLabel}
                    <span class="font-extrabold text-teal-300">$${inv.couponPrice}</span>
                </div>
            `;

            tooltip.style.left = `${Math.min(window.innerWidth - 250, e.clientX + 14)}px`;
            tooltip.style.top = `${Math.max(10, e.clientY - 22)}px`;
            tooltip.classList.remove('hidden');
        }

        function handlePinMouseLeave() {
            state.hoveredPharmacyId = null;
            document.getElementById('svgHoverTooltip').classList.add('hidden');
        }

        // =========================================================================
        // 6. MEDICATION CHIPS, SEARCH AUTOCOMPLETE & FILTERING
        // =========================================================================

        function renderMedChips() {
            const container = document.getElementById('medChipsContainer');
            container.innerHTML = MEDICATIONS.map(med => {
                const isSelected = med.id === state.selectedMed.id;
                return `
                    <button 
                        onclick="selectMedication('${med.id}')"
                        class="px-2.5 py-1 rounded-full text-xs font-semibold whitespace-nowrap transition-all border ${
                            isSelected 
                            ? 'bg-medical-600 text-white border-medical-600 shadow-2xs' 
                            : 'bg-white text-slate-700 border-slate-200 hover:border-medical-400 hover:bg-medical-50/50'
                        }"
                    >
                        ${med.name}
                    </button>
                `;
            }).join('');
        }

        function setupSearchAutocomplete() {
            const input = document.getElementById('medSearchInput');
            const dropdown = document.getElementById('autocompleteDropdown');
            const clearBtn = document.getElementById('clearSearchBtn');

            input.addEventListener('input', (e) => {
                const query = e.target.value.trim().toLowerCase();
                clearBtn.classList.toggle('hidden', query.length === 0);

                if (!query) {
                    dropdown.classList.add('hidden');
                    return;
                }

                const matches = MEDICATIONS.filter(m =>
                    m.name.toLowerCase().includes(query) ||
                    m.brand.toLowerCase().includes(query) ||
                    m.category.toLowerCase().includes(query)
                );

                if (matches.length === 0) {
                    dropdown.innerHTML = `<div class="p-3.5 text-xs text-slate-500">No medications matched "${e.target.value}". Try Amoxicillin, Albuterol, EpiPen, or Lisinopril.</div>`;
                } else {
                    dropdown.innerHTML = matches.map(m => `
                        <button onclick="selectMedication('${m.id}')" class="w-full text-left px-4 py-2.5 hover:bg-medical-50 border-b border-slate-100 last:border-none flex items-center justify-between transition-colors">
                            <div>
                                <div class="text-xs font-bold text-slate-900">${m.name}</div>
                                <div class="text-[11px] text-slate-500">${m.brand} • ${m.dosage}</div>
                            </div>
                            <span class="text-[11px] font-bold text-medical-700 bg-medical-50 px-2 py-0.5 rounded-md border border-medical-200">From $${m.baseCouponPrice.toFixed(2)}</span>
                        </button>
                    `).join('');
                }
                dropdown.classList.remove('hidden');
            });

            clearBtn.addEventListener('click', () => {
                input.value = '';
                clearBtn.classList.add('hidden');
                dropdown.classList.add('hidden');
            });

            document.addEventListener('click', (e) => {
                if (!input.contains(e.target) && !dropdown.contains(e.target)) {
                    dropdown.classList.add('hidden');
                }
            });
        }

        function selectMedication(medId) {
            const med = MEDICATIONS.find(m => m.id === medId);
            if (!med) return;
            state.selectedMed = med;

            const dropdown = document.getElementById('autocompleteDropdown');
            if (dropdown) dropdown.classList.add('hidden');

            renderMedChips();
            updateActiveMedBanner();
            refreshAllViews();
            if (state.selectedPharmacyId) {
                openDetailsDrawer(state.selectedPharmacyId);
            }
            showToast(`Updated NC pharmacy stock for ${med.name}`);
        }

        function updateActiveMedBanner() {
            const med = state.selectedMed;
            const banner = document.getElementById('activeMedBanner');
            banner.innerHTML = `
                <div class="flex items-start justify-between gap-2">
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="px-2 py-0.5 rounded-md text-[10px] font-bold uppercase tracking-wider bg-teal-500/20 text-teal-200 border border-teal-400/30">${med.category}</span>
                        </div>
                        <h2 class="text-base font-extrabold tracking-tight mt-1">${med.name}</h2>
                        <p class="text-xs text-slate-300">${med.brand} • ${med.dosage}</p>
                    </div>
                    <div class="text-right shrink-0 bg-white/10 px-2.5 py-1.5 rounded-xl border border-white/15">
                        <div class="text-[10px] uppercase tracking-wider text-teal-200 font-semibold">NC Coupon Est.</div>
                        <div class="text-sm font-extrabold text-white">$${med.baseCouponPrice.toFixed(2)}</div>
                    </div>
                </div>
            `;
        }

        function toggleQuickFilter(key) {
            state.filters[key] = !state.filters[key];
            const btnMap = {
                inStock: { id: 'filterInStock', activeClass: ['bg-emerald-50', 'border-emerald-500', 'text-emerald-800'] },
                is24Hr: { id: 'filter24Hr', activeClass: ['bg-blue-50', 'border-blue-500', 'text-blue-800'] },
                driveThru: { id: 'filterDriveThru', activeClass: ['bg-teal-50', 'border-teal-500', 'text-teal-800'] }
            };
            const cfg = btnMap[key];
            const el = document.getElementById(cfg.id);
            if (state.filters[key]) {
                el.classList.remove('bg-white', 'text-slate-700', 'border-slate-200');
                el.classList.add(...cfg.activeClass);
            } else {
                el.classList.remove(...cfg.activeClass);
                el.classList.add('bg-white', 'text-slate-700', 'border-slate-200');
            }
            refreshAllViews();
        }

        function applyFilters() {
            state.filters.city = document.getElementById('cityFilter').value;
            state.filters.chain = document.getElementById('chainFilter').value;
            state.filters.sort = document.getElementById('sortFilter').value;
            refreshAllViews();
        }

        function getFilteredPharmacies() {
            const list = NC_PHARMACIES.map(p => ({
                ...p,
                inventory: getInventoryForPharmacy(p, state.selectedMed)
            })).filter(p => {
                if (state.activeCounty !== 'ALL' && p.county !== state.activeCounty) return false;
                if (state.filters.city !== 'ALL' && p.city !== state.filters.city) return false;
                if (state.filters.chain !== 'ALL' && p.chain !== state.filters.chain) return false;
                if (state.filters.inStock && p.inventory.qty === 0) return false;
                if (state.filters.is24Hr && !p.is24Hr) return false;
                if (state.filters.driveThru && !p.driveThru) return false;
                return true;
            });

            if (state.filters.sort === 'stock') {
                list.sort((a, b) => b.inventory.qty - a.inventory.qty || a.inventory.distance - b.inventory.distance);
            } else if (state.filters.sort === 'distance') {
                list.sort((a, b) => a.inventory.distance - b.inventory.distance);
            } else if (state.filters.sort === 'price') {
                list.sort((a, b) => parseFloat(a.inventory.couponPrice) - parseFloat(b.inventory.couponPrice));
            }
            return list;
        }

        function refreshAllViews() {
            const pharmacies = getFilteredPharmacies();
            const countyCfg = NC_COUNTIES[state.activeCounty] || NC_COUNTIES['ALL'];

            document.getElementById('mapHeaderTitle').textContent = state.activeCounty === 'ALL'
                ? 'Viewing: All 100 North Carolina Counties'
                : `Viewing: ${countyCfg.label}, NC (Seat: ${countyCfg.seat || 'Raleigh'})`;

            document.getElementById('legendCountyLabel').textContent = state.activeCounty === 'ALL'
                ? 'Statewide NC Live Stock'
                : `${countyCfg.label} Live Stock`;

            const inStockCount = pharmacies.filter(p => p.inventory.status === 'in_stock').length;
            const lowStockCount = pharmacies.filter(p => p.inventory.status === 'low_stock').length;
            const outStockCount = pharmacies.filter(p => p.inventory.status === 'out_of_stock').length;

            document.getElementById('legendInStockCount').textContent = inStockCount;
            document.getElementById('legendLowStockCount').textContent = lowStockCount;
            document.getElementById('legendOutStockCount').textContent = outStockCount;

            document.getElementById('resultsCountText').textContent = `Showing ${pharmacies.length} ${pharmacies.length === 1 ? 'pharmacy' : 'pharmacies'}`;

            renderPharmacyList(pharmacies);
            renderSvgPharmacyPins(pharmacies);
        }

        function renderPharmacyList(pharmacies) {
            const container = document.getElementById('pharmacyListContainer');
            if (pharmacies.length === 0) {
                container.innerHTML = `
                    <div class="bg-white rounded-2xl border border-slate-200 p-6 text-center space-y-2">
                        <div class="w-10 h-10 rounded-full bg-slate-100 text-slate-400 flex items-center justify-center mx-auto">
                            <i class="fa-solid fa-filter-circle-xmark"></i>
                        </div>
                        <div class="text-sm font-bold text-slate-800">No pharmacies match these filters</div>
                        <p class="text-xs text-slate-500">Try turning off "In Stock Only" or switching to All 100 NC Counties.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = pharmacies.map(p => {
                const inv = p.inventory;
                const isSelected = state.selectedPharmacyId === p.id;
                const statusBadge = inv.status === 'in_stock'
                    ? `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200"><span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>${inv.qty} In Stock</span>`
                    : inv.status === 'low_stock'
                    ? `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[11px] font-bold bg-amber-50 text-amber-700 border border-amber-200"><span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>Low (${inv.qty} left)</span>`
                    : `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[11px] font-bold bg-rose-50 text-rose-700 border border-rose-200"><span class="w-1.5 h-1.5 rounded-full bg-rose-500"></span>Out of Stock</span>`;

                return `
                    <div 
                        id="card-${p.id}"
                        onclick="focusPharmacyOnMap('${p.id}')"
                        class="bg-white rounded-xl p-3.5 border transition-all cursor-pointer hover:shadow-md ${
                            isSelected ? 'border-medical-600 ring-2 ring-medical-500/20 shadow-sm' : 'border-slate-200 hover:border-slate-300'
                        }"
                    >
                        <div class="flex items-start justify-between gap-2">
                            <div>
                                <div class="flex items-center gap-1.5 flex-wrap">
                                    <span class="text-[10px] font-extrabold uppercase tracking-wider px-1.5 py-0.5 rounded bg-slate-100 text-slate-700">${p.chain}</span>
                                    <span class="text-[11px] font-semibold text-medical-700">${p.county} Co.</span>
                                    <span class="text-[11px] text-slate-400">• ${inv.distance} mi</span>
                                </div>
                                <h3 class="text-sm font-bold text-slate-900 mt-1 leading-snug">${p.name}</h3>
                                <p class="text-xs text-slate-500 mt-0.5">${p.address}</p>
                            </div>
                            <div class="text-right shrink-0">
                                ${statusBadge}
                                <div class="mt-1.5">
                                    <span class="text-xs font-extrabold text-slate-900">$${inv.couponPrice}</span>
                                    <span class="text-[10px] text-slate-400 line-through ml-1">$${inv.cashPrice}</span>
                                </div>
                            </div>
                        </div>

                        <div class="mt-2.5 pt-2 border-t border-slate-100 flex items-center justify-between text-[11px]">
                            <div class="flex items-center gap-2 text-slate-600">
                                <span><i class="fa-regular fa-clock text-slate-400 mr-1"></i>${p.hours}</span>
                                ${p.driveThru ? '<span class="text-teal-700 font-semibold"><i class="fa-solid fa-car mr-1"></i>Drive-Thru</span>' : ''}
                            </div>
                            <button onclick="event.stopPropagation(); openDetailsDrawer('${p.id}')" class="font-bold text-medical-700 hover:text-medical-900 flex items-center gap-1">
                                <span>Verify / Hold</span>
                                <i class="fa-solid fa-arrow-right text-[10px]"></i>
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function highlightSidebarCard(pharmacyId) {
            const card = document.getElementById(`card-${pharmacyId}`);
            if (card) {
                card.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
            }
        }

        function focusPharmacyOnMap(pharmacyId) {
            const p = NC_PHARMACIES.find(item => item.id === pharmacyId);
            if (!p) return;
            state.selectedPharmacyId = pharmacyId;
            refreshAllViews();

            const targetW = Math.min(state.viewBox.w, 125);
            const targetH = Math.min(state.viewBox.h, 108);
            animateViewBoxTo({
                x: p.x - targetW / 2,
                y: p.y - targetH / 2,
                w: targetW,
                h: targetH
            }, 340);
            openDetailsDrawer(pharmacyId);
        }

        function openDetailsDrawer(pharmacyId) {
            const p = NC_PHARMACIES.find(item => item.id === pharmacyId);
            if (!p) return;
            const med = state.selectedMed;
            const inv = getInventoryForPharmacy(p, med);
            const holdKey = `${p.id}-${med.id}`;
            const isReserved = Boolean(state.reservations[holdKey]);

            document.getElementById('drawerChainBadge').textContent = p.chain;

            const statusBanner = inv.status === 'in_stock'
                ? `<div class="p-3.5 rounded-xl bg-emerald-50 border border-emerald-200 flex items-center justify-between">
                        <div class="flex items-center gap-2.5">
                            <i class="fa-solid fa-circle-check text-emerald-600 text-lg"></i>
                            <div>
                                <div class="text-xs font-extrabold text-emerald-900">Verified In Stock</div>
                                <div class="text-[11px] text-emerald-700">${inv.qty} packages ready for immediate fill</div>
                            </div>
                        </div>
                        <span class="text-xs font-bold text-emerald-800 bg-white px-2.5 py-1 rounded-lg border border-emerald-200">${p.lastUpdated}</span>
                   </div>`
                : inv.status === 'low_stock'
                ? `<div class="p-3.5 rounded-xl bg-amber-50 border border-amber-200 flex items-center justify-between">
                        <div class="flex items-center gap-2.5">
                            <i class="fa-solid fa-triangle-exclamation text-amber-600 text-lg"></i>
                            <div>
                                <div class="text-xs font-extrabold text-amber-900">Low Inventory Alert</div>
                                <div class="text-[11px] text-amber-700">Only ${inv.qty} unit(s) remaining on shelf</div>
                            </div>
                        </div>
                        <span class="text-xs font-bold text-amber-800 bg-white px-2.5 py-1 rounded-lg border border-amber-200">${p.lastUpdated}</span>
                   </div>`
                : `<div class="p-3.5 rounded-xl bg-rose-50 border border-rose-200 flex items-center justify-between">
                        <div class="flex items-center gap-2.5">
                            <i class="fa-solid fa-circle-xmark text-rose-600 text-lg"></i>
                            <div>
                                <div class="text-xs font-extrabold text-rose-900">Currently Out of Stock</div>
                                <div class="text-[11px] text-rose-700">Next NC wholesaler delivery expected tomorrow 9:00 AM</div>
                            </div>
                        </div>
                   </div>`;

            document.getElementById('drawerBody').innerHTML = `
                <div>
                    <div class="text-xs font-bold text-medical-700 uppercase tracking-wider">${p.county} County, North Carolina</div>
                    <h2 class="text-xl font-extrabold text-slate-900 mt-0.5">${p.name}</h2>
                    <p class="text-xs text-slate-600 mt-1 flex items-center gap-1.5">
                        <i class="fa-solid fa-location-dot text-slate-400"></i> ${p.address}
                    </p>
                    <div class="flex flex-wrap items-center gap-3 mt-2.5 text-xs text-slate-600">
                        <span><i class="fa-solid fa-phone text-medical-600 mr-1"></i>${p.phone}</span>
                        <span><i class="fa-regular fa-clock text-medical-600 mr-1"></i>${p.hours}</span>
                    </div>
                </div>

                ${statusBanner}

                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-3">
                    <div class="flex items-center justify-between">
                        <div>
                            <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Selected Medication</div>
                            <div class="text-sm font-extrabold text-slate-900">${med.name}</div>
                            <div class="text-xs text-slate-500">${med.dosage}</div>
                        </div>
                        <div class="text-right">
                            <div class="text-[11px] text-slate-400">Coupon Price</div>
                            <div class="text-lg font-extrabold text-medical-700">$${inv.couponPrice}</div>
                            <div class="text-[11px] text-slate-400 line-through">Cash: $${inv.cashPrice}</div>
                        </div>
                    </div>
                    <p class="text-xs text-slate-600 leading-relaxed pt-2 border-t border-slate-200">${med.description}</p>
                    <div class="text-[11px] font-medium text-slate-600 bg-white p-2.5 rounded-xl border border-slate-200">
                        <i class="fa-solid fa-user-doctor text-wakeblue-600 mr-1.5"></i>Pharmacist on duty: <strong>${p.pharmacist}</strong>
                    </div>
                </div>

                <div class="space-y-2.5">
                    ${isReserved
                        ? `<div class="p-4 rounded-xl bg-teal-50 border border-teal-300 text-teal-900 space-y-1">
                                <div class="text-xs font-extrabold flex items-center gap-1.5">
                                    <i class="fa-solid fa-shield-check text-teal-600"></i> 4-Hour Inventory Hold Confirmed
                                </div>
                                <p class="text-xs text-teal-800">Hold Reference: <strong>NC-${holdKey.toUpperCase()}</strong>. Present your Rx or ID at ${p.name} within 4 hours.</p>
                           </div>`
                        : inv.qty > 0
                        ? `<button onclick="confirmPharmacyHold('${p.id}')" class="w-full py-3 px-4 rounded-xl bg-gradient-to-r from-medical-600 to-wakeblue-800 hover:from-medical-700 hover:to-wakeblue-900 text-white font-bold text-xs shadow-md transition-all flex items-center justify-center gap-2">
                                <i class="fa-solid fa-lock"></i>
                                <span>Place 4-Hour Pharmacy Inventory Hold</span>
                           </button>`
                        : `<button disabled class="w-full py-3 px-4 rounded-xl bg-slate-200 text-slate-500 font-bold text-xs cursor-not-allowed">
                                Out of Stock at This Location
                           </button>`
                    }
                </div>
            `;

            document.getElementById('detailsDrawerBackdrop').classList.remove('hidden');
            document.getElementById('detailsDrawer').classList.remove('translate-x-full');
        }

        function confirmPharmacyHold(pharmacyId) {
            const p = NC_PHARMACIES.find(item => item.id === pharmacyId);
            if (!p) return;
            const holdKey = `${p.id}-${state.selectedMed.id}`;
            state.reservations[holdKey] = true;
            refreshAllViews();
            openDetailsDrawer(pharmacyId);
            showToast(`4-Hour Hold placed at ${p.name}!`, 'success');
        }

        function closeDetailsDrawer() {
            document.getElementById('detailsDrawerBackdrop').classList.add('hidden');
            document.getElementById('detailsDrawer').classList.add('translate-x-full');
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toastContainer');
            const toast = document.createElement('div');
            const bgClass = type === 'success' ? 'bg-emerald-900 border-emerald-700' : 'bg-slate-900 border-slate-700';
            const iconClass = type === 'success' ? 'fa-circle-check text-emerald-400' : 'fa-circle-info text-teal-400';

            toast.className = `${bgClass} text-white px-4 py-3 rounded-xl shadow-xl border text-xs font-semibold flex items-center gap-2.5 transform transition-all duration-300 translate-y-2 opacity-0`;
            toast.innerHTML = `<i class="fa-solid ${iconClass} text-sm"></i><span>${message}</span>`;

            container.appendChild(toast);
            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }
    </script>
</body>
</html>
