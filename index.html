<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#0a0a0a">
<title>SUKUNA HABITS</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  body {
    background: #0a0a0a;
    color: #d4cfc6;
    font-family: 'Courier New', monospace;
    min-height: 100vh;
    padding: 16px 14px 100px;
    overflow-x: hidden;
  }
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    pointer-events: none;
    background: radial-gradient(circle at 50% 0%, rgba(139,0,0,0.12), transparent 60%);
    z-index: 0;
  }
  .wrap { position: relative; z-index: 1; max-width: 600px; margin: 0 auto; }

  /* ==== SUKUNA ==== */
  .sukuna {
    display: flex;
    gap: 12px;
    align-items: flex-start;
    margin-bottom: 20px;
    padding: 14px;
    background: linear-gradient(135deg, rgba(139,0,0,0.16), rgba(10,10,10,0.9));
    border: 1px solid rgba(139,0,0,0.35);
    border-radius: 4px;
    position: relative;
    overflow: hidden;
  }
  .sukuna::after {
    content: 'ROYAL';
    position: absolute;
    right: -14px;
    bottom: -10px;
    font-size: 52px;
    font-weight: 900;
    color: rgba(139,0,0,0.10);
    letter-spacing: -2px;
    pointer-events: none;
    font-family: Impact, 'Arial Black', sans-serif;
  }
  .sukuna-face {
    width: 46px;
    height: 46px;
    min-width: 46px;
    border-radius: 2px;
    background: #141010;
    border: 1px solid rgba(139,0,0,0.5);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 26px;
    font-weight: 900;
    color: #8b0000;
    text-shadow: 0 0 12px rgba(139,0,0,0.7);
    font-family: Impact, 'Arial Black', sans-serif;
  }
  .sukuna-text {
    font-size: 14px;
    line-height: 1.5;
    color: #e8e2d8;
    position: relative;
    z-index: 1;
    padding-top: 2px;
  }
  .sukuna-text b { color: #c0392b; }

  /* ==== HEADER ==== */
  h1 {
    font-family: Impact, 'Arial Black', sans-serif;
    font-size: 26px;
    letter-spacing: 2px;
    color: #c0392b;
    text-transform: uppercase;
    margin-bottom: 18px;
    text-shadow: 0 0 20px rgba(139,0,0,0.4);
  }
  h1 span { color: #5a5a5a; font-size: 12px; letter-spacing: 1px; display: block; margin-top: 4px; font-family: 'Courier New', monospace; text-transform: none; }

  /* ==== CALENDAR ==== */
  .cal-nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
  }
  .cal-nav button {
    background: #141010;
    border: 1px solid rgba(139,0,0,0.4);
    color: #c0392b;
    padding: 6px 12px;
    border-radius: 2px;
    font-size: 14px;
    cursor: pointer;
    font-family: inherit;
  }
  .cal-title { font-size: 13px; color: #8a8378; text-transform: uppercase; letter-spacing: 1px; }
  .week-days {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 4px;
    margin-bottom: 6px;
  }
  .week-days div {
    text-align: center;
    font-size: 10px;
    color: #5f5a52;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    padding-bottom: 4px;
  }
  .week-days div.today-col { color: #c0392b; font-weight: bold; }
  .week-grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 4px;
    margin-bottom: 22px;
  }
  .day-cell {
    aspect-ratio: 1;
    background: #111;
    border: 1px solid #222;
    border-radius: 2px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-size: 11px;
    color: #6a635a;
    cursor: pointer;
    transition: all 0.15s;
    position: relative;
    overflow: hidden;
  }
  .day-cell .num { font-size: 13px; font-weight: bold; }
  .day-cell .dow { font-size: 8px; color: #4a453f; text-transform: uppercase; }
  .day-cell.today { border-color: #c0392b; color: #e8e2d8; }
  .day-cell.today .dow { color: #c0392b; }
  .day-cell.disabled { opacity: 0.25; cursor: not-allowed; }
  .day-cell.has-habits::after {
    content: '●';
    position: absolute;
    bottom: 2px;
    font-size: 6px;
    color: #8b0000;
  }
  .day-cell.selected { background: #1a1010; border-color: #8b0000; }
  .day-cell.past-open { border-color: #4a3a1a; }

  /* ==== DAY PANEL ==== */
  .day-panel {
    border: 1px solid #222;
    background: #0d0d0d;
    border-radius: 4px;
    padding: 14px;
    margin-bottom: 22px;
  }
  .day-panel-title {
    font-family: Impact, 'Arial Black', sans-serif;
    font-size: 16px;
    color: #c0392b;
    letter-spacing: 1px;
    margin-bottom: 12px;
    text-transform: uppercase;
  }
  .day-panel-title small { color: #6a635a; font-family: 'Courier New', monospace; font-size: 11px; letter-spacing: 0; }
  .h-row {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 9px 0;
    border-bottom: 1px solid #1a1a1a;
  }
  .h-row:last-child { border-bottom: none; }
  .h-check {
    width: 26px; height: 26px; min-width: 26px;
    border: 1px solid #444;
    border-radius: 2px;
    background: #111;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 15px;
    color: transparent;
    transition: all 0.15s;
  }
  .h-check.done { background: #8b0000; border-color: #c0392b; color: #0a0a0a; }
  .h-check.closed { opacity: 0.3; cursor: not-allowed; }
  .h-name { flex: 1; font-size: 13px; color: #d4cfc6; }
  .h-name small { display: block; font-size: 10px; color: #5f5a52; margin-top: 2px; }
  .h-pct { font-size: 12px; color: #c0392b; font-weight: bold; width: 42px; text-align: right; }

  /* ==== HABITS LIST ==== */
  .section-title {
    font-family: Impact, 'Arial Black', sans-serif;
    font-size: 18px;
    color: #c0392b;
    letter-spacing: 1px;
    margin: 26px 0 14px;
    text-transform: uppercase;
  }
  .habit-card {
    background: #0d0d0d;
    border: 1px solid #222;
    border-radius: 4px;
    padding: 14px;
    margin-bottom: 12px;
    position: relative;
  }
  .habit-head {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 10px;
    margin-bottom: 8px;
  }
  .habit-title { font-size: 15px; color: #e8e2d8; font-weight: bold; }
  .habit-meta { font-size: 10px; color: #5f5a52; margin-top: 2px; text-transform: uppercase; letter-spacing: 0.5px; }
  .habit-actions { display: flex; gap: 6px; }
  .habit-actions button {
    background: none;
    border: 1px solid #333;
    color: #7a736a;
    width: 26px; height: 26px;
    border-radius: 2px;
    cursor: pointer;
    font-size: 12px;
    font-family: inherit;
  }
  .habit-actions button:active { background: #1a1010; }

  .streak-line {
    display: flex;
    justify-content: space-between;
    font-size: 10px;
    color: #6a635a;
    margin-bottom: 6px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }
  .streak-line b { color: #c0392b; }
  .bar {
    height: 5px;
    background: #1a1a1a;
    border-radius: 3px;
    overflow: hidden;
    margin-bottom: 4px;
  }
  .bar-fill {
    height: 100%;
    background: linear-gradient(90deg, #5c0000, #c0392b);
    transition: width 0.4s ease;
  }
  .habit-footer { font-size: 10px; color: #5f5a52; text-align: right; }

  /* ==== ADD FORM ==== */
  .add-btn {
    position: fixed;
    bottom: 22px;
    right: 22px;
    width: 56px; height: 56px;
    border-radius: 50%;
    background: #8b0000;
    border: 1px solid #c0392b;
    color: #0a0a0a;
    font-size: 28px;
    font-weight: 900;
    cursor: pointer;
    box-shadow: 0 0 24px rgba(139,0,0,0.5);
    z-index: 50;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .modal-bg {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.85);
    z-index: 100;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 20px;
  }
  .modal-bg.open { display: flex; }
  .modal {
    background: #0d0d0d;
    border: 1px solid rgba(139,0,0,0.5);
    border-radius: 4px;
    padding: 20px;
    width: 100%;
    max-width: 400px;
  }
  .modal h3 {
    font-family: Impact, 'Arial Black', sans-serif;
    color: #c0392b;
    font-size: 18px;
    letter-spacing: 1px;
    margin-bottom: 16px;
    text-transform: uppercase;
  }
  .modal label { display: block; font-size: 11px; color: #7a736a; text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 6px; margin-top: 14px; }
  .modal input, .modal select {
    width: 100%;
    background: #111;
    border: 1px solid #333;
    color: #e8e2d8;
    padding: 10px;
    border-radius: 2px;
    font-family: inherit;
    font-size: 14px;
  }
  .modal input:focus, .modal select:focus { outline: none; border-color: #8b0000; }
  .modal-btns { display: flex; gap: 10px; margin-top: 20px; }
  .modal-btns button {
    flex: 1;
    padding: 12px;
    border-radius: 2px;
    font-family: inherit;
    font-size: 13px;
    text-transform: uppercase;
    letter-spacing: 1px;
    cursor: pointer;
    border: 1px solid #333;
    background: #111;
    color: #7a736a;
  }
  .modal-btns button.primary { background: #8b0000; border-color: #c0392b; color: #0a0a0a; font-weight: bold; }
  .empty { text-align: center; color: #4a453f; font-size: 12px; padding: 30px 10px; line-height: 1.6; }
</style>
</head>
<body>
<div class="wrap">

  <div class="sukuna">
    <div class="sukuna-face">宿</div>
    <div class="sukuna-text" id="sukunaText">Ну чё, смертный. Показывай, на что ты способна. А то я не удивлюсь, если ты и это просрёшь.</div>
  </div>

  <h1>ПРИВЫЧКИ<span>// система контроля Сукуны //</span></h1>

  <div class="cal-nav">
    <button id="prevWeek">‹</button>
    <div class="cal-title" id="calTitle"></div>
    <button id="nextWeek">›</button>
  </div>
  <div class="week-days" id="weekDays"></div>
  <div class="week-grid" id="weekGrid"></div>

  <div class="day-panel">
    <div class="day-panel-title" id="dayPanelTitle"></div>
    <div id="dayHabits"></div>
  </div>

  <div class="section-title">// ТВОИ ПРИВЫЧКИ</div>
  <div id="habitsList"></div>

</div>

<button class="add-btn" id="addBtn">+</button>

<div class="modal-bg" id="modalBg">
  <div class="modal">
    <h3 id="modalTitle">Новая привычка</h3>
    <label>Название</label>
    <input type="text" id="inpName" placeholder="Например: Чтение">
    <label>Тип</label>
    <select id="inpType">
      <option value="daily">Ежедневная (стрик сгорает при пропуске)</option>
      <option value="weekly">Гибкая (N раз в неделю)</option>
    </select>
    <label id="weeklyCountLabel" style="display:none">Сколько раз в неделю?</label>
    <input type="number" id="inpWeeklyCount" min="1" max="7" value="3" style="display:none">
    <label>Цель, дней</label>
    <input type="number" id="inpGoal" min="1" value="30">
    <div class="modal-btns">
      <button id="cancelBtn">Отмена</button>
      <button class="primary" id="saveBtn">Да будет</button>
    </div>
  </div>
</div>

<script>
// ==== ХРАНИЛИЩЕ ====
let state = {
  habits: [],
  marks: {},   // marks[habitId][YYYY-MM-DD] = true
  viewOffset: 0 // недели от текущей
};

function save() {
  try { localStorage.setItem('sukuna_habits_v1', JSON.stringify(state)); } catch(e) {}
}
function load() {
  try {
    const d = localStorage.getItem('sukuna_habits_v1');
    if (d) state = JSON.parse(d);
    if (!state.habits) state.habits = [];
    if (!state.marks) state.marks = {};
    if (state.viewOffset === undefined) state.viewOffset = 0;
  } catch(e) {}
}

// ==== ДАТЫ ====
function ymd(d) {
  return d.getFullYear() + '-' + String(d.getMonth()+1).padStart(2,'0') + '-' + String(d.getDate()).padStart(2,'0');
}
function todayStr() { return ymd(new Date()); }
function getMonday(date) {
  const d = new Date(date);
  const day = d.getDay();
  const diff = (day === 0 ? -6 : 1 - day);
  d.setDate(d.getDate() + diff);
  d.setHours(0,0,0,0);
  return d;
}
function addDays(d, n) {
  const r = new Date(d);
  r.setDate(r.getDate() + n);
  return r;
}
const DOW = ['вс','пн','вт','ср','чт','пт','сб'];
const MONTHS = ['января','февраля','марта','апреля','мая','июня','июля','августа','сентября','октября','ноября','декабря'];

// ==== СЧЁТ ====
function countMarks(habit) {
  const m = state.marks[habit.id] || {};
  return Object.keys(m).filter(k => m[k]).length;
}
function progressPercent(habit) {
  const done = countMarks(habit);
  return Math.min(100, Math.round(done / habit.goalDays * 100));
}
function currentStreak(habit) {
  const m = state.marks[habit.id] || {};
  let d = new Date();
  d.setHours(0,0,0,0);
  if (!m[ymd(d)]) d = addDays(d, -1); // сегодня ещё не отмечено — начинаем со вчера
  let streak = 0;
  while (m[ymd(d)]) { streak++; d = addDays(d, -1); }
  return streak;
}
function weeklyDone(habit, mondayDate) {
  const m = state.marks[habit.id] || {};
  let c = 0;
  for (let i = 0; i < 7; i++) {
    const d = addDays(mondayDate, i);
    if (d > new Date() && ymd(d) > todayStr()) break; // в будущем не считаем
    if (m[ymd(d)]) c++;
  }
  return c;
}

// ==== РЕНДЕР СУКУНЫ ====
let lastSukunaTime = 0;
const sukunaNasty = [
  "Эй, [name]! Ты чё, отвлеклась, сука? Отмечай давай, обновляй нахуй!",
  "Я знал, что ты просрёшь. Чё, [name], привычка сама себя не выполнит, охуевшая?",
  "Ты вообще собираешься что-то делать, [name]? Или я тут зря воздух порчу?",
  "[name], ну ты и разочарование. Даже я, блядь, быстрее Sex Pistols лажаю, чем ты привычки закрываешь.",
  "Слушай сюда, [name]. Ты слабая. И я это доказал. Отмечай давай, нахуй!",
  "Чё, пустота в чекбоксах? А я думал, у тебя пустота только в жизни. [name], нахуй, обновляй!",
  "Хули ты не отмечаешь, [name]? Даже у моих пальцев больше толку, чем у твоей силы воли.",
  "[name], привычки не выполняются сами. Я вот не сам проявился, верно? Вот и ты шевелись, сука.",
  "Ты либо отмечаешь, либо я тебя съем. [name], нахуй, не проверяй меня.",
  "[name], ты щас прям как ведро с дерьмом — пустое и ничего не можешь. Отмечай!"
];
const sukunaNeutral = [
  "Чё, [name] тут? Ну давай, показывай класс. Я пока посмотрю.",
  "Ладно, [name], без слёз. Каждый день отмечай — и, может, доживёшь до результата.",
  "Я не впечатлён, [name]. Но я и не разочарован. Пока.",
  "Отмечай давай, [name]. Я хочу видеть прогресс, а не твои оправдания.",
  "[name], сегодня хоть один квадратик закрась. Один, блядь, не надорвёшься."
];
const sukunaGood = [
  "Ох ты ж... [name], ты не безнадёжна. Почти. Не расслабляйся, нахуй.",
  "[name], это... ну как-то даже неплохо. Но я тебя не хвалю, не обольщайся, сука.",
  "Неплохо идёшь, [name]. Но я всё равно лучше. Отмечай дальше, нахуй.",
  "[name], смотри-ка, шевелишься. Продолжай, и, может, я даже не съем тебя. Может.",
  "Ты меня удивила, [name]. Ещё пара недель — и я начну тебя уважать. Слегка. Нахуй."
];
const sukunaPassed = [
  "[name], пропустила? Охуела? Стрик сгорел, поздравляю, сука.",
  "Э, [name], где вчера был твой энтузиазм? Я тебе не гадалка, [name]. Отмечай!",
  "[name], пропуск. Хуёвый ты человек, [name]. Но, может, исправишься. Нахуй, обновляй!",
  "Стрик сгорел, [name]. Слышишь, как я ржу? Это я. Потому что ты слабая.",
  "[name], пропустила день — и всё, обнулилось. Так и с тобой, [name]. Никакой стабильности."
];

function pick(arr, name) {
  const s = arr[Math.floor(Math.random() * arr.length)];
  return s.replace(/\[name\]/g, name || 'человек');
}
function showSukuna(text) {
  const el = document.getElementById('sukunaText');
  el.style.opacity = '0';
  setTimeout(() => {
    el.textContent = text;
    el.style.opacity = '1';
  }, 200);
  document.getElementById('sukunaText').style.transition = 'opacity 0.25s';
}
function sukunaSays() {
  const now = Date.now();
  if (now - lastSukunaTime < 4000) return;
  lastSukunaTime = now;

  const total = state.habits.length;
  if (total === 0) {
    showSukuna("Привычек ноль, [name]. Ты либо гений, либо просто ленивая. Создавай давай, нахуй.".replace(/\[name\]/g, ''));
    return;
  }
  let anyToday = false;
  let totalDone = 0, totalNeed = 0;
  let hasPassedStreak = false;

  state.habits.forEach(h => {
    const done = countMarks(h);
    totalDone += done;
    totalNeed += h.goalDays;
    if (state.marks[h.id] && state.marks[h.id][todayStr()]) anyToday = true;

    if (h.type === 'daily' && currentStreak(h) === 0 && done > 0) hasPassedStreak = true;
  });

  const pct = totalNeed > 0 ? (totalDone / totalNeed) : 0;

  if (!anyToday) {
    if (hasPassedStreak && Math.random() < 0.5) showSukuna(pick(sukunaPassed, 'Алёна'));
    else showSukuna(pick(sukunaNasty, 'Алёна'));
  } else if (pct > 0.4) {
    showSukuna(pick(sukunaGood, 'Алёна'));
  } else {
    showSukuna(pick(sukunaNeutral, 'Алёна'));
  }
}

// ==== РЕНДЕР ====
let selectedDate = todayStr();

function render() {
  renderCalendar();
  renderDayPanel();
  renderHabits();
  save();
}

function renderCalendar() {
  const base = new Date();
  const monday = addDays(getMonday(base), state.viewOffset * 7);
  const today = todayStr();
  const todayDow = new Date().getDay();
  const todayCol = todayDow === 0 ? 6 : todayDow - 1;

  document.getElementById('calTitle').textContent =
    monday.getDate() + ' ' + MONTHS[monday.getMonth()] + ' — ' +
    addDays(monday, 6).getDate() + ' ' + MONTHS[addDays(monday, 6).getMonth()];

  // заголовки дней
  const wd = document.getElementById('weekDays');
  wd.innerHTML = '';
  for (let i = 0; i < 7; i++) {
    const d = addDays(monday, i);
    const div = document.createElement('div');
    div.textContent = DOW[d.getDay()];
    if (state.viewOffset === 0 && i === todayCol) div.classList.add('today-col');
    wd.appendChild(div);
  }

  // ячейки
  const grid = document.getElementById('weekGrid');
  grid.innerHTML = '';
  for (let i = 0; i < 7; i++) {
    const d = addDays(monday, i);
    const ds = ymd(d);
    const cell = document.createElement('div');
    cell.className = 'day-cell';
    cell.innerHTML = '<span class="num">' + d.getDate() + '</span><span class="dow">' + DOW[d.getDay()] + '</span>';
    if (ds === today) cell.classList.add('today');
    if (ds > today) cell.classList.add('disabled');
    if (ds === selectedDate) cell.classList.add('selected');
    // пометка, что есть отметки
    const hasMark = state.habits.some(h => state.marks[h.id] && state.marks[h.id][ds]);
    if (hasMark) cell.classList.add('has-habits');
    // поблажка: эту неделю (viewOffset 0) можно закрывать задним числом
    if (state.viewOffset === 0 && ds < today) cell.classList.add('past-open');

    cell.addEventListener('click', () => {
      if (ds > today) return;
      selectedDate = ds;
      renderCalendar();
      renderDayPanel();
    });
    grid.appendChild(cell);
  }

  document.getElementById('prevWeek').onclick = () => {
    state.viewOffset--;
    renderCalendar();
  };
  document.getElementById('nextWeek').onclick = () => {
    if (state.viewOffset < 0) state.viewOffset++;
    renderCalendar();
  };
}

function renderDayPanel() {
  const d = new Date(selectedDate + 'T00:00:00');
  const title = document.getElementById('dayPanelTitle');
  const isToday = selectedDate === todayStr();
  const future = selectedDate > todayStr();
  title.innerHTML = DOW[d.getDay()].toUpperCase() + ', ' + d.getDate() + ' ' + MONTHS[d.getMonth()] +
    ' <small>' + (isToday ? '// СЕГОДНЯ' : (future ? '// БУДУЩЕЕ' : '// ПРОШЛОЕ')) + '</small>';

  const cont = document.getElementById('dayHabits');
  if (state.habits.length === 0) {
    cont.innerHTML = '<div class="empty">Привычек пока нет.<br>Жми «+» и создавай. Сукуна ждёт.</div>';
    return;
  }

  cont.innerHTML = '';
  state.habits.forEach(h => {
    const doneToday = state.marks[h.id] && state.marks[h.id][selectedDate];
    const row = document.createElement('div');
    row.className = 'h-row';
    const check = document.createElement('div');
    check.className = 'h-check' + (doneToday ? ' done' : '');
    check.textContent = doneToday ? '✓' : '';

    // блокировка: будущее или "эту неделю можно закрывать задним числом", значит прошлое доступно
    const locked = future;
    if (locked) check.classList.add('closed');

    check.addEventListener('click', () => {
      if (locked) return;
      if (!state.marks[h.id]) state.marks[h.id] = {};
      if (state.marks[h.id][selectedDate]) {
        delete state.marks[h.id][selectedDate];
      } else {
        state.marks[h.id][selectedDate] = true;
      }
      sukunaSays();
      render();
    });
    row.appendChild(check);

    const name = document.createElement('div');
    name.className = 'h-name';
    name.innerHTML = h.name + '<small>' + (h.type === 'daily' ? 'ежедневная' : 'гибкая · ' + h.weeklyNeeded + '/нед') + ' · цель ' + h.goalDays + ' дн.</small>';
    row.appendChild(name);

    const pct = document.createElement('div');
    pct.className = 'h-pct';
    pct.textContent = progressPercent(h) + '%';
    row.appendChild(pct);

    cont.appendChild(row);
  });
}

function renderHabits() {
  const cont = document.getElementById('habitsList');
  if (state.habits.length === 0) {
    cont.innerHTML = '<div class="empty">Пока пусто. Даже Сукуна молчит от скуки.<br>Создай первую привычку — и понеслась.</div>';
    return;
  }
  cont.innerHTML = '';
  state.habits.forEach(h => {
    const done = countMarks(h);
    const pct = progressPercent(h);
    const streak = currentStreak(h);

    const info = h.type === 'daily'
      ? 'стрик: <b>' + streak + '</b> · отмечено: <b>' + done + '</b>'
      : 'за неделю: <b>' + weeklyDone(h, getMonday(new Date())) + '/' + h.weeklyNeeded + '</b> · отмечено: <b>' + done + '</b>';

    const card = document.createElement('div');
    card.className = 'habit-card';
    card.innerHTML =
      '<div class="habit-head">' +
        '<div><div class="habit-title">' + h.name + '</div>' +
        '<div class="habit-meta">' + (h.type === 'daily' ? 'ежедневная' : 'гибкая') + ' · цель ' + h.goalDays + ' дн.</div></div>' +
        '<div class="habit-actions"><button data-del="' + h.id + '">✕</button></div>' +
      '</div>' +
      '<div class="streak-line"><span>' + info + '</span><span><b>' + pct + '%</b></span></div>' +
      '<div class="bar"><div class="bar-fill" style="width:' + pct + '%"></div></div>' +
      '<div class="habit-footer">' + done + ' / ' + h.goalDays + ' дней</div>';

    card.querySelector('[data-del]').addEventListener('click', () => {
      if (confirm('Удалить привычку «' + h.name + '»? Сукуна запомнит.')) {
        state.habits = state.habits.filter(x => x.id !== h.id);
        delete state.marks[h.id];
        render();
      }
    });
    cont.appendChild(card);
  });
}

// ==== ДОБАВЛЕНИЕ ====
let modalOpen = false;
document.getElementById('addBtn').onclick = () => {
  document.getElementById('modalTitle').textContent = 'Новая привычка';
  document.getElementById('inpName').value = '';
  document.getElementById('inpType').value = 'daily';
  document.getElementById('inpWeeklyCount').value = 3;
  document.getElementById('inpGoal').value = 30;
  document.getElementById('weeklyCountLabel').style.display = 'none';
  document.getElementById('inpWeeklyCount').style.display = 'none';
  document.getElementById('modalBg').classList.add('open');
  modalOpen = true;
};
document.getElementById('cancelBtn').onclick = () => {
  document.getElementById('modalBg').classList.remove('open');
  modalOpen = false;
};
document.getElementById('inpType').onchange = (e) => {
  const w = e.target.value === 'weekly';
  document.getElementById('weeklyCountLabel').style.display = w ? 'block' : 'none';
  document.getElementById('inpWeeklyCount').style.display = w ? 'block' : 'none';
};
document.getElementById('saveBtn').onclick = () => {
  const name = document.getElementById('inpName').value.trim();
  if (!name) { alert('Название, блядь, напиши.'); return; }
  const type = document.getElementById('inpType').value;
  const goal = parseInt(document.getElementById('inpGoal').value) || 30;
  const weeklyNeeded = parseInt(document.getElementById('inpWeeklyCount').value) || 3;

  state.habits.push({
    id: 'h_' + Date.now(),
    name: name,
    type: type,
    goalDays: goal,
    weeklyNeeded: type === 'weekly' ? weeklyNeeded : 7,
    createdAt: todayStr()
  });
  document.getElementById('modalBg').classList.remove('open');
  modalOpen = false;
  sukunaSays();
  render();
};

// случайный пиздёж Сукуны
setInterval(() => {
  if (!modalOpen) sukunaSays();
}, 45000);

// ==== СТАРТ ====
load();
render();
sukunaSays();
</script>
</body>
</html>
