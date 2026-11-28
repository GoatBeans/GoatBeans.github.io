# GoatBeans.github.io
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#0f172a" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Spindle Calc" />
  <link rel="manifest" href="manifest.json" />
  <title>Stair Spindle Spacing Calculator (mm)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            blueprint: '#0f172a',
          }
        }
      }
    };
  </script>
  <style>
    /* Subtle blueprint grid background */
    body {
      background-color: #0f172a;
      background-image:
        linear-gradient(to right, rgba(30, 41, 59, 0.45) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(30, 41, 59, 0.45) 1px, transparent 1px);
      background-size: 28px 28px;
    }
    /* Custom scrollbar for marking table */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0f172a;
    }
    ::-webkit-scrollbar-thumb {
      background: #334155;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #475569;
    }
  </style>
</head>
<body class="text-slate-100 min-h-screen antialiased selection:bg-amber-500/30 selection:text-amber-200">

  <!-- Main Container -->
  <div class="max-w-6xl mx-auto px-4 sm:px-6 py-6 sm:py-8">

    <!-- Header -->
    <header class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 pb-6 border-b border-slate-800">
      <div class="flex items-center gap-3.5">
        <div class="w-11 h-11 rounded-xl bg-amber-500/15 border border-amber-500/40 flex items-center justify-center shrink-0">
          <!-- Simple Spindle SVG Icon -->
          <svg class="w-6 h-6 text-amber-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <line x1="3" y1="4" x2="21" y2="4" />
            <line x1="3" y1="20" x2="21" y2="20" />
            <rect x="6" y="4" width="2.5" height="16" rx="0.5" fill="currentColor" fill-opacity="0.25" />
            <rect x="11" y="4" width="2.5" height="16" rx="0.5" fill="currentColor" fill-opacity="0.25" />
            <rect x="16" y="4" width="2.5" height="16" rx="0.5" fill="currentColor" fill-opacity="0.25" />
          </svg>
        </div>
        <div>
          <h1 class="text-xl sm:text-2xl font-bold tracking-tight text-white">Stair Spindle Spacing Calculator</h1>
          <p class="text-xs sm:text-sm text-slate-400">Precision setting-out &amp; UK Building Regs (Part K) spacing check in mm</p>
        </div>
      </div>

      <div class="flex items-center gap-2.5 self-start sm:self-auto">
        <!-- Chrome PWA Install Button (hidden until beforeinstallprompt fires) -->
        <button id="installAppBtn" type="button" class="hidden px-3.5 py-2 text-xs font-semibold rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 shadow-lg shadow-amber-500/20 transition active:scale-95 flex items-center gap-1.5">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
            <polyline points="7 10 12 15 17 10" />
            <line x1="12" y1="15" x2="12" y2="3" />
          </svg>
          <span>Install App</span>
        </button>

        <button id="resetBtn" type="button" class="px-3.5 py-2 text-xs font-medium rounded-xl bg-slate-800/90 hover:bg-slate-700 text-slate-200 border border-slate-700 transition active:scale-95">
          Reset Defaults
        </button>
      </div>
    </header>

    <!-- Main Layout Grid -->
    <main class="grid grid-cols-1 lg:grid-cols-12 gap-6 mt-6">

      <!-- Left Column: Inputs & Formula Reference (5 cols) -->
      <div class="lg:col-span-5 space-y-6">

        <!-- Dimensions Card -->
        <section class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 sm:p-6 shadow-xl">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-sm font-semibold uppercase tracking-wider text-cyan-400">1. Measurements (mm)</h2>
            <span class="text-xs font-mono text-slate-400">All units in mm</span>
          </div>

          <!-- Orientation Toggle: Horizontal vs Sloped Rake -->
          <div class="mb-5">
            <label class="block text-xs font-medium text-slate-400 mb-2">Opening Orientation</label>
            <div class="grid grid-cols-2 gap-2 p-1 bg-slate-950 rounded-xl border border-slate-800">
              <button id="modeHorizontalBtn" type="button" class="py-2 px-3 rounded-lg text-xs font-semibold transition bg-cyan-500/20 text-cyan-300 border border-cyan-500/40">
                Horizontal Landing
              </button>
              <button id="modeRakeBtn" type="button" class="py-2 px-3 rounded-lg text-xs font-semibold transition text-slate-400 hover:text-slate-200 border border-transparent">
                Sloped Rake (Stairs)
              </button>
            </div>
          </div>

          <!-- Overall Opening Length -->
          <div class="mb-4">
            <div class="flex items-center justify-between mb-1.5">
              <label for="lengthInput" id="lengthLabel" class="text-sm font-medium text-slate-200">
                Opening Length between Newels (<span class="font-mono text-cyan-400">L</span>)
              </label>
              <span class="text-xs text-slate-400">Inside-to-inside</span>
            </div>
            <div class="relative">
              <input id="lengthInput" type="number" inputmode="decimal" min="50" max="20000" step="1" value="1800"
                class="w-full bg-slate-950 border border-slate-700 focus:border-cyan-400 focus:ring-2 focus:ring-cyan-400/20 rounded-xl px-4 py-3 text-lg font-mono font-semibold text-white outline-none transition" />
              <span class="absolute right-4 top-1/2 -translate-y-1/2 text-xs font-mono text-slate-400">mm</span>
            </div>
          </div>

          <!-- Sloped Rake Sub-panel (Hidden in Horizontal mode) -->
          <div id="rakePanel" class="hidden mb-4 p-4 rounded-xl bg-slate-950/80 border border-cyan-500/30 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-xs font-semibold text-cyan-300">Rake-to-Horizontal Conversion</span>
              <div class="flex gap-1 text-[11px]">
                <button id="rakeByAngleBtn" type="button" class="px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300 border border-cyan-500/40 font-medium">By Angle</button>
                <button id="rakeByStepBtn" type="button" class="px-2 py-0.5 rounded text-slate-400 hover:text-slate-200 border border-transparent font-medium">Rise / Going</button>
              </div>
            </div>

            <!-- Pitch Angle Input -->
            <div id="rakeAngleGroup">
              <label for="pitchAngleInput" class="block text-xs text-slate-400 mb-1">Stair Pitch Angle (<span class="font-mono text-cyan-400">&theta;&deg;</span>)</label>
              <div class="relative">
                <input id="pitchAngleInput" type="number" inputmode="decimal" min="1" max="75" step="0.1" value="41.5"
                  class="w-full bg-slate-900 border border-slate-700 focus:border-cyan-400 rounded-xl px-3.5 py-2 text-sm font-mono text-white outline-none" />
                <span class="absolute right-3.5 top-1/2 -translate-y-1/2 text-xs font-mono text-slate-400">deg</span>
              </div>
            </div>

            <!-- Rise & Going Inputs -->
            <div id="rakeStepGroup" class="hidden grid grid-cols-2 gap-2.5">
              <div>
                <label for="stepRiseInput" class="block text-xs text-slate-400 mb-1">Step Rise (mm)</label>
                <input id="stepRiseInput" type="number" inputmode="decimal" min="50" max="300" step="1" value="200"
                  class="w-full bg-slate-900 border border-slate-700 focus:border-cyan-400 rounded-xl px-3 py-2 text-sm font-mono text-white outline-none" />
              </div>
              <div>
                <label for="stepGoingInput" class="block text-xs text-slate-400 mb-1">Step Going (mm)</label>
                <input id="stepGoingInput" type="number" inputmode="decimal" min="100" max="450" step="1" value="225"
                  class="w-full bg-slate-900 border border-slate-700 focus:border-cyan-400 rounded-xl px-3 py-2 text-sm font-mono text-white outline-none" />
              </div>
            </div>

            <div class="flex items-center justify-between pt-2 border-t border-slate-800 text-xs">
              <span class="text-slate-400">Calculated Horizontal Run (<span class="font-mono text-slate-200">L<sub>horiz</sub></span>):</span>
              <span id="derivedHorizRun" class="font-mono font-semibold text-cyan-300">1348.1 mm</span>
            </div>
          </div>

          <!-- Spindle Width -->
          <div class="mb-4">
            <div class="flex items-center justify-between mb-1.5">
              <label for="widthInput" class="text-sm font-medium text-slate-200">
                Spindle Width (<span class="font-mono text-amber-400">W</span>)
              </label>
              <div class="flex gap-1.5">
                <button type="button" data-width="32" class="preset-width px-2 py-0.5 text-xs font-mono rounded-md bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700">32</button>
                <button type="button" data-width="35" class="preset-width px-2 py-0.5 text-xs font-mono rounded-md bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700">35</button>
                <button type="button" data-width="41" class="preset-width px-2 py-0.5 text-xs font-mono rounded-md bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700">41</button>
                <button type="button" data-width="42" class="preset-width px-2 py-0.5 text-xs font-mono rounded-md bg-amber-500/20 text-amber-300 border border-amber-500/40">42</button>
              </div>
            </div>
            <div class="relative">
              <input id="widthInput" type="number" inputmode="decimal" min="5" max="300" step="0.5" value="42"
                class="w-full bg-slate-950 border border-slate-700 focus:border-amber-400 focus:ring-2 focus:ring-amber-400/20 rounded-xl px-4 py-3 text-lg font-mono font-semibold text-white outline-none transition" />
              <span class="absolute right-4 top-1/2 -translate-y-1/2 text-xs font-mono text-slate-400">mm</span>
            </div>
          </div>

          <!-- Maximum Allowable Gap -->
          <div>
            <div class="flex items-center justify-between mb-1.5">
              <label for="maxGapInput" class="text-sm font-medium text-slate-200">
                Max Allowable Gap (<span class="font-mono text-emerald-400">G<sub>max</sub></span>)
              </label>
              <span class="text-xs text-slate-400">UK Part K &le; 100mm</span>
            </div>
            <div class="relative">
              <input id="maxGapInput" type="number" inputmode="decimal" min="10" max="500" step="1" value="100"
                class="w-full bg-slate-950 border border-slate-700 focus:border-emerald-400 focus:ring-2 focus:ring-emerald-400/20 rounded-xl px-4 py-3 text-lg font-mono font-semibold text-white outline-none transition" />
              <span class="absolute right-4 top-1/2 -translate-y-1/2 text-xs font-mono text-slate-400">mm</span>
            </div>
          </div>
        </section>

        <!-- Formula Reference Card -->
        <section class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 sm:p-6 shadow-xl">
          <h2 class="text-sm font-semibold uppercase tracking-wider text-amber-400 mb-3">Workshop Formula Reference</h2>
          <div class="space-y-3 text-xs sm:text-sm text-slate-300">
            <div class="p-3 rounded-xl bg-slate-950/90 border border-slate-800">
              <div class="text-slate-400 text-xs mb-1">1. Minimum Number of Spindles (<span class="font-mono text-amber-400">N</span>)</div>
              <div class="font-mono text-cyan-300 font-semibold">N = &lceil; (L &minus; G<sub>max</sub>) &divide; (W + G<sub>max</sub>) &rceil;</div>
              <div class="text-[11px] text-slate-400 mt-1">Always round <strong>up</strong> to the next whole spindle so gaps never exceed G<sub>max</sub>.</div>
            </div>
            <div class="p-3 rounded-xl bg-slate-950/90 border border-slate-800">
              <div class="text-slate-400 text-xs mb-1">2. Exact Equal Clear Gap (<span class="font-mono text-emerald-400">G</span>)</div>
              <div class="font-mono text-emerald-300 font-semibold">G = (L &minus; (N &times; W)) &divide; (N + 1)</div>
              <div class="text-[11px] text-slate-400 mt-1">Divides remaining space equally across <strong>N + 1</strong> gaps (including both end gaps).</div>
            </div>
            <div class="p-3 rounded-xl bg-slate-950/90 border border-slate-800">
              <div class="text-slate-400 text-xs mb-1">3. Center-to-Center Pitch (<span class="font-mono text-slate-200">P</span>)</div>
              <div class="font-mono text-slate-200 font-semibold">P = W + G</div>
            </div>
          </div>
        </section>

      </div>

      <!-- Right Column: Results, Visual Diagram & Tape Guide (7 cols) -->
      <div class="lg:col-span-7 space-y-6">

        <!-- Primary Results Card -->
        <section class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 sm:p-6 shadow-xl">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-5">
            <h2 class="text-sm font-semibold uppercase tracking-wider text-amber-400">2. Setting-Out Results</h2>
            <!-- UK Part K Compliance Badge -->
            <span id="complianceBadge" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-500/40">
              <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
              <span>UK Regs Compliant (&le; 100 mm)</span>
            </span>
          </div>

          <!-- Key Metric Tiles -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-5">
            <!-- Number of Spindles -->
            <div class="p-4 rounded-2xl bg-slate-950 border border-slate-800 flex flex-col justify-between">
              <span class="text-xs font-medium text-slate-400">Spindles Needed (<span class="font-mono text-amber-400">N</span>)</span>
              <div class="my-2 flex items-baseline gap-2">
                <span id="spindleCountDisplay" class="text-3xl sm:text-4xl font-mono font-bold text-amber-400">13</span>
                <span class="text-xs text-slate-400">spindles</span>
              </div>
              <span id="gapCountSubtext" class="text-[11px] font-mono text-slate-400">Creates 14 equal gaps</span>
            </div>

            <!-- Exact Clear Gap -->
            <div class="p-4 rounded-2xl bg-slate-950 border border-slate-800 flex flex-col justify-between">
              <span class="text-xs font-medium text-slate-400">Exact Clear Gap (<span class="font-mono text-emerald-400">G</span>)</span>
              <div class="my-2 flex items-baseline gap-1.5">
                <span id="exactGapDisplay" class="text-3xl sm:text-4xl font-mono font-bold text-emerald-400">89.6</span>
                <span class="text-xs font-mono text-slate-400">mm</span>
              </div>
              <span id="rakeGapSubtext" class="text-[11px] font-mono text-slate-400">Spacer block size</span>
            </div>

            <!-- Center-to-Center Pitch -->
            <div class="p-4 rounded-2xl bg-slate-950 border border-slate-800 flex flex-col justify-between">
              <span class="text-xs font-medium text-slate-400">Center Pitch (<span class="font-mono text-cyan-400">W + G</span>)</span>
              <div class="my-2 flex items-baseline gap-1.5">
                <span id="pitchDisplay" class="text-3xl sm:text-4xl font-mono font-bold text-cyan-400">131.6</span>
                <span class="text-xs font-mono text-slate-400">mm</span>
              </div>
              <span class="text-[11px] font-mono text-slate-400">Center-to-center step</span>
            </div>
          </div>

          <!-- Fine-Tune Spindle Count Buttons (-1 / Optimal / +1) -->
          <div class="flex flex-wrap items-center justify-between gap-3 pt-4 border-t border-slate-800">
            <span class="text-xs text-slate-400">Adjust spindle count to test tighter or wider gaps:</span>
            <div class="inline-flex rounded-xl bg-slate-950 p-1 border border-slate-800">
              <button id="minusSpindleBtn" type="button" class="px-3.5 py-2 text-xs font-mono font-semibold rounded-lg text-slate-300 hover:bg-slate-800 transition active:scale-95">
                &minus;1 Spindle
              </button>
              <button id="optimalSpindleBtn" type="button" class="px-3.5 py-2 text-xs font-semibold rounded-lg bg-amber-500/20 text-amber-300 border border-amber-500/40 transition active:scale-95">
                Optimal
              </button>
              <button id="plusSpindleBtn" type="button" class="px-3.5 py-2 text-xs font-mono font-semibold rounded-lg text-slate-300 hover:bg-slate-800 transition active:scale-95">
                +1 Spindle
              </button>
            </div>
          </div>
        </section>

        <!-- Scaled Visual Elevation Diagram -->
        <section class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 sm:p-6 shadow-xl">
          <div class="flex items-center justify-between mb-3">
            <h2 class="text-sm font-semibold uppercase tracking-wider text-cyan-400">3. Scaled Elevation Blueprint</h2>
            <span id="diagramScaleLabel" class="text-xs font-mono text-slate-400">L = 1800 mm</span>
          </div>

          <div class="w-full bg-slate-950 border border-slate-800 rounded-xl p-3 overflow-hidden">
            <svg id="blueprintSvg" viewBox="0 0 800 220" class="w-full h-auto block" role="img" aria-label="Scaled spindle layout diagram">
              <!-- Populated dynamically via JS -->
            </svg>
          </div>
        </section>

        <!-- Cumulative Tape Measure Marking-Out Table -->
        <section class="bg-slate-900/90 border border-slate-800 rounded-2xl p-5 sm:p-6 shadow-xl">
          <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
            <div>
              <h2 class="text-sm font-semibold uppercase tracking-wider text-amber-400">4. Tape Measure Marking-Out Guide</h2>
              <p id="markingSubtitle" class="text-xs text-slate-400 mt-0.5">Hook tape at 0 mm (inside face of start newel post) and mark along the rail.</p>
            </div>
            <button id="copyGuideBtn" type="button" class="px-3.5 py-2 text-xs font-semibold rounded-xl bg-slate-800 hover:bg-slate-700 text-cyan-300 border border-slate-700 transition active:scale-95 flex items-center gap-1.5">
              <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <rect x="9" y="9" width="13" height="13" rx="2" ry="2" />
                <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" />
              </svg>
              <span id="copyBtnText">Copy Marks</span>
            </button>
          </div>

          <div class="overflow-x-auto max-h-72 rounded-xl border border-slate-800">
            <table class="w-full text-left border-collapse">
              <thead class="bg-slate-950 sticky top-0 z-10 text-[11px] uppercase tracking-wider text-slate-400 border-b border-slate-800">
                <tr>
                  <th class="py-2.5 px-3.5 font-semibold">Spindle #</th>
                  <th class="py-2.5 px-3.5 font-semibold text-emerald-400">Leading Edge</th>
                  <th class="py-2.5 px-3.5 font-semibold text-cyan-400">Centerline</th>
                  <th class="py-2.5 px-3.5 font-semibold text-amber-400">Trailing Edge</th>
                </tr>
              </thead>
              <tbody id="markingTableBody" class="divide-y divide-slate-800/70 font-mono text-xs sm:text-sm bg-slate-950/50">
                <!-- Populated dynamically via JS -->
              </tbody>
            </table>
          </div>
        </section>

      </div>
    </main>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden px-4 py-2.5 rounded-xl bg-slate-800 border border-cyan-500/50 text-xs font-medium text-white shadow-2xl">
    Copied marking-out list to clipboard!
  </div>

  <script>
    // Application State
    const state = {
      mode: 'horizontal', // 'horizontal' | 'rake'
      rakeMethod: 'angle', // 'angle' | 'step'
      length: 1800,
      pitchAngle: 41.5,
      stepRise: 200,
      stepGoing: 225,
      spindleWidth: 42,
      maxGap: 100,
      spindleOffset: 0, // -1, 0 (optimal), +1, etc.
      lastMarksText: ''
    };

    // Cached DOM References
    const els = {
      modeHorizontalBtn: document.getElementById('modeHorizontalBtn'),
      modeRakeBtn: document.getElementById('modeRakeBtn'),
      lengthLabel: document.getElementById('lengthLabel'),
      lengthInput: document.getElementById('lengthInput'),
      rakePanel: document.getElementById('rakePanel'),
      rakeByAngleBtn: document.getElementById('rakeByAngleBtn'),
      rakeByStepBtn: document.getElementById('rakeByStepBtn'),
      rakeAngleGroup: document.getElementById('rakeAngleGroup'),
      rakeStepGroup: document.getElementById('rakeStepGroup'),
      pitchAngleInput: document.getElementById('pitchAngleInput'),
      stepRiseInput: document.getElementById('stepRiseInput'),
      stepGoingInput: document.getElementById('stepGoingInput'),
      derivedHorizRun: document.getElementById('derivedHorizRun'),
      widthInput: document.getElementById('widthInput'),
      maxGapInput: document.getElementById('maxGapInput'),
      presetWidthBtns: document.querySelectorAll('.preset-width'),
      resetBtn: document.getElementById('resetBtn'),
      installAppBtn: document.getElementById('installAppBtn'),
      complianceBadge: document.getElementById('complianceBadge'),
      spindleCountDisplay: document.getElementById('spindleCountDisplay'),
      gapCountSubtext: document.getElementById('gapCountSubtext'),
      exactGapDisplay: document.getElementById('exactGapDisplay'),
      rakeGapSubtext: document.getElementById('rakeGapSubtext'),
      pitchDisplay: document.getElementById('pitchDisplay'),
      minusSpindleBtn: document.getElementById('minusSpindleBtn'),
      optimalSpindleBtn: document.getElementById('optimalSpindleBtn'),
      plusSpindleBtn: document.getElementById('plusSpindleBtn'),
      diagramScaleLabel: document.getElementById('diagramScaleLabel'),
      blueprintSvg: document.getElementById('blueprintSvg'),
      markingSubtitle: document.getElementById('markingSubtitle'),
      markingTableBody: document.getElementById('markingTableBody'),
      copyGuideBtn: document.getElementById('copyGuideBtn'),
      copyBtnText: document.getElementById('copyBtnText'),
      toast: document.getElementById('toast')
    };

    // Format number cleanly to 1 decimal place (or integer if whole)
    function fmt(num) {
      if (!Number.isFinite(num)) return '0.0';
      return (Math.round(num * 10) / 10).toFixed(1);
    }

    // Show non-intrusive toast message
    function showToast(msg) {
      els.toast.textContent = msg;
      els.toast.classList.remove('hidden');
      clearTimeout(showToast._timer);
      showToast._timer = setTimeout(() => {
        els.toast.classList.add('hidden');
      }, 2400);
    }

    // Core calculation and UI rendering
    function calculateAndRender() {
      const rawLength = Math.max(10, parseFloat(els.lengthInput.value) || 0);
      const W = Math.max(1, parseFloat(els.widthInput.value) || 42);
      const Gmax = Math.max(1, parseFloat(els.maxGapInput.value) || 100);

      let cosTheta = 1;
      let effectiveHorizLength = rawLength;

      if (state.mode === 'rake') {
        if (state.rakeMethod === 'angle') {
          const deg = Math.min(80, Math.max(0, parseFloat(els.pitchAngleInput.value) || 0));
          cosTheta = Math.cos((deg * Math.PI) / 180);
        } else {
          const rise = Math.max(1, parseFloat(els.stepRiseInput.value) || 200);
          const going = Math.max(1, parseFloat(els.stepGoingInput.value) || 225);
          const hyp = Math.hypot(rise, going);
          cosTheta = going / hyp;
        }
        effectiveHorizLength = rawLength * cosTheta;
        els.derivedHorizRun.textContent = `${fmt(effectiveHorizLength)} mm`;
      }

      // Formula 1: Minimum spindles N = ceil((L - Gmax) / (W + Gmax))
      const rawOptimalN = Math.ceil((effectiveHorizLength - Gmax) / (W + Gmax));
      const optimalN = Math.max(1, rawOptimalN);

      // Apply user +/- offset while keeping N >= 1 and total spindle width < opening length
      let N = optimalN + state.spindleOffset;
      if (N < 1) {
        N = 1;
        state.spindleOffset = 1 - optimalN;
      }
      const maxPossibleN = Math.max(1, Math.floor((effectiveHorizLength - 1) / W));
      if (N > maxPossibleN) {
        N = maxPossibleN;
        state.spindleOffset = maxPossibleN - optimalN;
      }

      // Formula 2: Exact horizontal clear gap G = (L - N * W) / (N + 1)
      const G_horiz = Math.max(0, (effectiveHorizLength - N * W) / (N + 1));
      const P_horiz = W + G_horiz;

      // In rake mode, also compute the along-rake spacing for marking the handrail/baserail
      const G_rake = cosTheta > 0 ? G_horiz / cosTheta : G_horiz;
      const W_rake = cosTheta > 0 ? W / cosTheta : W;
      const P_rake = W_rake + G_rake;

      // Update Metric Cards
      els.spindleCountDisplay.textContent = N;
      els.gapCountSubtext.textContent = `Creates ${N + 1} equal gaps`;
      els.exactGapDisplay.textContent = fmt(G_horiz);
      els.pitchDisplay.textContent = fmt(state.mode === 'rake' ? P_rake : P_horiz);

      if (state.mode === 'rake') {
        els.rakeGapSubtext.textContent = `Along-rake gap: ${fmt(G_rake)} mm`;
        els.markingSubtitle.textContent = `Hook tape at 0 mm along the sloped rail (total rake length ${fmt(rawLength)} mm).`;
        els.diagramScaleLabel.textContent = `Rake = ${fmt(rawLength)} mm (Horiz = ${fmt(effectiveHorizLength)} mm)`;
      } else {
        els.rakeGapSubtext.textContent = `Cut spacer block to ${fmt(G_horiz)} mm`;
        els.markingSubtitle.textContent = `Hook tape at 0 mm (inside face of start newel post) across ${fmt(rawLength)} mm.`;
        els.diagramScaleLabel.textContent = `L = ${fmt(rawLength)} mm`;
      }

      // Update Compliance Badge (checks horizontal sphere clearance <= 100 mm & <= Gmax)
      const isPartKCompliant = G_horiz <= 100.05;
      const isWithinUserMax = G_horiz <= Gmax + 0.05;

      if (isPartKCompliant && isWithinUserMax) {
        els.complianceBadge.className = 'inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-500/40';
        els.complianceBadge.innerHTML = `<span class="w-2 h-2 rounded-full bg-emerald-400"></span><span>Compliant (&le; ${fmt(Math.min(100, Gmax))} mm)</span>`;
      } else if (!isPartKCompliant) {
        els.complianceBadge.className = 'inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-rose-500/15 text-rose-300 border border-rose-500/40';
        els.complianceBadge.innerHTML = `<span class="w-2 h-2 rounded-full bg-rose-400"></span><span>Exceeds 100 mm UK Regs!</span>`;
      } else {
        els.complianceBadge.className = 'inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-amber-500/15 text-amber-300 border border-amber-500/40';
        els.complianceBadge.innerHTML = `<span class="w-2 h-2 rounded-full bg-amber-400"></span><span>Exceeds ${fmt(Gmax)} mm Limit</span>`;
      }

      // Highlight active +/- spindle button
      if (state.spindleOffset === 0) {
        els.optimalSpindleBtn.className = 'px-3.5 py-2 text-xs font-semibold rounded-lg bg-amber-500/20 text-amber-300 border border-amber-500/40 transition active:scale-95';
      } else {
        els.optimalSpindleBtn.className = 'px-3.5 py-2 text-xs font-semibold rounded-lg text-slate-300 hover:bg-slate-800 border border-transparent transition active:scale-95';
      }

      // Render Blueprint SVG & Marking Table
      renderBlueprintSvg(
        state.mode === 'rake' ? rawLength : effectiveHorizLength,
        N,
        state.mode === 'rake' ? W_rake : W,
        state.mode === 'rake' ? G_rake : G_horiz,
        G_horiz
      );

      renderMarkingTable(
        state.mode === 'rake' ? rawLength : effectiveHorizLength,
        N,
        state.mode === 'rake' ? W_rake : W,
        state.mode === 'rake' ? G_rake : G_horiz
      );
    }

    // Draw scaled SVG elevation of newel posts, rails, spindles, and first gap dimension
    function renderBlueprintSvg(totalLen, N, unitW, unitG, clearHorizGap) {
      const svgW = 800;
      const svgH = 220;
      const postW = 34;
      const marginX = 24;
      const innerSpanPx = svgW - (marginX + postW) * 2;
      const scale = totalLen > 0 ? innerSpanPx / totalLen : 1;

      const railTopY = 44;
      const railBotY = 172;
      const railThick = 12;

      let parts = [];

      // Subtle background grid lines
      parts.push(`<rect x="0" y="0" width="${svgW}" height="${svgH}" fill="#020617" />`);

      // Top & Bottom Rails
      const spanStartX = marginX + postW;
      const spanEndX = svgW - marginX - postW;
      parts.push(`<rect x="${spanStartX}" y="${railTopY}" width="${innerSpanPx}" height="${railThick}" fill="#1e293b" stroke="#475569" stroke-width="1" />`);
      parts.push(`<rect x="${spanStartX}" y="${railBotY - railThick}" width="${innerSpanPx}" height="${railThick}" fill="#1e293b" stroke="#475569" stroke-width="1" />`);

      // Left & Right Newel Posts
      parts.push(`<rect x="${marginX}" y="22" width="${postW}" height="172" rx="3" fill="#334155" stroke="#64748b" stroke-width="1.5" />`);
      parts.push(`<rect x="${spanEndX}" y="22" width="${postW}" height="172" rx="3" fill="#334155" stroke="#64748b" stroke-width="1.5" />`);
      parts.push(`<text x="${marginX + postW / 2}" y="112" fill="#94a3b8" font-size="10" font-family="JetBrains Mono, monospace" text-anchor="middle" transform="rotate(-90 ${marginX + postW / 2} 112)">NEWEL</text>`);
      parts.push(`<text x="${spanEndX + postW / 2}" y="112" fill="#94a3b8" font-size="10" font-family="JetBrains Mono, monospace" text-anchor="middle" transform="rotate(-90 ${spanEndX + postW / 2} 112)">NEWEL</text>`);

      // Draw Spindles
      const spindleTop = railTopY + railThick;
      const spindleH = railBotY - railThick - spindleTop;
      const maxDrawSpindles = Math.min(N, 80); // Cap visual elements for ultra-long runs

      for (let i = 0; i < maxDrawSpindles; i++) {
        const leadingMm = unitG + i * (unitW + unitG);
        const x = spanStartX + leadingMm * scale;
        const wPx = Math.max(2, unitW * scale);
        parts.push(`<rect x="${x.toFixed(2)}" y="${spindleTop}" width="${wPx.toFixed(2)}" height="${spindleH}" fill="#f59e0b" fill-opacity="0.85" stroke="#fbbf24" stroke-width="0.75" />`);
      }

      // Gap Dimension Callout on First Gap
      const firstGapPx = Math.max(12, unitG * scale);
      const dimY = 108;
      const gapColor = clearHorizGap <= 100.05 ? '#34d399' : '#fb7185';
      parts.push(`<line x1="${spanStartX}" y1="${dimY}" x2="${spanStartX + unitG * scale}" y2="${dimY}" stroke="${gapColor}" stroke-width="2" />`);
      parts.push(`<rect x="${spanStartX + firstGapPx / 2 - 28}" y="${dimY - 19}" width="56" height="16" rx="4" fill="#0f172a" stroke="${gapColor}" stroke-width="1" />`);
      parts.push(`<text x="${spanStartX + firstGapPx / 2}" y="${dimY - 8}" fill="${gapColor}" font-size="10" font-weight="bold" font-family="JetBrains Mono, monospace" text-anchor="middle">${fmt(unitG)}</text>`);

      // Overall Opening Dimension Line at Bottom
      const totalDimY = 206;
      parts.push(`<line x1="${spanStartX}" y1="${totalDimY}" x2="${spanEndX}" y2="${totalDimY}" stroke="#38bdf8" stroke-width="1.2" stroke-dasharray="4 3" />`);
      parts.push(`<text x="${svgW / 2}" y="${totalDimY - 4}" fill="#38bdf8" font-size="11" font-family="JetBrains Mono, monospace" text-anchor="middle">Opening = ${fmt(totalLen)} mm (${N} spindles @ ${fmt(unitW)} mm)</text>`);

      els.blueprintSvg.innerHTML = parts.join('');
    }

    // Render Cumulative Tape Measure Marking-Out Table
    function renderMarkingTable(totalLen, N, unitW, unitG) {
      const rows = [];
      const plainLines = [
        `Stair Spindle Marking-Out Guide (${N} spindles, Gap: ${fmt(unitG)} mm, Total: ${fmt(totalLen)} mm)`,
        `------------------------------------------------------------`
      ];

      // Start Newel reference row
      rows.push(`
        <tr class="text-slate-400 bg-slate-900/40">
          <td class="py-2 px-3.5">Start Post</td>
          <td class="py-2 px-3.5">&mdash;</td>
          <td class="py-2 px-3.5">&mdash;</td>
          <td class="py-2 px-3.5 text-slate-200 font-semibold">0.0 mm</td>
        </tr>
      `);

      for (let i = 1; i <= N; i++) {
        const leading = unitG + (i - 1) * (unitW + unitG);
        const center = leading + unitW / 2;
        const trailing = leading + unitW;

        rows.push(`
          <tr class="hover:bg-slate-800/50 transition">
            <td class="py-2 px-3.5 text-slate-300 font-semibold">#${i}</td>
            <td class="py-2 px-3.5 text-emerald-300">${fmt(leading)} mm</td>
            <td class="py-2 px-3.5 text-cyan-300">${fmt(center)} mm</td>
            <td class="py-2 px-3.5 text-amber-300">${fmt(trailing)} mm</td>
          </tr>
        `);

        plainLines.push(`Spindle #${i}: Lead ${fmt(leading)} mm | Center ${fmt(center)} mm | Trail ${fmt(trailing)} mm`);
      }

      // End Newel reference row
      rows.push(`
        <tr class="text-slate-400 bg-slate-900/40">
          <td class="py-2 px-3.5">End Post</td>
          <td class="py-2 px-3.5 text-slate-200 font-semibold">${fmt(totalLen)} mm</td>
          <td class="py-2 px-3.5">&mdash;</td>
          <td class="py-2 px-3.5">&mdash;</td>
        </tr>
      `);

      plainLines.push(`End Post Inside Face: ${fmt(totalLen)} mm`);
      state.lastMarksText = plainLines.join('\n');
      els.markingTableBody.innerHTML = rows.join('');
    }

    // Copy marking-out table to clipboard safely (works inside iframes too)
    function copyMarkingGuide() {
      const textarea = document.createElement('textarea');
      textarea.value = state.lastMarksText;
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand('copy');
        els.copyBtnText.textContent = 'Copied!';
        showToast('Copied tape-measure marks to clipboard!');
        setTimeout(() => {
          els.copyBtnText.textContent = 'Copy Marks';
        }, 2000);
      } catch (err) {
        showToast('Unable to copy automatically.');
      }
      document.body.removeChild(textarea);
    }

    // Bind UI Event Listeners
    function initEvents() {
      // Orientation toggle
      els.modeHorizontalBtn.addEventListener('click', () => {
        state.mode = 'horizontal';
        state.spindleOffset = 0;
        els.modeHorizontalBtn.className = 'py-2 px-3 rounded-lg text-xs font-semibold transition bg-cyan-500/20 text-cyan-300 border border-cyan-500/40';
        els.modeRakeBtn.className = 'py-2 px-3 rounded-lg text-xs font-semibold transition text-slate-400 hover:text-slate-200 border border-transparent';
        els.rakePanel.classList.add('hidden');
        els.lengthLabel.innerHTML = 'Opening Length between Newels (<span class="font-mono text-cyan-400">L</span>)';
        calculateAndRender();
      });

      els.modeRakeBtn.addEventListener('click', () => {
        state.mode = 'rake';
        state.spindleOffset = 0;
        els.modeRakeBtn.className = 'py-2 px-3 rounded-lg text-xs font-semibold transition bg-cyan-500/20 text-cyan-300 border border-cyan-500/40';
        els.modeHorizontalBtn.className = 'py-2 px-3 rounded-lg text-xs font-semibold transition text-slate-400 hover:text-slate-200 border border-transparent';
        els.rakePanel.classList.remove('hidden');
        els.lengthLabel.innerHTML = 'Sloped Rake Length between Newels (<span class="font-mono text-cyan-400">L<sub>rake</sub></span>)';
        calculateAndRender();
      });

      // Rake calculation method toggle
      els.rakeByAngleBtn.addEventListener('click', () => {
        state.rakeMethod = 'angle';
        els.rakeByAngleBtn.className = 'px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300 border border-cyan-500/40 font-medium';
        els.rakeByStepBtn.className = 'px-2 py-0.5 rounded text-slate-400 hover:text-slate-200 border border-transparent font-medium';
        els.rakeAngleGroup.classList.remove('hidden');
        els.rakeStepGroup.classList.add('hidden');
        calculateAndRender();
      });

      els.rakeByStepBtn.addEventListener('click', () => {
        state.rakeMethod = 'step';
        els.rakeByStepBtn.className = 'px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300 border border-cyan-500/40 font-medium';
        els.rakeByAngleBtn.className = 'px-2 py-0.5 rounded text-slate-400 hover:text-slate-200 border border-transparent font-medium';
        els.rakeStepGroup.classList.remove('hidden');
        els.rakeAngleGroup.classList.add('hidden');
        calculateAndRender();
      });

      // Live numeric inputs
      [
        els.lengthInput,
        els.pitchAngleInput,
        els.stepRiseInput,
        els.stepGoingInput,
        els.widthInput,
        els.maxGapInput
      ].forEach((input) => {
        input.addEventListener('input', () => {
          state.spindleOffset = 0;
          calculateAndRender();
        });
      });

      // Preset spindle width buttons
      els.presetWidthBtns.forEach((btn) => {
        btn.addEventListener('click', () => {
          const w = btn.getAttribute('data-width');
          els.widthInput.value = w;
          state.spindleOffset = 0;
          els.presetWidthBtns.forEach((b) => {
            b.className = 'preset-width px-2 py-0.5 text-xs font-mono rounded-md bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700';
          });
          btn.className = 'preset-width px-2 py-0.5 text-xs font-mono rounded-md bg-amber-500/20 text-amber-300 border border-amber-500/40';
          calculateAndRender();
        });
      });

      // +/- 1 Spindle adjustments
      els.minusSpindleBtn.addEventListener('click', () => {
        state.spindleOffset -= 1;
        calculateAndRender();
      });

      els.optimalSpindleBtn.addEventListener('click', () => {
        state.spindleOffset = 0;
        calculateAndRender();
      });

      els.plusSpindleBtn.addEventListener('click', () => {
        state.spindleOffset += 1;
        calculateAndRender();
      });

      // Copy button
      els.copyGuideBtn.addEventListener('click', copyMarkingGuide);

      // Reset Defaults
      els.resetBtn.addEventListener('click', () => {
        state.mode = 'horizontal';
        state.rakeMethod = 'angle';
        state.spindleOffset = 0;
        els.lengthInput.value = 1800;
        els.pitchAngleInput.value = 41.5;
        els.stepRiseInput.value = 200;
        els.stepGoingInput.value = 225;
        els.widthInput.value = 42;
        els.maxGapInput.value = 100;
        els.modeHorizontalBtn.click();
        showToast('Reset to default workshop values');
      });
    }

    // Safe Chrome PWA Install Prompt Listener
    function initSafeInstallPrompt() {
      let deferredPrompt = null;

      window.addEventListener('beforeinstallprompt', (e) => {
        e.preventDefault();
        deferredPrompt = e;
        if (els.installAppBtn) {
          els.installAppBtn.classList.remove('hidden');
        }
      });

      if (els.installAppBtn) {
        els.installAppBtn.addEventListener('click', async () => {
          if (!deferredPrompt) return;
          try {
            deferredPrompt.prompt();
            const choice = await deferredPrompt.userChoice;
            if (choice && choice.outcome === 'accepted') {
              els.installAppBtn.classList.add('hidden');
            }
          } catch (err) {
            // Safely ignore if prompt cannot be shown in current context
          }
          deferredPrompt = null;
        });
      }

      window.addEventListener('appinstalled', () => {
        deferredPrompt = null;
        if (els.installAppBtn) {
          els.installAppBtn.classList.add('hidden');
        }
      });
    }

    // Initialize application on DOMContentLoaded
    window.addEventListener('DOMContentLoaded', () => {
      initEvents();
      initSafeInstallPrompt();
      calculateAndRender();
    });
  </script>
</body>
</html>
```
