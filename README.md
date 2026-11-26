<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GeoTrace IP — Real-Time IP Geolocation Intelligence</title>

  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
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
            slate: {
              925: '#0b1120',
              950: '#060a14',
            }
          }
        }
      }
    };
  </script>

  <!-- Leaflet.js CSS & JS for Interactive Map -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" crossorigin="" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" crossorigin=""></script>

  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <style>
    /* Custom subtle animations and Leaflet dark theme adjustments */
    @keyframes pulse-ring {
      0% { transform: scale(0.85); opacity: 0.9; }
      70% { transform: scale(2.1); opacity: 0; }
      100% { transform: scale(2.1); opacity: 0; }
    }

    .pulse-marker-ring {
      animation: pulse-ring 2s cubic-bezier(0.24, 0, 0.38, 1) infinite;
    }

    /* Dark theme filter for OpenStreetMap tiles so map fits the cyber/tech aesthetic */
    .dark-map-tiles {
      filter: invert(100%) hue-rotate(180deg) brightness(92%) contrast(92%);
    }

    .leaflet-container {
      background-color: #0b1120 !important;
      font-family: 'Inter', sans-serif !important;
    }

    .leaflet-popup-content-wrapper, .leaflet-popup-tip {
      background-color: #0f172a !important;
      color: #f8fafc !important;
      border: 1px solid #1e293b;
      border-radius: 12px !important;
    }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 font-sans min-h-screen flex flex-col selection:bg-cyan-500/30 selection:text-cyan-200">

  <!-- Subtle Radial Ambient Glow -->
  <div class="fixed inset-0 pointer-events-none overflow-hidden -z-10">
    <div class="absolute -top-40 left-1/2 -translate-x-1/2 w-[800px] h-[400px] bg-cyan-500/10 blur-[130px] rounded-full"></div>
    <div class="absolute bottom-0 right-0 w-[500px] h-[350px] bg-indigo-600/10 blur-[130px] rounded-full"></div>
  </div>

  <!-- Top Navigation Header -->
  <header class="border-b border-slate-800/80 bg-slate-950/80 backdrop-blur-md sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-cyan-400 to-blue-600 flex items-center justify-center shadow-lg shadow-cyan-500/20">
          <i class="fa-solid fa-satellite-dish text-slate-950 text-base"></i>
        </div>
        <div>
          <span class="font-bold text-lg tracking-tight text-white">GeoTrace<span class="text-cyan-400">IP</span></span>
          <span class="hidden sm:inline-block ml-2 text-xs font-mono px-2 py-0.5 rounded-full bg-slate-900 text-cyan-400 border border-slate-800">v2.4 TELEMETRY</span>
        </div>
      </div>

      <div class="flex items-center gap-2 sm:gap-3">
        <span class="hidden md:flex items-center gap-2 text-xs text-slate-400 bg-slate-900/90 px-3 py-1.5 rounded-full border border-slate-800">
          <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
          IPv4 & IPv6 Dual-Stack Ready
        </span>
        <button id="detectMyIpBtnTop" type="button" class="text-xs sm:text-sm font-medium bg-slate-900 hover:bg-slate-800 text-cyan-400 border border-cyan-500/30 hover:border-cyan-400/60 px-3.5 py-2 rounded-xl transition flex items-center gap-2 cursor-pointer">
          <i class="fa-solid fa-crosshairs"></i>
          <span>Detect My IP</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-10 space-y-8">

    <!-- Hero Search & Input Card -->
    <section class="bg-slate-900/70 backdrop-blur-xl border border-slate-800/90 rounded-2xl p-6 sm:p-8 shadow-2xl shadow-black/40">
      <div class="max-w-3xl mx-auto text-center space-y-2 mb-6">
        <h1 class="text-2xl sm:text-3xl font-bold tracking-tight text-white">
          Device IP Address Geolocation Lookup
        </h1>
        <p class="text-sm sm:text-base text-slate-400">
          Enter any public IPv4 or IPv6 address to inspect geographic coordinates, network routing, ISP ownership, and live map telemetry.
        </p>
      </div>

      <!-- IP Search Form -->
      <form id="ipLookupForm" class="max-w-3xl mx-auto space-y-4" novalidate>
        <div class="flex flex-col sm:flex-row gap-3">
          <div class="relative flex-1">
            <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none text-slate-400">
              <i class="fa-solid fa-network-wired"></i>
            </div>
            <input
              id="ipInput"
              type="text"
              autocomplete="off"
              spellcheck="false"
              placeholder="Enter device IP address (e.g., 8.8.8.8 or 2606:4700:4700::1111)"
              aria-label="Device IP Address"
              class="w-full pl-11 pr-24 py-3.5 bg-slate-950/90 border border-slate-700/90 focus:border-cyan-400 focus:ring-2 focus:ring-cyan-500/20 rounded-xl font-mono text-sm sm:text-base text-white placeholder-slate-500 outline-none transition"
            />
            <button
              id="clearInputBtn"
              type="button"
              title="Clear input"
              class="hidden absolute inset-y-0 right-3 my-auto h-7 px-2 text-xs text-slate-400 hover:text-white bg-slate-800/80 hover:bg-slate-700 rounded-lg transition items-center gap-1 cursor-pointer"
            >
              <i class="fa-solid fa-xmark"></i> Clear
            </button>
          </div>

          <button
            id="submitLookupBtn"
            type="submit"
            class="px-6 py-3.5 bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 text-slate-950 font-semibold rounded-xl shadow-lg shadow-cyan-500/20 transition flex items-center justify-center gap-2 sm:w-auto w-full cursor-pointer disabled:opacity-60 disabled:cursor-not-allowed"
          >
            <i class="fa-solid fa-magnifying-glass-location"></i>
            <span>Locate Device</span>
          </button>
        </div>

        <!-- Quick Actions & Sample IPs Bar -->
        <div class="flex flex-wrap items-center justify-between gap-3 pt-1 text-xs">
          <div class="flex flex-wrap items-center gap-2">
            <span class="text-slate-400 font-medium">Quick Test IPs:</span>
            <button type="button" data-sample-ip="8.8.8.8" class="sample-ip-btn font-mono px-2.5 py-1.5 rounded-lg bg-slate-800/80 hover:bg-slate-700/80 text-slate-300 hover:text-cyan-300 border border-slate-700/70 transition cursor-pointer">
              8.8.8.8 <span class="text-slate-500 font-sans">(Google)</span>
            </button>
            <button type="button" data-sample-ip="1.1.1.1" class="sample-ip-btn font-mono px-2.5 py-1.5 rounded-lg bg-slate-800/80 hover:bg-slate-700/80 text-slate-300 hover:text-cyan-300 border border-slate-700/70 transition cursor-pointer">
              1.1.1.1 <span class="text-slate-500 font-sans">(Cloudflare)</span>
            </button>
            <button type="button" data-sample-ip="2606:4700:4700::1111" class="sample-ip-btn font-mono px-2.5 py-1.5 rounded-lg bg-slate-800/80 hover:bg-slate-700/80 text-slate-300 hover:text-cyan-300 border border-slate-700/70 transition cursor-pointer">
              2606:4700:4700::1111 <span class="text-slate-500 font-sans">(IPv6)</span>
            </button>
            <button type="button" data-sample-ip="208.67.222.222" class="sample-ip-btn font-mono px-2.5 py-1.5 rounded-lg bg-slate-800/80 hover:bg-slate-700/80 text-slate-300 hover:text-cyan-300 border border-slate-700/70 transition cursor-pointer">
              208.67.222.222 <span class="text-slate-500 font-sans">(OpenDNS)</span>
            </button>
          </div>

          <button type="button" id="detectMyIpBtnInline" class="text-cyan-400 hover:text-cyan-300 font-medium inline-flex items-center gap-1.5 py-1 transition cursor-pointer">
            <i class="fa-solid fa-location-crosshairs"></i>
            Use My Current Device IP
          </button>
        </div>
      </form>

      <!-- Feedback Alert Banner (Errors / Warnings / Private IP notices) -->
      <div id="alertBanner" class="hidden max-w-3xl mx-auto mt-5 rounded-xl p-4 border flex items-start gap-3 transition-all" role="alert">
        <i id="alertIcon" class="fa-solid fa-circle-exclamation mt-0.5 text-lg"></i>
        <div class="flex-1 text-sm">
          <p id="alertTitle" class="font-semibold"></p>
          <p id="alertMessage" class="mt-0.5 opacity-90"></p>
        </div>
        <button id="closeAlertBtn" type="button" class="text-current opacity-60 hover:opacity-100 p-1 cursor-pointer" aria-label="Dismiss alert">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
    </section>

    <!-- Loading Skeleton / Spinner Overlay -->
    <div id="loadingState" class="hidden bg-slate-900/60 border border-slate-800 rounded-2xl p-12 text-center space-y-4">
      <div class="inline-flex items-center justify-center w-14 h-14 rounded-2xl bg-cyan-500/10 border border-cyan-500/30 text-cyan-400">
        <i class="fa-solid fa-circle-notch fa-spin text-2xl"></i>
      </div>
      <div>
        <h2 class="text-lg font-semibold text-white">Tracing IP Route & Coordinates...</h2>
        <p id="loadingSubtext" class="text-sm text-slate-400 mt-1">Querying global BGP and geolocation nodes</p>
      </div>
    </div>

    <!-- Results Dashboard Grid (Hidden until first lookup resolves) -->
    <section id="resultsSection" class="hidden space-y-6">

      <!-- Top Target Summary Bar -->
      <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-5 sm:p-6 flex flex-col md:flex-row md:items-center justify-between gap-4">
        <div class="flex items-center gap-4">
          <div id="countryFlagContainer" class="w-12 h-12 rounded-xl bg-slate-800 border border-slate-700 flex items-center justify-center text-2xl shrink-0">
            🌐
          </div>
          <div>
            <div class="flex flex-wrap items-center gap-2.5">
              <span class="text-xs uppercase tracking-wider font-semibold text-slate-400">Target IP</span>
              <span id="ipVersionBadge" class="text-[11px] font-mono font-semibold px-2 py-0.5 rounded-md bg-cyan-500/15 text-cyan-300 border border-cyan-500/30">IPv4</span>
              <span id="apiSourceBadge" class="text-[11px] font-mono px-2 py-0.5 rounded-md bg-slate-800 text-slate-400 border border-slate-700">via ipwho.is</span>
            </div>
            <div class="flex items-center gap-3 mt-1">
              <h2 id="displayIp" class="text-xl sm:text-2xl font-mono font-bold text-white break-all">—</h2>
              <button id="copyIpBtn" type="button" title="Copy IP Address" class="text-xs bg-slate-800 hover:bg-slate-700 text-slate-300 px-2.5 py-1.5 rounded-lg border border-slate-700 transition inline-flex items-center gap-1.5 cursor-pointer shrink-0">
                <i class="fa-regular fa-copy"></i>
                <span id="copyIpLabel">Copy</span>
              </button>
            </div>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-3 border-t md:border-t-0 pt-3 md:pt-0 border-slate-800">
          <div class="bg-slate-950/90 border border-slate-800 rounded-xl px-4 py-2.5">
            <span class="block text-[11px] uppercase tracking-wider text-slate-400">Resolved Location</span>
            <span id="summaryLocation" class="text-sm font-semibold text-emerald-400">—</span>
          </div>
          <div class="bg-slate-950/90 border border-slate-800 rounded-xl px-4 py-2.5">
            <span class="block text-[11px] uppercase tracking-wider text-slate-400">Coordinates</span>
            <span id="summaryCoords" class="text-sm font-mono font-medium text-slate-200">—</span>
          </div>
        </div>
      </div>

      <!-- Main Split View: Telemetry Details + Interactive Leaflet Map -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

        <!-- Left Column: Structured Geolocation & Network Cards (5 cols) -->
        <div class="lg:col-span-5 space-y-6">

          <!-- Geographic Details Card -->
          <div class="bg-slate-900/75 border border-slate-800 rounded-2xl p-5 sm:p-6 space-y-4">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
              <h3 class="font-semibold text-white flex items-center gap-2">
                <i class="fa-solid fa-earth-americas text-cyan-400"></i>
                Geographic Telemetry
              </h3>
              <span class="text-xs text-slate-400">Physical Estimate</span>
            </div>

            <dl class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 text-sm">
              <div class="bg-slate-950/70 p-3.5 rounded-xl border border-slate-800/80">
                <dt class="text-xs text-slate-400 mb-1">City</dt>
                <dd id="detailCity" class="font-semibold text-slate-100 truncate">—</dd>
              </div>
              <div class="bg-slate-950/70 p-3.5 rounded-xl border border-slate-800/80">
                <dt class="text-xs text-slate-400 mb-1">Region / State</dt>
                <dd id="detailRegion" class="font-semibold text-slate-100 truncate">—</dd>
              </div>
              <div class="bg-slate-950/70 p-3.5 rounded-xl border border-slate-800/80">
                <dt class="text-xs text-slate-400 mb-1">Country</dt>
                <dd id="detailCountry" class="font-semibold text-slate-100 truncate">—</dd>
              </div>
              <div class="bg-slate-950/70 p-3.5 rounded-xl border border-slate-800/80">
                <dt class="text-xs text-slate-400 mb-1">Postal / ZIP Code</dt>
                <dd id="detailPostal" class="font-mono font-medium text-slate-100">—</dd>
              </div>
              <div class="bg-slate-950/70 p-3.5 rounded-xl border border-slate-800/80">
                <dt class="text-xs text-slate-400 mb-1">Latitude / Longitude</dt>
                <dd id="detailLatLon" class="font-mono text-xs sm:text-sm font-medium text-cyan-300">—</dd>
              </div>
              <div class="bg-slate-950/70 p-3.5 rounded-xl border border-slate-800/80">
                <dt class="text-xs text-slate-400 mb-1">Timezone</dt>
                <dd id="detailTimezone" class="font-mono text-xs sm:text-sm font-medium text-slate-100 truncate">—</dd>
              </div>
            </dl>
          </div>

          <!-- Network & ISP Infrastructure Card -->
          <div class="bg-slate-900/75 border border-slate-800 rounded-2xl p-5 sm:p-6 space-y-4">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
              <h3 class="font-semibold text-white flex items-center gap-2">
                <i class="fa-solid fa-server text-indigo-400"></i>
                Network & Routing
              </h3>
              <span class="text-xs text-slate-400">BGP / ASN</span>
            </div>

            <dl class="space-y-3 text-sm">
              <div class="bg-slate-950/70 p-3.5 rounded-xl border border-slate-800/80">
                <dt class="text-xs text-slate-400 mb-1">ISP (Internet Service Provider)</dt>
                <dd id="detailIsp" class="font-semibold text-slate-100 break-words">—</dd>
              </div>
              <div class="bg-slate-950/70 p-3.5 rounded-xl border border-slate-800/80">
                <dt class="text-xs text-slate-400 mb-1">Organization</dt>
                <dd id="detailOrg" class="font-medium text-slate-200 break-words">—</dd>
              </div>
              <div class="grid grid-cols-2 gap-3">
                <div class="bg-slate-950/70 p-3.5 rounded-xl border border-slate-800/80">
                  <dt class="text-xs text-slate-400 mb-1">ASN</dt>
                  <dd id="detailAsn" class="font-mono font-semibold text-indigo-300">—</dd>
                </div>
                <div class="bg-slate-950/70 p-3.5 rounded-xl border border-slate-800/80">
                  <dt class="text-xs text-slate-400 mb-1">Continent</dt>
                  <dd id="detailContinent" class="font-medium text-slate-200">—</dd>
                </div>
              </div>
            </dl>
          </div>

        </div>

        <!-- Right Column: Interactive Map Container (7 cols) -->
        <div class="lg:col-span-7 flex flex-col bg-slate-900/75 border border-slate-800 rounded-2xl overflow-hidden shadow-xl">
          <div class="px-5 py-4 border-b border-slate-800 flex flex-wrap items-center justify-between gap-2 bg-slate-900">
            <div class="flex items-center gap-2">
              <i class="fa-solid fa-map-location-dot text-cyan-400"></i>
              <h3 class="font-semibold text-white text-sm sm:text-base">Interactive Geolocation Map</h3>
            </div>
            <div class="flex items-center gap-2">
              <button id="recenterMapBtn" type="button" class="text-xs bg-slate-800 hover:bg-slate-700 text-slate-200 px-3 py-1.5 rounded-lg border border-slate-700 transition inline-flex items-center gap-1.5 cursor-pointer">
                <i class="fa-solid fa-bullseye text-cyan-400"></i>
                Re-center Pin
              </button>
              <a id="externalMapLink" href="#" target="_blank" rel="noopener noreferrer" class="text-xs bg-slate-800 hover:bg-slate-700 text-slate-200 px-3 py-1.5 rounded-lg border border-slate-700 transition inline-flex items-center gap-1.5">
                <span>Open OSM</span>
                <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
              </a>
            </div>
          </div>

          <!-- Map Canvas Wrapper -->
          <div class="relative flex-1 min-h-[360px] sm:min-h-[450px] w-full bg-slate-950">
            <div id="geoMap" class="absolute inset-0 z-10"></div>
          </div>

          <div class="px-5 py-2.5 bg-slate-950/90 border-t border-slate-800 flex items-center justify-between text-[11px] text-slate-400">
            <span>Map data © OpenStreetMap contributors</span>
            <span>IP geolocation reflects ISP routing node accuracy</span>
          </div>
        </div>

      </div>
    </section>

    <!-- Recent Lookup History -->
    <section id="historySection" class="hidden bg-slate-900/60 border border-slate-800/80 rounded-2xl p-5 sm:p-6">
      <div class="flex items-center justify-between mb-3">
        <h3 class="text-sm font-semibold text-slate-300 flex items-center gap-2">
          <i class="fa-solid fa-clock-rotate-left text-slate-400"></i>
          Recent Lookups
        </h3>
        <button id="clearHistoryBtn" type="button" class="text-xs text-slate-400 hover:text-rose-400 transition cursor-pointer">
          Clear History
        </button>
      </div>
      <div id="historyList" class="flex flex-wrap gap-2"></div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="border-t border-slate-800/80 py-6 mt-12 text-center text-xs text-slate-500">
    <div class="max-w-7xl mx-auto px-4">
      GeoTrace IP Intelligence • Supports IPv4 & IPv6 CIDR/Host Lookups with Multi-Provider HTTPS Fallback
    </div>
  </footer>

  <!-- Application Logic -->
  <script>
    (function () {
      'use strict';

      // DOM Element References
      const ipLookupForm = document.getElementById('ipLookupForm');
      const ipInput = document.getElementById('ipInput');
      const clearInputBtn = document.getElementById('clearInputBtn');
      const submitLookupBtn = document.getElementById('submitLookupBtn');
      const detectMyIpBtnTop = document.getElementById('detectMyIpBtnTop');
      const detectMyIpBtnInline = document.getElementById('detectMyIpBtnInline');
      const sampleIpBtns = document.querySelectorAll('.sample-ip-btn');

      const alertBanner = document.getElementById('alertBanner');
      const alertIcon = document.getElementById('alertIcon');
      const alertTitle = document.getElementById('alertTitle');
      const alertMessage = document.getElementById('alertMessage');
      const closeAlertBtn = document.getElementById('closeAlertBtn');

      const loadingState = document.getElementById('loadingState');
      const loadingSubtext = document.getElementById('loadingSubtext');
      const resultsSection = document.getElementById('resultsSection');

      // Result Display Nodes
      const countryFlagContainer = document.getElementById('countryFlagContainer');
      const ipVersionBadge = document.getElementById('ipVersionBadge');
      const apiSourceBadge = document.getElementById('apiSourceBadge');
      const displayIp = document.getElementById('displayIp');
      const copyIpBtn = document.getElementById('copyIpBtn');
      const copyIpLabel = document.getElementById('copyIpLabel');
      const summaryLocation = document.getElementById('summaryLocation');
      const summaryCoords = document.getElementById('summaryCoords');

      const detailCity = document.getElementById('detailCity');
      const detailRegion = document.getElementById('detailRegion');
      const detailCountry = document.getElementById('detailCountry');
      const detailPostal = document.getElementById('detailPostal');
      const detailLatLon = document.getElementById('detailLatLon');
      const detailTimezone = document.getElementById('detailTimezone');
      const detailIsp = document.getElementById('detailIsp');
      const detailOrg = document.getElementById('detailOrg');
      const detailAsn = document.getElementById('detailAsn');
      const detailContinent = document.getElementById('detailContinent');

      const recenterMapBtn = document.getElementById('recenterMapBtn');
      const externalMapLink = document.getElementById('externalMapLink');

      const historySection = document.getElementById('historySection');
      const historyList = document.getElementById('historyList');
      const clearHistoryBtn = document.getElementById('clearHistoryBtn');

      // Application State
      let leafletMap = null;
      let locationMarker = null;
      let accuracyCircle = null;
      let currentCoords = { lat: 37.7749, lon: -122.4194 };
      let lookupHistory = [];

      // Load saved lookup history safely
      try {
        const saved = localStorage.getItem('geotrace_history');
        if (saved) {
          lookupHistory = JSON.parse(saved);
          renderHistory();
        }
      } catch (e) {
        // Ignore storage restrictions in sandboxed environments
      }

      /**
       * Validates whether an input string is a valid IPv4 or IPv6 address
       * and checks if it falls under private, loopback, or reserved bogon ranges.
       */
      function analyzeIpAddress(rawIp) {
        const ip = rawIp.trim();
        if (!ip) {
          return { valid: false, reason: 'Empty Input', message: 'Please enter an IPv4 or IPv6 address, or click "Detect My IP".' };
        }

        // Strict IPv4 regex
        const ipv4Regex = /^(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)(\.(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)){3}$/;
        if (ipv4Regex.test(ip)) {
          const octets = ip.split('.').map(Number);
          const [a, b] = octets;

          // Check Private / Reserved / Bogon IPv4 ranges
          if (a === 10) {
            return { valid: false, isPrivate: true, version: 'IPv4', reason: 'Private Network IP (RFC 1918)', message: `${ip} belongs to a private local network (10.0.0.0/8) and has no public geographic location.` };
          }
          if (a === 172 && b >= 16 && b <= 31) {
            return { valid: false, isPrivate: true, version: 'IPv4', reason: 'Private Network IP (RFC 1918)', message: `${ip} belongs to a private local network (172.16.0.0/12) and cannot be geolocated.` };
          }
          if (a === 192 && b === 168) {
            return { valid: false, isPrivate: true, version: 'IPv4', reason: 'Private LAN IP (RFC 1918)', message: `${ip} is a local router/LAN address (192.168.0.0/16). Try your public IP instead.` };
          }
          if (a === 127) {
            return { valid: false, isPrivate: true, version: 'IPv4', reason: 'Loopback Address', message: `${ip} is a localhost loopback address (127.0.0.0/8).` };
          }
          if (a === 169 && b === 254) {
            return { valid: false, isPrivate: true, version: 'IPv4', reason: 'Link-Local Address (APIPA)', message: `${ip} is a link-local address (169.254.0.0/16) used when DHCP fails.` };
          }
          if (a === 0 || a >= 224) {
            return { valid: false, isPrivate: true, version: 'IPv4', reason: 'Reserved / Multicast Range', message: `${ip} falls inside a reserved or multicast IPv4 block.` };
          }

          return { valid: true, version: 'IPv4', ip };
        }

        // Comprehensive IPv6 regex (supports compressed :: notation and IPv4-mapped IPv6)
        const ipv6Regex = /^(([0-9a-fA-F]{1,4}:){7,7}[0-9a-fA-F]{1,4}|([0-9a-fA-F]{1,4}:){1,7}:|([0-9a-fA-F]{1,4}:){1,6}:[0-9a-fA-F]{1,4}|([0-9a-fA-F]{1,4}:){1,5}(:[0-9a-fA-F]{1,4}){1,2}|([0-9a-fA-F]{1,4}:){1,4}(:[0-9a-fA-F]{1,4}){1,3}|([0-9a-fA-F]{1,4}:){1,3}(:[0-9a-fA-F]{1,4}){1,4}|([0-9a-fA-F]{1,4}:){1,2}(:[0-9a-fA-F]{1,4}){1,5}|[0-9a-fA-F]{1,4}:((:[0-9a-fA-F]{1,4}){1,6})|:((:[0-9a-fA-F]{1,4}){1,7}|:)|fe80:(:[0-9a-fA-F]{0,4}){0,4}%[0-9a-zA-Z]{1,}|::(ffff(:0{1,4}){0,1}:){0,1}((25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])\.){3,3}(25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])|([0-9a-fA-F]{1,4}:){1,4}:((25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9])\.){3,3}(25[0-5]|(2[0-4]|1{0,1}[0-9]){0,1}[0-9]))$/;

        if (ipv6Regex.test(ip)) {
          const lower = ip.toLowerCase();
          if (lower === '::1' || lower === '0:0:0:0:0:0:0:1') {
            return { valid: false, isPrivate: true, version: 'IPv6', reason: 'IPv6 Loopback Address', message: `${ip} is the IPv6 localhost loopback address.` };
          }
          if (lower.startsWith('fe80:')) {
            return { valid: false, isPrivate: true, version: 'IPv6', reason: 'IPv6 Link-Local Address', message: `${ip} is a link-local IPv6 address (fe80::/10) restricted to the local network segment.` };
          }
          if (lower.startsWith('fc') || lower.startsWith('fd')) {
            return { valid: false, isPrivate: true, version: 'IPv6', reason: 'IPv6 Unique Local Address (ULA)', message: `${ip} is a private Unique Local IPv6 address (fc00::/7).` };
          }
          return { valid: true, version: 'IPv6', ip };
        }

        return {
          valid: false,
          reason: 'Invalid IP Format',
          message: `"${ip}" is not a valid IPv4 (e.g., 8.8.8.8) or IPv6 (e.g., 2606:4700:4700::1111) address.`
        };
      }

      /**
       * Converts a 2-letter ISO country code to an emoji flag.
       */
      function countryCodeToFlag(countryCode) {
        if (!countryCode || countryCode.length !== 2) return '🌐';
        const codePoints = countryCode
          .toUpperCase()
          .split('')
          .map(char => 127397 + char.charCodeAt(0));
        return String.fromCodePoint(...codePoints);
      }

      /**
       * Displays styled feedback alerts (error, warning, info).
       */
      function showAlert(type, title, message) {
        alertBanner.classList.remove(
          'hidden',
          'bg-rose-950/70', 'border-rose-500/40', 'text-rose-200',
          'bg-amber-950/70', 'border-amber-500/40', 'text-amber-200',
          'bg-cyan-950/70', 'border-cyan-500/40', 'text-cyan-200'
        );

        if (type === 'warning') {
          alertBanner.classList.add('bg-amber-950/70', 'border-amber-500/40', 'text-amber-200');
          alertIcon.className = 'fa-solid fa-shield-halved mt-0.5 text-lg text-amber-400';
        } else if (type === 'info') {
          alertBanner.classList.add('bg-cyan-950/70', 'border-cyan-500/40', 'text-cyan-200');
          alertIcon.className = 'fa-solid fa-circle-info mt-0.5 text-lg text-cyan-400';
        } else {
          alertBanner.classList.add('bg-rose-950/70', 'border-rose-500/40', 'text-rose-200');
          alertIcon.className = 'fa-solid fa-circle-exclamation mt-0.5 text-lg text-rose-400';
        }

        alertTitle.textContent = title;
        alertMessage.textContent = message;
      }

      function hideAlert() {
        alertBanner.classList.add('hidden');
      }

      /**
       * Primary Geolocation Fetcher with Multi-Provider HTTPS Fallback:
       * 1. ipwho.is (Free HTTPS, supports IPv4 & IPv6, no key required)
       * 2. ipapi.co (Free HTTPS fallback, supports IPv4 & IPv6)
       */
      async function fetchIpGeolocation(targetIp = '') {
        const cleanIp = targetIp.trim();

        // Provider 1: ipwho.is
        try {
          loadingSubtext.textContent = 'Querying primary telemetry node (ipwho.is)...';
          const endpoint = cleanIp ? `https://ipwho.is/${encodeURIComponent(cleanIp)}` : 'https://ipwho.is/';
          const res = await fetch(endpoint, { headers: { 'Accept': 'application/json' } });

          if (res.ok) {
            const data = await res.json();
            if (data.success === false) {
              throw new Error(data.message || 'Invalid or reserved IP address.');
            }
            return {
              provider: 'ipwho.is',
              ip: data.ip,
              type: data.type || (data.ip && data.ip.includes(':') ? 'IPv6' : 'IPv4'),
              city: data.city || 'Unknown',
              region: data.region || 'Unknown',
              country: data.country || 'Unknown',
              countryCode: data.country_code || '',
              continent: data.continent || 'Unknown',
              postal: data.postal || 'N/A',
              latitude: Number(data.latitude),
              longitude: Number(data.longitude),
              timezone: data.timezone?.id ? `${data.timezone.id} (${data.timezone.utc || ''})` : 'Unknown',
              isp: data.connection?.isp || data.connection?.org || 'Unknown',
              org: data.connection?.org || data.connection?.isp || 'Unknown',
              asn: data.connection?.asn ? `AS${data.connection.asn}` : 'N/A'
            };
          }
        } catch (primaryErr) {
          // If ipwho.is explicitly rejected a bogon/reserved IP, propagate immediately
          if (primaryErr.message && /reserved|invalid|bogon|private/i.test(primaryErr.message)) {
            throw primaryErr;
          }
          console.warn('Primary API fallback triggered:', primaryErr);
        }

        // Provider 2: ipapi.co fallback
        loadingSubtext.textContent = 'Switching to secondary geolocation node (ipapi.co)...';
        const fallbackEndpoint = cleanIp ? `https://ipapi.co/${encodeURIComponent(cleanIp)}/json/` : 'https://ipapi.co/json/';
        const fallbackRes = await fetch(fallbackEndpoint, { headers: { 'Accept': 'application/json' } });

        if (!fallbackRes.ok) {
          throw new Error(`Geolocation service unavailable (HTTP ${fallbackRes.status}). Please try again shortly.`);
        }

        const fbData = await fallbackRes.json();
        if (fbData.error) {
          throw new Error(fbData.reason || 'Unable to geolocate this IP address.');
        }

        return {
          provider: 'ipapi.co',
          ip: fbData.ip,
          type: fbData.version || (fbData.ip && fbData.ip.includes(':') ? 'IPv6' : 'IPv4'),
          city: fbData.city || 'Unknown',
          region: fbData.region || 'Unknown',
          country: fbData.country_name || 'Unknown',
          countryCode: fbData.country_code || '',
          continent: fbData.continent_code || 'Unknown',
          postal: fbData.postal || 'N/A',
          latitude: Number(fbData.latitude),
          longitude: Number(fbData.longitude),
          timezone: fbData.timezone ? `${fbData.timezone} (${fbData.utc_offset || ''})` : 'Unknown',
          isp: fbData.org || 'Unknown',
          org: fbData.org || 'Unknown',
          asn: fbData.asn || 'N/A'
        };
      }

      /**
       * Initializes or updates the Leaflet.js interactive map with a custom pulsing pin.
       */
      function updateInteractiveMap(lat, lon, labelText, ipAddress) {
        currentCoords = { lat, lon };

        if (!leafletMap) {
          leafletMap = L.map('geoMap', {
            center: [lat, lon],
            zoom: 11,
            zoomControl: true
          });

          L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            maxZoom: 19,
            className: 'dark-map-tiles',
            attribution: '&copy; OpenStreetMap'
          }).addTo(leafletMap);
        } else {
          leafletMap.setView([lat, lon], 11, { animate: true });
        }

        // Remove previous marker & circle
        if (locationMarker) {
          leafletMap.removeLayer(locationMarker);
        }
        if (accuracyCircle) {
          leafletMap.removeLayer(accuracyCircle);
        }

        // Custom glowing cyber pin icon
        const customPin = L.divIcon({
          className: 'custom-geo-pin',
          html: `
            <div class="relative flex items-center justify-center w-8 h-8 -ml-2 -mt-2">
              <span class="pulse-marker-ring absolute w-8 h-8 rounded-full bg-cyan-400/50"></span>
              <span class="relative w-4 h-4 rounded-full bg-cyan-400 border-2 border-slate-950 shadow-lg shadow-cyan-400/80"></span>
            </div>
          `,
          iconSize: [16, 16],
          iconAnchor: [8, 8],
          popupAnchor: [0, -10]
        });

        // Subtle radius highlight
        accuracyCircle = L.circle([lat, lon], {
          color: '#22d3ee',
          fillColor: '#06b6d4',
          fillOpacity: 0.12,
          weight: 1,
          radius: 3500
        }).addTo(leafletMap);

        locationMarker = L.marker([lat, lon], { icon: customPin })
          .addTo(leafletMap)
          .bindPopup(`
            <div class="p-1">
              <div class="font-mono text-xs text-cyan-400 font-semibold">${ipAddress}</div>
              <div class="text-sm font-bold text-white mt-0.5">${labelText}</div>
              <div class="text-[11px] text-slate-400 font-mono mt-1">${lat.toFixed(4)}, ${lon.toFixed(4)}</div>
            </div>
          `)
          .openPopup();

        // Ensure proper tile rendering after container becomes visible
        setTimeout(() => {
          if (leafletMap) {
            leafletMap.invalidateSize();
          }
        }, 120);
      }

      /**
       * Renders fetched geolocation telemetry into the UI cards.
       */
      function renderGeolocationData(geo) {
        const lat = isFinite(geo.latitude) ? geo.latitude : 0;
        const lon = isFinite(geo.longitude) ? geo.longitude : 0;
        const locationSummary = [geo.city, geo.region, geo.country]
          .filter(v => v && v !== 'Unknown')
          .join(', ') || 'Location Resolved';

        countryFlagContainer.textContent = countryCodeToFlag(geo.countryCode);
        ipVersionBadge.textContent = geo.type;
        apiSourceBadge.textContent = `via ${geo.provider}`;
        displayIp.textContent = geo.ip;
        summaryLocation.textContent = locationSummary;
        summaryCoords.textContent = `${lat.toFixed(4)}°, ${lon.toFixed(4)}°`;

        detailCity.textContent = geo.city;
        detailRegion.textContent = geo.region;
        detailCountry.textContent = geo.countryCode ? `${geo.country} (${geo.countryCode})` : geo.country;
        detailPostal.textContent = geo.postal;
        detailLatLon.textContent = `${lat.toFixed(5)}, ${lon.toFixed(5)}`;
        detailTimezone.textContent = geo.timezone;
        detailIsp.textContent = geo.isp;
        detailOrg.textContent = geo.org;
        detailAsn.textContent = geo.asn;
        detailContinent.textContent = geo.continent;

        externalMapLink.href = `https://www.openstreetmap.org/?mlat=${lat}&mlon=${lon}#map=12/${lat}/${lon}`;

        resultsSection.classList.remove('hidden');
        updateInteractiveMap(lat, lon, locationSummary, geo.ip);
        saveToHistory(geo.ip, locationSummary);
      }

      /**
       * Saves recent valid lookups for quick 1-click re-inspection.
       */
      function saveToHistory(ip, locationLabel) {
        lookupHistory = lookupHistory.filter(item => item.ip !== ip);
        lookupHistory.unshift({ ip, location: locationLabel });
        if (lookupHistory.length > 6) {
          lookupHistory = lookupHistory.slice(0, 6);
        }
        try {
          localStorage.setItem('geotrace_history', JSON.stringify(lookupHistory));
        } catch (e) {}
        renderHistory();
      }

      function renderHistory() {
        if (!lookupHistory.length) {
          historySection.classList.add('hidden');
          return;
        }
        historySection.classList.remove('hidden');
        historyList.innerHTML = '';

        lookupHistory.forEach(item => {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = 'inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-slate-950/90 hover:bg-slate-800 border border-slate-800 hover:border-cyan-500/40 text-xs transition cursor-pointer';
          btn.innerHTML = `
            <span class="font-mono text-cyan-300 font-medium">${item.ip}</span>
            <span class="text-slate-500">•</span>
            <span class="text-slate-300 truncate max-w-[160px]">${item.location}</span>
          `;
          btn.addEventListener('click', () => {
            ipInput.value = item.ip;
            toggleClearButton();
            executeLookup(item.ip);
          });
          historyList.appendChild(btn);
        });
      }

      /**
       * Main lookup workflow orchestrator.
       */
      async function executeLookup(targetIp = '', detectOwn = false) {
        hideAlert();

        if (!detectOwn) {
          const check = analyzeIpAddress(targetIp);
          if (!check.valid) {
            showAlert(check.isPrivate ? 'warning' : 'error', check.reason, check.message);
            return;
          }
        }

        // Enter loading state
        submitLookupBtn.disabled = true;
        loadingState.classList.remove('hidden');
        resultsSection.classList.add('hidden');

        try {
          const geoData = await fetchIpGeolocation(detectOwn ? '' : targetIp.trim());
          if (detectOwn && geoData.ip) {
            ipInput.value = geoData.ip;
            toggleClearButton();
          }
          renderGeolocationData(geoData);
        } catch (err) {
          showAlert(
            'error',
            'Geolocation Lookup Failed',
            err.message || 'Could not retrieve location data for the requested IP address.'
          );
        } finally {
          submitLookupBtn.disabled = false;
          loadingState.classList.add('hidden');
        }
      }

      function toggleClearButton() {
        if (ipInput.value.trim().length > 0) {
          clearInputBtn.classList.remove('hidden');
          clearInputBtn.classList.add('inline-flex');
        } else {
          clearInputBtn.classList.add('hidden');
          clearInputBtn.classList.remove('inline-flex');
        }
      }

      // Event Listeners
      ipLookupForm.addEventListener('submit', (e) => {
        e.preventDefault();
        executeLookup(ipInput.value, false);
      });

      ipInput.addEventListener('input', () => {
        toggleClearButton();
        if (!alertBanner.classList.contains('hidden')) {
          hideAlert();
        }
      });

      clearInputBtn.addEventListener('click', () => {
        ipInput.value = '';
        toggleClearButton();
        hideAlert();
        ipInput.focus();
      });

      closeAlertBtn.addEventListener('click', hideAlert);

      // Detect My IP buttons
      [detectMyIpBtnTop, detectMyIpBtnInline].forEach(btn => {
        btn.addEventListener('click', () => {
          executeLookup('', true);
        });
      });

      // Sample IP quick-test buttons
      sampleIpBtns.forEach(btn => {
        btn.addEventListener('click', () => {
          const sampleIp = btn.getAttribute('data-sample-ip');
          ipInput.value = sampleIp;
          toggleClearButton();
          executeLookup(sampleIp, false);
        });
      });

      // Copy resolved IP to clipboard (using execCommand fallback for iframe compatibility)
      copyIpBtn.addEventListener('click', () => {
        const textToCopy = displayIp.textContent;
        if (!textToCopy || textToCopy === '—') return;

        const tempTextarea = document.createElement('textarea');
        tempTextarea.value = textToCopy;
        tempTextarea.style.position = 'fixed';
        tempTextarea.style.opacity = '0';
        document.body.appendChild(tempTextarea);
        tempTextarea.select();

        try {
          document.execCommand('copy');
          copyIpLabel.textContent = 'Copied!';
          copyIpBtn.classList.add('text-emerald-400', 'border-emerald-500/40');
          setTimeout(() => {
            copyIpLabel.textContent = 'Copy';
            copyIpBtn.classList.remove('text-emerald-400', 'border-emerald-500/40');
          }, 1800);
        } catch (err) {
          console.error('Copy failed', err);
        } finally {
          document.body.removeChild(tempTextarea);
        }
      });

      // Re-center map pin button
      recenterMapBtn.addEventListener('click', () => {
        if (leafletMap && currentCoords) {
          leafletMap.setView([currentCoords.lat, currentCoords.lon], 12, { animate: true });
          if (locationMarker) {
            locationMarker.openPopup();
          }
        }
      });

      // Clear history button
      clearHistoryBtn.addEventListener('click', () => {
        lookupHistory = [];
        try {
          localStorage.removeItem('geotrace_history');
        } catch (e) {}
        renderHistory();
      });

      // Auto-detect visitor's own public IP on initial load for immediate utility
      window.addEventListener('DOMContentLoaded', () => {
        executeLookup('', true);
      });
    })();
  </script>
</body>
</html>
