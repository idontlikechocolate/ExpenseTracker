<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Monthly Expense Calculator (Offline)</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --surface: #ffffff;
      --surface-alt: #f8fafc;
      --border: #e2e8f0;
      --border-strong: #cbd5e1;
      --text: #0f172a;
      --text-muted: #475569;
      --text-soft: #64748b;
      --text-faint: #94a3b8;
      --primary: #0d9488;
      --primary-hover: #0f766e;
      --primary-soft: #f0fdfa;
      --primary-border: #99f6e4;
      --emerald: #059669;
      --emerald-soft: #ecfdf5;
      --rose: #e11d48;
      --rose-soft: #fff1f2;
      --amber: #d97706;
      --amber-soft: #fffbeb;
      --indigo: #4f46e5;
      --indigo-soft: #eef2ff;
      --radius: 14px;
      --radius-sm: 9px;
      --shadow: 0 1px 2px rgba(15, 23, 42, 0.04), 0 1px 3px rgba(15, 23, 42, 0.03);
      --shadow-lg: 0 20px 45px rgba(15, 23, 42, 0.16);
    }

    *, *::before, *::after { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.45;
      -webkit-font-smoothing: antialiased;
    }

    .tabular { font-variant-numeric: tabular-nums; }
    .hidden { display: none !important; }

    /* Header */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 30;
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
    }
    .topbar-inner {
      max-width: 1180px;
      margin: 0 auto;
      padding: 10px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
    }
    .brand { display: flex; align-items: center; gap: 10px; min-width: 0; }
    .brand-icon {
      width: 36px; height: 36px; border-radius: 10px;
      background: var(--primary); color: #fff;
      display: flex; align-items: center; justify-content: center; flex-shrink: 0;
      font-weight: 800; font-size: 16px;
    }
    .brand-title { font-size: 16px; font-weight: 700; margin: 0; white-space: nowrap; }
    .brand-sub { font-size: 11px; color: var(--text-soft); margin: 0; }
    .top-actions { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }

    /* Buttons & Inputs */
    .btn {
      display: inline-flex; align-items: center; justify-content: center; gap: 6px;
      height: 35px; padding: 0 11px; border-radius: var(--radius-sm);
      border: 1px solid var(--border); background: var(--surface); color: var(--text);
      font-size: 12.5px; font-weight: 600; cursor: pointer;
      transition: background 0.15s, border-color 0.15s; white-space: nowrap; font-family: inherit;
    }
    .btn:hover { background: var(--surface-alt); border-color: var(--border-strong); }
    .btn-primary { background: var(--primary); border-color: var(--primary); color: #fff; }
    .btn-primary:hover { background: var(--primary-hover); border-color: var(--primary-hover); }
    .btn-danger-ghost { background: transparent; border-color: transparent; color: var(--rose); }
    .btn-danger-ghost:hover { background: var(--rose-soft); border-color: #fecdd3; }
    .btn-icon { width: 34px; padding: 0; }
    .btn-sm { height: 30px; padding: 0 9px; font-size: 12px; }
    .btn-full { width: 100%; }

    .input, .select {
      width: 100%; height: 37px; padding: 0 11px; border-radius: var(--radius-sm);
      border: 1px solid var(--border); background: var(--surface-alt); color: var(--text);
      font-size: 13.5px; font-family: inherit; outline: none;
    }
    .input:focus, .select:focus {
      background: #fff; border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(13, 148, 136, 0.14);
    }
    .input-sm, .select-sm { height: 33px; font-size: 12.5px; padding: 0 9px; }
    .label {
      display: flex; align-items: center; justify-content: space-between;
      font-size: 11.5px; font-weight: 600; color: var(--text-muted); margin-bottom: 4px;
    }
    .prefix-wrap { position: relative; }
    .prefix {
      position: absolute; left: 10px; top: 50%; transform: translateY(-50%);
      color: var(--text-faint); font-size: 13px; font-weight: 600; pointer-events: none;
    }
    .has-prefix { padding-left: 25px; }

    /* Layout Container */
    .container {
      max-width: 1180px; margin: 0 auto; padding: 16px;
      display: flex; flex-direction: column; gap: 16px;
    }
    .card {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: var(--radius); padding: 16px; box-shadow: var(--shadow);
    }
    .card-header {
      display: flex; align-items: center; justify-content: space-between;
      gap: 10px; flex-wrap: wrap; margin-bottom: 12px;
    }
    .card-title { font-size: 15px; font-weight: 700; margin: 0; }
    .card-sub { font-size: 12px; color: var(--text-soft); margin: 2px 0 0; }

    /* Month Toolbar */
    .month-bar { display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
    .month-nav, .month-controls { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    .inline-field { display: flex; align-items: center; gap: 6px; font-size: 12px; font-weight: 600; color: var(--text-soft); }

    /* Badges */
    .badge {
      display: inline-flex; align-items: center; padding: 2px 8px;
      border-radius: 999px; font-size: 11px; font-weight: 600; white-space: nowrap;
    }
    .badge-teal { background: var(--primary-soft); color: var(--primary-hover); border: 1px solid var(--primary-border); }
    .badge-slate { background: #f1f5f9; color: var(--text-muted); border: 1px solid var(--border); }
    .badge-rose { background: var(--rose-soft); color: var(--rose); border: 1px solid #fecdd3; }
    .badge-emerald { background: var(--emerald-soft); color: var(--emerald); border: 1px solid #a7f3d0; }

    /* KPI Grid */
    .kpi-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
    @media (min-width: 900px) { .kpi-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); } }
    .kpi-card {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: var(--radius); padding: 14px 16px; box-shadow: var(--shadow); min-width: 0;
    }
    .kpi-label { font-size: 12px; font-weight: 600; color: var(--text-soft); margin-bottom: 6px; }
    .kpi-value { font-size: 22px; font-weight: 800; margin: 0; letter-spacing: -0.02em; }
    .kpi-sub { font-size: 11.5px; color: var(--text-soft); margin: 4px 0 0; }
    .progress-track { height: 6px; width: 100%; background: #e2e8f0; border-radius: 999px; overflow: hidden; margin-top: 8px; }
    .progress-fill { height: 100%; border-radius: 999px; transition: width 0.25s ease; }

    /* Main Split Grid */
    .main-grid { display: grid; grid-template-columns: 1fr; gap: 16px; }
    @media (min-width: 960px) { .main-grid { grid-template-columns: 380px minmax(0, 1fr); } }
    .form-grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .form-stack { display: flex; flex-direction: column; gap: 11px; }

    /* Chart */
    .doughnut-layout { display: grid; grid-template-columns: 1fr; gap: 16px; align-items: center; }
    @media (min-width: 600px) { .doughnut-layout { grid-template-columns: 200px minmax(0, 1fr); } }
    .chart-box { position: relative; width: 100%; display: flex; align-items: center; justify-content: center; }
    .legend-list { display: flex; flex-direction: column; gap: 8px; max-height: 220px; overflow-y: auto; }
    .legend-row { display: flex; align-items: center; justify-content: space-between; gap: 8px; font-size: 12.5px; }
    .legend-left { display: flex; align-items: center; gap: 8px; min-width: 0; }
    .dot { width: 10px; height: 10px; border-radius: 50%; flex-shrink: 0; }

    /* Table */
    .table-card { padding: 0; overflow: hidden; }
    .table-toolbar {
      padding: 14px 16px; border-bottom: 1px solid var(--border);
      display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap;
    }
    .filter-group { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; text-align: left; }
    th {
      background: var(--surface-alt); font-size: 11px; font-weight: 700; text-transform: uppercase;
      letter-spacing: 0.04em; color: var(--text-soft); padding: 10px 14px;
      border-bottom: 1px solid var(--border); white-space: nowrap;
    }
    td { padding: 11px 14px; border-bottom: 1px solid #f1f5f9; font-size: 13px; vertical-align: middle; }
    tbody tr:hover { background: #f8fafc; }
    .text-right { text-align: right; }
    .empty-state { padding: 36px 16px; text-align: center; color: var(--text-soft); font-size: 13px; }
    .callout {
      padding: 10px 12px; border-radius: var(--radius-sm); font-size: 12px;
      background: var(--primary-soft); border: 1px solid var(--primary-border); color: var(--primary-hover);
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand">
        <div class="brand-icon">₹</div>
        <div>
          <h1 class="brand-title">Monthly Expense Calculator</h1>
          <p class="brand-sub">Offline &bull; Saved automatically on this device</p>
        </div>
      </div>
      <div class="top-actions">
        <button class="btn btn-sm" id="exportBtn" type="button">Export CSV</button>
        <button class="btn btn-sm btn-danger-ghost" id="clearMonthBtn" type="button">Clear Month</button>
      </div>
    </div>
  </header>

  <main class="container">
    <!-- Month Toolbar -->
    <section class="card">
      <div class="month-bar">
        <div class="month-nav">
          <button class="btn btn-icon btn-sm" id="prevMonthBtn" type="button" aria-label="Previous month">&larr;</button>
          <strong id="monthLabel" style="min-width:130px;text-align:center;"></strong>
          <button class="btn btn-icon btn-sm" id="nextMonthBtn" type="button" aria-label="Next month">&rarr;</button>
        </div>
        <div class="month-controls">
          <label class="inline-field">
            Income
            <input class="input input-sm tabular" id="incomeInput" type="number" min="0" step="any" style="width:120px;" placeholder="0">
          </label>
          <label class="inline-field">
            Budget
            <input class="input input-sm tabular" id="budgetInput" type="number" min="0" step="any" style="width:120px;" placeholder="0">
          </label>
          <select class="select select-sm" id="currencySelect" style="width:76px;" aria-label="Currency">
            <option value="₹">INR (₹)</option>
            <option value="$">USD ($)</option>
            <option value="€">EUR (€)</option>
            <option value="£">GBP (£)</option>
          </select>
        </div>
      </div>
    </section>

    <!-- KPI Grid -->
    <section class="kpi-grid">
      <div class="kpi-card">
        <div class="kpi-label">Total Spent</div>
        <p class="kpi-value tabular" id="kpiSpent">₹0.00</p>
        <p class="kpi-sub" id="kpiCount">0 expenses this month</p>
      </div>
      <div class="kpi-card">
        <div class="kpi-label">Remaining Budget</div>
        <p class="kpi-value tabular" id="kpiRemaining">₹0.00</p>
        <div class="progress-track"><div class="progress-fill" id="budgetBar" style="width:0%;background:var(--primary);"></div></div>
      </div>
      <div class="kpi-card">
        <div class="kpi-label">Net Balance (Income &minus; Spent)</div>
        <p class="kpi-value tabular" id="kpiNet">₹0.00</p>
        <p class="kpi-sub" id="kpiSavingsRate">Set income to track savings</p>
      </div>
      <div class="kpi-card">
        <div class="kpi-label">Top Category</div>
        <p class="kpi-value" id="kpiTopCat" style="font-size:18px;">—</p>
        <p class="kpi-sub tabular" id="kpiTopCatAmt">₹0.00</p>
      </div>
    </section>

    <!-- Main Split Grid -->
    <section class="main-grid">
      <!-- Add Expense Form -->
      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">Add Expense</h2>
            <p class="card-sub">Log a new transaction for the selected month</p>
          </div>
        </div>
        <form id="expenseForm" class="form-stack">
          <div>
            <label class="label" for="expTitle">Description</label>
            <input class="input" id="expTitle" type="text" placeholder="e.g. Groceries, Rent, Coffee" required>
          </div>
          <div class="form-grid-2">
            <div>
              <label class="label" for="expAmount">Amount</label>
              <div class="prefix-wrap">
                <span class="prefix" id="amountPrefix">₹</span>
                <input class="input has-prefix tabular" id="expAmount" type="number" min="0.01" step="0.01" placeholder="0.00" required>
              </div>
            </div>
            <div>
              <label class="label" for="expDate">Date</label>
              <input class="input" id="expDate" type="date" required>
            </div>
          </div>
          <div>
            <label class="label" for="expCategory">Category</label>
            <select class="select" id="expCategory"></select>
          </div>
          <button class="btn btn-primary btn-full" type="submit">+ Add Expense</button>
        </form>
      </div>

      <!-- Category Breakdown Chart -->
      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">Spending by Category</h2>
            <p class="card-sub">Breakdown for the selected month</p>
          </div>
        </div>
        <div class="doughnut-layout">
          <div class="chart-box">
            <canvas id="donutChart" width="200" height="200" style="max-width:200px;max-height:200px;"></canvas>
          </div>
          <div class="legend-list" id="legendList"></div>
        </div>
      </div>
    </section>

    <!-- Expenses Table -->
    <section class="card table-card">
      <div class="table-toolbar">
        <div>
          <h2 class="card-title">Transactions</h2>
        </div>
        <div class="filter-group">
          <input class="input input-sm" id="searchInput" type="search" placeholder="Search..." style="width:150px;">
          <select class="select select-sm" id="filterCategory" style="width:140px;"></select>
        </div>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Date</th>
              <th>Description</th>
              <th>Category</th>
              <th class="text-right">Amount</th>
              <th class="text-right">Action</th>
            </tr>
          </thead>
          <tbody id="expenseTableBody"></tbody>
        </table>
      </div>
      <div class="empty-state hidden" id="emptyState">No expenses logged for this month yet.</div>
    </section>
  </main>

  <script>
    (function () {
      const STORAGE_KEY = 'offline_expense_calc_v1';
      const CATEGORIES = [
        { name: 'Housing & Rent', color: '#0d9488' },
        { name: 'Food & Groceries', color: '#4f46e5' },
        { name: 'Transport', color: '#d97706' },
        { name: 'Utilities & Bills', color: '#0284c7' },
        { name: 'Shopping', color: '#e11d48' },
        { name: 'Health', color: '#059669' },
        { name: 'Entertainment', color: '#9333ea' },
        { name: 'Other', color: '#64748b' }
      ];

      let state = loadState();
      let currentMonth = new Date().toISOString().slice(0, 7); // YYYY-MM

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (raw) return JSON.parse(raw);
        } catch (e) {}
        return { currency: '₹', months: {} };
      }

      function saveState() {
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) {}
      }

      function getMonthData(key) {
        if (!state.months[key]) {
          state.months[key] = { income: 0, budget: 0, items: [] };
        }
        return state.months[key];
      }

      function fmt(num) {
        return state.currency + Number(num || 0).toLocaleString(undefined, {
          minimumFractionDigits: 2,
          maximumFractionDigits: 2
        });
      }

      function monthLabelText(ym) {
        const [y, m] = ym.split('-').map(Number);
        return new Date(y, m - 1, 1).toLocaleDateString(undefined, { month: 'long', year: 'numeric' });
      }

      function shiftMonth(ym, delta) {
        const [y, m] = ym.split('-').map(Number);
        const d = new Date(y, m - 1 + delta, 1);
        return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0');
      }

      function getCatColor(name) {
        const found = CATEGORIES.find(c => c.name === name);
        return found ? found.color : '#64748b';
      }

      function escapeHtml(str) {
        return String(str).replace(/[&<>"']/g, m => ({
          '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
        }[m]));
      }

      // DOM refs
      const elMonthLabel = document.getElementById('monthLabel');
      const elIncome = document.getElementById('incomeInput');
      const elBudget = document.getElementById('budgetInput');
      const elCurrency = document.getElementById('currencySelect');
      const elAmountPrefix = document.getElementById('amountPrefix');
      const elExpDate = document.getElementById('expDate');
      const elExpCategory = document.getElementById('expCategory');
      const elFilterCategory = document.getElementById('filterCategory');
      const elSearch = document.getElementById('searchInput');
      const elTableBody = document.getElementById('expenseTableBody');
      const elEmpty = document.getElementById('emptyState');
      const elLegend = document.getElementById('legendList');
      const canvas = document.getElementById('donutChart');
      const ctx = canvas.getContext('2d');

      // Populate category dropdowns
      elExpCategory.innerHTML = CATEGORIES.map(c => `<option value="${c.name}">${c.name}</option>`).join('');
      elFilterCategory.innerHTML = `<option value="">All Categories</option>` +
        CATEGORIES.map(c => `<option value="${c.name}">${c.name}</option>`).join('');

      function defaultDateForMonth(ym) {
        const today = new Date().toISOString().slice(0, 10);
        return today.startsWith(ym) ? today : ym + '-01';
      }

      function drawDonut(totals, grandTotal) {
        const w = canvas.width, h = canvas.height;
        const cx = w / 2, cy = h / 2, r = 74, lineW = 26;
        ctx.clearRect(0, 0, w, h);

        if (grandTotal <= 0) {
          ctx.beginPath();
          ctx.arc(cx, cy, r, 0, Math.PI * 2);
          ctx.strokeStyle = '#e2e8f0';
          ctx.lineWidth = lineW;
          ctx.stroke();
          ctx.fillStyle = '#64748b';
          ctx.font = '600 13px sans-serif';
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.fillText('No data', cx, cy);
          return;
        }

        let start = -Math.PI / 2;
        totals.forEach(entry => {
          const slice = (entry.value / grandTotal) * Math.PI * 2;
          ctx.beginPath();
          ctx.arc(cx, cy, r, start, start + slice);
          ctx.strokeStyle = entry.color;
          ctx.lineWidth = lineW;
          ctx.stroke();
          start += slice;
        });

        ctx.fillStyle = '#0f172a';
        ctx.font = '700 15px sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(fmt(grandTotal), cx, cy);
      }

      function render() {
        const md = getMonthData(currentMonth);
        elMonthLabel.textContent = monthLabelText(currentMonth);
        elIncome.value = md.income || '';
        elBudget.value = md.budget || '';
        elCurrency.value = state.currency;
        elAmountPrefix.textContent = state.currency;

        const items = md.items || [];
        const totalSpent = items.reduce((s, x) => s + Number(x.amount), 0);
        const remaining = (Number(md.budget) || 0) - totalSpent;
        const net = (Number(md.income) || 0) - totalSpent;

        document.getElementById('kpiSpent').textContent = fmt(totalSpent);
        document.getElementById('kpiCount').textContent = `${items.length} expense${items.length === 1 ? '' : 's'} this month`;
        document.getElementById('kpiRemaining').textContent = fmt(remaining);
        document.getElementById('kpiRemaining').style.color = (md.budget > 0 && remaining < 0) ? 'var(--rose)' : 'var(--text)';

        const pct = md.budget > 0 ? Math.min(100, (totalSpent / md.budget) * 100) : 0;
        const bar = document.getElementById('budgetBar');
        bar.style.width = pct + '%';
        bar.style.background = (md.budget > 0 && totalSpent > md.budget) ? 'var(--rose)' : 'var(--primary)';

        document.getElementById('kpiNet').textContent = fmt(net);
        document.getElementById('kpiNet').style.color = (md.income > 0 && net < 0) ? 'var(--rose)' : 'var(--emerald)';
        document.getElementById('kpiSavingsRate').textContent = md.income > 0
          ? `${((net / md.income) * 100).toFixed(1)}% of income left`
          : 'Set income to track savings';

        // Category totals
        const map = {};
        items.forEach(it => {
          map[it.category] = (map[it.category] || 0) + Number(it.amount);
        });
        const sorted = Object.entries(map)
          .map(([name, value]) => ({ name, value, color: getCatColor(name) }))
          .sort((a, b) => b.value - a.value);

        document.getElementById('kpiTopCat').textContent = sorted[0] ? sorted[0].name : '—';
        document.getElementById('kpiTopCatAmt').textContent = sorted[0] ? fmt(sorted[0].value) : fmt(0);

        drawDonut(sorted, totalSpent);
        elLegend.innerHTML = sorted.length
          ? sorted.map(e => `
            <div class="legend-row">
              <div class="legend-left">
                <span class="dot" style="background:${e.color};"></span>
                <span>${escapeHtml(e.name)}</span>
              </div>
              <span class="tabular" style="font-weight:600;">${fmt(e.value)} (${((e.value / totalSpent) * 100).toFixed(0)}%)</span>
            </div>
          `).join('')
          : `<div class="callout">Add an expense to see your category breakdown.</div>`;

        // Filter table
        const q = elSearch.value.trim().toLowerCase();
        const catFilter = elFilterCategory.value;
        const filtered = items
          .filter(it => (!catFilter || it.category === catFilter) &&
            (!q || it.title.toLowerCase().includes(q) || it.category.toLowerCase().includes(q)))
          .sort((a, b) => b.date.localeCompare(a.date));

        elTableBody.innerHTML = filtered.map(it => `
          <tr>
            <td class="tabular">${escapeHtml(it.date)}</td>
            <td><strong>${escapeHtml(it.title)}</strong></td>
            <td><span class="badge badge-slate">${escapeHtml(it.category)}</span></td>
            <td class="text-right tabular"><strong>${fmt(it.amount)}</strong></td>
            <td class="text-right">
              <button class="btn btn-sm btn-danger-ghost" data-del="${escapeHtml(it.id)}" type="button">Delete</button>
            </td>
          </tr>
        `).join('');

        elEmpty.classList.toggle('hidden', filtered.length > 0);
      }

      // Events
      document.getElementById('prevMonthBtn').addEventListener('click', () => {
        currentMonth = shiftMonth(currentMonth, -1);
        elExpDate.value = defaultDateForMonth(currentMonth);
        render();
      });
      document.getElementById('nextMonthBtn').addEventListener('click', () => {
        currentMonth = shiftMonth(currentMonth, 1);
        elExpDate.value = defaultDateForMonth(currentMonth);
        render();
      });

      elIncome.addEventListener('input', () => {
        getMonthData(currentMonth).income = parseFloat(elIncome.value) || 0;
        saveState();
        render();
      });
      elBudget.addEventListener('input', () => {
        getMonthData(currentMonth).budget = parseFloat(elBudget.value) || 0;
        saveState();
        render();
      });
      elCurrency.addEventListener('change', () => {
        state.currency = elCurrency.value;
        saveState();
        render();
      });

      document.getElementById('expenseForm').addEventListener('submit', e => {
        e.preventDefault();
        const title = document.getElementById('expTitle').value.trim();
        const amount = parseFloat(document.getElementById('expAmount').value);
        const date = elExpDate.value || defaultDateForMonth(currentMonth);
        const category = elExpCategory.value;
        if (!title || !(amount > 0)) return;

        const targetMonth = date.slice(0, 7);
        getMonthData(targetMonth).items.push({
          id: Date.now().toString(36) + Math.random().toString(36).slice(2, 6),
          title, amount, date, category
        });
        saveState();
        currentMonth = targetMonth;
        e.target.reset();
        elExpDate.value = defaultDateForMonth(currentMonth);
        render();
      });

      elTableBody.addEventListener('click', e => {
        const id = e.target.getAttribute('data-del');
        if (!id) return;
        const md = getMonthData(currentMonth);
        md.items = md.items.filter(x => x.id !== id);
        saveState();
        render();
      });

      elSearch.addEventListener('input', render);
      elFilterCategory.addEventListener('change', render);

      document.getElementById('clearMonthBtn').addEventListener('click', () => {
        if (!confirm(`Clear all expenses for ${monthLabelText(currentMonth)}?`)) return;
        getMonthData(currentMonth).items = [];
        saveState();
        render();
      });

      document.getElementById('exportBtn').addEventListener('click', () => {
        const items = getMonthData(currentMonth).items;
        const rows = [['Date', 'Description', 'Category', 'Amount']];
        items.forEach(i => rows.push([i.date, `"${i.title.replace(/"/g, '""')}"`, i.category, i.amount]));
        const csv = rows.map(r => r.join(',')).join('\n');
        const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `expenses-${currentMonth}.csv`;
        a.click();
        URL.revokeObjectURL(url);
      });

      // Init
      elExpDate.value = defaultDateForMonth(currentMonth);
      render();
    })();
  </script>
</body>
</html>
