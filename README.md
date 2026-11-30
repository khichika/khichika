<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ICS SOLARIS — AI Security Operations Center & Digital Twin</title>
    <style>
        :root {
            --bg-main: #060911;
            --bg-panel: #0d1320;
            --bg-panel-alt: #131b2e;
            --border: #1e293b;
            --border-bright: #334155;
            --text: #e2e8f0;
            --muted: #64748b;
            --cyan: #00f0ff;
            --green: #00ff88;
            --amber: #ffb700;
            --red: #ff1e56;
            --purple: #a855f7;
            --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
            --font-mono: "JetBrains Mono", "Fira Code", Consolas, monospace;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; }

        body {
            background: var(--bg-main);
            color: var(--text);
            font-family: var(--font-sans);
            padding: 16px;
            min-height: 100vh;
            transition: box-shadow 0.3s ease;
        }

        body.under-attack {
            box-shadow: inset 0 0 45px rgba(255, 30, 86, 0.35);
        }

        .mono { font-family: var(--font-mono); }

        /* Top Bar */
        .topbar {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 12px;
            padding: 14px 20px;
            background: var(--bg-panel);
            border: 1px solid var(--border);
            border-radius: 12px;
            margin-bottom: 16px;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 14px;
        }

        .brand-logo {
            width: 42px;
            height: 42px;
            border-radius: 10px;
            background: linear-gradient(135deg, var(--cyan), var(--purple));
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 900;
            font-size: 20px;
            color: #050810;
            box-shadow: 0 0 20px rgba(0, 240, 255, 0.35);
        }

        .brand h1 { font-size: 18px; letter-spacing: 0.6px; }
        .brand p { font-size: 12px; color: var(--muted); }

        .nav-tabs {
            display: flex;
            gap: 8px;
            background: var(--bg-main);
            padding: 4px;
            border-radius: 8px;
            border: 1px solid var(--border);
        }

        .tab-btn {
            background: transparent;
            border: none;
            color: var(--muted);
            padding: 7px 14px;
            border-radius: 6px;
            font-size: 12px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s;
        }

        .tab-btn.active {
            background: var(--bg-panel-alt);
            color: var(--cyan);
            border: 1px solid rgba(0, 240, 255, 0.3);
        }

        .status-pill {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 7px 14px;
            border-radius: 999px;
            font-size: 12px;
            font-weight: 600;
            border: 1px solid var(--green);
            background: rgba(0, 255, 136, 0.08);
            color: var(--green);
        }

        .status-pill.danger {
            border-color: var(--red);
            background: rgba(255, 30, 86, 0.14);
            color: var(--red);
            animation: blinkBorder 1s infinite;
        }

        .status-pill.stealth {
            border-color: var(--purple);
            background: rgba(168, 85, 247, 0.14);
            color: var(--purple);
        }

        @keyframes blinkBorder {
            0%, 100% { box-shadow: 0 0 12px rgba(255, 30, 86, 0.4); }
            50% { box-shadow: 0 0 2px rgba(255, 30, 86, 0.1); }
        }

        .dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: currentColor;
            box-shadow: 0 0 8px currentColor;
        }

        /* Attack Control Ribbon */
        .control-bar {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            background: var(--bg-panel);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 12px 18px;
            margin-bottom: 16px;
        }

        .btn-row { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }

        .btn {
            padding: 8px 13px;
            border-radius: 7px;
            font-size: 12px;
            font-weight: 600;
            cursor: pointer;
            border: 1px solid var(--border-bright);
            background: var(--bg-panel-alt);
            color: var(--text);
            transition: all 0.2s;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        .btn:hover { transform: translateY(-1px); border-color: var(--cyan); }
        .btn-red { border-color: rgba(255, 30, 86, 0.6); color: #ff6b8b; background: rgba(255, 30, 86, 0.1); }
        .btn-red:hover { background: var(--red); color: #fff; box-shadow: 0 0 15px rgba(255, 30, 86, 0.5); }
        .btn-purple { border-color: rgba(168, 85, 247, 0.6); color: #d8b4fe; background: rgba(168, 85, 247, 0.1); }
        .btn-purple:hover { background: var(--purple); color: #fff; box-shadow: 0 0 15px rgba(168, 85, 247, 0.5); }
        .btn-amber { border-color: rgba(255, 183, 0, 0.6); color: #fcd34d; background: rgba(255, 183, 0, 0.1); }
        .btn-amber:hover { background: var(--amber); color: #000; }
        .btn-green { border-color: rgba(0, 255, 136, 0.6); color: var(--green); background: rgba(0, 255, 136, 0.1); }
        .btn-green:hover { background: var(--green); color: #000; box-shadow: 0 0 15px rgba(0, 255, 136, 0.4); }

        .toggle-wrap {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 12px;
            color: var(--muted);
            background: var(--bg-main);
            padding: 6px 12px;
            border-radius: 8px;
            border: 1px solid var(--border);
        }

        .toggle-wrap input { accent-color: var(--cyan); width: 15px; height: 15px; cursor: pointer; }

        /* Grid */
        .grid {
            display: grid;
            grid-template-columns: repeat(12, 1fr);
            gap: 16px;
        }

        .card {
            background: var(--bg-panel);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 16px;
            display: flex;
            flex-direction: column;
        }

        .card-head {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
            padding-bottom: 8px;
            border-bottom: 1px solid rgba(255,255,255,0.05);
        }

        .card-title {
            font-size: 12px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.9px;
            color: #94a3b8;
        }

        .col-5 { grid-column: span 5; }
        .col-7 { grid-column: span 7; }
        .col-6 { grid-column: span 6; }
        .col-12 { grid-column: span 12; }

        @media (max-width: 1100px) {
            .col-5, .col-7, .col-6 { grid-column: span 12; }
        }

        /* Digital Twin Hardware Board */
        .twin-board {
            background: #18202c;
            border: 2px solid #2c384a;
            border-radius: 10px;
            padding: 14px;
            position: relative;
        }

        .din-rail {
            display: grid;
            grid-template-columns: 1fr 1fr 1.3fr;
            gap: 10px;
            background: linear-gradient(180deg, #2a3441 0%, #1b222c 50%, #2a3441 100%);
            padding: 10px;
            border-radius: 6px;
            border: 1px solid #3f4e63;
            margin-bottom: 14px;
        }

        .hw-module {
            background: #0f1520;
            border: 1px solid #334155;
            border-radius: 6px;
            padding: 8px;
            font-size: 11px;
        }

        .hw-module.psu { border-top: 3px solid #e2e8f0; }
        .hw-module.wifi { border-top: 3px solid #38bdf8; }
        .hw-module.plc { border-top: 3px solid var(--green); }

        .led-row { display: flex; gap: 6px; margin-top: 6px; align-items: center; }
        .mini-led { width: 7px; height: 7px; border-radius: 50%; background: #334155; }
        .mini-led.on-green { background: var(--green); box-shadow: 0 0 6px var(--green); }
        .mini-led.on-cyan { background: var(--cyan); box-shadow: 0 0 6px var(--cyan); }
        .mini-led.on-red { background: var(--red); box-shadow: 0 0 6px var(--red); }

        .actuators-row {
            display: grid;
            grid-template-columns: 1.4fr 1fr 0.8fr;
            gap: 10px;
            align-items: center;
        }

        .lamps-panel {
            display: flex;
            justify-content: space-around;
            background: #0f1520;
            border: 1px solid #283548;
            border-radius: 8px;
            padding: 12px 8px;
        }

        .pilot-lamp { text-align: center; font-size: 10px; color: var(--muted); }
        .bulb {
            width: 28px;
            height: 28px;
            border-radius: 50%;
            margin: 0 auto 6px;
            background: #1e293b;
            border: 2px solid #475569;
            transition: 0.25s;
        }
        .bulb.g-on { background: radial-gradient(circle, #a7f3d0, var(--green)); box-shadow: 0 0 18px var(--green); border-color: #fff; }
        .bulb.y-on { background: radial-gradient(circle, #fde68a, var(--amber)); box-shadow: 0 0 18px var(--amber); border-color: #fff; }
        .bulb.r-on { background: radial-gradient(circle, #fecdd3, var(--red)); box-shadow: 0 0 22px var(--red); border-color: #fff; }

        .fan-unit {
            background: #0f1520;
            border: 1px solid #283548;
            border-radius: 8px;
            padding: 10px;
            text-align: center;
        }

        .fan-svg {
            width: 46px;
            height: 46px;
            animation: spinFan var(--fan-speed, 1.2s) linear infinite;
        }

        .fan-svg.stopped { animation: none; opacity: 0.45; }

        @keyframes spinFan {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .estop-btn {
            background: #2b0912;
            border: 2px solid var(--red);
            border-radius: 8px;
            padding: 10px 6px;
            text-align: center;
            cursor: pointer;
            transition: 0.15s;
            user-select: none;
        }

        .estop-btn:hover { background: #450d1c; }
        .estop-btn.pressed { background: var(--red); color: #fff; transform: scale(0.96); }

        .mushroom {
            width: 34px;
            height: 34px;
            border-radius: 50%;
            background: radial-gradient(circle at 30% 30%, #ff5c8a, #b91c1c);
            border: 3px solid #fca5a5;
            margin: 0 auto 5px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.6);
        }

        /* AI Section */
        .ai-kpis {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            margin-bottom: 12px;
        }

        .kpi {
            background: var(--bg-main);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 10px 12px;
        }

        .kpi-label { font-size: 11px; color: var(--muted); }
        .kpi-val { font-size: 22px; font-weight: 800; margin-top: 2px; }

        .canvas-box {
            background: var(--bg-main);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 8px;
            height: 165px;
            position: relative;
        }

        canvas { width: 100%; height: 100%; display: block; }

        /* SHAP Feature Bars */
        .shap-list { display: flex; flex-direction: column; gap: 8px; margin-top: 8px; }
        .shap-item { font-size: 11px; }
        .shap-top { display: flex; justify-content: space-between; margin-bottom: 3px; }
        .bar-bg { height: 6px; background: var(--bg-main); border-radius: 4px; overflow: hidden; }
        .bar-fill { height: 100%; background: var(--cyan); border-radius: 4px; transition: width 0.4s ease, background 0.3s; }

        /* Modbus Packet Sniffer */
        .sniffer-box {
            background: #04070d;
            border: 1px solid var(--border);
            border-radius: 8px;
            height: 210px;
            overflow-y: auto;
            font-size: 11px;
        }

        .pkt-table { width: 100%; border-collapse: collapse; }
        .pkt-table th {
            position: sticky;
            top: 0;
            background: #0d1320;
            color: var(--muted);
            text-align: left;
            padding: 7px 8px;
            border-bottom: 1px solid var(--border);
        }
        .pkt-table td {
            padding: 5px 8px;
            border-bottom: 1px solid rgba(255,255,255,0.03);
            white-space: nowrap;
        }
        .pkt-bad { background: rgba(255, 30, 86, 0.14); color: #ff8fa3; }
        .pkt-stealth { background: rgba(168, 85, 247, 0.16); color: #e9d5ff; }

        /* MITRE & Incident Banner */
        .mitre-banner {
            display: none;
            background: linear-gradient(90deg, rgba(255,30,86,0.18), rgba(168,85,247,0.18));
            border: 1px solid var(--red);
            border-radius: 10px;
            padding: 12px 16px;
            margin-bottom: 16px;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }
        .mitre-banner.visible { display: flex; }

        .mitre-tag {
            background: var(--red);
            color: #fff;
            padding: 3px 8px;
            border-radius: 4px;
            font-size: 11px;
            font-weight: 700;
        }

        /* Telegram Toast */
        .tg-toast {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 330px;
            background: #17212b;
            border: 1px solid #2b5278;
            border-left: 4px solid #2ea6ff;
            border-radius: 10px;
            padding: 12px 14px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.65);
            transform: translateX(130%);
            transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
            z-index: 999;
            font-size: 12px;
        }
        .tg-toast.show { transform: translateX(0); }
        .tg-head { display: flex; justify-content: space-between; color: #5eb5f7; font-weight: 700; margin-bottom: 5px; }

        /* Tab 2 Architecture */
        .hidden { display: none !important; }
        .arch-diagram {
            background: var(--bg-main);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 16px;
            overflow-x: auto;
        }
        .reg-table { width: 100%; border-collapse: collapse; font-size: 12px; }
        .reg-table th, .reg-table td {
            padding: 9px 10px;
            border-bottom: 1px solid var(--border);
            text-align: left;
        }
        .reg-table th { color: var(--cyan); }
    </style>
</head>
<body>

    <!-- Top Header -->
    <div class="topbar">
        <div class="brand">
            <div class="brand-logo">S</div>
            <div>
                <h1>ICS SOLARIS <span style="color:var(--cyan); font-size:13px;">v2.4 AI-SOC</span></h1>
                <p>Цифровой двойник стенда АСУ ТП + Нейросетевой детектор аномалий Modbus TCP</p>
            </div>
        </div>

        <div class="nav-tabs">
            <button class="tab-btn active" id="btnTabSoc" onclick="switchTab('soc')">📡 Мониторинг & Digital Twin</button>
            <button class="tab-btn" id="btnTabArch" onclick="switchTab('arch')">🧠 Архитектура AI & Карта регистров</button>
        </div>

        <div class="status-pill" id="globalPill">
            <div class="dot"></div>
            <span id="globalPillText">НОРМА: Modbus TCP 192.168.11.1:502</span>
        </div>
    </div>

    <!-- MITRE ATT&CK Alert Banner -->
    <div class="mitre-banner" id="mitreBanner">
        <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
            <span class="mitre-tag mono" id="mitreId">MITRE ICS: T0855</span>
            <strong id="mitreTitle" style="font-size:13px;">Несанкционированная команда записи в регистр ПЛК</strong>
            <span class="mono" style="font-size:12px; color:#cbd5e1;" id="mitreDetail">Источник: 192.168.11.105 -> FX3U Coil M2</span>
        </div>
        <button class="btn btn-green" onclick="runIpsMitigation()">🛡️ Выполнить Playbook IPS</button>
    </div>

    <!-- TAB 1: LIVE SOC & DIGITAL TWIN -->
    <div id="viewSoc">
        <!-- Simulation Controls -->
        <div class="control-bar">
            <div class="btn-row">
                <span style="font-size:12px; color:var(--muted); font-weight:600;">Сценарии Red Team:</span>
                <button class="btn btn-red" onclick="triggerScenario('override')">⚔️ Подмена регистров (Modbus Write)</button>
                <button class="btn btn-purple" onclick="triggerScenario('stealth')">🕵️ Stealth-атака (Обход правил / AI-детект)</button>
                <button class="btn btn-amber" onclick="triggerScenario('dos')">💥 DoS-флуд на DB9-to-WiFi</button>
            </div>
            <div class="btn-row">
                <label class="toggle-wrap" title="Автоматическая блокировка нарушителя нейросетью">
                    <input type="checkbox" id="autoIpsCheck">
                    <span>Auto-IPS (Авто-защита)</span>
                </label>
                <button class="btn btn-green" onclick="runIpsMitigation()">🛡️ Изолировать атакующего</button>
                <button class="btn" onclick="resetAll()">🔄 Сброс</button>
            </div>
        </div>

        <!-- Dashboard Grid -->
        <div class="grid">
            <!-- Left: Digital Twin of Hardware Stand (Col 5) -->
            <div class="card col-5">
                <div class="card-head">
                    <span class="card-title">🔌 Цифровой двойник стенда (OT Layer)</span>
                    <span class="mono" style="font-size:11px; color:var(--cyan);">24V DC Bus</span>
                </div>

                <div class="twin-board">
                    <!-- DIN Rail Modules -->
                    <div class="din-rail">
                        <!-- Mean Well PSU -->
                        <div class="hw-module psu">
                            <div style="font-weight:700; color:#f8fafc;">Mean Well</div>
                            <div class="mono" style="font-size:10px; color:var(--muted);">DR-60-24</div>
                            <div class="mono" style="margin-top:6px; color:var(--green);" id="psuMetrics">24.1V / 0.42A</div>
                            <div class="led-row">
                                <div class="mini-led on-green"></div>
                                <span style="font-size:9px; color:var(--muted);">DC OK</span>
                            </div>
                        </div>

                        <!-- DB9-to-WiFi Gateway -->
                        <div class="hw-module wifi">
                            <div style="font-weight:700; color:#38bdf8;">DB9-WiFi</div>
                            <div class="mono" style="font-size:10px; color:var(--muted);">.11.1:502</div>
                            <div class="mono" style="margin-top:6px; font-size:10px;" id="gwLoad">14 pkt/s</div>
                            <div class="led-row">
                                <div class="mini-led on-green"></div>
                                <div class="mini-led on-cyan" id="txLed"></div>
                                <span style="font-size:9px; color:var(--muted);">TX/RX</span>
                            </div>
                        </div>

                        <!-- Mitsubishi FX3U PLC -->
                        <div class="hw-module plc">
                            <div style="font-weight:700; color:var(--green);">Mitsubishi FX3U</div>
                            <div class="mono" style="font-size:10px; color:var(--muted);">RS485 Modbus RTU</div>
                            <div class="mono" style="margin-top:6px; font-size:10px;" id="plcRegSummary">D0: 32°C | M0: 1</div>
                            <div class="led-row">
                                <div class="mini-led on-green" title="POWER"></div>
                                <div class="mini-led on-green" title="RUN"></div>
                                <div class="mini-led" id="plcErrLed" title="ERROR"></div>
                                <span style="font-size:9px; color:var(--muted);">PWR RUN ERR</span>
                            </div>
                        </div>
                    </div>

                    <!-- Actuators: Lamps, Fan, E-Stop -->
                    <div class="actuators-row">
                        <div class="lamps-panel">
                            <div class="pilot-lamp">
                                <div class="bulb g-on" id="bulbY1"></div>
                                <div class="mono">Y1 Норма</div>
                            </div>
                            <div class="pilot-lamp">
                                <div class="bulb" id="bulbY2"></div>
                                <div class="mono">Y2 Вним.</div>
                            </div>
                            <div class="pilot-lamp">
                                <div class="bulb" id="bulbY3"></div>
                                <div class="mono">Y3 Авария</div>
                            </div>
                        </div>

                        <div class="fan-unit">
                            <svg class="fan-svg" id="fanSvg" viewBox="0 0 64 64">
                                <circle cx="32" cy="32" r="29" fill="none" stroke="#334155" stroke-width="3"/>
                                <path d="M32 32 C32 14, 46 14, 42 28 Z" fill="#00f0ff"/>
                                <path d="M32 32 C50 32, 50 46, 36 42 Z" fill="#00f0ff"/>
                                <path d="M32 32 C32 50, 18 50, 22 36 Z" fill="#00f0ff"/>
                                <path d="M32 32 C14 32, 14 18, 28 22 Z" fill="#00f0ff"/>
                                <circle cx="32" cy="32" r="6" fill="#0f1520" stroke="#94a3b8" stroke-width="2"/>
                            </svg>
                            <div class="mono" style="font-size:10px; margin-top:4px;" id="fanText">Y0: 1450 RPM</div>
                        </div>

                        <div class="estop-btn" id="estopBox" onclick="toggleEStop()" title="Нажмите для имитации физического нажатия грибка E-Stop">
                            <div class="mushroom"></div>
                            <div class="mono" style="font-size:10px; font-weight:700;" id="estopLabel">E-STOP (X0=1)</div>
                        </div>
                    </div>
                </div>

                <!-- Explainable AI (SHAP Feature Attribution) -->
                <div style="margin-top:14px;">
                    <div style="display:flex; justify-content:space-between; font-size:11px; color:var(--muted);">
                        <span>🧠 Вклад признаков в оценку нейросети (SHAP Attribution):</span>
                        <span class="mono" style="color:var(--purple);">Model: IForest + LSTM-AE</span>
                    </div>
                    <div class="shap-list">
                        <div class="shap-item">
                            <div class="shap-top"><span>Корреляция регистров (Y0 RPM ↔ D0 Temp)</span><span class="mono" id="shap1Val">8%</span></div>
                            <div class="bar-bg"><div class="bar-fill" id="shap1Bar" style="width:8%;"></div></div>
                        </div>
                        <div class="shap-item">
                            <div class="shap-top"><span>Джиттер интервалов Modbus-запросов (Δt)</span><span class="mono" id="shap2Val">5%</span></div>
                            <div class="bar-bg"><div class="bar-fill" id="shap2Bar" style="width:5%;"></div></div>
                        </div>
                        <div class="shap-item">
                            <div class="shap-top"><span>Энтропия команд записи (Function Code 0x06/0x10)</span><span class="mono" id="shap3Val">3%</span></div>
                            <div class="bar-bg"><div class="bar-fill" id="shap3Bar" style="width:3%;"></div></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Right: AI Telemetry Oscilloscope & Hybrid Detection (Col 7) -->
            <div class="card col-7">
                <div class="card-head">
                    <span class="card-title">📈 AI Telemetry & Reconstruction Error (Real-Time)</span>
                    <span class="mono" style="font-size:11px; color:var(--muted);">Порог аномалии: 0.65</span>
                </div>

                <div class="ai-kpis">
                    <div class="kpi">
                        <div class="kpi-label">AI Anomaly Score</div>
                        <div class="kpi-val mono" style="color:var(--cyan);" id="kpiAi">0.07</div>
                        <div style="font-size:10px; color:var(--green);" id="kpiAiSub">Нормальный профиль</div>
                    </div>
                    <div class="kpi">
                        <div class="kpi-label">Классический SIEM (Rules)</div>
                        <div class="kpi-val mono" style="color:var(--green);" id="kpiSiem">PASS</div>
                        <div style="font-size:10px; color:var(--muted);" id="kpiSiemSub">IP в белом списке</div>
                    </div>
                    <div class="kpi">
                        <div class="kpi-label">Регистр D0 (Нагрузка)</div>
                        <div class="kpi-val mono" style="color:var(--purple);" id="kpiD0">32.4°C</div>
                        <div style="font-size:10px; color:var(--muted);" id="kpiRpm">Штатный режим 30%</div>
                    </div>
                </div>

                <div class="canvas-box">
                    <canvas id="aiCanvas"></canvas>
                </div>

                <!-- Live Modbus Packet Sniffer -->
                <div style="margin-top:12px;">
                    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">
                        <span class="card-title">🔍 Сниффер пакетов Modbus TCP (Deep Packet Inspection)</span>
                        <span class="mono" style="font-size:10px; color:var(--cyan);">Interface: wlan0 -> 192.168.11.1:502</span>
                    </div>
                    <div class="sniffer-box mono">
                        <table class="pkt-table">
                            <thead>
                                <tr>
                                    <th>Время</th>
                                    <th>Источник IP</th>
                                    <th>Функция Modbus</th>
                                    <th>Raw HEX Payload</th>
                                    <th>Вердикт AI/SOC</th>
                                </tr>
                            </thead>
                            <tbody id="pktBody"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- TAB 2: ARCHITECTURE & REGISTER MAP -->
    <div id="viewArch" class="hidden">
        <div class="grid">
            <div class="card col-7">
                <div class="card-head">
                    <span class="card-title">🏗️ Архитектура гибридной защиты Mini-SOC «ICS SOLARIS»</span>
                    <span class="mono" style="font-size:11px; color:var(--cyan);">OT + IT + AI Security</span>
                </div>
                <div class="arch-diagram">
                    <svg viewBox="0 0 760 290" width="100%" height="auto">
                        <!-- Boxes -->
                        <rect x="15" y="25" width="165" height="75" rx="8" fill="#131b2e" stroke="#00ff88" stroke-width="1.5"/>
                        <text x="97" y="52" fill="#00ff88" font-size="12" font-weight="bold" text-anchor="middle">Android HMI (Оператор)</text>
                        <text x="97" y="70" fill="#94a3b8" font-size="10" text-anchor="middle">IP: 192.168.11.42</text>
                        <text x="97" y="85" fill="#64748b" font-size="10" text-anchor="middle">Штатное управление ПЛК</text>

                        <rect x="15" y="175" width="165" height="75" rx="8" fill="#23101a" stroke="#ff1e56" stroke-width="1.5"/>
                        <text x="97" y="202" fill="#ff6b8b" font-size="12" font-weight="bold" text-anchor="middle">Red Team (Атакующий)</text>
                        <text x="97" y="220" fill="#94a3b8" font-size="10" text-anchor="middle">Python pymodbus / scapy</text>
                        <text x="97" y="235" fill="#64748b" font-size="10" text-anchor="middle">DoS / Spoofing / Override</text>

                        <!-- Center SOC Gateway -->
                        <rect x="255" y="45" width="245" height="190" rx="10" fill="#0d1320" stroke="#00f0ff" stroke-width="2"/>
                        <text x="377" y="72" fill="#00f0ff" font-size="13" font-weight="bold" text-anchor="middle">Сервер Mini-SOC SOLARIS</text>
                        <rect x="275" y="88" width="205" height="36" rx="5" fill="#131b2e" stroke="#334155"/>
                        <text x="377" y="110" fill="#e2e8f0" font-size="11" text-anchor="middle">1. Scapy DPI + SIEM Правила</text>

                        <rect x="275" y="134" width="205" height="40" rx="5" fill="#1d142e" stroke="#a855f7"/>
                        <text x="377" y="153" fill="#d8b4fe" font-size="11" font-weight="bold" text-anchor="middle">2. AI Engine (Isolation Forest)</text>
                        <text x="377" y="167" fill="#94a3b8" font-size="9" text-anchor="middle">Анализ временных рядов D0, M0-M2</text>

                        <rect x="275" y="184" width="205" height="36" rx="5" fill="#10261e" stroke="#00ff88"/>
                        <text x="377" y="206" fill="#00ff88" font-size="11" text-anchor="middle">3. Active IPS (iptables + Telegram)</text>

                        <!-- Right PLC -->
                        <rect x="575" y="65" width="170" height="150" rx="8" fill="#131b2e" stroke="#ffb700" stroke-width="1.5"/>
                        <text x="660" y="92" fill="#ffb700" font-size="12" font-weight="bold" text-anchor="middle">Стенд АСУ ТП</text>
                        <text x="660" y="114" fill="#e2e8f0" font-size="11" text-anchor="middle">DB9-to-WiFi (Port 502)</text>
                        <text x="660" y="134" fill="#00ff88" font-size="11" text-anchor="middle">ПЛК Mitsubishi FX3U</text>
                        <text x="660" y="158" fill="#94a3b8" font-size="10" text-anchor="middle">Y0: Вентилятор 24V</text>
                        <text x="660" y="174" fill="#94a3b8" font-size="10" text-anchor="middle">Y1-Y3: Лампы | X0: E-Stop</text>
                        <text x="660" y="194" fill="#64748b" font-size="9" text-anchor="middle">БП Mean Well DR-60-24</text>

                        <!-- Arrows -->
                        <line x1="180" y1="62" x2="255" y2="105" stroke="#00ff88" stroke-width="2"/>
                        <line x1="180" y1="212" x2="255" y2="165" stroke="#ff1e56" stroke-width="2" stroke-dasharray="5,4"/>
                        <line x1="500" y1="140" x2="575" y2="140" stroke="#00f0ff" stroke-width="2.5"/>
                    </svg>
                </div>
            </div>

            <div class="card col-5">
                <div class="card-head">
                    <span class="card-title">📋 Карта регистров ПЛК (Modbus Register Map)</span>
                    <span class="mono" style="font-size:11px; color:var(--green);">Slave ID: 1</span>
                </div>
                <table class="reg-table mono">
                    <thead>
                        <tr>
                            <th>ПЛК</th>
                            <th>Modbus</th>
                            <th>Назначение</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr><td>X0</td><td>Discrete In 0</td><td>Кнопка E-Stop (1=Норма, 0=Стоп)</td></tr>
                        <tr><td>M0</td><td>Coil 0</td><td>Флаг запуска процесса с HMI</td></tr>
                        <tr><td>M1</td><td>Coil 1</td><td>Предупреждение (Желтая лампа)</td></tr>
                        <tr><td>M2</td><td>Coil 2</td><td>Флаг аварии / перехвата</td></tr>
                        <tr><td>Y0</td><td>Coil 10</td><td>Реле вентилятора 24V DC</td></tr>
                        <tr><td>Y1–Y3</td><td>Coils 11–13</td><td>Лампы: Зеленая / Желтая / Красная</td></tr>
                        <tr><td>D0</td><td>Holding Reg 0</td><td>Телеметрия (Температура / Обороты)</td></tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>

    <!-- Simulated Telegram Bot Notification -->
    <div class="tg-toast" id="tgToast">
        <div class="tg-head">
            <span>✈️ @solaris_soc_bot (Telegram Alert)</span>
            <span style="cursor:pointer; color:#94a3b8;" onclick="hideToast()">✕</span>
        </div>
        <div id="tgBody" style="line-height:1.45; color:#e2e8f0;"></div>
    </div>

    <script>
        // --- State ---
        let mode = 'normal'; // 'normal' | 'override' | 'stealth' | 'dos'
        let estopPressed = false;
        let d0 = 32.0;
        let aiScore = 0.07;
        let pktRate = 14;
        let historyD0 = Array(45).fill(32);
        let historyAi = Array(45).fill(0.07);
        let autoIpsTimer = null;

        // --- Tabs ---
        function switchTab(tab) {
            document.getElementById('viewSoc').classList.toggle('hidden', tab !== 'soc');
            document.getElementById('viewArch').classList.toggle('hidden', tab !== 'arch');
            document.getElementById('btnTabSoc').classList.toggle('active', tab === 'soc');
            document.getElementById('btnTabArch').classList.toggle('active', tab === 'arch');
        }

        // --- Telegram Toast ---
        function showToast(htmlText) {
            const toast = document.getElementById('tgToast');
            document.getElementById('tgBody').innerHTML = htmlText;
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 7500);
        }
        function hideToast() {
            document.getElementById('tgToast').classList.remove('show');
        }

        // --- Packet Sniffer Row ---
        function pushPacket(srcIp, func, hex, verdict, rowClass = '') {
            const tbody = document.getElementById('pktBody');
            const tr = document.createElement('tr');
            if (rowClass) tr.className = rowClass;
            const time = new Date().toLocaleTimeString();
            tr.innerHTML = `
                <td style="color:#64748b;">${time}</td>
                <td>${srcIp}</td>
                <td>${func}</td>
                <td style="color:#94a3b8;">${hex}</td>
                <td><strong>${verdict}</strong></td>
            `;
            tbody.insertBefore(tr, tbody.firstChild);
            if (tbody.children.length > 25) tbody.removeChild(tbody.lastChild);
        }

        // --- E-Stop Toggle ---
        function toggleEStop() {
            estopPressed = !estopPressed;
            const box = document.getElementById('estopBox');
            const label = document.getElementById('estopLabel');
            box.classList.toggle('pressed', estopPressed);
            label.innerText = estopPressed ? 'E-STOP (X0=0!)' : 'E-STOP (X0=1)';
            updateVisuals();
            if (estopPressed) {
                pushPacket('192.168.11.1', '0x02 Read Discrete In', '00 1A 00 00 00 04 01 02 01 00', '🛑 E-STOP РАЗОРВАН (X0=0)', 'pkt-bad');
            }
        }

        // --- Attack Scenarios ---
        function triggerScenario(newMode) {
            mode = newMode;
            clearTimeout(autoIpsTimer);

            const banner = document.getElementById('mitreBanner');
            const pill = document.getElementById('globalPill');
            const pillText = document.getElementById('globalPillText');

            if (mode === 'override') {
                document.body.classList.add('under-attack');
                banner.classList.add('visible');
                document.getElementById('mitreId').innerText = 'MITRE ICS: T0855';
                document.getElementById('mitreTitle').innerText = 'Несанкционированная запись в регистр ПЛК (Unauthorized Write)';
                document.getElementById('mitreDetail').innerText = 'Attacker: 192.168.11.105 -> FX3U Coil M2=1, Y0=100%';

                pill.className = 'status-pill danger';
                pillText.innerText = 'АТАКА ОБНАРУЖЕНА: Перехват управления ПЛК!';

                setShap(89, 44, 96);
                showToast('🚨 <b>КРИТИЧЕСКИЙ ИНЦИДЕНТ [T0855]</b><br>Неизвестный хост <code>192.168.11.105</code> перезаписал регистры FX3U! AI Score: <b>0.94</b>.');
            }
            else if (mode === 'stealth') {
                document.body.classList.add('under-attack');
                banner.classList.add('visible');
                document.getElementById('mitreId').innerText = 'MITRE ICS: T0836';
                document.getElementById('mitreTitle').innerText = 'Скрытая подмена параметров (IP Spoofing + Slow-Rate Drift)';
                document.getElementById('mitreDetail').innerText = 'Spoofed IP: 192.168.11.42 (HMI) -> Медленный разгон D0';

                pill.className = 'status-pill stealth';
                pillText.innerText = 'AI-ДЕТЕКТ: Скрытая аномалия (Правила SIEM обойдены!)';

                setShap(94, 78, 31);
                showToast('🤖 <b>AI-ДЕТЕКТОР АНОМАЛИЙ [T0836]</b><br>Классический SIEM пропущен (подмена IP HMI), но <b>Isolation Forest</b> выявил аномальный дрейф температуры D0! Score: <b>0.86</b>.');
            }
            else if (mode === 'dos') {
                document.body.classList.add('under-attack');
                banner.classList.add('visible');
                document.getElementById('mitreId').innerText = 'MITRE ICS: T0814';
                document.getElementById('mitreTitle').innerText = 'Отказ в обслуживании (Modbus TCP Flood на DB9-to-WiFi)';
                document.getElementById('mitreDetail').innerText = 'Flood: 920 pkt/s -> Потеря связи с Android HMI';

                pill.className = 'status-pill danger';
                pillText.innerText = 'DoS-АТАКА: Перегрузка шлюза DB9-to-WiFi!';

                setShap(22, 98, 65);
                showToast('💥 <b>DoS-АТАКА НА ШЛЮЗ [T0814]</b><br>Резкий всплеск трафика (920 pps) на <code>192.168.11.1:502</code>. Риск потери управления!');
            }

            updateVisuals();

            // Check Auto-IPS
            if (document.getElementById('autoIpsCheck').checked) {
                autoIpsTimer = setTimeout(() => {
                    runIpsMitigation(true);
                }, 2200);
            }
        }

        // --- IPS Active Response ---
        function runIpsMitigation(isAuto = false) {
            clearTimeout(autoIpsTimer);
            const prefix = isAuto ? '[AUTO-IPS]' : '[MANUAL-IPS]';
            pushPacket('127.0.0.1 (SOC)', 'IPS Firewall Rule', 'DROP SRC 192.168.11.105', `🛡️ ${prefix} ЗАБЛОКИРОВАНО`, '');
            pushPacket('192.168.11.10', '0x05 Write Single Coil', '00 F1 00 00 00 06 01 05 00 02 00 00', '✅ СБРОС M2 -> 0 (SAFE STATE)', '');
            showToast(`🛡️ <b>${prefix} Инцидент нейтрализован</b><br>Вредоносная сессия разорвана, ПЛК Mitsubishi FX3U возвращен в штатный режим.`);
            resetAll();
        }

        // --- Reset ---
        function resetAll() {
            mode = 'normal';
            estopPressed = false;
            d0 = 32.0;
            aiScore = 0.07;
            pktRate = 14;

            document.body.classList.remove('under-attack');
            document.getElementById('mitreBanner').classList.remove('visible');
            document.getElementById('estopBox').classList.remove('pressed');
            document.getElementById('estopLabel').innerText = 'E-STOP (X0=1)';

            const pill = document.getElementById('globalPill');
            pill.className = 'status-pill';
            document.getElementById('globalPillText').innerText = 'НОРМА: Modbus TCP 192.168.11.1:502';

            setShap(8, 5, 3);
            updateVisuals();
        }

        function setShap(v1, v2, v3) {
            const items = [
                { val: v1, elV: 'shap1Val', elB: 'shap1Bar' },
                { val: v2, elV: 'shap2Val', elB: 'shap2Bar' },
                { val: v3, elV: 'shap3Val', elB: 'shap3Bar' }
            ];
            items.forEach(item => {
                document.getElementById(item.elV).innerText = item.val + '%';
                const bar = document.getElementById(item.elB);
                bar.style.width = item.val + '%';
                bar.style.background = item.val > 70 ? '#ff1e56' : (item.val > 40 ? '#a855f7' : '#00f0ff');
            });
        }

        // --- Visual Sync ---
        function updateVisuals() {
            const bY1 = document.getElementById('bulbY1');
            const bY2 = document.getElementById('bulbY2');
            const bY3 = document.getElementById('bulbY3');
            const fanSvg = document.getElementById('fanSvg');
            const fanText = document.getElementById('fanText');
            const errLed = document.getElementById('plcErrLed');

            bY1.className = 'bulb';
            bY2.className = 'bulb';
            bY3.className = 'bulb';
            errLed.className = 'mini-led';

            if (estopPressed) {
                bY3.classList.add('r-on');
                errLed.classList.add('on-red');
                fanSvg.classList.add('stopped');
                fanText.innerText = 'Y0: 0 RPM (E-STOP)';
                document.getElementById('psuMetrics').innerText = '24.1V / 0.18A';
                return;
            }

            fanSvg.classList.remove('stopped');

            if (mode === 'normal') {
                bY1.classList.add('g-on');
                fanSvg.style.setProperty('--fan-speed', '1.1s');
                fanText.innerText = 'Y0: 1450 RPM';
                fanText.style.color = 'var(--text)';
                document.getElementById('psuMetrics').innerText = '24.1V / 0.42A';
                document.getElementById('kpiSiem').innerText = 'PASS';
                document.getElementById('kpiSiem').style.color = 'var(--green)';
                document.getElementById('kpiSiemSub').innerText = 'IP в белом списке';
            } else if (mode === 'override') {
                bY3.classList.add('r-on');
                errLed.classList.add('on-red');
                fanSvg.style.setProperty('--fan-speed', '0.18s');
                fanText.innerText = 'Y0: 5100 RPM (!)';
                fanText.style.color = 'var(--red)';
                document.getElementById('psuMetrics').innerText = '23.4V / 2.38A';
                document.getElementById('kpiSiem').innerText = 'ALERT';
                document.getElementById('kpiSiem').style.color = 'var(--red)';
                document.getElementById('kpiSiemSub').innerText = 'Чужой IP .105!';
            } else if (mode === 'stealth') {
                bY2.classList.add('y-on');
                fanSvg.style.setProperty('--fan-speed', '0.35s');
                fanText.innerText = 'Y0: 3680 RPM (Drift)';
                fanText.style.color = 'var(--purple)';
                document.getElementById('psuMetrics').innerText = '23.8V / 1.65A';
                // SIEM rules fooled!
                document.getElementById('kpiSiem').innerText = 'BYPASSED';
                document.getElementById('kpiSiem').style.color = 'var(--amber)';
                document.getElementById('kpiSiemSub').innerText = 'Подмена IP HMI (.42)';
            } else if (mode === 'dos') {
                bY2.classList.add('y-on');
                bY3.classList.add('r-on');
                fanSvg.style.setProperty('--fan-speed', '0.7s');
                fanText.innerText = 'Y0: Шлюз занят';
                document.getElementById('kpiSiem').innerText = 'FLOOD';
                document.getElementById('kpiSiem').style.color = 'var(--red)';
                document.getElementById('kpiSiemSub').innerText = '> 900 pkt/s';
            }
        }

        // --- Custom High-DPI Oscilloscope Canvas ---
        const canvas = document.getElementById('aiCanvas');
        const c = canvas.getContext('2d');

        function drawChart() {
            const dpr = window.devicePixelRatio || 1;
            const rect = canvas.getBoundingClientRect();
            canvas.width = rect.width * dpr;
            canvas.height = rect.height * dpr;
            c.scale(dpr, dpr);

            const w = rect.width;
            const h = rect.height;
            c.clearRect(0, 0, w, h);

            // Grid lines
            c.strokeStyle = '#1e293b';
            c.lineWidth = 1;
            for (let i = 1; i < 4; i++) {
                const y = (h / 4) * i;
                c.beginPath();
                c.moveTo(0, y);
                c.lineTo(w, y);
                c.stroke();
            }

            // Threshold dashed line (AI 0.65)
            const threshY = h - (0.65 * (h - 20)) - 10;
            c.strokeStyle = 'rgba(255, 30, 86, 0.5)';
            c.setLineDash([5, 5]);
            c.beginPath();
            c.moveTo(0, threshY);
            c.lineTo(w, threshY);
            c.stroke();
            c.setLineDash([]);

            // Line 1: D0 Telemetry (Purple)
            plotSeries(historyD0, 0, 100, '#a855f7', 2);
            // Line 2: AI Score (Cyan or Red)
            const aiColor = aiScore > 0.65 ? '#ff1e56' : '#00f0ff';
            plotSeries(historyAi, 0, 1.0, aiColor, 2.5);
        }

        function plotSeries(arr, min, max, color, lw) {
            const rect = canvas.getBoundingClientRect();
            const w = rect.width;
            const h = rect.height;
            const step = w / (arr.length - 1);

            c.strokeStyle = color;
            c.lineWidth = lw;
            c.beginPath();
            arr.forEach((val, idx) => {
                const norm = Math.max(0, Math.min(1, (val - min) / (max - min)));
                const x = idx * step;
                const y = h - (norm * (h - 20)) - 10;
                if (idx === 0) c.moveTo(x, y);
                else c.lineTo(x, y);
            });
            c.stroke();
        }

        // --- Main Telemetry Loop (1s) ---
        setInterval(() => {
            // Blink TX LED
            const tx = document.getElementById('txLed');
            tx.classList.toggle('on-cyan');

            if (estopPressed) {
                d0 = Math.max(24.0, d0 - 1.5);
                aiScore = 0.12;
                pktRate = 8;
            } else if (mode === 'normal') {
                d0 = 31.5 + Math.random() * 2.2;
                aiScore = 0.06 + Math.random() * 0.04;
                pktRate = 12 + Math.floor(Math.random() * 4);
                pushPacket('192.168.11.42 (HMI)', '0x03 Read Holding Regs', '00 4B 00 00 00 06 01 03 00 00 00 02', '✅ OK (0.07)');
            } else if (mode === 'override') {
                d0 = Math.min(96.0, d0 + 6.5);
                aiScore = 0.91 + Math.random() * 0.06;
                pktRate = 48;
                pushPacket('192.168.11.105 (ROGUE)', '0x06 Write Single Reg', '09 F2 00 00 00 06 01 06 00 02 00 01', '🚨 АТАКА (0.94)', 'pkt-bad');
            } else if (mode === 'stealth') {
                d0 = Math.min(84.0, d0 + 2.4);
                aiScore = 0.83 + Math.random() * 0.06;
                pktRate = 15;
                pushPacket('192.168.11.42 (SPOOF)', '0x06 Write Single Reg', '04 1C 00 00 00 06 01 06 00 00 00 54', '🤖 AI АНОМАЛИЯ (0.86)', 'pkt-stealth');
            } else if (mode === 'dos') {
                d0 = 45 + Math.random() * 15;
                aiScore = 0.88 + Math.random() * 0.08;
                pktRate = 890 + Math.floor(Math.random() * 60);
                pushPacket('192.168.11.211 (FLOOD)', '0x03 Read Holding Regs', 'FF FF 00 00 00 06 01 03 00 00 00 7D', '💥 DoS FLOOD (0.92)', 'pkt-bad');
            }

            historyD0.push(d0);
            historyD0.shift();
            historyAi.push(aiScore);
            historyAi.shift();

            // Update KPIs
            const kpiAi = document.getElementById('kpiAi');
            kpiAi.innerText = aiScore.toFixed(2);
            kpiAi.style.color = aiScore > 0.65 ? 'var(--red)' : 'var(--cyan)';
            document.getElementById('kpiAiSub').innerText = aiScore > 0.65 ? 'АНОМАЛИЯ ПОДТВЕРЖДЕНА' : 'Нормальный профиль';
            document.getElementById('kpiAiSub').style.color = aiScore > 0.65 ? 'var(--red)' : 'var(--green)';

            document.getElementById('kpiD0').innerText = d0.toFixed(1) + '°C';
            document.getElementById('gwLoad').innerText = pktRate + ' pkt/s';
            document.getElementById('plcRegSummary').innerText = `D0: ${Math.round(d0)}°C | M0: ${estopPressed ? 0 : 1}`;

            drawChart();
        }, 1000);

        // Initial seed
        pushPacket('192.168.11.42 (HMI)', '0x03 Read Holding Regs', '00 01 00 00 00 06 01 03 00 00 00 02', '✅ OK (0.06)');
        updateVisuals();
        setTimeout(drawChart, 50);
        window.addEventListener('resize', drawChart);
    </script>
</body>
</html>
