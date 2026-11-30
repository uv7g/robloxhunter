# robloxhunter
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="theme-color" content="#09090f" />
  <title>Roblox Username Hunter</title>
  <style>
    :root {
      --bg-primary: #09090f;
      --bg-secondary: #12121d;
      --bg-card: #171726;
      --bg-input: #1e1e30;
      --border-color: #2b2b44;
      --accent-primary: #8b5cf6;
      --accent-hover: #7c3aed;
      --accent-glow: rgba(139, 92, 246, 0.28);
      --accent-soft: rgba(139, 92, 246, 0.15);
      --text-primary: #f8fafc;
      --text-secondary: #94a3b8;
      --text-muted: #64748b;
      --green: #10b981;
      --green-bg: rgba(16, 185, 129, 0.14);
      --green-border: rgba(16, 185, 129, 0.36);
      --red: #f43f5e;
      --red-bg: rgba(244, 63, 94, 0.14);
      --red-border: rgba(244, 63, 94, 0.36);
      --amber: #f59e0b;
      --amber-bg: rgba(245, 158, 11, 0.14);
      --amber-border: rgba(245, 158, 11, 0.36);
      --slate: #94a3b8;
      --slate-bg: rgba(148, 163, 184, 0.12);
      --slate-border: rgba(148, 163, 184, 0.25);
      --radius-lg: 16px;
      --radius-md: 12px;
      --radius-sm: 8px;
      --safe-top: env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      background-color: var(--bg-primary);
      color: var(--text-primary);
      font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      line-height: 1.45;
      min-height: 100vh;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    body {
      padding-top: calc(12px + var(--safe-top));
      padding-bottom: calc(36px + var(--safe-bottom));
      background-image:
        radial-gradient(circle at 15% 0%, rgba(139, 92, 246, 0.16) 0%, transparent 45%),
        radial-gradient(circle at 85% 8%, rgba(109, 40, 217, 0.12) 0%, transparent 42%);
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 16px;
    }

    /* Header */
    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 10px 0 18px;
      border-bottom: 1px solid var(--border-color);
      margin-bottom: 18px;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-icon {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      background: linear-gradient(135deg, #8b5cf6 0%, #5b21b6 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 18px var(--accent-glow);
      flex-shrink: 0;
    }

    .brand-icon svg {
      width: 22px;
      height: 22px;
      color: #fff;
    }

    .brand-text h1 {
      font-size: 1.18rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .badge-turbo {
      font-size: 0.66rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      padding: 2px 8px;
      border-radius: 999px;
      background: var(--accent-soft);
      color: #c4b5fd;
      border: 1px solid rgba(139, 92, 246, 0.35);
    }

    .brand-text p {
      font-size: 0.8rem;
      color: var(--text-secondary);
      margin-top: 2px;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .api-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      padding: 8px 12px;
      border-radius: 999px;
      font-size: 0.78rem;
      color: var(--text-secondary);
    }

    .status-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--slate);
      flex-shrink: 0;
    }

    .status-dot.running {
      background: var(--green);
      box-shadow: 0 0 10px var(--green);
      animation: pulse 1.2s infinite;
    }

    .status-dot.cooldown {
      background: var(--amber);
      box-shadow: 0 0 10px var(--amber);
    }

    .status-dot.error {
      background: var(--red);
      box-shadow: 0 0 10px var(--red);
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.55; transform: scale(1.2); }
    }

    /* Stats Grid */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin-bottom: 18px;
    }

    @media (min-width: 720px) {
      .stats-grid {
        grid-template-columns: repeat(6, 1fr);
      }
    }

    .stat-card {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      padding: 12px 14px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .stat-label {
      font-size: 0.72rem;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-secondary);
      font-weight: 600;
    }

    .stat-value {
      font-size: 1.4rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      font-variant-numeric: tabular-nums;
    }

    .stat-card.available .stat-value { color: var(--green); }
    .stat-card.taken .stat-value { color: var(--red); }
    .stat-card.error .stat-value { color: var(--amber); }
    .stat-card.unchecked .stat-value { color: #c4b5fd; }
    .stat-card.speed .stat-value { color: #38bdf8; }

    /* Dashboard Grid */
    .dashboard-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 16px;
      margin-bottom: 18px;
    }

    @media (min-width: 880px) {
      .dashboard-grid {
        grid-template-columns: 1.2fr 1fr;
      }
    }

    .panel {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-lg);
      padding: 18px;
    }

    .panel-title {
      font-size: 0.96rem;
      font-weight: 700;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      color: var(--text-primary);
    }

    .panel-title span.sub {
      font-size: 0.76rem;
      font-weight: 500;
      color: var(--text-secondary);
    }

    .control-group {
      margin-bottom: 16px;
    }

    .control-group:last-child {
      margin-bottom: 0;
    }

    .control-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
      font-size: 0.85rem;
      color: var(--text-secondary);
      font-weight: 500;
    }

    .value-badge {
      background: var(--accent-soft);
      color: #c4b5fd;
      border: 1px solid rgba(139, 92, 246, 0.35);
      padding: 2px 10px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.82rem;
      font-variant-numeric: tabular-nums;
    }

    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 8px;
      background: var(--bg-input);
      border-radius: 999px;
      outline: none;
      border: 1px solid var(--border-color);
    }

    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: var(--accent-primary);
      cursor: pointer;
      border: 2px solid #fff;
      box-shadow: 0 2px 10px var(--accent-glow);
    }

    .segmented-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }

    .seg-btn {
      min-height: 44px;
      background: var(--bg-input);
      border: 1px solid var(--border-color);
      color: var(--text-secondary);
      border-radius: var(--radius-sm);
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      line-height: 1.15;
    }

    .seg-btn small {
      font-size: 0.66rem;
      font-weight: 500;
      opacity: 0.8;
      margin-top: 2px;
    }

    .seg-btn.active {
      background: var(--accent-soft);
      border-color: var(--accent-primary);
      color: #fff;
      box-shadow: 0 0 0 1px var(--accent-primary);
    }

    .toggle-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .toggle-chip {
      min-height: 44px;
      background: var(--bg-input);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-sm);
      padding: 8px 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      font-size: 0.84rem;
      font-weight: 600;
      color: var(--text-secondary);
      cursor: pointer;
      user-select: none;
      transition: all 0.15s ease;
    }

    .toggle-chip.active {
      background: var(--accent-soft);
      border-color: var(--accent-primary);
      color: var(--text-primary);
    }

    .toggle-chip input {
      display: none;
    }

    /* Buttons */
    .btn {
      min-height: 46px;
      padding: 10px 16px;
      border-radius: var(--radius-md);
      border: 1px solid transparent;
      font-size: 0.92rem;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: all 0.15s ease;
      user-select: none;
      text-decoration: none;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
      transform: none;
    }

    .btn-primary {
      background: linear-gradient(135deg, #8b5cf6 0%, #7c3aed 100%);
      color: #fff;
      box-shadow: 0 4px 16px var(--accent-glow);
      width: 100%;
    }

    .btn-primary:hover:not(:disabled) {
      background: linear-gradient(135deg, #9333ea 0%, #6d28d9 100%);
    }

    .btn-success {
      background: var(--green);
      color: #052e16;
      font-weight: 700;
    }

    .btn-danger {
      background: var(--red);
      color: #fff;
    }

    .btn-secondary {
      background: var(--bg-input);
      border-color: var(--border-color);
      color: var(--text-primary);
    }

    .btn-secondary:hover:not(:disabled) {
      border-color: var(--accent-primary);
    }

    .btn-sm {
      min-height: 38px;
      padding: 6px 12px;
      font-size: 0.8rem;
      border-radius: var(--radius-sm);
    }

    .action-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 12px;
    }

    .utility-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    /* Progress */
    .progress-wrap {
      margin-top: 14px;
    }

    .progress-meta {
      display: flex;
      justify-content: space-between;
      font-size: 0.78rem;
      color: var(--text-secondary);
      margin-bottom: 6px;
      font-variant-numeric: tabular-nums;
    }

    .progress-track {
      width: 100%;
      height: 8px;
      background: var(--bg-input);
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid var(--border-color);
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #8b5cf6, #10b981);
      border-radius: 999px;
      transition: width 0.2s ease;
    }

    /* Diagnostics & Custom Proxy Drawer */
    .diagnostics-box {
      margin-top: 12px;
      background: var(--bg-secondary);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-sm);
      padding: 10px 12px;
      font-size: 0.78rem;
      color: var(--text-secondary);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .diagnostics-box code {
      color: #c4b5fd;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.74rem;
    }

    .proxy-drawer {
      display: none;
      margin-top: 12px;
      background: var(--bg-secondary);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      padding: 14px;
    }

    .proxy-drawer.open {
      display: block;
    }

    .proxy-drawer p {
      font-size: 0.8rem;
      color: var(--text-secondary);
      margin-bottom: 8px;
    }

    .proxy-input-row {
      display: flex;
      gap: 8px;
      margin-bottom: 10px;
    }

    .proxy-input-row input {
      flex: 1;
      min-height: 44px;
      background: var(--bg-input);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-sm);
      padding: 0 12px;
      color: var(--text-primary);
      font-size: 16px;
      outline: none;
    }

    .proxy-input-row input:focus {
      border-color: var(--accent-primary);
    }

    /* Results Panel */
    .results-panel {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-lg);
      padding: 18px;
    }

    .toolbar {
      display: flex;
      flex-direction: column;
      gap: 12px;
      margin-bottom: 14px;
    }

    @media (min-width: 760px) {
      .toolbar {
        flex-direction: row;
        align-items: center;
        justify-content: space-between;
      }
    }

    .search-box {
      position: relative;
      flex: 1;
      min-width: 220px;
    }

    .search-box input {
      width: 100%;
      min-height: 44px;
      background: var(--bg-input);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      padding: 0 14px 0 38px;
      color: var(--text-primary);
      font-size: 16px;
      outline: none;
      transition: border-color 0.15s ease;
    }

    .search-box input:focus {
      border-color: var(--accent-primary);
    }

    .search-box svg {
      position: absolute;
      left: 12px;
      top: 50%;
      transform: translateY(-50%);
      width: 18px;
      height: 18px;
      color: var(--text-muted);
      pointer-events: none;
    }

    .filter-pills {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 2px;
      -webkit-overflow-scrolling: touch;
    }

    .filter-pill {
      min-height: 38px;
      padding: 0 12px;
      border-radius: 999px;
      background: var(--bg-input);
      border: 1px solid var(--border-color);
      color: var(--text-secondary);
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .filter-pill.active {
      background: var(--accent-soft);
      border-color: var(--accent-primary);
      color: #fff;
    }

    .results-actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 14px;
    }

    .username-list {
      display: grid;
      grid-template-columns: 1fr;
      gap: 8px;
      max-height: 540px;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
      padding-right: 2px;
    }

    @media (min-width: 720px) {
      .username-list {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .user-card {
      background: var(--bg-secondary);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      padding: 10px 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      transition: border-color 0.15s ease, background 0.15s ease;
    }

    .user-card.status-available {
      border-color: var(--green-border);
      background: linear-gradient(90deg, rgba(16, 185, 129, 0.08), var(--bg-secondary));
    }

    .user-card.status-checking {
      border-color: var(--accent-primary);
      background: linear-gradient(90deg, rgba(139, 92, 246, 0.1), var(--bg-secondary));
    }

    .user-info {
      min-width: 0;
      flex: 1;
    }

    .username-text {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 1rem;
      font-weight: 700;
      color: var(--text-primary);
      letter-spacing: 0.02em;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .user-meta {
      font-size: 0.74rem;
      color: var(--text-muted);
      margin-top: 2px;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .user-right {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-shrink: 0;
    }

    .status-badge {
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.74rem;
      font-weight: 700;
      letter-spacing: 0.02em;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      border: 1px solid transparent;
    }

    .badge-unchecked {
      background: var(--slate-bg);
      color: var(--slate);
      border-color: var(--slate-border);
    }

    .badge-checking {
      background: var(--accent-soft);
      color: #c4b5fd;
      border-color: rgba(139, 92, 246, 0.4);
    }

    .badge-available {
      background: var(--green-bg);
      color: var(--green);
      border-color: var(--green-border);
    }

    .badge-taken {
      background: var(--red-bg);
      color: var(--red);
      border-color: var(--red-border);
    }

    .badge-error {
      background: var(--amber-bg);
      color: var(--amber);
      border-color: var(--amber-border);
    }

    .spinner {
      width: 11px;
      height: 11px;
      border: 2px solid rgba(196, 181, 253, 0.3);
      border-top-color: #c4b5fd;
      border-radius: 50%;
      animation: spin 0.7s linear infinite;
    }

    @keyframes spin {
      to { transform: rotate(360deg); }
    }

    .icon-btn {
      width: 38px;
      height: 38px;
      border-radius: var(--radius-sm);
      background: var(--bg-input);
      border: 1px solid var(--border-color);
      color: var(--text-secondary);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .icon-btn:hover {
      border-color: var(--accent-primary);
      color: #fff;
    }

    .icon-btn.copied {
      border-color: var(--green);
      color: var(--green);
      background: var(--green-bg);
    }

    .empty-state {
      text-align: center;
      padding: 40px 16px;
      color: var(--text-secondary);
      grid-column: 1 / -1;
    }

    .empty-state p {
      font-size: 0.9rem;
      margin-top: 6px;
      color: var(--text-muted);
    }

    /* Toast Notification */
    .toast {
      position: fixed;
      left: 50%;
      bottom: calc(20px + var(--safe-bottom));
      transform: translateX(-50%) translateY(90px);
      background: #1e1b2e;
      color: #fff;
      border: 1px solid var(--accent-primary);
      padding: 11px 18px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.55);
      z-index: 9999;
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s cubic-bezier(0.22, 1, 0.36, 1);
      white-space: nowrap;
      max-width: 92vw;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    .footnote {
      margin-top: 14px;
      font-size: 0.76rem;
      color: var(--text-muted);
      text-align: center;
      line-height: 1.5;
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- Top Header -->
    <header>
      <div class="brand">
        <div class="brand-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon>
          </svg>
        </div>
        <div class="brand-text">
          <h1>Roblox Username Hunter <span class="badge-turbo">Parallel</span></h1>
          <p>iPhone Safari &amp; GitHub Pages ready • Local state saved</p>
        </div>
      </div>

      <div class="header-actions">
        <button type="button" class="btn btn-secondary btn-sm" id="testApiBtn">Test API</button>
        <button type="button" class="btn btn-secondary btn-sm" id="toggleProxyBtn">Custom Proxy</button>
        <div class="api-pill" id="engineStatusPill">
          <span class="status-dot" id="statusDot"></span>
          <span id="engineStatusText">Idle • Ready</span>
        </div>
      </div>
    </header>

    <!-- Live Counters -->
    <section class="stats-grid" aria-label="Username statistics">
      <div class="stat-card">
        <span class="stat-label">Total</span>
        <span class="stat-value" id="statTotal">0</span>
      </div>
      <div class="stat-card available">
        <span class="stat-label">Available</span>
        <span class="stat-value" id="statAvailable">0</span>
      </div>
      <div class="stat-card taken">
        <span class="stat-label">Taken</span>
        <span class="stat-value" id="statTaken">0</span>
      </div>
      <div class="stat-card unchecked">
        <span class="stat-label">Unchecked</span>
        <span class="stat-value" id="statUnchecked">0</span>
      </div>
      <div class="stat-card error">
        <span class="stat-label">Errors</span>
        <span class="stat-value" id="statError">0</span>
      </div>
      <div class="stat-card speed">
        <span class="stat-label">Speed</span>
        <span class="stat-value" id="statSpeed">0.0/s</span>
      </div>
    </section>

    <!-- Generator & Parallel Checker Controls -->
    <section class="dashboard-grid">
      <div class="panel">
        <div class="panel-title">
          <span>Generator Settings</span>
          <span class="sub">Roblox 3–20 char rules</span>
        </div>

        <div class="control-group">
          <div class="control-header">
            <label for="lengthSlider">Username Length</label>
            <span class="value-badge" id="lengthValue">5 chars</span>
          </div>
          <input type="range" id="lengthSlider" min="3" max="20" value="5" />
        </div>

        <div class="control-group">
          <div class="control-header">
            <span>Batch Quantity</span>
            <span class="sub">Usernames per click</span>
          </div>
          <div class="segmented-grid" id="quantityGroup">
            <button type="button" class="seg-btn" data-qty="10">10</button>
            <button type="button" class="seg-btn active" data-qty="25">25</button>
            <button type="button" class="seg-btn" data-qty="50">50</button>
            <button type="button" class="seg-btn" data-qty="100">100</button>
          </div>
        </div>

        <div class="control-group">
          <div class="control-header">
            <span>Character Set</span>
            <span class="sub">Max 1 middle underscore</span>
          </div>
          <div class="toggle-grid">
            <label class="toggle-chip active" id="chipLetters">
              <input type="checkbox" id="optLetters" checked />
              <span>Letters (a-z)</span>
            </label>
            <label class="toggle-chip active" id="chipNumbers">
              <input type="checkbox" id="optNumbers" checked />
              <span>Numbers (0-9)</span>
            </label>
            <label class="toggle-chip" id="chipUnderscore">
              <input type="checkbox" id="optUnderscore" />
              <span>Underscore (_)</span>
            </label>
          </div>
        </div>

        <div class="control-group">
          <button type="button" class="btn btn-primary" id="generateBtn">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"></path>
              <polyline points="3.27 6.96 12 12.01 20.73 6.96"></polyline>
              <line x1="12" y1="22.08" x2="12" y2="12"></line>
            </svg>
            Generate Usernames
          </button>
        </div>
      </div>

      <div class="panel">
        <div class="panel-title">
          <span>Parallel API Checker</span>
          <span class="sub">Multi-route RoProxy</span>
        </div>

        <div class="control-group">
          <div class="control-header">
            <span>Parallel Threads</span>
            <span class="value-badge" id="concurrencyValue">5 threads</span>
          </div>
          <div class="segmented-grid" id="concurrencyGroup">
            <button type="button" class="seg-btn" data-threads="1">1x<small>Safe</small></button>
            <button type="button" class="seg-btn" data-threads="3">3x<small>Fast</small></button>
            <button type="button" class="seg-btn active" data-threads="5">5x<small>Turbo</small></button>
            <button type="button" class="seg-btn" data-threads="8">8x<small>Max</small></button>
          </div>
        </div>

        <div class="control-group">
          <div class="control-header">
            <label for="delaySlider">Delay Between Checks</label>
            <span class="value-badge" id="delayValue">200 ms</span>
          </div>
          <input type="range" id="delaySlider" min="50" max="2000" step="50" value="200" />
        </div>

        <div class="action-row">
          <button type="button" class="btn btn-success" id="startBtn">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="currentColor">
              <polygon points="5 3 19 12 5 21 5 3"></polygon>
            </svg>
            Start
          </button>
          <button type="button" class="btn btn-danger" id="stopBtn" disabled>
            <svg width="17" height="17" viewBox="0 0 24 24" fill="currentColor">
              <rect x="6" y="6" width="12" height="12" rx="2"></rect>
            </svg>
            Stop
          </button>
        </div>

        <div class="utility-row">
          <button type="button" class="btn btn-secondary btn-sm" id="retryErrorsBtn">Retry Errors</button>
          <button type="button" class="btn btn-secondary btn-sm" id="clearAllBtn">Clear All</button>
        </div>

        <div class="progress-wrap">
          <div class="progress-meta">
            <span id="progressLabel">0 / 0 checked</span>
            <span id="progressPercent">0%</span>
          </div>
          <div class="progress-track">
            <div class="progress-fill" id="progressFill"></div>
          </div>
        </div>

        <div class="diagnostics-box">
          <span>Route: <code id="activeRouteLabel">auth.roproxy.com</code></span>
          <span id="lastApiNote">Ready</span>
        </div>

        <div class="proxy-drawer" id="proxyDrawer">
          <p>Optional custom proxy endpoint accepting <code>?u=username</code> and returning Roblox validation JSON:</p>
          <div class="proxy-input-row">
            <input type="url" id="customProxyInput" placeholder="https://your-proxy.example.com" autocomplete="off" autocapitalize="off" />
            <button type="button" class="btn btn-primary btn-sm" id="saveProxyBtn" style="width:auto;">Save</button>
          </div>
        </div>
      </div>
    </section>

    <!-- Search, Filters & Results List -->
    <section class="results-panel">
      <div class="toolbar">
        <div class="search-box">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="11" cy="11" r="8"></circle>
            <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
          </svg>
          <input type="search" id="searchInput" placeholder="Search usernames..." autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" />
        </div>

        <div class="filter-pills" id="filterGroup">
          <button type="button" class="filter-pill active" data-filter="all">All (<span id="pillAll">0</span>)</button>
          <button type="button" class="filter-pill" data-filter="available">Available (<span id="pillAvailable">0</span>)</button>
          <button type="button" class="filter-pill" data-filter="unchecked">Unchecked (<span id="pillUnchecked">0</span>)</button>
          <button type="button" class="filter-pill" data-filter="taken">Taken (<span id="pillTaken">0</span>)</button>
          <button type="button" class="filter-pill" data-filter="error">Errors (<span id="pillError">0</span>)</button>
        </div>
      </div>

      <div class="results-actions">
        <button type="button" class="btn btn-secondary btn-sm" id="copyAvailableBtn">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
            <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
          </svg>
          Copy All Available (<span id="copyAvailCount">0</span>)
        </button>
        <button type="button" class="btn btn-secondary btn-sm" id="clearTakenBtn">Remove Taken</button>
      </div>

      <div class="username-list" id="usernameList"></div>

      <p class="footnote">
        Checks usernames through CORS-enabled RoProxy endpoints. Unchecked or errored usernames are never labeled Available. Data persists locally in your browser.
      </p>
    </section>
  </div>

  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <script>
    (function () {
      "use strict";

      const STORAGE_KEY = "rbx_username_hunter_single_v1";
      const DEFAULT_SETTINGS = {
        length: 5,
        quantity: 25,
        letters: true,
        numbers: true,
        underscore: false,
        delayMs: 200,
        concurrency: 5,
        customProxy: ""
      };

      const state = {
        items: [],
        settings: { ...DEFAULT_SETTINGS },
        filter: "all",
        search: "",
        isRunning: false,
        rateLimitUntil: 0,
        checkTimestamps: [],
        routeIndex: 0
      };

      let renderScheduled = false;
      let speedTimer = null;
      let toastTimer = null;

      const els = {
        lengthSlider: document.getElementById("lengthSlider"),
        lengthValue: document.getElementById("lengthValue"),
        quantityGroup: document.getElementById("quantityGroup"),
        concurrencyGroup: document.getElementById("concurrencyGroup"),
        concurrencyValue: document.getElementById("concurrencyValue"),
        optLetters: document.getElementById("optLetters"),
        optNumbers: document.getElementById("optNumbers"),
        optUnderscore: document.getElementById("optUnderscore"),
        chipLetters: document.getElementById("chipLetters"),
        chipNumbers: document.getElementById("chipNumbers"),
        chipUnderscore: document.getElementById("chipUnderscore"),
        generateBtn: document.getElementById("generateBtn"),
        delaySlider: document.getElementById("delaySlider"),
        delayValue: document.getElementById("delayValue"),
        startBtn: document.getElementById("startBtn"),
        stopBtn: document.getElementById("stopBtn"),
        retryErrorsBtn: document.getElementById("retryErrorsBtn"),
        clearAllBtn: document.getElementById("clearAllBtn"),
        clearTakenBtn: document.getElementById("clearTakenBtn"),
        copyAvailableBtn: document.getElementById("copyAvailableBtn"),
        copyAvailCount: document.getElementById("copyAvailCount"),
        searchInput: document.getElementById("searchInput"),
        filterGroup: document.getElementById("filterGroup"),
        usernameList: document.getElementById("usernameList"),
        statTotal: document.getElementById("statTotal"),
        statAvailable: document.getElementById("statAvailable"),
        statTaken: document.getElementById("statTaken"),
        statUnchecked: document.getElementById("statUnchecked"),
        statError: document.getElementById("statError"),
        statSpeed: document.getElementById("statSpeed"),
        pillAll: document.getElementById("pillAll"),
        pillAvailable: document.getElementById("pillAvailable"),
        pillUnchecked: document.getElementById("pillUnchecked"),
        pillTaken: document.getElementById("pillTaken"),
        pillError: document.getElementById("pillError"),
        progressLabel: document.getElementById("progressLabel"),
        progressPercent: document.getElementById("progressPercent"),
        progressFill: document.getElementById("progressFill"),
        statusDot: document.getElementById("statusDot"),
        engineStatusText: document.getElementById("engineStatusText"),
        activeRouteLabel: document.getElementById("activeRouteLabel"),
        lastApiNote: document.getElementById("lastApiNote"),
        testApiBtn: document.getElementById("testApiBtn"),
        toggleProxyBtn: document.getElementById("toggleProxyBtn"),
        proxyDrawer: document.getElementById("proxyDrawer"),
        customProxyInput: document.getElementById("customProxyInput"),
        saveProxyBtn: document.getElementById("saveProxyBtn"),
        toast: document.getElementById("toast")
      };

      function showToast(message) {
        els.toast.textContent = message;
        els.toast.classList.add("show");
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          els.toast.classList.remove("show");
        }, 2500);
      }

      // Clipboard helper with iOS Safari textarea fallback
      async function copyText(text) {
        if (!text) return false;
        try {
          if (navigator.clipboard && window.isSecureContext) {
            await navigator.clipboard.writeText(text);
            return true;
          }
        } catch (_) {}

        try {
          const textarea = document.createElement("textarea");
          textarea.value = text;
          textarea.setAttribute("readonly", "");
          textarea.style.position = "fixed";
          textarea.style.top = "-9999px";
          textarea.style.left = "-9999px";
          textarea.style.fontSize = "16px";
          document.body.appendChild(textarea);
          textarea.focus();
          textarea.select();
          textarea.setSelectionRange(0, textarea.value.length);
          const ok = document.execCommand("copy");
          document.body.removeChild(textarea);
          return ok;
        } catch (_) {
          return false;
        }
      }

      function saveState() {
        try {
          const cleanItems = state.items.map((item) => ({
            username: item.username,
            status: item.status === "checking" ? "unchecked" : item.status,
            note: item.status === "checking" ? "Unchecked" : item.note
          }));
          localStorage.setItem(
            STORAGE_KEY,
            JSON.stringify({
              items: cleanItems,
              settings: state.settings
            })
          );
        } catch (_) {}
      }

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return;
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.items)) {
            state.items = parsed.items.map((item) => ({
              username: String(item.username || ""),
              status: ["available", "taken", "error", "unchecked"].includes(item.status)
                ? item.status
                : "unchecked",
              note: String(item.note || "")
            }));
          }
          if (parsed && parsed.settings) {
            state.settings = { ...DEFAULT_SETTINGS, ...parsed.settings };
          }
        } catch (_) {}
      }

      // Generate a single Roblox-valid username (3-20 chars, at most 1 non-edge underscore)
      function generateSingleUsername(length, useLetters, useNumbers, useUnderscore) {
        const letters = "abcdefghijklmnopqrstuvwxyz";
        const numbers = "0123456789";
        let pool = "";
        if (useLetters) pool += letters;
        if (useNumbers) pool += numbers;
        if (!pool) pool = letters;

        const chars = [];
        for (let i = 0; i < length; i++) {
          chars.push(pool[Math.floor(Math.random() * pool.length)]);
        }

        if (useUnderscore && length >= 3 && Math.random() < 0.45) {
          const pos = 1 + Math.floor(Math.random() * (length - 2));
          chars[pos] = "_";
        }

        return chars.join("");
      }

      function handleGenerate() {
        const { length, quantity, letters, numbers, underscore } = state.settings;
        if (!letters && !numbers) {
          showToast("Enable Letters or Numbers first");
          return;
        }

        const existingSet = new Set(state.items.map((i) => i.username.toLowerCase()));
        const generated = [];
        let attempts = 0;
        const maxAttempts = quantity * 30;

        while (generated.length < quantity && attempts < maxAttempts) {
          attempts++;
          const candidate = generateSingleUsername(length, letters, numbers, underscore);
          const key = candidate.toLowerCase();
          if (!existingSet.has(key)) {
            existingSet.add(key);
            generated.push({
              username: candidate,
              status: "unchecked",
              note: "Queued"
            });
          }
        }

        if (generated.length === 0) {
          showToast("No new unique usernames could be generated");
          return;
        }

        state.items = [...generated, ...state.items];
        saveState();
        renderAll();
        showToast(`Generated ${generated.length} username${generated.length > 1 ? "s" : ""}`);
      }

      function getRoutes(username) {
        const encoded = encodeURIComponent(username);
        const routes = [];

        if (state.settings.customProxy && state.settings.customProxy.trim()) {
          const base = state.settings.customProxy.trim().replace(/\/+$/, "");
          routes.push({
            name: "Custom Proxy",
            url: `${base}?u=${encoded}`,
            type: "validate"
          });
        }

        routes.push(
          {
            name: "auth.roproxy v1",
            url: `https://auth.roproxy.com/v1/usernames/validate?request.username=${encoded}&request.birthday=2000-01-01`,
            type: "validate"
          },
          {
            name: "auth.roproxy v2",
            url: `https://auth.roproxy.com/v2/usernames/validate?request.username=${encoded}&request.birthday=2000-01-01`,
            type: "validate"
          },
          {
            name: "users.roproxy",
            url: `https://users.roproxy.com/v1/users/search?keyword=${encoded}&limit=10`,
            type: "users_search"
          }
        );

        return routes;
      }

      async function fetchWithTimeout(url, timeoutMs = 8000) {
        const controller = new AbortController();
        const timer = setTimeout(() => controller.abort(), timeoutMs);
        try {
          return await fetch(url, {
            method: "GET",
            mode: "cors",
            cache: "no-store",
            signal: controller.signal
          });
        } finally {
          clearTimeout(timer);
        }
      }

      async function checkUsernameViaRobloxAPI(username) {
        const routes = getRoutes(username);
        const startIdx = state.routeIndex++ % routes.length;
        const ordered = [];
        for (let i = 0; i < routes.length; i++) {
          ordered.push(routes[(startIdx + i) % routes.length]);
        }

        let lastErr = "Network error";

        for (const route of ordered) {
          try {
            const response = await fetchWithTimeout(route.url, 8000);

            if (response.status === 429) {
              return { status: "rate_limited", note: `Rate limited (${route.name})`, route: route.name };
            }

            if (!response.ok) {
              lastErr = `HTTP ${response.status} (${route.name})`;
              continue;
            }

            const data = await response.json();

            if (route.type === "validate") {
              if (typeof data.code === "number") {
                if (data.code === 0) {
                  return { status: "available", note: `Available (${route.name})`, route: route.name };
                }
                if (data.code === 1) {
                  return { status: "taken", note: "Username is taken", route: route.name };
                }
                if (data.code === 2) {
                  return { status: "taken", note: "Filtered / not allowed", route: route.name };
                }
                return { status: "taken", note: data.message || `Code ${data.code}`, route: route.name };
              }
            } else if (route.type === "users_search") {
              if (data && Array.isArray(data.data)) {
                const exactMatch = data.data.some(
                  (u) => u && typeof u.name === "string" && u.name.toLowerCase() === username.toLowerCase()
                );
                if (exactMatch) {
                  return { status: "taken", note: "Existing account found", route: route.name };
                }
                lastErr = "Search inconclusive";
                continue;
              }
            }
          } catch (err) {
            lastErr = err && err.name === "AbortError" ? `Timeout (${route.name})` : `Request failed (${route.name})`;
          }
        }

        // Never mark an errored check as available
        return { status: "error", note: lastErr, route: "Error" };
      }

      function sleep(ms) {
        return new Promise((resolve) => setTimeout(resolve, ms));
      }

      function recordCheckSpeed() {
        const now = Date.now();
        state.checkTimestamps.push(now);
        const cutoff = now - 5000;
        while (state.checkTimestamps.length && state.checkTimestamps[0] < cutoff) {
          state.checkTimestamps.shift();
        }
      }

      function updateSpeedDisplay() {
        const now = Date.now();
        const cutoff = now - 5000;
        while (state.checkTimestamps.length && state.checkTimestamps[0] < cutoff) {
          state.checkTimestamps.shift();
        }
        if (!state.isRunning && state.checkTimestamps.length === 0) {
          els.statSpeed.textContent = "0.0/s";
          return;
        }
        const rate = state.checkTimestamps.length / 5;
        els.statSpeed.textContent = `${rate.toFixed(1)}/s`;
      }

      function scheduleRender() {
        if (renderScheduled) return;
        renderScheduled = true;
        requestAnimationFrame(() => {
          renderScheduled = false;
          renderAll();
        });
      }

      function claimNextWorkItem() {
        return state.items.find((item) => item.status === "unchecked") || null;
      }

      async function workerLoop(workerId) {
        await sleep(workerId * 45);

        while (state.isRunning) {
          const now = Date.now();
          if (state.rateLimitUntil > now) {
            updateEngineIndicator("cooldown", `Rate limit • ${Math.ceil((state.rateLimitUntil - now) / 1000)}s`);
            await sleep(300);
            continue;
          }

          const target = claimNextWorkItem();
          if (!target) {
            break;
          }

          target.status = "checking";
          target.note = `Thread #${workerId + 1} checking...`;
          scheduleRender();

          const result = await checkUsernameViaRobloxAPI(target.username);

          if (result.route && result.route !== "Error") {
            els.activeRouteLabel.textContent = result.route;
          }
          els.lastApiNote.textContent = `${target.username}: ${result.note}`;

          if (result.status === "rate_limited") {
            target.status = "unchecked";
            target.note = "Paused (429 rate limit)";
            state.rateLimitUntil = Date.now() + 4500;
            updateEngineIndicator("cooldown", "Rate limited (429) • Cooling down");
            scheduleRender();
            continue;
          }

          target.status = result.status;
          target.note = result.note;
          recordCheckSpeed();
          saveState();
          scheduleRender();

          if (!state.isRunning) break;
          await sleep(state.settings.delayMs);
        }
      }

      async function startChecker() {
        if (state.isRunning) return;

        const hasUnchecked = state.items.some((item) => item.status === "unchecked");
        if (!hasUnchecked) {
          showToast("No unchecked usernames left");
          return;
        }

        state.isRunning = true;
        state.rateLimitUntil = 0;
        updateControlsState();

        const threadCount = Math.min(Math.max(Number(state.settings.concurrency) || 5, 1), 8);
        updateEngineIndicator("running", `Running (${threadCount}x)`);

        if (!speedTimer) {
          speedTimer = setInterval(updateSpeedDisplay, 400);
        }

        const workers = [];
        for (let i = 0; i < threadCount; i++) {
          workers.push(workerLoop(i));
        }

        await Promise.all(workers);

        const completedAll = !claimNextWorkItem();
        state.isRunning = false;
        clearInterval(speedTimer);
        speedTimer = null;
        updateSpeedDisplay();
        saveState();
        updateControlsState();
        renderAll();

        if (completedAll) {
          updateEngineIndicator("idle", "Completed");
          showToast("Finished checking usernames");
        } else {
          updateEngineIndicator("idle", "Stopped");
        }
      }

      function stopChecker() {
        if (!state.isRunning) return;
        state.isRunning = false;
        state.items.forEach((item) => {
          if (item.status === "checking") {
            item.status = "unchecked";
            item.note = "Stopped";
          }
        });
        saveState();
        updateControlsState();
        updateEngineIndicator("idle", "Stopped");
        renderAll();
        showToast("Checking stopped");
      }

      async function handleTestApi() {
        els.testApiBtn.disabled = true;
        els.testApiBtn.textContent = "Testing...";
        updateEngineIndicator("running", "Testing API...");

        const res = await checkUsernameViaRobloxAPI("builderman");
        els.testApiBtn.disabled = false;
        els.testApiBtn.textContent = "Test API";

        if (res.status === "taken") {
          els.activeRouteLabel.textContent = res.route;
          els.lastApiNote.textContent = `OK via ${res.route}`;
          updateEngineIndicator("idle", `Connected (${res.route})`);
          showToast(`API connected via ${res.route}`);
        } else {
          els.lastApiNote.textContent = res.note;
          updateEngineIndicator("error", "API test failed");
          showToast(`Test failed: ${res.note}`);
        }
      }

      function updateEngineIndicator(mode, text) {
        els.statusDot.className = "status-dot";
        if (mode === "running") els.statusDot.classList.add("running");
        if (mode === "cooldown") els.statusDot.classList.add("cooldown");
        if (mode === "error") els.statusDot.classList.add("error");
        els.engineStatusText.textContent = text;
      }

      function updateControlsState() {
        els.startBtn.disabled = state.isRunning;
        els.stopBtn.disabled = !state.isRunning;
        els.generateBtn.disabled = state.isRunning;
      }

      function escapeHtml(str) {
        return String(str)
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;")
          .replace(/"/g, "&quot;")
          .replace(/'/g, "&#039;");
      }

      function renderAll() {
        const total = state.items.length;
        let available = 0;
        let taken = 0;
        let error = 0;
        let unchecked = 0;

        for (const item of state.items) {
          if (item.status === "available") available++;
          else if (item.status === "taken") taken++;
          else if (item.status === "error") error++;
          else unchecked++;
        }

        els.statTotal.textContent = total;
        els.statAvailable.textContent = available;
        els.statTaken.textContent = taken;
        els.statUnchecked.textContent = unchecked;
        els.statError.textContent = error;

        els.pillAll.textContent = total;
        els.pillAvailable.textContent = available;
        els.pillUnchecked.textContent = unchecked;
        els.pillTaken.textContent = taken;
        els.pillError.textContent = error;
        els.copyAvailCount.textContent = available;

        const completed = available + taken + error;
        const pct = total === 0 ? 0 : Math.round((completed / total) * 100);
        els.progressLabel.textContent = `${completed} / ${total} checked`;
        els.progressPercent.textContent = `${pct}%`;
        els.progressFill.style.width = `${pct}%`;

        const query = state.search.trim().toLowerCase();
        const filtered = state.items.filter((item) => {
          const matchesFilter =
            state.filter === "all" ||
            item.status === state.filter ||
            (state.filter === "unchecked" && item.status === "checking");
          const matchesSearch = !query || item.username.toLowerCase().includes(query);
          return matchesFilter && matchesSearch;
        });

        if (filtered.length === 0) {
          els.usernameList.innerHTML = `
            <div class="empty-state">
              <strong>No usernames to display</strong>
              <p>${total === 0 ? 'Tap "Generate Usernames" above to create a batch.' : "No usernames match the active filter or search."}</p>
            </div>
          `;
          return;
        }

        els.usernameList.innerHTML = filtered
          .map((item) => {
            let badgeHtml = "";
            if (item.status === "available") {
              badgeHtml = `<span class="status-badge badge-available">Available</span>`;
            } else if (item.status === "taken") {
              badgeHtml = `<span class="status-badge badge-taken">Taken</span>`;
            } else if (item.status === "error") {
              badgeHtml = `<span class="status-badge badge-error">Error</span>`;
            } else if (item.status === "checking") {
              badgeHtml = `<span class="status-badge badge-checking"><span class="spinner"></span>Checking</span>`;
            } else {
              badgeHtml = `<span class="status-badge badge-unchecked">Unchecked</span>`;
            }

            const safeName = escapeHtml(item.username);
            const safeNote = escapeHtml(item.note || "");

            return `
              <div class="user-card status-${item.status}">
                <div class="user-info">
                  <div class="username-text">${safeName}</div>
                  <div class="user-meta">${safeNote}</div>
                </div>
                <div class="user-right">
                  ${badgeHtml}
                  <button type="button" class="icon-btn copy-single-btn" data-username="${safeName}" title="Copy ${safeName}" aria-label="Copy ${safeName}">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
                      <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
                    </svg>
                  </button>
                </div>
              </div>
            `;
          })
          .join("");
      }

      function syncSettingsUI() {
        els.lengthSlider.value = state.settings.length;
        els.lengthValue.textContent = `${state.settings.length} chars`;

        els.delaySlider.value = state.settings.delayMs;
        els.delayValue.textContent = `${state.settings.delayMs} ms`;

        els.concurrencyValue.textContent = `${state.settings.concurrency} thread${state.settings.concurrency > 1 ? "s" : ""}`;
        els.customProxyInput.value = state.settings.customProxy || "";

        els.optLetters.checked = state.settings.letters;
        els.optNumbers.checked = state.settings.numbers;
        els.optUnderscore.checked = state.settings.underscore;

        els.chipLetters.classList.toggle("active", state.settings.letters);
        els.chipNumbers.classList.toggle("active", state.settings.numbers);
        els.chipUnderscore.classList.toggle("active", state.settings.underscore);

        els.quantityGroup.querySelectorAll(".seg-btn").forEach((btn) => {
          btn.classList.toggle("active", Number(btn.dataset.qty) === state.settings.quantity);
        });

        els.concurrencyGroup.querySelectorAll(".seg-btn").forEach((btn) => {
          btn.classList.toggle("active", Number(btn.dataset.threads) === state.settings.concurrency);
        });
      }

      function bindEvents() {
        els.lengthSlider.addEventListener("input", (e) => {
          state.settings.length = Number(e.target.value);
          els.lengthValue.textContent = `${state.settings.length} chars`;
          saveState();
        });

        els.delaySlider.addEventListener("input", (e) => {
          state.settings.delayMs = Number(e.target.value);
          els.delayValue.textContent = `${state.settings.delayMs} ms`;
          saveState();
        });

        els.quantityGroup.addEventListener("click", (e) => {
          const btn = e.target.closest(".seg-btn");
          if (!btn) return;
          state.settings.quantity = Number(btn.dataset.qty);
          syncSettingsUI();
          saveState();
        });

        els.concurrencyGroup.addEventListener("click", (e) => {
          const btn = e.target.closest(".seg-btn");
          if (!btn) return;
          state.settings.concurrency = Number(btn.dataset.threads);
          syncSettingsUI();
          saveState();
        });

        function handleCharsetToggle(key, checkboxEl) {
          const nextVal = checkboxEl.checked;
          if (!nextVal && (key === "letters" || key === "numbers")) {
            const otherEnabled = key === "letters" ? state.settings.numbers : state.settings.letters;
            if (!otherEnabled) {
              checkboxEl.checked = true;
              showToast("Keep Letters or Numbers enabled");
              return;
            }
          }
          state.settings[key] = nextVal;
          syncSettingsUI();
          saveState();
        }

        els.optLetters.addEventListener("change", () => handleCharsetToggle("letters", els.optLetters));
        els.optNumbers.addEventListener("change", () => handleCharsetToggle("numbers", els.optNumbers));
        els.optUnderscore.addEventListener("change", () => handleCharsetToggle("underscore", els.optUnderscore));

        els.generateBtn.addEventListener("click", handleGenerate);
        els.startBtn.addEventListener("click", startChecker);
        els.stopBtn.addEventListener("click", stopChecker);
        els.testApiBtn.addEventListener("click", handleTestApi);

        els.toggleProxyBtn.addEventListener("click", () => {
          els.proxyDrawer.classList.toggle("open");
        });

        els.saveProxyBtn.addEventListener("click", () => {
          state.settings.customProxy = els.customProxyInput.value.trim();
          saveState();
          els.activeRouteLabel.textContent = state.settings.customProxy ? "Custom Proxy" : "auth.roproxy.com";
          showToast(state.settings.customProxy ? "Custom proxy saved" : "Using default RoProxy routes");
        });

        els.retryErrorsBtn.addEventListener("click", () => {
          let count = 0;
          state.items.forEach((item) => {
            if (item.status === "error") {
              item.status = "unchecked";
              item.note = "Queued for retry";
              count++;
            }
          });
          if (count === 0) {
            showToast("No errored usernames to retry");
            return;
          }
          saveState();
          renderAll();
          showToast(`Re-queued ${count} username${count > 1 ? "s" : ""}`);
        });

        els.clearTakenBtn.addEventListener("click", () => {
          const before = state.items.length;
          state.items = state.items.filter((item) => item.status !== "taken");
          const removed = before - state.items.length;
          if (removed === 0) {
            showToast("No taken usernames to remove");
            return;
          }
          saveState();
          renderAll();
          showToast(`Removed ${removed} taken username${removed > 1 ? "s" : ""}`);
        });

        els.clearAllBtn.addEventListener("click", () => {
          if (state.isRunning) stopChecker();
          state.items = [];
          saveState();
          renderAll();
          updateEngineIndicator("idle", "Idle • Ready");
          showToast("Cleared all usernames");
        });

        els.copyAvailableBtn.addEventListener("click", async () => {
          const availList = state.items
            .filter((item) => item.status === "available")
            .map((item) => item.username);
          if (availList.length === 0) {
            showToast("No available usernames to copy");
            return;
          }
          const ok = await copyText(availList.join("\n"));
          showToast(ok ? `Copied ${availList.length} available username${availList.length > 1 ? "s" : ""}` : "Copy failed");
        });

        els.searchInput.addEventListener("input", (e) => {
          state.search = e.target.value;
          renderAll();
        });

        els.filterGroup.addEventListener("click", (e) => {
          const pill = e.target.closest(".filter-pill");
          if (!pill) return;
          state.filter = pill.dataset.filter;
          els.filterGroup.querySelectorAll(".filter-pill").forEach((p) => {
            p.classList.toggle("active", p === pill);
          });
          renderAll();
        });

        els.usernameList.addEventListener("click", async (e) => {
          const btn = e.target.closest(".copy-single-btn");
          if (!btn) return;
          const username = btn.dataset.username;
          const ok = await copyText(username);
          if (ok) {
            btn.classList.add("copied");
            showToast(`Copied "${username}"`);
            setTimeout(() => btn.classList.remove("copied"), 1100);
          } else {
            showToast("Copy blocked by browser");
          }
        });
      }

      loadState();
      syncSettingsUI();
      bindEvents();
      if (state.settings.customProxy) {
        els.activeRouteLabel.textContent = "Custom Proxy";
      }
      renderAll();
    })();
  </script>
</body>
</html>