```html
<!DOCTYPE html>
<html lang="es" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#050806" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>Meta 10K Delivery</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            obsidian: '#050806',
            card: '#0D1310',
            borderDark: '#1E2D25',
            emeraldMain: '#10b981',
            amberMain: '#f59e0b',
          }
        }
      }
    };
  </script>
  <style>
    * {
      -webkit-tap-highlight-color: transparent;
      box-sizing: border-box;
    }
    body {
      background-color: #050806;
      color: #F3F4F6;
      font-family: 'Inter', system-ui, sans-serif;
      overscroll-behavior-y: none;
    }
    .safe-bottom {
      padding-bottom: calc(env(safe-area-inset-bottom, 0px) + 5.5rem);
    }
    .nav-safe-bottom {
      padding-bottom: calc(env(safe-area-inset-bottom, 0px) + 0.5rem);
    }
    .tab-panel {
      display: none;
      animation: fadeIn 0.18s ease-out;
    }
    .tab-panel.active {
      display: block;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type="number"] {
      -moz-appearance: textfield;
    }
    /* Estilos exclusivos para impresión / Guardar como PDF */
    #print-area {
      display: none;
    }
    @media print {
      @page {
        margin: 12mm;
        size: auto;
      }
      body {
        background: #ffffff !important;
        color: #111827 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }
      #app-shell,
      .no-print {
        display: none !important;
      }
      #print-area {
        display: block !important;
        width: 100% !important;
        background: #ffffff !important;
        color: #111827 !important;
      }
      .pdf-table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 14px;
        font-size: 11px;
      }
      .pdf-table th,
      .pdf-table td {
        border: 1px solid #d1d5db;
        padding: 7px 8px;
        text-align: left;
      }
      .pdf-table th {
        background-color: #f3f4f6 !important;
        font-weight: 700;
        color: #111827;
      }
      .pdf-table th.num,
      .pdf-table td.num {
        text-align: right;
      }
    }
  </style>
</head>
<body class="bg-obsidian text-gray-100 min-h-screen antialiased">

  <!-- CONTENEDOR PRINCIPAL -->
  <div id="app-shell" class="max-w-md mx-auto min-h-screen flex flex-col relative">

    <!-- HEADER SUPERIOR -->
    <header class="sticky top-0 z-30 bg-obsidian/95 backdrop-blur-md border-b border-borderDark px-4 py-3 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <div class="w-9 h-9 rounded-xl bg-emeraldMain/15 border border-emeraldMain/40 flex items-center justify-center text-emeraldMain shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
          </svg>
        </div>
        <div>
          <h1 class="text-sm font-extrabold text-white tracking-tight leading-tight">Meta 10K Delivery</h1>
          <p id="header-today-badge" class="text-[11px] font-semibold text-emerald-400">Cargando escala...</p>
        </div>
      </div>
      <span id="header-save-dot" class="inline-flex items-center gap-1.5 text-[10px] font-semibold px-2.5 py-1 rounded-full bg-card border border-borderDark text-gray-300">
        <span class="w-1.5 h-1.5 rounded-full bg-emeraldMain"></span>
        Auto-guardado
      </span>
    </header>

    <!-- CONTENIDO DE PESTAÑAS -->
    <main class="flex-1 px-4 pt-4 safe-bottom">

      <!-- ================= PESTAÑA 1: INICIO ================= -->
      <section id="tab-home" class="tab-panel active space-y-4">

        <!-- Tarjeta de Progreso hacia Meta -->
        <div class="bg-card border border-borderDark rounded-2xl p-4 shadow-lg">
          <div class="flex items-end justify-between mb-2">
            <div>
              <p class="text-[11px] uppercase tracking-wider text-gray-400 font-semibold">Total acumulado neto</p>
              <p id="stat-total-net" class="text-2xl font-extrabold text-white mt-0.5">R$ 0,00</p>
            </div>
            <div class="text-right">
              <p class="text-[11px] text-gray-400">Meta: <strong id="stat-goal-label" class="text-gray-200">R$ 10.000,00</strong></p>
              <p id="stat-percent" class="text-base font-extrabold text-emeraldMain">0.0%</p>
            </div>
          </div>

          <div class="w-full h-3 bg-obsidian rounded-full overflow-hidden border border-borderDark">
            <div id="goal-progress-bar" class="h-full bg-gradient-to-r from-emerald-600 to-emeraldMain rounded-full transition-all duration-300" style="width: 0%;"></div>
          </div>

          <div class="grid grid-cols-3 gap-2 mt-3.5 pt-3 border-t border-borderDark text-center">
            <div>
              <p class="text-[10px] uppercase text-gray-400 font-medium">Falta</p>
              <p id="stat-remaining" class="text-xs font-bold text-white mt-0.5">R$ 10.000,00</p>
            </div>
            <div>
              <p class="text-[10px] uppercase text-gray-400 font-medium">Prom. / día</p>
              <p id="stat-avg-day" class="text-xs font-bold text-emerald-400 mt-0.5">R$ 0,00</p>
            </div>
            <div>
              <p class="text-[10px] uppercase text-gray-400 font-medium">Folgas aprox.</p>
              <p id="stat-folgas-left" class="text-xs font-bold text-amberMain mt-0.5">--</p>
            </div>
          </div>
        </div>

        <!-- Formulario Rápido de Registro -->
        <div class="bg-card border border-borderDark rounded-2xl p-4">
          <div class="mb-3">
            <h2 class="text-sm font-bold text-white">Registrar movimiento</h2>
            <p class="text-[11px] text-gray-400">iFood principal • Uber y 99 extras • Gastos</p>
          </div>

          <form id="movement-form" class="space-y-3">
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label for="mov-date" class="block text-xs font-medium text-gray-300 mb-1">Fecha</label>
                <input id="mov-date" type="date" required class="w-full bg-obsidian border border-borderDark rounded-xl px-3 py-2.5 text-xs text-gray-100 focus:outline-none focus:border-emeraldMain" />
              </div>
              <div>
                <label for="mov-type" class="block text-xs font-medium text-gray-300 mb-1">App / Tipo</label>
                <select id="mov-type" class="w-full bg-obsidian border border-borderDark rounded-xl px-3 py-2.5 text-xs font-semibold text-white focus:outline-none focus:border-emeraldMain">
                  <option value="ifood">iFood (Principal)</option>
                  <option value="uber">Uber (Extra)</option>
                  <option value="app99">99 (Extra)</option>
                  <option value="expense">Gasto / Despesa (-)</option>
                </select>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-3">
              <div>
                <label for="mov-amount" class="block text-xs font-medium text-gray-300 mb-1">Monto (R$)</label>
                <input id="mov-amount" type="number" step="0.01" min="0.01" inputmode="decimal" placeholder="0,00" required class="w-full bg-obsidian border border-borderDark rounded-xl px-3 py-2.5 text-sm font-bold text-white placeholder-gray-600 focus:outline-none focus:border-emeraldMain" />
              </div>
              <div>
                <label for="mov-note" class="block text-xs font-medium text-gray-300 mb-1">Nota (opcional)</label>
                <input id="mov-note" type="text" placeholder="Ej: Bono, lluvia..." class="w-full bg-obsidian border border-borderDark rounded-xl px-3 py-2.5 text-xs text-gray-200 placeholder-gray-600 focus:outline-none focus:border-emeraldMain" />
              </div>
            </div>

            <button type="submit" class="w-full bg-emeraldMain hover:bg-emerald-400 text-obsidian font-extrabold py-3 rounded-xl text-sm shadow-lg shadow-emeraldMain/20 active:scale-[0.98] transition">
              Guardar registro
            </button>
          </form>
        </div>

        <!-- Historial y Botón PDF -->
        <div class="bg-card border border-borderDark rounded-2xl p-4 space-y-3">
          <div class="flex items-center justify-between gap-2">
            <div>
              <h2 class="text-sm font-bold text-white">Historial</h2>
              <p id="history-count" class="text-[11px] text-gray-400">0 movimientos</p>
            </div>
            <button type="button" id="btn-open-pdf" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-emeraldMain/15 border border-emeraldMain/40 text-emerald-300 text-xs font-bold hover:bg-emeraldMain/25 active:scale-95 transition">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
              </svg>
              Descargar / Imprimir PDF
            </button>
          </div>
          <div id="history-list" class="space-y-2"></div>
        </div>

      </section>

      <!-- ================= PESTAÑA 2: HORARIO ================= -->
      <section id="tab-schedule" class="tab-panel space-y-4">

        <!-- Aviso de descanso CLT -->
        <div class="bg-emeraldMain/10 border border-emeraldMain/30 rounded-2xl p-3.5 flex items-start gap-3">
          <div class="w-8 h-8 rounded-lg bg-emeraldMain/20 flex items-center justify-center text-emeraldMain shrink-0 mt-0.5">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
            </svg>
          </div>
          <div>
            <h2 class="text-xs font-bold text-emerald-300 uppercase tracking-wide">Planificador CLT 12x36</h2>
            <p class="text-xs text-gray-300 mt-0.5 leading-relaxed">
              Tu turno CLT es de <strong class="text-white">11:30 a.m. a 12:00 a.m. (medianoche)</strong>. Cortar a tiempo en tus folgas protege tu sueño para el día siguiente.
            </p>
          </div>
        </div>

        <!-- Estrategias de Horario -->
        <div class="space-y-2.5">
          <h3 class="text-xs font-bold uppercase tracking-wider text-gray-400 px-1">Estrategias recomendadas</h3>

          <button type="button" data-strategy="balanced" class="strategy-card w-full text-left bg-card border-2 border-emeraldMain rounded-2xl p-3.5 transition">
            <div class="flex items-center justify-between">
              <span class="text-sm font-bold text-white">Turno Almuerzo + Cena</span>
              <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-emeraldMain/20 text-emerald-300 border border-emeraldMain/30">Recomendado</span>
            </div>
            <p class="text-xs text-gray-300 mt-1.5">
              <strong class="text-emerald-400">11:00–14:30</strong> Almuerzo • <span class="text-gray-400">Pausa 14:30–18:00</span> • <strong class="text-emerald-400">18:00–22:00</strong> Cena
            </p>
            <p class="text-[11px] text-gray-400 mt-1">Corte límite: <strong class="text-white">22:00</strong> • 7h30m productivas</p>
          </button>

          <button type="button" data-strategy="short" class="strategy-card w-full text-left bg-card border border-borderDark rounded-2xl p-3.5 transition">
            <div class="flex items-center justify-between">
              <span class="text-sm font-bold text-white">Turno Noche Corto</span>
              <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-amberMain/20 text-amber-300 border border-amberMain/30">Descanso extra</span>
            </div>
            <p class="text-xs text-gray-300 mt-1.5">
              Solo pico de cena: <strong class="text-amberMain">18:00–22:30</strong> (sin pausa larga)
            </p>
            <p class="text-[11px] text-gray-400 mt-1">Corte límite: <strong class="text-white">22:30</strong> • 4h30m en calle</p>
          </button>
        </div>

        <!-- Cronómetro de Jornada -->
        <div class="bg-card border border-borderDark rounded-2xl p-4 space-y-4">
          <div class="flex items-center justify-between">
            <div>
              <h3 class="text-sm font-bold text-white">Cronómetro de jornada</h3>
              <p id="timer-strategy-label" class="text-[11px] text-emerald-400">Turno Almuerzo + Cena (Corte 22:00)</p>
            </div>
            <span id="timer-status-badge" class="text-[10px] font-semibold px-2 py-1 rounded-full bg-obsidian border border-borderDark text-gray-400">
              Detenido
            </span>
          </div>

          <div class="bg-obsidian border border-borderDark rounded-2xl py-5 text-center">
            <div id="timer-display" class="text-4xl font-extrabold tracking-widest text-white font-mono">00:00:00</div>
            <div class="mt-2.5 flex items-center justify-center gap-4 text-xs">
              <span class="text-gray-400">Hoy: <strong id="timer-today-earned" class="text-emerald-400">R$ 0,00</strong></span>
              <span class="text-gray-600">|</span>
              <span class="text-gray-400">Ritmo: <strong id="timer-rph" class="text-white">R$ 0,00/h</strong></span>
            </div>
          </div>

          <div class="grid grid-cols-3 gap-2">
            <button type="button" id="btn-timer-start" class="bg-emeraldMain hover:bg-emerald-400 text-obsidian font-bold py-3 rounded-xl text-xs active:scale-95 transition">
              Iniciar
            </button>
            <button type="button" id="btn-timer-pause" class="bg-obsidian border border-borderDark text-gray-200 font-semibold py-3 rounded-xl text-xs active:scale-95 transition disabled:opacity-40" disabled>
              Pausar
            </button>
            <button type="button" id="btn-timer-finish" class="bg-obsidian border border-red-500/40 text-red-300 font-semibold py-3 rounded-xl text-xs active:scale-95 transition disabled:opacity-40" disabled>
              Finalizar
            </button>
          </div>
        </div>

      </section>

      <!-- ================= PESTAÑA 3: CALENDARIO ================= -->
      <section id="tab-calendar" class="tab-panel space-y-4">

        <!-- Tarjeta del Calendario Mensual -->
        <div class="bg-card border border-borderDark rounded-2xl p-4">
          <div class="flex items-center justify-between mb-4">
            <button type="button" id="cal-prev-month" class="w-9 h-9 rounded-xl bg-obsidian border border-borderDark flex items-center justify-center text-gray-300 hover:text-emeraldMain active:scale-95 transition" aria-label="Mes anterior">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
              </svg>
            </button>
            <h2 id="cal-month-label" class="text-sm font-bold text-white capitalize">Diciembre 2026</h2>
            <button type="button" id="cal-next-month" class="w-9 h-9 rounded-xl bg-obsidian border border-borderDark flex items-center justify-center text-gray-300 hover:text-emeraldMain active:scale-95 transition" aria-label="Mes siguiente">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
              </svg>
            </button>
          </div>

          <div class="grid grid-cols-7 gap-1 text-center text-[10px] font-semibold text-gray-400 uppercase mb-2">
            <div>Dom</div>
            <div>Lun</div>
            <div>Mar</div>
            <div>Mié</div>
            <div>Jue</div>
            <div>Vie</div>
            <div>Sáb</div>
          </div>

          <div id="calendar-grid" class="grid grid-cols-7 gap-1.5"></div>

          <!-- Leyenda -->
          <div class="mt-4 pt-3 border-t border-borderDark grid grid-cols-2 gap-2 text-[11px] text-gray-300">
            <span class="flex items-center gap-1.5">
              <span class="w-3 h-3 rounded bg-emeraldMain/25 border border-emeraldMain shrink-0"></span>
              Sí trabajé / hice dinero
            </span>
            <span class="flex items-center gap-1.5">
              <span class="w-3 h-3 rounded bg-amberMain/25 border border-amberMain shrink-0"></span>
              No hice nada / Descansé
            </span>
            <span class="flex items-center gap-1.5">
              <span class="w-3 h-3 rounded bg-slate-800 border border-slate-600 shrink-0"></span>
              Trabajo CLT (11:30–00:00)
            </span>
            <span class="flex items-center gap-1.5">
              <span class="w-3 h-3 rounded bg-obsidian border border-emeraldMain/40 shrink-0"></span>
              Pendiente / Folga
            </span>
          </div>
        </div>

        <p class="text-center text-[11px] text-gray-400">
          Toca cualquier día del calendario para marcar si hiciste dinero o ver tu resumen.
        </p>

      </section>

      <!-- ================= PESTAÑA 4: AJUSTES ================= -->
      <section id="tab-settings" class="tab-panel space-y-4">

        <!-- Metas y Escala -->
        <div class="bg-card border border-borderDark rounded-2xl p-4 space-y-3">
          <h2 class="text-sm font-bold text-white">Metas y escala 12x36</h2>
          <div>
            <label for="setting-goal" class="block text-xs font-medium text-gray-300 mb-1">Meta total (R$)</label>
            <input id="setting-goal" type="number" step="50" min="100" class="w-full bg-obsidian border border-borderDark rounded-xl px-3.5 py-2.5 text-sm font-bold text-white focus:outline-none focus:border-emeraldMain" />
          </div>
          <div>
            <label for="setting-daily-target" class="block text-xs font-medium text-gray-300 mb-1">Meta diaria sugerida en folga (R$)</label>
            <input id="setting-daily-target" type="number" step="10" min="10" class="w-full bg-obsidian border border-borderDark rounded-xl px-3.5 py-2.5 text-sm font-bold text-white focus:outline-none focus:border-emeraldMain" />
          </div>
          <div>
            <label for="setting-anchor-date" class="block text-xs font-medium text-gray-300 mb-1">Fecha ancla de Folga (12x36)</label>
            <input id="setting-anchor-date" type="date" class="w-full bg-obsidian border border-borderDark rounded-xl px-3.5 py-2.5 text-sm font-semibold text-emerald-300 focus:outline-none focus:border-emeraldMain" />
            <p class="text-[11px] text-gray-500 mt-1">Desde esta fecha alterna: 1 día Folga, 1 día Trabajo CLT.</p>
          </div>
          <button type="button" id="btn-save-settings" class="w-full bg-emeraldMain hover:bg-emerald-400 text-obsidian font-extrabold py-3 rounded-xl text-sm active:scale-95 transition">
            Guardar ajustes
          </button>
        </div>

        <!-- Respaldo JSON -->
        <div class="bg-card border border-borderDark rounded-2xl p-4 space-y-3">
          <div>
            <h2 class="text-sm font-bold text-white">Respaldo de datos (JSON)</h2>
            <p class="text-xs text-gray-400 mt-0.5">Guarda una copia de tus movimientos y calendario.</p>
          </div>
          <button type="button" id="btn-export-json" class="w-full flex items-center justify-center gap-2 bg-obsidian border border-emeraldMain/40 text-emerald-300 font-bold py-2.5 rounded-xl text-xs hover:bg-emeraldMain/10 active:scale-95 transition">
            Descargar Respaldo (JSON)
          </button>
          <label class="w-full flex items-center justify-center gap-2 bg-obsidian border border-borderDark text-gray-200 font-bold py-2.5 rounded-xl text-xs hover:border-gray-500 cursor-pointer active:scale-95 transition">
            Restaurar Respaldo (JSON)
            <input type="file" id="input-import-json" accept="application/json" class="hidden" />
          </label>
        </div>

        <!-- Guía Chrome Android -->
        <div class="bg-card border border-borderDark rounded-2xl p-4 space-y-2">
          <h2 class="text-sm font-bold text-white">Instalar en tu celular (Chrome Android)</h2>
          <ol class="text-xs text-gray-300 space-y-1.5 list-decimal list-inside leading-relaxed">
            <li>Abre este archivo en <strong class="text-white">Google Chrome</strong>.</li>
            <li>Toca el menú <strong class="text-white">⋮</strong> arriba a la derecha.</li>
            <li>Selecciona <strong class="text-emerald-400">Añadir a pantalla de inicio</strong>.</li>
          </ol>
        </div>

      </section>

    </main>

    <!-- NAVEGACIÓN INFERIOR FIJA -->
    <nav class="fixed bottom-0 left-0 right-0 z-40 bg-obsidian/95 backdrop-blur-lg border-t border-borderDark nav-safe-bottom">
      <div class="max-w-md mx-auto grid grid-cols-4 px-2 pt-2">
        <button type="button" data-tab="tab-home" class="nav-btn flex flex-col items-center gap-1 py-1.5 text-emeraldMain transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
          </svg>
          <span class="text-[11px] font-semibold">Inicio</span>
        </button>

        <button type="button" data-tab="tab-schedule" class="nav-btn flex flex-col items-center gap-1 py-1.5 text-gray-500 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          <span class="text-[11px] font-semibold">Horario</span>
        </button>

        <button type="button" data-tab="tab-calendar" class="nav-btn flex flex-col items-center gap-1 py-1.5 text-gray-500 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
          </svg>
          <span class="text-[11px] font-semibold">Calendario</span>
        </button>

        <button type="button" data-tab="tab-settings" class="nav-btn flex flex-col items-center gap-1 py-1.5 text-gray-500 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
          <span class="text-[11px] font-semibold">Ajustes</span>
        </button>
      </div>
    </nav>

    <!-- MODAL DE DÍA DEL CALENDARIO -->
    <div id="day-modal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-sm flex items-end sm:items-center justify-center p-3">
      <div class="bg-card border border-borderDark rounded-2xl w-full max-w-sm p-4 space-y-4">
        <div class="flex items-start justify-between">
          <div>
            <h3 id="day-modal-date" class="text-base font-bold text-white">--</h3>
            <p id="day-modal-auto-type" class="text-xs font-medium text-gray-400 mt-0.5">--</p>
          </div>
          <button type="button" id="btn-close-day-modal" class="w-8 h-8 rounded-lg bg-obsidian border border-borderDark flex items-center justify-center text-gray-400 hover:text-white">✕</button>
        </div>

        <div class="space-y-2">
          <p class="text-xs font-semibold text-gray-300">¿Hiciste dinero este día?</p>
          <div class="grid grid-cols-2 gap-2">
            <button type="button" data-status="worked" class="day-status-btn py-2.5 px-2 rounded-xl border border-emeraldMain/50 bg-emeraldMain/15 text-emerald-300 text-xs font-bold active:scale-95 transition">
              Sí, trabajé delivery
            </button>
            <button type="button" data-status="rest" class="day-status-btn py-2.5 px-2 rounded-xl border border-amberMain/50 bg-amberMain/15 text-amber-300 text-xs font-bold active:scale-95 transition">
              No hice nada / Descansé
            </button>
            <button type="button" data-status="clt" class="day-status-btn py-2.5 px-2 rounded-xl border border-slate-600 bg-slate-800 text-slate-200 text-xs font-bold active:scale-95 transition">
              Trabajo CLT
            </button>
            <button type="button" data-status="clear" class="day-status-btn py-2.5 px-2 rounded-xl border border-borderDark bg-obsidian text-gray-400 text-xs font-semibold active:scale-95 transition">
              Limpiar estado
            </button>
          </div>
        </div>

        <div id="day-modal-summary" class="bg-obsidian border border-borderDark rounded-xl p-3 text-xs space-y-1"></div>

        <button type="button" id="btn-day-add-mov" class="w-full bg-emeraldMain hover:bg-emerald-400 text-obsidian font-extrabold py-2.5 rounded-xl text-xs active:scale-95 transition">
          + Agregar movimiento en esta fecha
        </button>
      </div>
    </div>

    <!-- MODAL DE VISTA PREVIA PDF -->
    <div id="pdf-modal" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-end sm:items-center justify-center p-3">
      <div class="bg-card border border-borderDark rounded-2xl w-full max-w-md max-h-[90vh] flex flex-col overflow-hidden">
        <div class="p-4 border-b border-borderDark flex items-center justify-between">
          <div>
            <h3 class="text-sm font-bold text-white">Extracto PDF</h3>
            <p class="text-[11px] text-gray-400">Vista previa antes de imprimir o guardar</p>
          </div>
          <button type="button" id="btn-close-pdf" class="w-8 h-8 rounded-lg bg-obsidian border border-borderDark flex items-center justify-center text-gray-400 hover:text-white">✕</button>
        </div>

        <div class="px-4 py-2.5 flex gap-2 border-b border-borderDark bg-obsidian/50">
          <button type="button" data-filter="all" class="pdf-filter-btn flex-1 py-1.5 rounded-lg text-[11px] font-bold bg-emeraldMain text-obsidian transition">
            Todo el historial
          </button>
          <button type="button" data-filter="month" class="pdf-filter-btn flex-1 py-1.5 rounded-lg text-[11px] font-semibold bg-card border border-borderDark text-gray-300 transition">
            Este mes
          </button>
          <button type="button" data-filter="30d" class="pdf-filter-btn flex-1 py-1.5 rounded-lg text-[11px] font-semibold bg-card border border-borderDark text-gray-300 transition">
            Últimos 30 días
          </button>
        </div>

        <div id="pdf-preview-content" class="p-4 overflow-y-auto flex-1 space-y-3 bg-obsidian/40"></div>

        <div class="p-4 border-t border-borderDark bg-card">
          <button type="button" id="btn-print-now" class="w-full bg-emeraldMain hover:bg-emerald-400 text-obsidian font-extrabold py-3 rounded-xl text-xs flex items-center justify-center gap-2 active:scale-95 transition">
            Imprimir / Guardar PDF
          </button>
        </div>
      </div>
    </div>

    <!-- TOAST -->
    <div id="toast" class="fixed top-16 left-1/2 -translate-x-1/2 z-50 hidden bg-card border border-emeraldMain/50 text-white text-xs font-semibold px-4 py-2 rounded-full shadow-2xl pointer-events-none">
      Guardado
    </div>

  </div>

  <!-- ÁREA EXCLUSIVA PARA IMPRESIÓN / PDF -->
  <div id="print-area"></div>

  <script>
    document.addEventListener('DOMContentLoaded', () => {
      'use strict';

      const STORAGE_KEY = 'meta10k_v2';

      const STRATEGIES = {
        balanced: { label: 'Turno Almuerzo + Cena (Corte 22:00)' },
        short: { label: 'Turno Noche Corto (Corte 22:30)' }
      };

      const TYPE_LABELS = {
        ifood: 'iFood',
        uber: 'Uber',
        app99: '99',
        expense: 'Gasto'
      };

      function toLocalDateStr(d) {
        const y = d.getFullYear();
        const m = String(d.getMonth() + 1).padStart(2, '0');
        const day = String(d.getDate()).padStart(2, '0');
        return `${y}-${m}-${day}`;
      }

      function parseLocalDate(str) {
        const [y, m, d] = str.split('-').map(Number);
        return new Date(y, m - 1, d);
      }

      function formatBRL(num) {
        return (Number(num) || 0).toLocaleString('pt-BR', {
          style: 'currency',
          currency: 'BRL'
        });
      }

      function formatDisplayDate(str) {
        if (!str) return '--';
        const d = parseLocalDate(str);
        return d.toLocaleDateString('es-ES', { day: '2-digit', month: 'short', year: 'numeric' });
      }

      function escapeHtml(str) {
        return String(str || '').replace(/[&<>"']/g, s => ({
          '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
        }[s]));
      }

      const defaultState = {
        goal: 10000,
        dailyTarget: 200,
        anchorFolgaDate: '2026-11-21',
        strategy: 'balanced',
        movements: [], // { id, date, type: 'ifood'|'uber'|'app99'|'expense', amount, note }
        dayStatuses: {}, // { 'YYYY-MM-DD': 'worked'|'rest'|'clt' }
        timer: {
          running: false,
          startTime: null,
          elapsedMs: 0
        }
      };

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return JSON.parse(JSON.stringify(defaultState));
          const parsed = JSON.parse(raw);
          return {
            goal: Number(parsed.goal) > 0 ? Number(parsed.goal) : 10000,
            dailyTarget: Number(parsed.dailyTarget) > 0 ? Number(parsed.dailyTarget) : 200,
            anchorFolgaDate: parsed.anchorFolgaDate || '2026-11-21',
            strategy: parsed.strategy && STRATEGIES[parsed.strategy] ? parsed.strategy : 'balanced',
            movements: Array.isArray(parsed.movements) ? parsed.movements : [],
            dayStatuses: parsed.dayStatuses && typeof parsed.dayStatuses === 'object' ? parsed.dayStatuses : {},
            timer: {
              running: Boolean(parsed.timer && parsed.timer.running),
              startTime: parsed.timer && parsed.timer.startTime ? Number(parsed.timer.startTime) : null,
              elapsedMs: parsed.timer && parsed.timer.elapsedMs ? Number(parsed.timer.elapsedMs) : 0
            }
          };
        } catch (err) {
          console.error('Error al cargar estado:', err);
          return JSON.parse(JSON.stringify(defaultState));
        }
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (err) {
          console.error('Error al guardar estado:', err);
        }
      }

      let state = loadState();
      let currentCalDate = new Date();
      currentCalDate.setDate(1);
      let selectedDayStr = null;
      let currentPdfFilter = 'all';
      let timerInterval = null;

      function showToast(msg) {
        const toast = document.getElementById('toast');
        toast.textContent = msg;
        toast.classList.remove('hidden');
        clearTimeout(toast._tid);
        toast._tid = setTimeout(() => toast.classList.add('hidden'), 2200);
      }

      function isFolga12x36(dateStr) {
        const anchor = parseLocalDate(state.anchorFolgaDate);
        const target = parseLocalDate(dateStr);
        const diffDays = Math.round((target.getTime() - anchor.getTime()) / 86400000);
        return Math.abs(diffDays) % 2 === 0;
      }

      function getSignedAmount(mov) {
        const amt = Number(mov.amount) || 0;
        return mov.type === 'expense' ? -amt : amt;
      }

      // ================= NAVEGACIÓN POR PESTAÑAS =================
      const navButtons = document.querySelectorAll('.nav-btn');
      const tabPanels = document.querySelectorAll('.tab-panel');

      function switchTab(tabId) {
        tabPanels.forEach(panel => {
          panel.classList.toggle('active', panel.id === tabId);
        });
        navButtons.forEach(btn => {
          const active = btn.dataset.tab === tabId;
          btn.classList.toggle('text-emeraldMain', active);
          btn.classList.toggle('text-gray-500', !active);
        });
      }

      navButtons.forEach(btn => {
        btn.addEventListener('click', () => switchTab(btn.dataset.tab));
      });

      // ================= RENDER HEADER =================
      function renderHeader() {
        const badge = document.getElementById('header-today-badge');
        const todayStr = toLocalDateStr(new Date());
        const folga = isFolga12x36(todayStr);
        if (folga) {
          badge.textContent = 'Hoy: FOLGA (Delivery)';
          badge.className = 'text-[11px] font-semibold text-emerald-400';
        } else {
          badge.textContent = 'Hoy: CLT (11:30–00:00)';
          badge.className = 'text-[11px] font-semibold text-amber-300';
        }
      }

      // ================= RENDER INICIO =================
      function renderHome() {
        const goal = Number(state.goal) || 10000;
        const totalNet = state.movements.reduce((s, m) => s + getSignedAmount(m), 0);
        const remaining = Math.max(0, goal - totalNet);
        const pct = Math.min(100, Math.max(0, (totalNet / goal) * 100));

        const dailyTotals = {};
        state.movements.forEach(m => {
          dailyTotals[m.date] = (dailyTotals[m.date] || 0) + getSignedAmount(m);
        });
        const daysCount = Object.keys(dailyTotals).length;
        const avgPerDay = daysCount > 0 ? totalNet / daysCount : 0;
        const pace = avgPerDay > 0 ? avgPerDay : (Number(state.dailyTarget) || 200);
        const folgasLeft = remaining === 0 ? 0 : Math.ceil(remaining / pace);

        document.getElementById('stat-total-net').textContent = formatBRL(totalNet);
        document.getElementById('stat-goal-label').textContent = formatBRL(goal);
        document.getElementById('stat-percent').textContent = `${pct.toFixed(1)}%`;
        document.getElementById('goal-progress-bar').style.width = `${pct}%`;
        document.getElementById('stat-remaining').textContent = formatBRL(remaining);
        document.getElementById('stat-avg-day').textContent = daysCount > 0 ? formatBRL(avgPerDay) : formatBRL(state.dailyTarget);
        document.getElementById('stat-folgas-left').textContent = remaining === 0 ? '¡Listo!' : `${folgasLeft} folgas`;

        renderHistory();
        updateTimerEarnings();
      }

      function renderHistory() {
        const list = document.getElementById('history-list');
        const count = document.getElementById('history-count');
        count.textContent = `${state.movements.length} ${state.movements.length === 1 ? 'movimiento' : 'movimientos'}`;

        if (state.movements.length === 0) {
          list.innerHTML = `<div class="text-center py-6 text-xs text-gray-500 border border-dashed border-borderDark rounded-xl">Aún no hay movimientos registrados.</div>`;
          return;
        }

        const sorted = [...state.movements].sort((a, b) => b.date.localeCompare(a.date) || b.id.localeCompare(a.id));
        list.innerHTML = sorted.map(m => {
          const isExp = m.type === 'expense';
          const badgeColors = {
            ifood: 'bg-red-500/15 text-red-300 border-red-500/30',
            uber: 'bg-gray-200/10 text-gray-200 border-gray-400/30',
            app99: 'bg-amberMain/15 text-amber-300 border-amberMain/30',
            expense: 'bg-orange-500/15 text-orange-300 border-orange-500/30'
          };
          return `
            <div class="bg-obsidian border border-borderDark rounded-xl px-3 py-2.5 flex items-center justify-between gap-2">
              <div class="min-w-0 flex-1">
                <div class="flex items-center gap-2">
                  <span class="text-[10px] font-bold px-2 py-0.5 rounded-md border ${badgeColors[m.type] || ''}">${TYPE_LABELS[m.type] || m.type}</span>
                  <span class="text-[11px] text-gray-400">${formatDisplayDate(m.date)}</span>
                </div>
                ${m.note ? `<p class="text-[11px] text-gray-300 mt-1 truncate">${escapeHtml(m.note)}</p>` : ''}
              </div>
              <div class="flex items-center gap-2 shrink-0">
                <span class="text-xs font-extrabold ${isExp ? 'text-orange-400' : 'text-emerald-400'}">
                  ${isExp ? '-' : '+'}${formatBRL(m.amount)}
                </span>
                <button type="button" data-del-id="${m.id}" class="btn-del-mov p-1.5 rounded-lg text-gray-500 hover:text-red-400 hover:bg-card transition" aria-label="Eliminar">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                  </svg>
                </button>
              </div>
            </div>
          `;
        }).join('');
      }

      document.getElementById('history-list').addEventListener('click', e => {
        const btn = e.target.closest('.btn-del-mov');
        if (!btn) return;
        const id = btn.dataset.delId;
        state.movements = state.movements.filter(m => m.id !== id);
        saveState();
        renderHome();
        renderCalendar();
        showToast('Movimiento eliminado');
      });

      const movDateInput = document.getElementById('mov-date');
      movDateInput.value = toLocalDateStr(new Date());

      document.getElementById('movement-form').addEventListener('submit', e => {
        e.preventDefault();
        const date = movDateInput.value || toLocalDateStr(new Date());
        const type = document.getElementById('mov-type').value;
        const amount = Number(document.getElementById('mov-amount').value);
        const note = document.getElementById('mov-note').value.trim();

        if (!amount || amount <= 0) {
          showToast('Ingresa un monto válido');
          return;
        }

        state.movements.push({
          id: `${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
          date,
          type,
          amount,
          note
        });

        if (type !== 'expense' && !state.dayStatuses[date]) {
          state.dayStatuses[date] = 'worked';
        }

        saveState();
        document.getElementById('mov-amount').value = '';
        document.getElementById('mov-note').value = '';
        renderHome();
        renderCalendar();
        showToast('Registro guardado');
      });

      // ================= HORARIO Y CRONÓMETRO =================
      function renderStrategy() {
        document.querySelectorAll('.strategy-card').forEach(card => {
          const active = card.dataset.strategy === state.strategy;
          card.classList.toggle('border-emeraldMain', active);
          card.classList.toggle('border-2', active);
          card.classList.toggle('border-borderDark', !active);
          card.classList.toggle('border', !active);
        });
        document.getElementById('timer-strategy-label').textContent = STRATEGIES[state.strategy].label;
      }

      document.querySelectorAll('.strategy-card').forEach(card => {
        card.addEventListener('click', () => {
          state.strategy = card.dataset.strategy;
          saveState();
          renderStrategy();
          showToast('Estrategia actualizada');
        });
      });

      function getElapsedMs() {
        if (state.timer.running && state.timer.startTime) {
          return state.timer.elapsedMs + (Date.now() - state.timer.startTime);
        }
        return state.timer.elapsedMs;
      }

      function formatHMS(ms) {
        const totalSec = Math.floor(ms / 1000);
        const h = String(Math.floor(totalSec / 3600)).padStart(2, '0');
        const m = String(Math.floor((totalSec % 3600) / 60)).padStart(2, '0');
        const s = String(totalSec % 60).padStart(2, '0');
        return `${h}:${m}:${s}`;
      }

      function updateTimerEarnings() {
        const today = toLocalDateStr(new Date());
        const earnedToday = state.movements
          .filter(m => m.date === today)
          .reduce((s, m) => s + getSignedAmount(m), 0);
        document.getElementById('timer-today-earned').textContent = formatBRL(earnedToday);
        const hours = getElapsedMs() / 3600000;
        const rph = hours > 0.02 ? earnedToday / hours : 0;
        document.getElementById('timer-rph').textContent = `${formatBRL(rph)}/h`;
      }

      function updateTimerUI() {
        const ms = getElapsedMs();
        document.getElementById('timer-display').textContent = formatHMS(ms);
        updateTimerEarnings();

        const btnStart = document.getElementById('btn-timer-start');
        const btnPause = document.getElementById('btn-timer-pause');
        const btnFinish = document.getElementById('btn-timer-finish');
        const badge = document.getElementById('timer-status-badge');

        if (state.timer.running) {
          btnStart.disabled = true;
          btnStart.classList.add('opacity-40');
          btnPause.disabled = false;
          btnFinish.disabled = false;
          badge.textContent = 'En ruta';
          badge.className = 'text-[10px] font-semibold px-2 py-1 rounded-full bg-emeraldMain/20 border border-emeraldMain/40 text-emerald-300';
        } else if (ms > 0) {
          btnStart.disabled = false;
          btnStart.textContent = 'Reanudar';
          btnStart.classList.remove('opacity-40');
          btnPause.disabled = true;
          btnFinish.disabled = false;
          badge.textContent = 'En pausa';
          badge.className = 'text-[10px] font-semibold px-2 py-1 rounded-full bg-amberMain/20 border border-amberMain/40 text-amber-300';
        } else {
          btnStart.disabled = false;
          btnStart.textContent = 'Iniciar';
          btnStart.classList.remove('opacity-40');
          btnPause.disabled = true;
          btnFinish.disabled = true;
          badge.textContent = 'Detenido';
          badge.className = 'text-[10px] font-semibold px-2 py-1 rounded-full bg-obsidian border border-borderDark text-gray-400';
        }
      }

      function startTimerLoop() {
        clearInterval(timerInterval);
        timerInterval = setInterval(updateTimerUI, 1000);
      }

      document.getElementById('btn-timer-start').addEventListener('click', () => {
        if (state.timer.running) return;
        state.timer.running = true;
        state.timer.startTime = Date.now();
        saveState();
        startTimerLoop();
        updateTimerUI();
      });

      document.getElementById('btn-timer-pause').addEventListener('click', () => {
        if (!state.timer.running) return;
        state.timer.elapsedMs += Date.now() - state.timer.startTime;
        state.timer.running = false;
        state.timer.startTime = null;
        saveState();
        clearInterval(timerInterval);
        updateTimerUI();
      });

      document.getElementById('btn-timer-finish').addEventListener('click', () => {
        state.timer.running = false;
        state.timer.startTime = null;
        state.timer.elapsedMs = 0;
        saveState();
        clearInterval(timerInterval);
        updateTimerUI();
        showToast('Jornada finalizada');
      });

      // ================= CALENDARIO 12x36 =================
      function renderCalendar() {
        const year = currentCalDate.getFullYear();
        const month = currentCalDate.getMonth();
        document.getElementById('cal-month-label').textContent = currentCalDate.toLocaleDateString('es-ES', { month: 'long', year: 'numeric' });

        const firstDay = new Date(year, month, 1).getDay();
        const daysInMonth = new Date(year, month + 1, 0).getDate();
        const todayStr = toLocalDateStr(new Date());
        const grid = document.getElementById('calendar-grid');

        let html = '';
        for (let i = 0; i < firstDay; i++) {
          html += `<div class="h-12"></div>`;
        }

        for (let day = 1; day <= daysInMonth; day++) {
          const dStr = `${year}-${String(month + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
          const folga = isFolga12x36(dStr);
          const dayNet = state.movements
            .filter(m => m.date === dStr)
            .reduce((s, m) => s + getSignedAmount(m), 0);
          const status = state.dayStatuses[dStr] || null;
          const isToday = dStr === todayStr;

          let cls = '';
          let sub = '';

          if (status === 'worked') {
            cls = 'bg-emeraldMain/20 border-emeraldMain text-emerald-100';
            sub = dayNet !== 0 ? `R$${Math.round(dayNet)}` : 'Trabajé';
          } else if (status === 'rest') {
            cls = 'bg-amberMain/20 border-amberMain text-amber-100';
            sub = 'Descansé';
          } else if (status === 'clt') {
            cls = 'bg-slate-800 border-slate-600 text-slate-300';
            sub = 'CLT';
          } else if (folga) {
            cls = 'bg-obsidian border-emeraldMain/40 text-emerald-300';
            sub = dayNet > 0 ? `R$${Math.round(dayNet)}` : 'Folga';
          } else {
            cls = 'bg-slate-900/70 border-slate-700/60 text-slate-400';
            sub = 'CLT';
          }

          const ring = isToday ? 'ring-2 ring-white/80' : '';

          html += `
            <button type="button" data-date="${dStr}" class="cal-day-btn h-12 rounded-xl border ${cls} ${ring} flex flex-col items-center justify-center active:scale-95 transition">
              <span class="text-xs font-bold leading-none">${day}</span>
              <span class="text-[8px] font-semibold mt-0.5 leading-none truncate max-w-full px-0.5">${sub}</span>
            </button>
          `;
        }
        grid.innerHTML = html;
      }

      document.getElementById('cal-prev-month').addEventListener('click', () => {
        currentCalDate.setMonth(currentCalDate.getMonth() - 1);
        renderCalendar();
      });

      document.getElementById('cal-next-month').addEventListener('click', () => {
        currentCalDate.setMonth(currentCalDate.getMonth() + 1);
        renderCalendar();
      });

      const dayModal = document.getElementById('day-modal');

      function openDayModal(dStr) {
        selectedDayStr = dStr;
        const folga = isFolga12x36(dStr);
        const status = state.dayStatuses[dStr];
        const statusText = status === 'worked' ? 'Marcado: Sí trabajé delivery'
          : status === 'rest' ? 'Marcado: No hice nada / Descansé'
          : status === 'clt' ? 'Marcado: Trabajo CLT'
          : (folga ? 'Escala automática: Folga / Delivery' : 'Escala automática: Trabajo CLT');

        document.getElementById('day-modal-date').textContent = formatDisplayDate(dStr);
        document.getElementById('day-modal-auto-type').textContent = statusText;

        const dayMovs = state.movements.filter(m => m.date === dStr);
        const sumIfood = dayMovs.filter(m => m.type === 'ifood').reduce((s, m) => s + Number(m.amount), 0);
        const sumUber = dayMovs.filter(m => m.type === 'uber').reduce((s, m) => s + Number(m.amount), 0);
        const sum99 = dayMovs.filter(m => m.type === 'app99').reduce((s, m) => s + Number(m.amount), 0);
        const sumExp = dayMovs.filter(m => m.type === 'expense').reduce((s, m) => s + Number(m.amount), 0);
        const net = sumIfood + sumUber + sum99 - sumExp;

        document.getElementById('day-modal-summary').innerHTML = `
          <div class="flex justify-between"><span class="text-gray-400">iFood:</span><span class="text-white font-semibold">${formatBRL(sumIfood)}</span></div>
          <div class="flex justify-between"><span class="text-gray-400">Uber / 99:</span><span class="text-white font-semibold">${formatBRL(sumUber + sum99)}</span></div>
          <div class="flex justify-between"><span class="text-gray-400">Gastos:</span><span class="text-orange-300 font-semibold">-${formatBRL(sumExp)}</span></div>
          <div class="flex justify-between pt-1.5 border-t border-borderDark"><span class="text-gray-300 font-bold">Neto del día:</span><span class="text-emerald-400 font-extrabold">${formatBRL(net)}</span></div>
        `;

        dayModal.classList.remove('hidden');
      }

      document.getElementById('calendar-grid').addEventListener('click', e => {
        const btn = e.target.closest('.cal-day-btn');
        if (!btn) return;
        openDayModal(btn.dataset.date);
      });

      document.getElementById('btn-close-day-modal').addEventListener('click', () => {
        dayModal.classList.add('hidden');
      });

      document.querySelectorAll('.day-status-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          if (!selectedDayStr) return;
          const st = btn.dataset.status;
          if (st === 'clear') {
            delete state.dayStatuses[selectedDayStr];
            showToast('Estado limpiado');
          } else {
            state.dayStatuses[selectedDayStr] = st;
            showToast('Estado guardado');
          }
          saveState();
          renderCalendar();
          openDayModal(selectedDayStr);
        });
      });

      document.getElementById('btn-day-add-mov').addEventListener('click', () => {
        if (selectedDayStr) {
          movDateInput.value = selectedDayStr;
        }
        dayModal.classList.add('hidden');
        switchTab('tab-home');
        document.getElementById('mov-amount').focus();
      });

      // ================= PDF / EXTRACTO =================
      const pdfModal = document.getElementById('pdf-modal');

      function getFilteredMovements(filter) {
        const now = new Date();
        const monthPrefix = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`;
        const cutoff = new Date(now);
        cutoff.setDate(cutoff.getDate() - 30);
        const cutoffStr = toLocalDateStr(cutoff);

        return [...state.movements]
          .filter(m => {
            if (filter === 'month') return m.date.startsWith(monthPrefix);
            if (filter === '30d') return m.date >= cutoffStr;
            return true;
          })
          .sort((a, b) => b.date.localeCompare(a.date) || b.id.localeCompare(a.id));
      }

      function getExtractTotals(movs) {
        let ifood = 0, uber = 0, app99 = 0, expense = 0;
        movs.forEach(m => {
          const amt = Number(m.amount) || 0;
          if (m.type === 'ifood') ifood += amt;
          else if (m.type === 'uber') uber += amt;
          else if (m.type === 'app99') app99 += amt;
          else if (m.type === 'expense') expense += amt;
        });
        return { ifood, uber, app99, expense, net: ifood + uber + app99 - expense };
      }

      function renderPdfPreview() {
        document.querySelectorAll('.pdf-filter-btn').forEach(btn => {
          const active = btn.dataset.filter === currentPdfFilter;
          btn.className = active
            ? 'pdf-filter-btn flex-1 py-1.5 rounded-lg text-[11px] font-bold bg-emeraldMain text-obsidian transition'
            : 'pdf-filter-btn flex-1 py-1.5 rounded-lg text-[11px] font-semibold bg-card border border-borderDark text-gray-300 transition';
        });

        const movs = getFilteredMovements(currentPdfFilter);
        const t = getExtractTotals(movs);
        const box = document.getElementById('pdf-preview-content');

        const rows = movs.length === 0
          ? `<div class="text-center py-6 text-xs text-gray-400 border border-dashed border-borderDark rounded-xl">Sin movimientos en este período.</div>`
          : `
            <div class="overflow-x-auto border border-borderDark rounded-xl">
              <table class="w-full text-[11px]">
                <thead class="bg-card text-gray-400 border-b border-borderDark">
                  <tr>
                    <th class="px-2.5 py-2 text-left">Fecha</th>
                    <th class="px-2 py-2 text-left">Tipo</th>
                    <th class="px-2.5 py-2 text-right">Monto</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-borderDark">
                  ${movs.map(m => `
                    <tr>
                      <td class="px-2.5 py-2 text-gray-200 whitespace-nowrap">${formatDisplayDate(m.date)}</td>
                      <td class="px-2 py-2 text-gray-300">${TYPE_LABELS[m.type] || m.type}</td>
                      <td class="px-2.5 py-2 text-right font-bold ${m.type === 'expense' ? 'text-orange-400' : 'text-emerald-400'}">
                        ${m.type === 'expense' ? '-' : '+'}${formatBRL(m.amount)}
                      </td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `;

        box.innerHTML = `
          <div class="grid grid-cols-2 gap-2 text-xs">
            <div class="bg-card border border-borderDark rounded-xl p-2.5"><span class="text-gray-400 block text-[10px]">iFood</span><strong class="text-white">${formatBRL(t.ifood)}</strong></div>
            <div class="bg-card border border-borderDark rounded-xl p-2.5"><span class="text-gray-400 block text-[10px]">Uber + 99</span><strong class="text-white">${formatBRL(t.uber + t.app99)}</strong></div>
            <div class="bg-card border border-borderDark rounded-xl p-2.5"><span class="text-gray-400 block text-[10px]">Gastos</span><strong class="text-orange-300">-${formatBRL(t.expense)}</strong></div>
            <div class="bg-card border border-borderDark rounded-xl p-2.5"><span class="text-gray-400 block text-[10px]">Neto del período</span><strong class="text-emerald-400">${formatBRL(t.net)}</strong></div>
          </div>
          ${rows}
        `;
      }

      document.getElementById('btn-open-pdf').addEventListener('click', () => {
        renderPdfPreview();
        pdfModal.classList.remove('hidden');
      });

      document.getElementById('btn-close-pdf').addEventListener('click', () => {
        pdfModal.classList.add('hidden');
      });

      document.querySelectorAll('.pdf-filter-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          currentPdfFilter = btn.dataset.filter;
          renderPdfPreview();
        });
      });

      document.getElementById('btn-print-now').addEventListener('click', () => {
        const movs = getFilteredMovements(currentPdfFilter);
        const t = getExtractTotals(movs);
        const label = currentPdfFilter === 'month' ? 'Este mes' : currentPdfFilter === '30d' ? 'Últimos 30 días' : 'Todo el historial';

        document.getElementById('print-area').innerHTML = `
          <div style="border-bottom: 2px solid #10b981; padding-bottom: 10px; display: flex; justify-content: space-between; align-items: flex-end;">
            <div>
              <h1 style="margin:0; font-size:20px; font-weight:800; color:#111827;">Meta 10K Delivery — Extracto</h1>
              <p style="margin:2px 0 0; font-size:12px; color:#4b5563;">Período: <strong>${label}</strong> • Escala CLT 12x36</p>
            </div>
            <div style="font-size:10px; color:#6b7280; text-align:right;">${new Date().toLocaleString('es-ES')}</div>
          </div>
          <div style="display:grid; grid-template-columns:repeat(4,1fr); gap:8px; margin-top:12px;">
            <div style="border:1px solid #d1d5db; padding:8px; border-radius:6px;"><div style="font-size:10px; color:#6b7280;">iFood</div><div style="font-size:14px; font-weight:700;">${formatBRL(t.ifood)}</div></div>
            <div style="border:1px solid #d1d5db; padding:8px; border-radius:6px;"><div style="font-size:10px; color:#6b7280;">Uber / 99</div><div style="font-size:14px; font-weight:700;">${formatBRL(t.uber + t.app99)}</div></div>
            <div style="border:1px solid #d1d5db; padding:8px; border-radius:6px;"><div style="font-size:10px; color:#6b7280;">Gastos</div><div style="font-size:14px; font-weight:700; color:#ea580c;">-${formatBRL(t.expense)}</div></div>
            <div style="border:1px solid #d1d5db; padding:8px; border-radius:6px; background:#f9fafb;"><div style="font-size:10px; color:#6b7280;">NETO</div><div style="font-size:14px; font-weight:800; color:#059669;">${formatBRL(t.net)}</div></div>
          </div>
          <table class="pdf-table">
            <thead>
              <tr>
                <th>Fecha</th>
                <th>App / Tipo</th>
                <th>Nota</th>
                <th class="num">Monto</th>
              </tr>
            </thead>
            <tbody>
              ${movs.length === 0
                ? `<tr><td colspan="4" style="text-align:center; padding:16px;">Sin movimientos registrados en este período.</td></tr>`
                : movs.map(m => `
                  <tr>
                    <td>${formatDisplayDate(m.date)}</td>
                    <td>${TYPE_LABELS[m.type] || m.type}</td>
                    <td>${escapeHtml(m.note || '-')}</td>
                    <td class="num" style="font-weight:700; color:${m.type === 'expense' ? '#ea580c' : '#059669'};">${m.type === 'expense' ? '-' : '+'}${formatBRL(m.amount)}</td>
                  </tr>
                `).join('')
              }
            </tbody>
          </table>
        `;
        window.print();
      });

      // ================= AJUSTES Y BACKUP =================
      function renderSettings() {
        document.getElementById('setting-goal').value = state.goal;
        document.getElementById('setting-daily-target').value = state.dailyTarget;
        document.getElementById('setting-anchor-date').value = state.anchorFolgaDate;
      }

      document.getElementById('btn-save-settings').addEventListener('click', () => {
        const g = Number(document.getElementById('setting-goal').value) || 10000;
        const d = Number(document.getElementById('setting-daily-target').value) || 200;
        const a = document.getElementById('setting-anchor-date').value || '2026-11-21';
        state.goal = Math.max(100, g);
        state.dailyTarget = Math.max(10, d);
        state.anchorFolgaDate = a;
        saveState();
        renderHeader();
        renderHome();
        renderCalendar();
        showToast('Ajustes guardados');
      });

      document.getElementById('btn-export-json').addEventListener('click', () => {
        const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `meta10k_respaldo_${toLocalDateStr(new Date())}.json`;
        document.body.appendChild(a);
        a.click();
        a.remove();
        URL.revokeObjectURL(url);
        showToast('Respaldo descargado');
      });

      document.getElementById('input-import-json').addEventListener('change', e => {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          try {
            const parsed = JSON.parse(reader.result);
            if (!parsed || !Array.isArray(parsed.movements)) {
              throw new Error('Formato inválido');
            }
            state = {
              ...JSON.parse(JSON.stringify(defaultState)),
              ...parsed
            };
            saveState();
            renderHeader();
            renderHome();
            renderStrategy();
            renderCalendar();
            renderSettings();
            updateTimerUI();
            showToast('Respaldo restaurado');
          } catch (err) {
            showToast('Archivo JSON inválido');
          }
          e.target.value = '';
        };
        reader.readAsText(file);
      });

      // ================= INICIALIZACIÓN =================
      renderHeader();
      renderHome();
      renderStrategy();
      renderCalendar();
      renderSettings();
      updateTimerUI();
      if (state.timer.running) startTimerLoop();
    });
  </script>
</body>
</html>
```
