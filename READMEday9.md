# Day9
Build &amp; Enhance an AI Nutrition Analytics App
Design plan for NutriScope:
Prompt 1 and generate the MVP version of NutriScope:
Build MVP

Build a complete single-file HTML application called NutriScope.

Requirements:

Profile Inputs:
Age, gender, Height, Weight, Activity Level, Dietary Preference (Vegetarian, Non-Vegetarian, Eggetarian).

Food Logging:
Add Food, Quantity, Unit, Editable Table, Remove Entry.

Food Database:
Include 20 common foods only:
Rice, Roti, Dal, Paneer, Curd, Chana, Rajma, Banana, Apple, Milk, Oats, Bread, Egg, Chicken, Fish, Potato, Poha, Idli, Dosa, Spinach.

Track:
Calories, Protein, Carbs, Fat, Fiber, Iron, Calcium, Vitamin C, Vitamin D, Vitamin B12.

Calculations:
Energy, Macro Targets, Micronutrient Targets, Percentage Completion.

Dashboard:
Energy Progress, Macro Chart, Top Deficiencies, Top Excesses, Nutrient Table.

Recommendations:
Food additions, food swaps, portion adjustments based on dietary preference.

[nutri-scope.html](https://github.com/user-attachments/files/28791016/nutri-scope.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NutriScope — Nutrition Tracker</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<style>
  :root {
    --bg: #0d0f14;
    --bg2: #151821;
    --bg3: #1c2030;
    --bg4: #232739;
    --border: rgba(255,255,255,0.08);
    --border2: rgba(255,255,255,0.14);
    --text: #f0f2f8;
    --text2: #9099b5;
    --text3: #5d6785;
    --accent: #7c6fef;
    --accent2: #5b52d4;
    --green: #3ecf8e;
    --amber: #f5a623;
    --red: #f45b5b;
    --blue: #4da3ff;
    --radius: 12px;
    --radius-sm: 8px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { background: var(--bg); color: var(--text); font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; font-size: 14px; line-height: 1.5; }
  body { min-height: 100vh; }

  /* Layout */
  .app { display: flex; min-height: 100vh; }
  .sidebar { width: 220px; background: var(--bg2); border-right: 1px solid var(--border); padding: 20px 0; flex-shrink: 0; display: flex; flex-direction: column; position: sticky; top: 0; height: 100vh; }
  .main { flex: 1; padding: 28px; overflow: auto; max-width: 1100px; }
  .logo { padding: 0 20px 24px; display: flex; align-items: center; gap: 10px; border-bottom: 1px solid var(--border); margin-bottom: 16px; }
  .logo-icon { width: 32px; height: 32px; background: var(--accent); border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 16px; flex-shrink: 0; }
  .logo-text { font-size: 16px; font-weight: 600; letter-spacing: -0.3px; }
  .logo-sub { font-size: 11px; color: var(--text3); }
  .nav-item { padding: 9px 20px; cursor: pointer; display: flex; align-items: center; gap: 10px; color: var(--text2); font-size: 13px; border-left: 2px solid transparent; transition: all 0.15s; }
  .nav-item:hover { background: var(--bg3); color: var(--text); }
  .nav-item.active { color: var(--accent); border-left-color: var(--accent); background: rgba(124,111,239,0.08); }
  .nav-icon { font-size: 16px; width: 18px; text-align: center; }

  /* Sections */
  .section { display: none; }
  .section.active { display: block; }
  .section-title { font-size: 20px; font-weight: 600; margin-bottom: 4px; }
  .section-sub { color: var(--text2); font-size: 13px; margin-bottom: 24px; }

  /* Cards */
  .card { background: var(--bg2); border: 1px solid var(--border); border-radius: var(--radius); padding: 20px; }
  .card-title { font-size: 13px; font-weight: 600; color: var(--text2); text-transform: uppercase; letter-spacing: 0.6px; margin-bottom: 16px; }
  .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
  .grid-4 { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; }

  /* Form elements */
  label { display: block; font-size: 12px; color: var(--text2); margin-bottom: 6px; font-weight: 500; }
  input, select { width: 100%; background: var(--bg3); border: 1px solid var(--border2); border-radius: var(--radius-sm); padding: 9px 12px; color: var(--text); font-size: 13px; outline: none; transition: border-color 0.15s; }
  input:focus, select:focus { border-color: var(--accent); }
  select option { background: var(--bg3); }
  .form-group { margin-bottom: 16px; }
  .btn { padding: 10px 20px; border-radius: var(--radius-sm); border: none; cursor: pointer; font-size: 13px; font-weight: 500; transition: all 0.15s; }
  .btn-primary { background: var(--accent); color: #fff; }
  .btn-primary:hover { background: var(--accent2); }
  .btn-secondary { background: var(--bg3); color: var(--text2); border: 1px solid var(--border2); }
  .btn-secondary:hover { background: var(--bg4); color: var(--text); }
  .btn-danger { background: rgba(244,91,91,0.12); color: var(--red); border: 1px solid rgba(244,91,91,0.2); }
  .btn-danger:hover { background: rgba(244,91,91,0.2); }
  .btn-sm { padding: 5px 12px; font-size: 12px; }

  /* Metric cards */
  .metric { background: var(--bg3); border-radius: var(--radius-sm); padding: 14px 16px; }
  .metric-label { font-size: 11px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 6px; }
  .metric-value { font-size: 24px; font-weight: 600; }
  .metric-sub { font-size: 11px; color: var(--text3); margin-top: 2px; }

  /* Progress bar */
  .progress-bar { height: 6px; background: var(--bg4); border-radius: 3px; overflow: hidden; }
  .progress-fill { height: 100%; border-radius: 3px; transition: width 0.4s ease; }

  /* Energy ring */
  .energy-ring-wrap { display: flex; align-items: center; gap: 24px; }
  .ring-canvas-wrap { position: relative; width: 140px; height: 140px; flex-shrink: 0; }
  .ring-center { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); text-align: center; }
  .ring-kcal { font-size: 22px; font-weight: 600; }
  .ring-label { font-size: 11px; color: var(--text3); }

  /* Table */
  .table-wrap { overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; }
  th { font-size: 11px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.5px; padding: 10px 12px; text-align: left; border-bottom: 1px solid var(--border); }
  td { padding: 10px 12px; border-bottom: 1px solid var(--border); font-size: 13px; vertical-align: middle; }
  tr:last-child td { border-bottom: none; }
  tr:hover td { background: var(--bg3); }

  /* Tags */
  .tag { display: inline-block; padding: 2px 10px; border-radius: 20px; font-size: 11px; font-weight: 500; }
  .tag-green { background: rgba(62,207,142,0.12); color: var(--green); }
  .tag-red { background: rgba(244,91,91,0.12); color: var(--red); }
  .tag-amber { background: rgba(245,166,35,0.12); color: var(--amber); }
  .tag-blue { background: rgba(77,163,255,0.12); color: var(--blue); }

  /* Recommendation card */
  .reco-item { display: flex; align-items: flex-start; gap: 12px; padding: 14px; background: var(--bg3); border-radius: var(--radius-sm); margin-bottom: 10px; }
  .reco-icon { width: 34px; height: 34px; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 16px; flex-shrink: 0; }
  .reco-body { flex: 1; }
  .reco-title { font-size: 13px; font-weight: 500; margin-bottom: 2px; }
  .reco-desc { font-size: 12px; color: var(--text2); }

  /* Mobile */
  @media (max-width: 768px) {
    .app { flex-direction: column; }
    .sidebar { width: 100%; height: auto; position: relative; padding: 12px 0; }
    .sidebar-nav { display: flex; overflow-x: auto; padding: 0 12px; gap: 4px; }
    .nav-item { padding: 8px 14px; border-left: none; border-bottom: 2px solid transparent; border-radius: var(--radius-sm); white-space: nowrap; }
    .nav-item.active { border-bottom-color: var(--accent); border-left-color: transparent; background: rgba(124,111,239,0.08); }
    .main { padding: 16px; }
    .grid-2, .grid-3, .grid-4 { grid-template-columns: 1fr 1fr; }
    .energy-ring-wrap { flex-direction: column; align-items: flex-start; }
  }
  @media (max-width: 480px) {
    .grid-2, .grid-3, .grid-4 { grid-template-columns: 1fr; }
  }

  /* Inline edit */
  .td-edit { background: var(--bg3); border: 1px solid var(--accent); border-radius: 4px; padding: 4px 8px; width: 70px; color: var(--text); font-size: 13px; }
  .food-select { background: var(--bg3); border: 1px solid var(--border2); border-radius: 4px; padding: 4px 8px; color: var(--text); font-size: 13px; }
  .divider { height: 1px; background: var(--border); margin: 20px 0; }
  .empty-state { text-align: center; padding: 40px; color: var(--text3); }
  .chip-row { display: flex; gap: 8px; flex-wrap: wrap; }
  .chip { padding: 5px 14px; border-radius: 20px; font-size: 12px; cursor: pointer; border: 1px solid var(--border2); color: var(--text2); transition: all 0.15s; }
  .chip.sel { background: rgba(124,111,239,0.18); color: var(--accent); border-color: var(--accent); }
  .macro-legend { display: flex; flex-wrap: wrap; gap: 14px; margin-top: 12px; }
  .legend-item { display: flex; align-items: center; gap: 6px; font-size: 12px; color: var(--text2); }
  .legend-dot { width: 10px; height: 10px; border-radius: 2px; }
  .bar-row { display: flex; align-items: center; gap: 10px; margin-bottom: 10px; }
  .bar-label { width: 90px; font-size: 12px; color: var(--text2); flex-shrink: 0; }
  .bar-wrap { flex: 1; height: 8px; background: var(--bg4); border-radius: 4px; overflow: hidden; }
  .bar-fill { height: 100%; border-radius: 4px; transition: width 0.4s; }
  .bar-val { width: 80px; font-size: 12px; text-align: right; color: var(--text2); }
  .alert-banner { background: rgba(124,111,239,0.1); border: 1px solid rgba(124,111,239,0.25); border-radius: var(--radius-sm); padding: 12px 16px; margin-bottom: 20px; font-size: 13px; color: var(--text2); }
  .stat-row { display: flex; justify-content: space-between; align-items: center; padding: 8px 0; border-bottom: 1px solid var(--border); font-size: 13px; }
  .stat-row:last-child { border-bottom: none; }
  .micro-pct { font-size: 11px; padding: 2px 8px; border-radius: 20px; font-weight: 500; }
</style>
</head>
<body>
<div class="app">
  <!-- Sidebar -->
  <aside class="sidebar">
    <div class="logo">
      <div class="logo-icon">🥗</div>
      <div>
        <div class="logo-text">NutriScope</div>
        <div class="logo-sub">Nutrition Tracker</div>
      </div>
    </div>
    <nav class="sidebar-nav" id="sidebarNav">
      <div class="nav-item active" data-section="dashboard" onclick="showSection('dashboard')">
        <span class="nav-icon">📊</span> Dashboard
      </div>
      <div class="nav-item" data-section="profile" onclick="showSection('profile')">
        <span class="nav-icon">👤</span> Profile
      </div>
      <div class="nav-item" data-section="log" onclick="showSection('log')">
        <span class="nav-icon">🍽️</span> Food Log
      </div>
      <div class="nav-item" data-section="nutrients" onclick="showSection('nutrients')">
        <span class="nav-icon">🔬</span> Nutrients
      </div>
      <div class="nav-item" data-section="reco" onclick="showSection('reco')">
        <span class="nav-icon">💡</span> Advice
      </div>
    </nav>
  </aside>

  <!-- Main -->
  <main class="main">

    <!-- DASHBOARD -->
    <section class="section active" id="section-dashboard">
      <div class="section-title">Dashboard</div>
      <div class="section-sub" id="dashGreet">Set up your profile to get personalised targets</div>

      <!-- Energy Row -->
      <div class="grid-2" style="margin-bottom:16px">
        <div class="card">
          <div class="card-title">Energy balance</div>
          <div class="energy-ring-wrap">
            <div class="ring-canvas-wrap">
              <canvas id="ringChart" width="140" height="140" role="img" aria-label="Calorie ring progress"></canvas>
              <div class="ring-center">
                <div class="ring-kcal" id="ringConsumed">0</div>
                <div class="ring-label">kcal</div>
              </div>
            </div>
            <div style="flex:1">
              <div class="metric" style="margin-bottom:10px">
                <div class="metric-label">Target</div>
                <div class="metric-value" id="metTarget">—</div>
                <div class="metric-sub">kcal / day</div>
              </div>
              <div class="metric">
                <div class="metric-label">Remaining</div>
                <div class="metric-value" id="metRemain" style="color:var(--green)">—</div>
                <div class="metric-sub">kcal left</div>
              </div>
            </div>
          </div>
        </div>

        <div class="card">
          <div class="card-title">Macronutrients</div>
          <div style="position:relative; height:160px;">
            <canvas id="macroChart" role="img" aria-label="Macro distribution pie chart"></canvas>
          </div>
          <div class="macro-legend">
            <div class="legend-item"><div class="legend-dot" style="background:#7c6fef"></div>Protein</div>
            <div class="legend-item"><div class="legend-dot" style="background:#4da3ff"></div>Carbs</div>
            <div class="legend-item"><div class="legend-dot" style="background:#f5a623"></div>Fat</div>
            <div class="legend-item"><div class="legend-dot" style="background:#3ecf8e"></div>Fiber</div>
          </div>
        </div>
      </div>

      <!-- Macro bars -->
      <div class="card" style="margin-bottom:16px">
        <div class="card-title">Macro progress</div>
        <div id="macroBars"></div>
      </div>

      <!-- Deficiencies / Excesses -->
      <div class="grid-2">
        <div class="card">
          <div class="card-title">⚠️ Top deficiencies</div>
          <div id="defList"><div class="empty-state">Log food to see insights</div></div>
        </div>
        <div class="card">
          <div class="card-title">🔺 Top excesses</div>
          <div id="excList"><div class="empty-state">Log food to see insights</div></div>
        </div>
      </div>
    </section>

    <!-- PROFILE -->
    <section class="section" id="section-profile">
      <div class="section-title">Profile</div>
      <div class="section-sub">Your details personalise calorie and nutrient targets</div>
      <div class="grid-2">
        <div class="card">
          <div class="card-title">Personal details</div>
          <div class="form-group">
            <label>Age (years)</label>
            <input type="number" id="pAge" placeholder="e.g. 28" min="5" max="100">
          </div>
          <div class="form-group">
            <label>Gender</label>
            <select id="pGender">
              <option value="">— select —</option>
              <option value="male">Male</option>
              <option value="female">Female</option>
            </select>
          </div>
          <div class="form-group">
            <label>Height (cm)</label>
            <input type="number" id="pHeight" placeholder="e.g. 170" min="100" max="250">
          </div>
          <div class="form-group">
            <label>Weight (kg)</label>
            <input type="number" id="pWeight" placeholder="e.g. 65" min="20" max="300">
          </div>
        </div>
        <div class="card">
          <div class="card-title">Lifestyle</div>
          <div class="form-group">
            <label>Activity level</label>
            <select id="pActivity">
              <option value="">— select —</option>
              <option value="1.2">Sedentary (desk job, no exercise)</option>
              <option value="1.375">Lightly active (1–3 days/week)</option>
              <option value="1.55">Moderately active (3–5 days/week)</option>
              <option value="1.725">Very active (6–7 days/week)</option>
              <option value="1.9">Extra active (athlete / physical job)</option>
            </select>
          </div>
          <div class="form-group">
            <label>Dietary preference</label>
            <div class="chip-row" id="dietChips">
              <div class="chip sel" data-val="veg" onclick="selectDiet(this)">🌱 Vegetarian</div>
              <div class="chip" data-val="egg" onclick="selectDiet(this)">🥚 Eggetarian</div>
              <div class="chip" data-val="non" onclick="selectDiet(this)">🍗 Non-Veg</div>
            </div>
          </div>
          <div class="divider"></div>
          <button class="btn btn-primary" style="width:100%" onclick="saveProfile()">Save profile</button>
          <div id="profileSaved" style="display:none; color:var(--green); font-size:12px; margin-top:10px; text-align:center">✓ Profile saved — targets updated</div>
        </div>
      </div>

      <!-- Targets Preview -->
      <div class="card" style="margin-top:16px">
        <div class="card-title">Computed targets</div>
        <div class="grid-4">
          <div class="metric"><div class="metric-label">TDEE</div><div class="metric-value" id="tTDEE" style="color:var(--accent)">—</div><div class="metric-sub">kcal</div></div>
          <div class="metric"><div class="metric-label">Protein</div><div class="metric-value" id="tProt">—</div><div class="metric-sub">g</div></div>
          <div class="metric"><div class="metric-label">Carbs</div><div class="metric-value" id="tCarbs">—</div><div class="metric-sub">g</div></div>
          <div class="metric"><div class="metric-label">Fat</div><div class="metric-value" id="tFat">—</div><div class="metric-sub">g</div></div>
        </div>
      </div>
    </section>

    <!-- FOOD LOG -->
    <section class="section" id="section-log">
      <div class="section-title">Food log</div>
      <div class="section-sub">Track what you've eaten today</div>

      <div class="card" style="margin-bottom:16px">
        <div class="card-title">Add food entry</div>
        <div class="grid-3" style="align-items:flex-end; gap:12px">
          <div>
            <label>Food item</label>
            <select id="addFood">
              <option value="">— choose food —</option>
            </select>
          </div>
          <div>
            <label>Quantity</label>
            <input type="number" id="addQty" placeholder="e.g. 150" min="1" max="2000">
          </div>
          <div>
            <label>Unit</label>
            <select id="addUnit">
              <option value="g">grams (g)</option>
              <option value="ml">millilitres (ml)</option>
              <option value="piece">piece</option>
              <option value="cup">cup (~240g)</option>
              <option value="tbsp">tbsp (~15g)</option>
            </select>
          </div>
        </div>
        <div style="margin-top:12px; display:flex; gap:10px">
          <button class="btn btn-primary" onclick="addFoodEntry()">+ Add to log</button>
          <div id="addError" style="color:var(--red);font-size:12px;align-self:center"></div>
        </div>
      </div>

      <div class="card">
        <div class="card-title">Today's entries</div>
        <div id="logTable">
          <div class="empty-state">No food logged yet — add entries above</div>
        </div>
        <div id="logSummary" style="margin-top:16px; display:none">
          <div class="divider" style="margin:0 0 14px"></div>
          <div class="grid-4" id="logTotals"></div>
        </div>
      </div>
    </section>

    <!-- NUTRIENTS -->
    <section class="section" id="section-nutrients">
      <div class="section-title">Nutrient breakdown</div>
      <div class="section-sub">Detailed view of all tracked nutrients vs targets</div>
      <div class="card">
        <div class="table-wrap">
          <table id="nutriTable">
            <thead>
              <tr>
                <th>Nutrient</th>
                <th>Consumed</th>
                <th>Target</th>
                <th>% of target</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody id="nutriBody">
              <tr><td colspan="5" class="empty-state">Log food to see nutrient data</td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- RECOMMENDATIONS -->
    <section class="section" id="section-reco">
      <div class="section-title">Personalised advice</div>
      <div class="section-sub">Based on your log and profile</div>
      <div id="recoContent">
        <div class="empty-state" style="padding:60px">Log food and save your profile to see recommendations</div>
      </div>
    </section>

  </main>
</div>

<script>
// ===== FOOD DATABASE =====
const FOODS = {
  "Rice":     { cal:130, prot:2.7, carb:28.0, fat:0.3, fiber:0.4, iron:0.8, calcium:10,  vitC:0,  vitD:0,   vitB12:0   },
  "Roti":     { cal:105, prot:3.1, carb:20.0, fat:1.5, fiber:2.7, iron:1.7, calcium:30,  vitC:0,  vitD:0,   vitB12:0   },
  "Dal":      { cal:116, prot:9.0, carb:20.0, fat:0.4, fiber:8.0, iron:3.3, calcium:74,  vitC:2,  vitD:0,   vitB12:0   },
  "Paneer":   { cal:265, prot:18.3,carb:1.2,  fat:20.8,fiber:0,   iron:0.5, calcium:480, vitC:0,  vitD:0,   vitB12:0.8 },
  "Curd":     { cal:61,  prot:3.5, carb:4.7,  fat:3.3, fiber:0,   iron:0.1, calcium:120, vitC:0,  vitD:0,   vitB12:0.3 },
  "Chana":    { cal:164, prot:8.9, carb:27.4, fat:2.6, fiber:7.6, iron:2.9, calcium:49,  vitC:1.3,vitD:0,   vitB12:0   },
  "Rajma":    { cal:127, prot:8.7, carb:22.8, fat:0.5, fiber:6.4, iron:2.6, calcium:29,  vitC:1,  vitD:0,   vitB12:0   },
  "Banana":   { cal:89,  prot:1.1, carb:23.0, fat:0.3, fiber:2.6, iron:0.3, calcium:5,   vitC:8.7,vitD:0,   vitB12:0   },
  "Apple":    { cal:52,  prot:0.3, carb:14.0, fat:0.2, fiber:2.4, iron:0.1, calcium:6,   vitC:4.6,vitD:0,   vitB12:0   },
  "Milk":     { cal:61,  prot:3.2, carb:4.8,  fat:3.3, fiber:0,   iron:0.1, calcium:120, vitC:0,  vitD:1.2, vitB12:0.4 },
  "Oats":     { cal:389, prot:16.9,carb:66.3, fat:6.9, fiber:10.6,iron:4.7, calcium:54,  vitC:0,  vitD:0,   vitB12:0   },
  "Bread":    { cal:265, prot:9.0, carb:49.0, fat:3.2, fiber:2.7, iron:3.6, calcium:260, vitC:0,  vitD:0,   vitB12:0   },
  "Egg":      { cal:155, prot:13.0,carb:1.1,  fat:11.0,fiber:0,   iron:1.8, calcium:56,  vitC:0,  vitD:2.0, vitB12:1.1 },
  "Chicken":  { cal:165, prot:31.0,carb:0,    fat:3.6, fiber:0,   iron:1.0, calcium:15,  vitC:0,  vitD:0.1, vitB12:0.3 },
  "Fish":     { cal:144, prot:20.0,carb:0,    fat:6.3, fiber:0,   iron:0.9, calcium:29,  vitC:0,  vitD:4.5, vitB12:3.0 },
  "Potato":   { cal:77,  prot:2.0, carb:17.0, fat:0.1, fiber:2.2, iron:0.8, calcium:12,  vitC:19.7,vitD:0,  vitB12:0   },
  "Poha":     { cal:110, prot:2.5, carb:23.0, fat:0.5, fiber:1.0, iron:2.7, calcium:7,   vitC:0,  vitD:0,   vitB12:0   },
  "Idli":     { cal:58,  prot:1.9, carb:12.0, fat:0.1, fiber:0.5, iron:0.3, calcium:18,  vitC:0,  vitD:0,   vitB12:0   },
  "Dosa":     { cal:168, prot:3.8, carb:33.0, fat:2.5, fiber:1.1, iron:0.7, calcium:22,  vitC:0,  vitD:0,   vitB12:0   },
  "Spinach":  { cal:23,  prot:2.9, carb:3.6,  fat:0.4, fiber:2.2, iron:2.7, calcium:99,  vitC:28.1,vitD:0,  vitB12:0   }
};

// Per-100g values. Unit multipliers
const UNIT_MULT = { g:1, ml:1, piece:100, cup:240, tbsp:15 };

// Profile state
let profile = { age:25, gender:'male', height:170, weight:65, activity:1.55, diet:'veg' };
let targets = {};
let foodLog = [];
let ringChart, macroChart;

// ===== PROFILE & TARGETS =====
function calcTargets() {
  const p = profile;
  if (!p.age || !p.gender || !p.height || !p.weight || !p.activity) return;
  // Mifflin-St Jeor BMR
  let bmr = p.gender === 'male'
    ? 10*p.weight + 6.25*p.height - 5*p.age + 5
    : 10*p.weight + 6.25*p.height - 5*p.age - 161;
  const tdee = Math.round(bmr * p.activity);
  const protG = Math.round(p.weight * 1.6);
  const fatG  = Math.round((tdee * 0.25) / 9);
  const carbG = Math.round((tdee - protG*4 - fatG*9) / 4);
  targets = {
    calories: tdee,
    protein:  protG,
    carbs:    carbG,
    fat:      fatG,
    fiber:    p.gender === 'male' ? 38 : 25,
    iron:     p.gender === 'male' ? 8  : 18,
    calcium:  1000,
    vitC:     65,
    vitD:     15,
    vitB12:   2.4
  };
  return targets;
}

function saveProfile() {
  profile.age      = +document.getElementById('pAge').value || 25;
  profile.gender   = document.getElementById('pGender').value || 'male';
  profile.height   = +document.getElementById('pHeight').value || 170;
  profile.weight   = +document.getElementById('pWeight').value || 65;
  profile.activity = +document.getElementById('pActivity').value || 1.55;
  const sel = document.querySelector('#dietChips .chip.sel');
  profile.diet = sel ? sel.dataset.val : 'veg';
  calcTargets();
  document.getElementById('tTDEE').textContent  = targets.calories || '—';
  document.getElementById('tProt').textContent  = targets.protein  || '—';
  document.getElementById('tCarbs').textContent = targets.carbs    || '—';
  document.getElementById('tFat').textContent   = targets.fat      || '—';
  document.getElementById('profileSaved').style.display = 'block';
  setTimeout(()=>document.getElementById('profileSaved').style.display='none', 2500);
  updateDashboard();
}

function selectDiet(el) {
  document.querySelectorAll('#dietChips .chip').forEach(c => c.classList.remove('sel'));
  el.classList.add('sel');
  profile.diet = el.dataset.val;
}

// ===== FOOD LOG =====
function populateFoodSelect() {
  const sel = document.getElementById('addFood');
  Object.keys(FOODS).forEach(name => {
    const opt = document.createElement('option');
    opt.value = name; opt.textContent = name;
    sel.appendChild(opt);
  });
}

function addFoodEntry() {
  const food = document.getElementById('addFood').value;
  const qty  = +document.getElementById('addQty').value;
  const unit = document.getElementById('addUnit').value;
  const err  = document.getElementById('addError');
  if (!food) { err.textContent = 'Select a food item'; return; }
  if (!qty || qty <= 0) { err.textContent = 'Enter a valid quantity'; return; }
  err.textContent = '';
  const grams = qty * UNIT_MULT[unit];
  foodLog.push({ id: Date.now(), food, qty, unit, grams });
  renderLogTable();
  updateDashboard();
  document.getElementById('addFood').value = '';
  document.getElementById('addQty').value  = '';
}

function removeEntry(id) {
  foodLog = foodLog.filter(e => e.id !== id);
  renderLogTable();
  updateDashboard();
}

function updateEntryQty(id, newQty, unit) {
  const entry = foodLog.find(e => e.id === id);
  if (entry) {
    entry.qty   = +newQty || entry.qty;
    entry.grams = entry.qty * UNIT_MULT[unit];
    updateDashboard();
  }
}

function renderLogTable() {
  const wrap = document.getElementById('logTable');
  if (foodLog.length === 0) {
    wrap.innerHTML = '<div class="empty-state">No food logged yet — add entries above</div>';
    document.getElementById('logSummary').style.display = 'none';
    return;
  }
  let html = '<div class="table-wrap"><table><thead><tr><th>Food</th><th>Qty</th><th>Unit</th><th>Calories</th><th>Protein</th><th>Carbs</th><th>Fat</th><th></th></tr></thead><tbody>';
  foodLog.forEach(e => {
    const f = FOODS[e.food];
    const m = e.grams / 100;
    html += `<tr>
      <td>${e.food}</td>
      <td><input class="td-edit" type="number" value="${e.qty}" min="1" onchange="updateEntryQty(${e.id}, this.value, '${e.unit}'); renderLogTable(); updateDashboard();"></td>
      <td>${e.unit}</td>
      <td>${Math.round(f.cal * m)} kcal</td>
      <td>${(f.prot * m).toFixed(1)}g</td>
      <td>${(f.carb * m).toFixed(1)}g</td>
      <td>${(f.fat  * m).toFixed(1)}g</td>
      <td><button class="btn btn-danger btn-sm" onclick="removeEntry(${e.id})">✕</button></td>
    </tr>`;
  });
  html += '</tbody></table></div>';
  wrap.innerHTML = html;

  // Totals row
  const totals = getTotals();
  document.getElementById('logSummary').style.display = 'block';
  document.getElementById('logTotals').innerHTML = `
    <div class="metric"><div class="metric-label">Calories</div><div class="metric-value">${Math.round(totals.calories)}</div><div class="metric-sub">kcal</div></div>
    <div class="metric"><div class="metric-label">Protein</div><div class="metric-value">${totals.protein.toFixed(1)}</div><div class="metric-sub">g</div></div>
    <div class="metric"><div class="metric-label">Carbs</div><div class="metric-value">${totals.carbs.toFixed(1)}</div><div class="metric-sub">g</div></div>
    <div class="metric"><div class="metric-label">Fat</div><div class="metric-value">${totals.fat.toFixed(1)}</div><div class="metric-sub">g</div></div>
  `;
}

function getTotals() {
  const t = { calories:0, protein:0, carbs:0, fat:0, fiber:0, iron:0, calcium:0, vitC:0, vitD:0, vitB12:0 };
  foodLog.forEach(e => {
    const f = FOODS[e.food]; const m = e.grams / 100;
    t.calories += f.cal    * m;
    t.protein  += f.prot   * m;
    t.carbs    += f.carb   * m;
    t.fat      += f.fat    * m;
    t.fiber    += f.fiber  * m;
    t.iron     += f.iron   * m;
    t.calcium  += f.calcium* m;
    t.vitC     += f.vitC   * m;
    t.vitD     += f.vitD   * m;
    t.vitB12   += f.vitB12 * m;
  });
  return t;
}

// ===== DASHBOARD =====
function updateDashboard() {
  const totals = getTotals();
  const tgt = Object.keys(targets).length ? targets : { calories:2000, protein:60, carbs:250, fat:65, fiber:30, iron:15, calcium:1000, vitC:65, vitD:15, vitB12:2.4 };

  // Energy ring
  const consumed = Math.round(totals.calories);
  const tgtCal   = tgt.calories;
  const pct      = Math.min(consumed / tgtCal, 1);
  const remain   = tgtCal - consumed;

  document.getElementById('ringConsumed').textContent = consumed;
  document.getElementById('metTarget').textContent    = tgtCal;
  document.getElementById('metRemain').textContent    = remain > 0 ? remain : 0;
  document.getElementById('metRemain').style.color    = remain < 0 ? 'var(--red)' : 'var(--green)';

  if (Object.keys(targets).length) {
    document.getElementById('dashGreet').textContent = `Hi! Your daily target is ${tgtCal} kcal. Keep it up! 💪`;
  }

  // Ring chart
  if (ringChart) ringChart.destroy();
  ringChart = new Chart(document.getElementById('ringChart'), {
    type: 'doughnut',
    data: {
      datasets: [{ data: [consumed, Math.max(0, tgtCal - consumed)],
        backgroundColor: ['#7c6fef', '#1c2030'], borderWidth: 0, cutout: '78%' }]
    },
    options: { responsive: false, plugins: { legend: { display: false }, tooltip: { enabled: false } } }
  });

  // Macro donut
  const macroData = [totals.protein, totals.carbs, totals.fat, totals.fiber];
  if (macroChart) macroChart.destroy();
  macroChart = new Chart(document.getElementById('macroChart'), {
    type: 'doughnut',
    data: {
      labels: ['Protein','Carbs','Fat','Fiber'],
      datasets: [{ data: macroData.map(v => Math.max(v, 0.01)),
        backgroundColor: ['#7c6fef','#4da3ff','#f5a623','#3ecf8e'],
        borderWidth: 0, cutout: '65%' }]
    },
    options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false }, tooltip: { callbacks: { label: ctx => ` ${ctx.label}: ${ctx.parsed.toFixed(1)}g` } } } }
  });

  // Macro bars
  const macros = [
    { label:'Protein', val:totals.protein,  tgt:tgt.protein,  color:'#7c6fef', unit:'g' },
    { label:'Carbs',   val:totals.carbs,    tgt:tgt.carbs,    color:'#4da3ff', unit:'g' },
    { label:'Fat',     val:totals.fat,      tgt:tgt.fat,      color:'#f5a623', unit:'g' },
    { label:'Fiber',   val:totals.fiber,    tgt:tgt.fiber,    color:'#3ecf8e', unit:'g' },
  ];
  document.getElementById('macroBars').innerHTML = macros.map(m => {
    const p = Math.min((m.val / m.tgt) * 100, 100);
    return `<div class="bar-row">
      <div class="bar-label">${m.label}</div>
      <div class="bar-wrap"><div class="bar-fill" style="width:${p}%; background:${m.color}"></div></div>
      <div class="bar-val">${m.val.toFixed(1)}/${m.tgt}${m.unit}</div>
    </div>`;
  }).join('');

  // Deficiencies / Excesses
  const nutrients = [
    { name:'Calories', val:totals.calories, tgt:tgt.calories, unit:'kcal' },
    { name:'Protein',  val:totals.protein,  tgt:tgt.protein,  unit:'g' },
    { name:'Iron',     val:totals.iron,     tgt:tgt.iron,     unit:'mg' },
    { name:'Calcium',  val:totals.calcium,  tgt:tgt.calcium,  unit:'mg' },
    { name:'Vitamin C',val:totals.vitC,     tgt:tgt.vitC,     unit:'mg' },
    { name:'Vitamin D',val:totals.vitD,     tgt:tgt.vitD,     unit:'μg' },
    { name:'Vitamin B12',val:totals.vitB12, tgt:tgt.vitB12,   unit:'μg' },
    { name:'Fiber',    val:totals.fiber,    tgt:tgt.fiber,    unit:'g' },
  ];

  const defs = nutrients.filter(n => n.val < n.tgt * 0.7).sort((a,b)=>(a.val/a.tgt)-(b.val/b.tgt)).slice(0,4);
  const excs = nutrients.filter(n => n.val > n.tgt * 1.15).sort((a,b)=>(b.val/b.tgt)-(a.val/a.tgt)).slice(0,4);

  document.getElementById('defList').innerHTML = defs.length === 0
    ? '<div class="empty-state">No significant deficiencies 🎉</div>'
    : defs.map(n => `
      <div class="stat-row">
        <span>${n.name}</span>
        <span><span class="tag tag-red">${Math.round(n.val)} / ${Math.round(n.tgt)} ${n.unit}</span></span>
      </div>`).join('');

  document.getElementById('excList').innerHTML = excs.length === 0
    ? '<div class="empty-state">No significant excesses ✅</div>'
    : excs.map(n => `
      <div class="stat-row">
        <span>${n.name}</span>
        <span><span class="tag tag-amber">${Math.round(n.val)} / ${Math.round(n.tgt)} ${n.unit}</span></span>
      </div>`).join('');

  // Nutrients table
  const allNutrients = [
    { name:'Calories',    val:totals.calories, tgt:tgt.calories, unit:'kcal' },
    { name:'Protein',     val:totals.protein,  tgt:tgt.protein,  unit:'g' },
    { name:'Carbohydrates',val:totals.carbs,   tgt:tgt.carbs,    unit:'g' },
    { name:'Fat',         val:totals.fat,      tgt:tgt.fat,      unit:'g' },
    { name:'Fiber',       val:totals.fiber,    tgt:tgt.fiber,    unit:'g' },
    { name:'Iron',        val:totals.iron,     tgt:tgt.iron,     unit:'mg' },
    { name:'Calcium',     val:totals.calcium,  tgt:tgt.calcium,  unit:'mg' },
    { name:'Vitamin C',   val:totals.vitC,     tgt:tgt.vitC,     unit:'mg' },
    { name:'Vitamin D',   val:totals.vitD,     tgt:tgt.vitD,     unit:'μg' },
    { name:'Vitamin B12', val:totals.vitB12,   tgt:tgt.vitB12,   unit:'μg' },
  ];

  document.getElementById('nutriBody').innerHTML = allNutrients.map(n => {
    const pct = Math.round((n.val / n.tgt) * 100);
    let status, cls;
    if (pct < 50)       { status = 'Low';  cls = 'tag-red'; }
    else if (pct < 80)  { status = 'Fair'; cls = 'tag-amber'; }
    else if (pct <= 115){ status = 'Good'; cls = 'tag-green'; }
    else                { status = 'High'; cls = 'tag-amber'; }
    return `<tr>
      <td>${n.name}</td>
      <td>${n.val.toFixed(1)} ${n.unit}</td>
      <td>${n.tgt} ${n.unit}</td>
      <td>
        <div style="display:flex;align-items:center;gap:8px">
          <div class="progress-bar" style="width:80px">
            <div class="progress-fill" style="width:${Math.min(pct,100)}%;background:${pct<80?'var(--amber)':pct<=115?'var(--green)':'var(--red)'}"></div>
          </div>
          <span style="font-size:12px">${pct}%</span>
        </div>
      </td>
      <td><span class="tag ${cls}">${status}</span></td>
    </tr>`;
  }).join('');

  updateRecommendations(totals, tgt);
}

// ===== RECOMMENDATIONS =====
function updateRecommendations(totals, tgt) {
  const diet = profile.diet || 'veg';
  const recs = [];

  // Protein deficiency
  if (totals.protein < tgt.protein * 0.8) {
    const options = diet === 'veg' ? 'Dal, Paneer, Curd, Chana, Rajma'
      : diet === 'egg' ? 'Eggs, Dal, Paneer, Curd'
      : 'Chicken, Fish, Eggs, Dal';
    recs.push({ icon:'💪', color:'rgba(124,111,239,0.18)', title:'Boost your protein intake', desc:`You're at ${totals.protein.toFixed(1)}g of ${tgt.protein}g target. Try adding: ${options}.` });
  }

  // Iron low
  if (totals.iron < tgt.iron * 0.7) {
    const opt = diet === 'non' ? 'Spinach, Poha, Chicken, or Rajma' : 'Spinach, Poha, Chana, or Rajma';
    recs.push({ icon:'🩸', color:'rgba(244,91,91,0.12)', title:'Iron levels are low', desc:`Try adding ${opt} to your meals. Pair with Vitamin C foods (Apple, Potato) to improve absorption.` });
  }

  // Calcium
  if (totals.calcium < tgt.calcium * 0.7) {
    recs.push({ icon:'🦴', color:'rgba(77,163,255,0.12)', title:'Calcium needs attention', desc:`Add Milk, Curd, or Paneer to reach your ${tgt.calcium}mg calcium target. Current: ${totals.calcium.toFixed(0)}mg.` });
  }

  // Vitamin D
  if (totals.vitD < tgt.vitD * 0.5) {
    const opt = diet === 'veg' ? 'Milk (fortified)' : 'Fish, Eggs, and Milk';
    recs.push({ icon:'☀️', color:'rgba(245,166,35,0.12)', title:'Vitamin D is very low', desc:`Consider ${opt}. Sun exposure also helps — 15 mins of morning sun supports synthesis.` });
  }

  // B12 (veg specific)
  if (diet === 'veg' && totals.vitB12 < tgt.vitB12 * 0.6) {
    recs.push({ icon:'🌿', color:'rgba(62,207,142,0.12)', title:'B12 — vegetarian concern', desc:`Vegetarians often miss B12. Include Milk, Curd, Paneer daily. A supplement may be worth considering — consult your doctor.` });
  }

  // Fibre
  if (totals.fiber < tgt.fiber * 0.7) {
    recs.push({ icon:'🌾', color:'rgba(77,163,255,0.12)', title:'Add more fibre', desc:`Include Oats, Rajma, Chana, or Spinach. Fibre aids digestion and keeps you full longer.` });
  }

  // Overeating calories
  if (totals.calories > tgt.calories * 1.2) {
    recs.push({ icon:'⚖️', color:'rgba(245,166,35,0.12)', title:'Calorie intake above target', desc:`You've consumed ${Math.round(totals.calories - tgt.calories)} kcal over target. Consider portion reduction in Rice, Bread, or Dosa for your next meal.` });
  }

  // High fat swap
  if (totals.fat > tgt.fat * 1.2 && diet !== 'non') {
    recs.push({ icon:'🔄', color:'rgba(124,111,239,0.18)', title:'Swap: reduce saturated fat', desc:`Consider replacing Paneer (high fat) with Curd or Dal for similar protein with less fat.` });
  }

  // Positive if all good
  if (recs.length === 0) {
    if (foodLog.length === 0) {
      document.getElementById('recoContent').innerHTML = '<div class="empty-state" style="padding:60px">Log food and save your profile to see recommendations</div>';
      return;
    }
    recs.push({ icon:'🎉', color:'rgba(62,207,142,0.12)', title:'Great job! Nutrition looks balanced', desc:'Your current log shows good balance across macros and key micronutrients. Keep it up!' });
  }

  document.getElementById('recoContent').innerHTML = recs.map(r => `
    <div class="reco-item">
      <div class="reco-icon" style="background:${r.color}">${r.icon}</div>
      <div class="reco-body">
        <div class="reco-title">${r.title}</div>
        <div class="reco-desc">${r.desc}</div>
      </div>
    </div>`).join('');
}

// ===== NAV =====
function showSection(id) {
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  document.getElementById('section-'+id).classList.add('active');
  document.querySelector(`[data-section="${id}"]`).classList.add('active');
  if (id === 'dashboard') updateDashboard();
}

// ===== INIT =====
populateFoodSelect();
calcTargets();
updateDashboard();
</script>
</body>
</html>

https://claude.ai/public/artifacts/a87ed1e8-399f-48dc-a854-b91cc7fec6c9
