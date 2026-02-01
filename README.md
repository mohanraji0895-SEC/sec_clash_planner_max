<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SEC Clash Planner MAX | MOHANRAJI D (ECE)</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.31/jspdf.plugin.autotable.min.js"></script>
<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800;900&display=swap');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --primary: #e91e63;
    --primary-light: #f48fb1;
    --secondary: #9c27b0;
    --accent: #00bcd4;
    --success: #4caf50;
    --warning: #ff9800;
    --danger: #f44336;
    --navy: #0d1b2a;
    --navy-light: #1b263b;
    --white: #ffffff;
    --gray-50: #fafafa;
    --gray-100: #f5f5f5;
    --gray-200: #eeeeee;
    --gray-300: #e0e0e0;
    --gray-400: #bdbdbd;
    --gray-500: #9e9e9e;
    --gray-600: #757575;
    --gray-700: #616161;
    --text-dark: #212121;
    --text-secondary: #757575;
    
    --glow-cyan: #00e5ff;
    --glow-pink: #ff4081;
    --glow-purple: #e040fb;
    --glow-orange: #ffab00;
}

body {
    font-family: 'Poppins', sans-serif;
    background: var(--navy);
    min-height: 100vh;
    color: var(--text-dark);
}

.header {
    background: var(--navy);
    padding: 30px 24px;
    text-align: center;
}

.header-icon {
    width: 70px;
    height: 70px;
    background: linear-gradient(135deg, #e91e63, #9c27b0);
    border-radius: 16px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 20px;
    box-shadow: 0 0 30px rgba(233, 30, 99, 0.5), 0 0 60px rgba(156, 39, 176, 0.3);
}

.header-icon svg {
    width: 36px;
    height: 36px;
    fill: white;
}

.header h1 {
    font-size: 2.2rem;
    font-weight: 800;
    margin-bottom: 8px;
    letter-spacing: 3px;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
}

.header h1 .sec {
    color: var(--glow-cyan);
    text-shadow: 
        0 0 10px var(--glow-cyan),
        0 0 20px var(--glow-cyan),
        0 0 40px var(--glow-cyan),
        0 0 80px var(--glow-cyan);
    animation: glowPulse 2s ease-in-out infinite alternate;
}

.header h1 .clash {
    color: var(--glow-pink);
    /* Removed font-style: italic; to make it straight */
    text-shadow: 
        0 0 10px var(--glow-pink),
        0 0 20px var(--glow-pink),
        0 0 40px var(--glow-pink),
        0 0 80px var(--glow-pink);
    animation: glowPulse 2s ease-in-out infinite alternate;
    animation-delay: 0.5s;
}

.header h1 .planner {
    color: var(--glow-purple);
    text-shadow: 
        0 0 10px var(--glow-purple),
        0 0 20px var(--glow-purple),
        0 0 40px var(--glow-purple),
        0 0 80px var(--glow-purple);
    animation: glowPulse 2s ease-in-out infinite alternate;
    animation-delay: 1s;
}

.header h1 .max {
    color: var(--glow-orange);
    text-shadow: 
        0 0 10px var(--glow-orange),
        0 0 20px var(--glow-orange),
        0 0 40px var(--glow-orange),
        0 0 80px var(--glow-orange);
    animation: glowPulse 2s ease-in-out infinite alternate;
    animation-delay: 1.5s;
}

@keyframes glowPulse {
    0% { filter: brightness(1); }
    100% { filter: brightness(1.2); }
}

.header .subtitle {
    color: var(--gray-400);
    font-size: 0.9rem;
    margin-bottom: 16px;
    text-transform: uppercase;
    letter-spacing: 6px;
    text-shadow: 0 0 10px rgba(255, 255, 255, 0.1);
}

.slogan-banner {
    background: linear-gradient(135deg, var(--primary), var(--secondary));
    color: white;
    padding: 10px 28px;
    border-radius: 25px;
    display: inline-block;
    font-size: 0.85rem;
    font-weight: 500;
    margin-bottom: 14px;
    box-shadow: 0 0 20px rgba(233, 30, 99, 0.4);
}

.author-text {
    color: var(--accent);
    font-size: 0.9rem;
    font-weight: 500;
    text-shadow: 0 0 10px rgba(0, 188, 212, 0.5);
}

.tabs-container {
    background: var(--gray-100);
    padding: 16px 24px;
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
}

.tab-btn {
    padding: 10px 24px;
    border: 2px solid var(--gray-300);
    background: var(--white);
    border-radius: 25px;
    cursor: pointer;
    font-family: inherit;
    font-size: 0.9rem;
    font-weight: 500;
    color: var(--text-secondary);
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    gap: 8px;
}

.tab-btn:hover {
    border-color: var(--primary);
    color: var(--primary);
}

.tab-btn.active {
    background: var(--primary);
    border-color: var(--primary);
    color: white;
}

.tab-btn .badge {
    background: var(--secondary);
    color: white;
    padding: 2px 10px;
    border-radius: 15px;
    font-size: 0.75rem;
    font-weight: 600;
}

.tab-btn.active .badge {
    background: white;
    color: var(--primary);
}

.main-content {
    background: var(--gray-50);
    min-height: calc(100vh - 300px);
    padding: 24px;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
}

.panel {
    display: none;
    animation: fadeIn 0.3s ease;
}

.panel.active {
    display: block;
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
}

.section-title {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 20px;
    color: var(--text-dark);
    font-size: 1.1rem;
    font-weight: 600;
}

.section-title .icon {
    font-size: 1.3rem;
}

.upload-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
    margin-bottom: 24px;
}

.upload-zone {
    border: 2px dashed var(--gray-300);
    border-radius: 12px;
    padding: 40px 24px;
    text-align: center;
    cursor: pointer;
    background: var(--white);
    transition: all 0.3s ease;
}

.upload-zone:hover {
    border-color: var(--primary);
    background: #fce4ec;
}

.upload-zone .icon {
    font-size: 3rem;
    margin-bottom: 12px;
    display: block;
}

.upload-zone h3 {
    font-size: 1rem;
    color: var(--text-dark);
    margin-bottom: 4px;
}

.upload-zone p {
    font-size: 0.85rem;
    color: var(--text-secondary);
}

.text-area-box {
    background: var(--white);
    border-radius: 12px;
    padding: 16px;
    border: 1px solid var(--gray-300);
}

.text-area-box label {
    display: block;
    font-weight: 500;
    margin-bottom: 10px;
    color: var(--text-dark);
}

textarea {
    width: 100%;
    height: 180px;
    padding: 12px;
    border: 1px solid var(--gray-300);
    border-radius: 8px;
    font-family: inherit;
    font-size: 0.9rem;
    resize: none;
    transition: border-color 0.3s;
}

textarea:focus {
    outline: none;
    border-color: var(--primary);
}

.file-chip {
    background: var(--primary);
    color: white;
    padding: 10px 20px;
    border-radius: 25px;
    display: inline-flex;
    align-items: center;
    gap: 10px;
    margin-top: 12px;
    font-size: 0.9rem;
}

.file-chip button {
    background: rgba(255,255,255,0.2);
    border: none;
    width: 24px;
    height: 24px;
    border-radius: 50%;
    cursor: pointer;
    color: white;
    font-size: 0.8rem;
}

.btn {
    padding: 12px 28px;
    border: none;
    border-radius: 8px;
    font-family: inherit;
    font-size: 0.9rem;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.3s ease;
    display: inline-flex;
    align-items: center;
    gap: 8px;
}

.btn-primary {
    background: var(--primary);
    color: white;
}

.btn-primary:hover {
    background: #c2185b;
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(233, 30, 99, 0.3);
}

.btn-secondary {
    background: var(--secondary);
    color: white;
}

.btn-secondary:hover {
    background: #7b1fa2;
}

.btn-outline {
    background: white;
    border: 2px solid var(--gray-300);
    color: var(--text-secondary);
}

.btn-outline:hover {
    border-color: var(--primary);
    color: var(--primary);
}

.btn-group {
    display: flex;
    gap: 12px;
    margin-top: 24px;
}

.search-box {
    position: relative;
    margin-bottom: 20px;
}

.search-box input {
    width: 100%;
    padding: 12px 16px 12px 44px;
    border: 1px solid var(--gray-300);
    border-radius: 8px;
    font-family: inherit;
    font-size: 0.9rem;
    background: var(--white);
}

.search-box input:focus {
    outline: none;
    border-color: var(--primary);
}

.search-box .search-icon {
    position: absolute;
    left: 14px;
    top: 50%;
    transform: translateY(-50%);
    color: var(--gray-500);
}

.subjects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 16px;
    max-height: 450px;
    overflow-y: auto;
    padding: 4px;
}

.subjects-grid::-webkit-scrollbar {
    width: 6px;
}
.subjects-grid::-webkit-scrollbar-thumb {
    background: var(--gray-400);
    border-radius: 3px;
}

.subject-card {
    background: var(--white);
    border: 1px solid var(--gray-300);
    border-radius: 10px;
    padding: 16px;
    cursor: pointer;
    transition: all 0.3s ease;
    position: relative;
    overflow: hidden;
}

.subject-card:hover {
    border-color: var(--primary);
    box-shadow: 0 4px 15px rgba(0,0,0,0.08);
}

.subject-card .code {
    color: var(--primary);
    font-weight: 600;
    font-size: 0.85rem;
    margin-bottom: 6px;
}

.subject-card .name {
    color: var(--text-dark);
    font-size: 0.95rem;
    font-weight: 500;
    margin-bottom: 12px;
    line-height: 1.4;
}

.subject-card .tags {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
}

.subject-card .tag {
    padding: 4px 12px;
    border-radius: 15px;
    font-size: 0.75rem;
    font-weight: 500;
}

.subject-card .tag.credits {
    background: #e3f2fd;
    color: #1976d2;
}

.subject-card .tag.sections {
    background: #f3e5f5;
    color: #7b1fa2;
}

.subject-card.selected {
    border-color: var(--success);
    background: linear-gradient(135deg, #e8f5e9, #c8e6c9);
    animation: selectBlink 0.5s ease;
}

.subject-card.selected .tag.selected-tag {
    background: var(--success);
    color: white;
}

@keyframes selectBlink {
    0% { transform: scale(1); box-shadow: 0 0 0 rgba(76, 175, 80, 0); }
    25% { transform: scale(1.02); box-shadow: 0 0 20px rgba(76, 175, 80, 0.5); }
    50% { transform: scale(0.98); box-shadow: 0 0 30px rgba(76, 175, 80, 0.7); }
    75% { transform: scale(1.01); box-shadow: 0 0 15px rgba(76, 175, 80, 0.4); }
    100% { transform: scale(1); box-shadow: 0 0 0 rgba(76, 175, 80, 0); }
}

.subject-card.deselecting {
    animation: deselectBlink 0.4s ease;
}

@keyframes deselectBlink {
    0% { transform: scale(1); }
    50% { transform: scale(0.95); opacity: 0.7; }
    100% { transform: scale(1); opacity: 1; }
}

.selection-bar {
    background: var(--accent);
    color: white;
    padding: 16px 24px;
    border-radius: 10px;
    margin-top: 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
}

.selection-bar .text {
    font-weight: 500;
    font-size: 1rem;
}

.selection-bar .count {
    font-weight: 700;
    font-size: 1.2rem;
}

.pref-section {
    background: var(--white);
    border: 1px solid var(--gray-300);
    border-radius: 10px;
    padding: 20px;
    margin-bottom: 20px;
}

.pref-section h3 {
    font-size: 1rem;
    color: var(--text-dark);
    margin-bottom: 8px;
    display: flex;
    align-items: center;
    gap: 8px;
}

.pref-section p {
    font-size: 0.85rem;
    color: var(--text-secondary);
    margin-bottom: 16px;
}

.day-grid, .time-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
}

.day-btn, .time-btn {
    padding: 10px 20px;
    background: var(--white);
    border: 2px solid var(--gray-300);
    border-radius: 8px;
    cursor: pointer;
    font-family: inherit;
    font-size: 0.85rem;
    font-weight: 500;
    color: var(--text-secondary);
    transition: all 0.3s ease;
}

.day-btn:hover {
    border-color: var(--danger);
    color: var(--danger);
}

.day-btn.selected {
    background: var(--danger);
    border-color: var(--danger);
    color: white;
    animation: selectBlink 0.4s ease;
}

.time-btn:hover {
    border-color: var(--primary);
    color: var(--primary);
}

.time-btn.selected {
    background: var(--primary);
    border-color: var(--primary);
    color: white;
    animation: selectBlink 0.4s ease;
}

.staff-list {
    max-height: 350px;
    overflow-y: auto;
}

.staff-row {
    display: flex;
    align-items: center;
    gap: 16px;
    padding: 14px;
    background: var(--gray-50);
    border: 1px solid var(--gray-200);
    border-radius: 8px;
    margin-bottom: 10px;
}

.staff-row .info {
    flex: 1;
}

.staff-row .info h4 {
    font-size: 0.9rem;
    color: var(--text-dark);
    font-weight: 600;
}

.staff-row .info .meta {
    font-size: 0.8rem;
    color: var(--text-secondary);
    margin-top: 4px;
}

.staff-row select {
    padding: 10px 14px;
    border: 1px solid var(--gray-300);
    border-radius: 6px;
    font-family: inherit;
    font-size: 0.85rem;
    min-width: 250px;
    cursor: pointer;
}

.staff-row select:focus {
    outline: none;
    border-color: var(--primary);
}

.tt-nav {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 24px;
    margin-bottom: 20px;
    background: var(--white);
    padding: 16px;
    border-radius: 10px;
    border: 1px solid var(--gray-300);
}

.tt-nav button {
    padding: 10px 24px;
    background: var(--white);
    border: 2px solid var(--primary);
    border-radius: 8px;
    color: var(--primary);
    font-family: inherit;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
}

.tt-nav button:hover:not(:disabled) {
    background: var(--primary);
    color: white;
}

.tt-nav button:disabled {
    opacity: 0.4;
    cursor: not-allowed;
}

.tt-nav .info {
    text-align: center;
}

.tt-nav .current {
    font-size: 1.3rem;
    font-weight: 700;
    color: var(--primary);
}

.tt-nav .total {
    font-size: 0.85rem;
    color: var(--text-secondary);
}

.stats-row {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
    gap: 12px;
    margin-bottom: 20px;
}

.stat-card {
    background: var(--white);
    border: 1px solid var(--gray-300);
    border-radius: 10px;
    padding: 16px;
    text-align: center;
}

.stat-card .icon {
    font-size: 1.3rem;
    margin-bottom: 8px;
}

.stat-card .value {
    font-size: 1.8rem;
    font-weight: 700;
    color: var(--primary);
}

.stat-card .label {
    font-size: 0.7rem;
    color: var(--text-secondary);
    text-transform: uppercase;
    letter-spacing: 1px;
}

.message {
    padding: 16px;
    border-radius: 8px;
    margin-bottom: 16px;
    border-left: 4px solid;
}

.message-info {
    background: #e3f2fd;
    border-color: #2196f3;
}

.message-warning {
    background: #fff3e0;
    border-color: #ff9800;
}

.message h4 {
    margin-bottom: 10px;
    font-size: 0.95rem;
}

.message ul {
    margin-left: 20px;
    font-size: 0.85rem;
}

.message li {
    margin-bottom: 6px;
}

.message strong {
    color: var(--primary);
}

.table-wrapper {
    overflow-x: auto;
    border-radius: 10px;
    border: 1px solid var(--gray-300);
}

table {
    width: 100%;
    border-collapse: collapse;
    min-width: 800px;
    background: var(--white);
}

th {
    background: var(--primary);
    color: white;
    padding: 14px 12px;
    font-size: 0.8rem;
    font-weight: 600;
    text-transform: uppercase;
}

th.leave-day {
    background: var(--danger);
}

td {
    border: 1px solid var(--gray-200);
    padding: 10px;
    text-align: center;
    height: 70px;
    font-size: 0.75rem;
    color: var(--text-secondary);
}

.time-cell {
    background: var(--gray-100);
    font-weight: 600;
    color: var(--text-dark);
}

.leave-cell {
    background: #ffebee;
    color: var(--danger);
    font-weight: 600;
}

.class-cell {
    background: #fce4ec;
    border-radius: 6px;
    padding: 8px;
}

.class-cell .course-code {
    font-weight: 700;
    color: var(--primary);
    font-size: 0.8rem;
}

.class-cell .staff {
    font-size: 0.7rem;
    color: var(--text-secondary);
    margin-top: 4px;
}

.class-cell .section {
    font-size: 0.65rem;
    color: var(--secondary);
    font-weight: 600;
    margin-top: 4px;
}

.footer {
    background: var(--navy);
    padding: 24px;
    text-align: center;
}

.footer-content {
    color: var(--gray-400);
    font-size: 0.85rem;
}

.footer-content .brand {
    display: inline-block;
    margin-bottom: 8px;
    font-weight: 700;
    letter-spacing: 2px;
}

.footer-content .brand .sec {
    color: var(--glow-cyan);
    text-shadow: 0 0 10px var(--glow-cyan);
}

.footer-content .brand .clash {
    color: var(--glow-pink);
    /* No italic style here anymore */
    text-shadow: 0 0 10px var(--glow-pink);
}

.footer-content .brand .planner {
    color: var(--glow-purple);
    text-shadow: 0 0 10px var(--glow-purple);
}

.footer-content .brand .max {
    color: var(--glow-orange);
    text-shadow: 0 0 10px var(--glow-orange);
}

.footer-content strong {
    color: var(--accent);
}

.loading {
    position: fixed;
    inset: 0;
    background: rgba(13, 27, 42, 0.95);
    display: none;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    gap: 20px;
    z-index: 1000;
}

.loading.show {
    display: flex;
}

.spinner {
    width: 50px;
    height: 50px;
    border: 4px solid var(--gray-600);
    border-top-color: var(--primary);
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
}

@keyframes spin {
    to { transform: rotate(360deg); }
}

.loading p {
    color: white;
    font-weight: 500;
}

.toast {
    position: fixed;
    bottom: 24px;
    right: 24px;
    padding: 14px 28px;
    border-radius: 8px;
    font-weight: 500;
    transform: translateY(100px);
    opacity: 0;
    transition: all 0.4s ease;
    z-index: 1000;
}

.toast.show {
    transform: translateY(0);
    opacity: 1;
}

.toast.success {
    background: var(--success);
    color: white;
}

.toast.error {
    background: var(--danger);
    color: white;
}

.modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(13, 27, 42, 0.9);
    display: none;
    justify-content: center;
    align-items: center;
    z-index: 1000;
    padding: 24px;
}

.modal-overlay.show {
    display: flex;
}

.modal {
    background: white;
    border-radius: 12px;
    padding: 28px;
    max-width: 450px;
    width: 100%;
}

.modal h3 {
    color: var(--danger);
    margin-bottom: 12px;
    text-align: center;
}

.modal p {
    color: var(--text-secondary);
    margin-bottom: 16px;
    text-align: center;
    font-size: 0.9rem;
}

.conflict-list {
    background: var(--gray-100);
    border-radius: 8px;
    padding: 12px;
    margin-bottom: 20px;
    max-height: 180px;
    overflow-y: auto;
}

.conflict-item {
    padding: 10px;
    background: #ffebee;
    border-radius: 6px;
    margin-bottom: 8px;
    font-size: 0.85rem;
    border-left: 3px solid var(--danger);
}

.conflict-item:last-child {
    margin-bottom: 0;
}

@media (max-width: 768px) {
    .upload-grid {
        grid-template-columns: 1fr;
    }
    .subjects-grid {
        grid-template-columns: 1fr;
    }
    .staff-row {
        flex-direction: column;
        align-items: stretch;
    }
    .staff-row select {
        min-width: 100%;
    }
    .tt-nav {
        flex-direction: column;
    }
    .header h1 {
        font-size: 1.5rem;
        letter-spacing: 2px;
    }
}
</style>
</head>
<body>
<header class="header">
    <div class="header-icon">
        <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
            <rect x="3" y="4" width="18" height="18" rx="2" ry="2" fill="none" stroke="white" stroke-width="2"/>
            <line x1="16" y1="2" x2="16" y2="6" stroke="white" stroke-width="2" stroke-linecap="round"/>
            <line x1="8" y1="2" x2="8" y2="6" stroke="white" stroke-width="2" stroke-linecap="round"/>
            <line x1="3" y1="10" x2="21" y2="10" stroke="white" stroke-width="2"/>
            <rect x="7" y="14" width="3" height="3" fill="white"/>
            <rect x="14" y="14" width="3" height="3" fill="white"/>
        </svg>
    </div>
    <h1>
        <span class="sec">SEC</span>
        <span class="clash">CLASH</span>
        <span class="planner">PLANNER</span>
        <span class="max">MAX</span>
    </h1>
    <p class="subtitle">Timetable Generator</p>
    <div class="slogan-banner">"Even small tries create big changes."</div>
    <p class="author-text">Prepared by <strong>MOHANRAJI D (ECE)</strong></p>
</header>

<div class="tabs-container">
    <button class="tab-btn active" data-step="1">📤 Upload</button>
    <button class="tab-btn" data-step="2">📚 Select <span class="badge" id="countBadge">0</span></button>
    <button class="tab-btn" data-step="3">⚙ Preferences</button>
    <button class="tab-btn" data-step="4">📅 Timetable</button>
</div>

<main class="main-content">
    <div class="container">
        <!-- Panel 1: Upload -->
        <div class="panel active" id="panel1">
            <h2 class="section-title"><span class="icon">📤</span> Upload Enrollment Data</h2>
            <div class="upload-grid">
                <div>
                    <div class="upload-zone" id="uploadZone">
                        <span class="icon">📁</span>
                        <h3>Upload PDF File</h3>
                        <p>Click to browse or drag & drop your enrollment PDF</p>
                    </div>
                    <input type="file" id="fileInput" accept=".pdf" hidden>
                    <div class="file-chip" id="fileChip" style="display:none">
                        <span>📄</span>
                        <span id="fileName"></span>
                        <button id="removeFile">✕</button>
                    </div>
                </div>
                <div class="text-area-box">
                    <label>Or Paste Text Data</label>
                    <textarea id="textInput" placeholder="Paste your enrollment data here..."></textarea>
                </div>
            </div>
            <div class="btn-group">
                <button class="btn btn-primary" id="parseBtn">🔍 Parse & Continue</button>
            </div>
        </div>

        <!-- Panel 2: Select Subjects -->
        <div class="panel" id="panel2">
            <h2 class="section-title"><span class="icon">📚</span> Select Your Subjects</h2>
            <div class="search-box">
                <span class="search-icon">🔍</span>
                <input type="text" id="searchInput" placeholder="Search subjects...">
            </div>
            <div class="subjects-grid" id="subjectsGrid"></div>
            <div class="selection-bar">
                <div class="text">Selected: <span class="count" id="selectedCount">0</span> subjects</div>
                <div class="text">Total Credits: <span class="count" id="selectedCredits">0</span></div>
            </div>
            <div class="btn-group">
                <button class="btn btn-outline" id="back1">← Back</button>
                <button class="btn btn-primary" id="next2">Next: Preferences →</button>
            </div>
        </div>

        <!-- Panel 3: Preferences -->
        <div class="panel" id="panel3">
            <h2 class="section-title"><span class="icon">⚙</span> Preferences</h2>
            
            <div class="pref-section">
                <h3>🚫 Leave Days</h3>
                <p>Select days you want to keep completely free</p>
                <div class="day-grid" id="dayGrid"></div>
                <div id="conflictAlert" style="margin-top:16px"></div>
            </div>

            <div class="pref-section">
                <h3>👨‍🏫 Section Preferences</h3>
                <p>Choose specific sections or let the system auto-select</p>
                <div class="staff-list" id="staffList"></div>
            </div>

            <div class="pref-section">
                <h3>⏰ Time Preference</h3>
                <p>When do you prefer classes?</p>
                <div class="time-grid" id="timeGrid"></div>
            </div>

            <div class="btn-group">
                <button class="btn btn-outline" id="back2">← Back</button>
                <button class="btn btn-primary" id="generateBtn">⚡ Generate Timetables</button>
            </div>
        </div>

        <!-- Panel 4: Results -->
        <div class="panel" id="panel4">
            <h2 class="section-title"><span class="icon">📅</span> Generated Timetables</h2>
            <div class="tt-nav">
                <button id="prevTT" disabled>← Prev</button>
                <div class="info">
                    <div class="current">Timetable <span id="currentNum">1</span></div>
                    <div class="total">of <span id="totalNum">1</span></div>
                </div>
                <button id="nextTT" disabled>Next →</button>
            </div>
            
            <div class="stats-row" id="statsRow"></div>
            <div id="messageArea"></div>
            <div class="table-wrapper"><table id="ttTable"></table></div>
            
            <div class="btn-group" style="justify-content:space-between">
                <button class="btn btn-outline" id="back3">← Settings</button>
                <button class="btn btn-secondary" id="downloadBtn">📥 Download All PDF</button>
                <button class="btn btn-primary" id="resetBtn">🔄 New Session</button>
            </div>
        </div>
    </div>
</main>

<footer class="footer">
    <div class="footer-content">
        <div class="brand">
            <span class="sec">SEC</span>
            <span class="clash">CLASH</span>
            <span class="planner">PLANNER</span>
            <span class="max">MAX</span>
        </div>
        <br>
        Prepared by <strong>MOHANRAJI D (ECE)</strong> | "Even small tries create big changes."
    </div>
</footer>

<div class="modal-overlay" id="conflictModal">
    <div class="modal">
        <h3>⚠ Conflict Detected</h3>
        <p>These subjects only have sections on your leave days:</p>
        <div class="conflict-list" id="conflictList"></div>
        <div class="btn-group" style="justify-content:center">
            <button class="btn btn-outline" id="removeLeaveBtn">Remove Leave</button>
            <button class="btn btn-primary" id="skipSubjectsBtn">Skip These</button>
        </div>
    </div>
</div>

<div class="loading" id="loading">
    <div class="spinner"></div>
    <p>Generating timetables...</p>
</div>

<div class="toast" id="toast"></div>

<script>
const APP = {
    courses: [],
    selected: [],
    prefs: { section: {}, leaveDays: [], timePref: 'none' },
    conflicts: [],
    allTimetables: [],
    currentIndex: 0
};

const DAYS = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'];
const SLOTS = [];
for (let h = 8; h < 18; h++) {
    SLOTS.push({ start: `${String(h).padStart(2, '0')}:00`, label: `${h}:00 - ${h+1}:00` });
}

const $ = id => document.getElementById(id);

const toast = (msg, type = 'success') => {
    const t = $('toast');
    t.textContent = msg;
    t.className = `toast ${type} show`;
    setTimeout(() => t.classList.remove('show'), 3000);
};

const showLoading = () => $('loading').classList.add('show');
const hideLoading = () => $('loading').classList.remove('show');

function updateCredits() {
    const total = APP.selected.reduce((sum, c) => sum + (c.credits || 0), 0);
    $('selectedCredits').textContent = total;
}

function goToStep(n) {
    document.querySelectorAll('.tab-btn').forEach((t, i) => t.classList.toggle('active', i + 1 === n));
    document.querySelectorAll('.panel').forEach((p, i) => p.classList.toggle('active', i + 1 === n));
}

function extractTimes(str) {
    const slots = [];
    // Helper to fix common spacing issues like "1 3:00" -> "13:00" if needed, 
    // but primarily looks for HH:MM pattern
    str = str.replace(/1\s+(\d):00/g, '1$100'); 
    for (let i = 0; i < 5; i++) {
        str = str.replace(/(\d{2}:\d{2})(\d{2}:\d{2})/g, '$1 $2');
    }
    const pattern = /(\d{1,2}:\d{2})\s*-\s*(\d{1,2}:\d{2})/g;
    let match;
    while ((match = pattern.exec(str)) !== null) {
        let start = match[1], end = match[2];
        if (start.length === 4) start = '0' + start;
        if (end.length === 4) end = '0' + end;
        slots.push({ start, end });
    }
    return slots;
}

function parseText(text) {
    const courses = [];
    // Correct common OCR or text paste spacing errors
    text = text.replace(/1\s+000/g, '1000')
               .replace(/1\s+100/g, '1100')
               .replace(/1\s+200/g, '1200')
               .replace(/1\s+300/g, '1300')
               .replace(/1\s+400/g, '1400')
               .replace(/1\s+500/g, '1500')
               .replace(/1\s+600/g, '1600')
               .replace(/1\s+700/g, '1700');
               
    const parts = text.split(/(\d{2}[A-Z]{2}\d{2,3})\s*\[(\d+)\s*Credits?\]/gi);
    
    for (let i = 1; i < parts.length; i += 3) {
        const course = parseCourse(parts[i], parseInt(parts[i+1]), parts[i+2] || '');
        if (course && course.sections.length > 0) courses.push(course);
    }
    return courses;
}

function parseCourse(code, credits, content) {
    const lines = content.split('\n').map(l => l.trim()).filter(l => l);
    const course = { code, credits, name: '', sections: [] };
    
    let foundOverview = false;
    for (const line of lines) {
        if (line.toLowerCase().includes('overview')) { foundOverview = true; continue; }
        if (foundOverview && line.length > 3 && !line.match(/^UG\s*-/i) && !line.includes('Date:')) {
            course.name = line; break;
        }
    }

    let currentSection = null, currentDay = null;
    
    for (let idx = 0; idx < lines.length; idx++) {
        const line = lines[idx];
        // Match Section like "UG - 1, T1 - A1"
        const secMatch = line.match(/UG\s*-\s*\d+,?\s*(T\d+-[A-Z0-9]+),?\s*(?:([A-Z]+)\s*-\s*)?(.+)/i);
        
        if (secMatch) {
            if (currentSection && currentSection.schedule.length > 0) course.sections.push(currentSection);
            
            const staffName = secMatch[3].trim().replace(/\([^)]*\)/g, '').trim();
            currentSection = { 
                code: secMatch[1].trim(), 
                staff: staffName, 
                schedule: [] 
            };
            currentDay = null; 
            continue;
        }

        const dayMatch = line.match(/^(Monday|Tuesday|Wednesday|Thursday|Friday|Saturday):\s*(.*)$/i);
        if (dayMatch && currentSection) {
            currentDay = dayMatch[1];
            const times = extractTimes(dayMatch[2] || '');
            times.forEach(t => currentSection.schedule.push({ day: currentDay, start: t.start, end: t.end }));
            
            let nextIdx = idx + 1;
            while (nextIdx < lines.length) {
                const nextLine = lines[nextIdx];
                if (nextLine.match(/^(Monday|Tuesday|Wednesday|Thursday|Friday|Saturday):/i) || 
                    nextLine.match(/^UG\s*-/i) || nextLine.match(/^Date:/i)) break;
                
                const contTimes = extractTimes(nextLine);
                if (contTimes.length > 0) {
                    contTimes.forEach(t => currentSection.schedule.push({ day: currentDay, start: t.start, end: t.end }));
                    idx = nextIdx; nextIdx++;
                } else break;
            }
        }
    }
    
    if (currentSection && currentSection.schedule.length > 0) course.sections.push(currentSection);
    return course;
}

async function parsePDF(file) {
    const buffer = await file.arrayBuffer();
    pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
    
    const pdf = await pdfjsLib.getDocument({ data: buffer }).promise;
    let text = '';
    
    for (let i = 1; i <= pdf.numPages; i++) {
        const page = await pdf.getPage(i);
        const content = await page.getTextContent();
        let lastY = null;
        for (const item of content.items) {
            if (lastY !== null && Math.abs(item.transform[5] - lastY) > 5) text += '\n';
            text += item.str;
            lastY = item.transform[5];
        }
        text += '\n\n';
    }
    return parseText(text);
}

$('uploadZone').onclick = () => $('fileInput').click();
$('uploadZone').ondragover = e => e.preventDefault();
$('uploadZone').ondrop = async e => { e.preventDefault(); if (e.dataTransfer.files[0]) await handleFile(e.dataTransfer.files[0]); };
$('fileInput').onchange = async e => { if (e.target.files[0]) await handleFile(e.target.files[0]); };

async function handleFile(file) {
    showLoading();
    try {
        $('fileName').textContent = file.name;
        $('fileChip').style.display = 'inline-flex';
        APP.courses = await parsePDF(file);
        $('countBadge').textContent = APP.courses.length;
        toast(`Found ${APP.courses.length} subjects!`);
    } catch (err) {
        console.error(err);
        toast('Error parsing PDF', 'error');
    }
    hideLoading();
}

$('removeFile').onclick = () => {
    $('fileInput').value = '';
    $('fileChip').style.display = 'none';
    APP.courses = [];
    $('countBadge').textContent = '0';
};

$('parseBtn').onclick = () => {
    if ($('textInput').value.trim() && !APP.courses.length) {
        APP.courses = parseText($('textInput').value);
        $('countBadge').textContent = APP.courses.length;
    }
    if (!APP.courses.length) { toast('No subjects found!', 'error'); return; }
    renderSubjects();
    goToStep(2);
};

function renderSubjects() {
    $('subjectsGrid').innerHTML = APP.courses.map(c => `
        <div class="subject-card" data-code="${c.code}">
            <div class="code">${c.code}</div>
            <div class="name">${c.name || 'N/A'}</div>
            <div class="tags">
                <span class="tag credits">${c.credits} Credits</span>
                <span class="tag sections">${c.sections.length} Sections</span>
            </div>
        </div>
    `).join('');
    
    $('subjectsGrid').querySelectorAll('.subject-card').forEach(card => {
        card.onclick = () => {
            if (card.classList.contains('selected')) {
                card.classList.add('deselecting');
                setTimeout(() => {
                    card.classList.remove('selected', 'deselecting');
                    updateCount();
                }, 400);
            } else {
                card.classList.add('selected');
                updateCount();
            }
        };
    });
}

function updateCount() {
    APP.selected = Array.from(document.querySelectorAll('.subject-card.selected'))
        .map(c => APP.courses.find(x => x.code === c.dataset.code));
    $('selectedCount').textContent = APP.selected.length;
    updateCredits();
}

$('searchInput').oninput = e => {
    const q = e.target.value.toLowerCase();
    document.querySelectorAll('.subject-card').forEach(c => {
        const match = c.dataset.code.toLowerCase().includes(q) || 
                      c.querySelector('.name').textContent.toLowerCase().includes(q);
        c.style.display = match ? '' : 'none';
    });
};

$('back1').onclick = () => goToStep(1);
$('next2').onclick = () => {
    if (!APP.selected.length) { toast('Select at least one subject!', 'error'); return; }
    renderPreferences();
    goToStep(3);
};

function renderPreferences() {
    $('dayGrid').innerHTML = DAYS.map(d => `<button class="day-btn" data-day="${d}">${d}</button>`).join('');
    
    document.querySelectorAll('#dayGrid .day-btn').forEach(btn => {
        btn.onclick = function() {
            this.classList.toggle('selected');
            APP.prefs.leaveDays = Array.from(document.querySelectorAll('#dayGrid .day-btn.selected')).map(b => b.dataset.day);
            checkConflicts();
            renderStaffList();
        };
    });
    
    renderStaffList();
    
    $('timeGrid').innerHTML = `
        <button class="time-btn selected" data-time="none">❌ No Preference</button>
        <button class="time-btn" data-time="dayscholar">☀️ Day Scholar (8-10 AM)</button>
        <button class="time-btn" data-time="hosteller">🌙 Hosteller (3-5 PM)</button>
    `;
    
    document.querySelectorAll('#timeGrid .time-btn').forEach(btn => {
        btn.onclick = function() {
            document.querySelectorAll('#timeGrid .time-btn').forEach(b => b.classList.remove('selected'));
            this.classList.add('selected');
            APP.prefs.timePref = this.dataset.time;
        };
    });
}

function checkConflicts() {
    const leave = APP.prefs.leaveDays;
    APP.conflicts = [];
    if (leave.length === 0) { $('conflictAlert').innerHTML = ''; return; }
    
    APP.selected.forEach(sub => {
        // Collect all possible day sets for this subject across all sections
        const allDays = sub.sections.map(sec => [...new Set(sec.schedule.map(s => s.day))]);
        // Check if ANY section is compatible with leave days (has NO classes on leave days)
        const hasAvailable = allDays.some(days => !days.some(d => leave.includes(d)));
        
        if (!hasAvailable) {
            APP.conflicts.push({ code: sub.code, name: sub.name, credits: sub.credits });
        }
    });
    
    if (APP.conflicts.length > 0) {
        $('conflictAlert').innerHTML = `
            <div class="message message-warning">
                <h4>⚠ ${APP.conflicts.length} subject(s) conflict with leave days</h4>
                <ul>${APP.conflicts.map(c => `<li><strong>${c.code}</strong> (${c.credits} Credits)</li>`).join('')}</ul>
            </div>
        `;
    } else {
        $('conflictAlert').innerHTML = '';
    }
}

function renderStaffList() {
    const leave = APP.prefs.leaveDays;
    $('staffList').innerHTML = APP.selected.map(sub => {
        const analysis = sub.sections.map(sec => {
            const days = [...new Set(sec.schedule.map(s => s.day))];
            const hasConflict = days.some(d => leave.includes(d));
            return { code: sec.code, staff: sec.staff, days, hasConflict };
        });
        
        const available = analysis.filter(s => !s.hasConflict);
        const isConflict = APP.conflicts.some(c => c.code === sub.code);
        
        return `
            <div class="staff-row" style="${isConflict ? 'opacity:0.5' : ''}">
                <div class="info">
                    <h4>${sub.code}</h4>
                    <div class="meta">${sub.name || 'N/A'} • ${sub.credits} Credits</div>
                </div>
                <select data-code="${sub.code}" ${isConflict ? 'disabled' : ''}>
                    <option value="">🔄 Auto Select</option>
                    ${analysis.map(s => `
                        <option value="${s.code}" ${s.hasConflict && available.length ? 'disabled' : ''}>
                            ${s.hasConflict ? '⚠' : '✓'} ${s.code} | ${s.staff}
                        </option>
                    `).join('')}
                </select>
            </div>
        `;
    }).join('');
}

$('back2').onclick = () => goToStep(2);
$('generateBtn').onclick = () => {
    if (APP.conflicts.length > 0) {
        $('conflictList').innerHTML = APP.conflicts.map(c => `
            <div class="conflict-item"><strong>${c.code}</strong> (${c.credits} Credits)</div>
        `).join('');
        $('conflictModal').classList.add('show');
    } else {
        generateAllTimetables();
    }
};

$('removeLeaveBtn').onclick = () => {
    APP.prefs.leaveDays = [];
    document.querySelectorAll('#dayGrid .day-btn').forEach(b => b.classList.remove('selected'));
    APP.conflicts = [];
    $('conflictAlert').innerHTML = '';
    renderStaffList();
    $('conflictModal').classList.remove('show');
    toast('Leave days removed!');
};

$('skipSubjectsBtn').onclick = () => {
    $('conflictModal').classList.remove('show');
    generateAllTimetables();
};

function generateAllTimetables() {
    showLoading();
    APP.prefs.section = {};
    document.querySelectorAll('#staffList select').forEach(sel => {
        if (sel.value) APP.prefs.section[sel.dataset.code] = sel.value;
    });
    
    const leave = APP.prefs.leaveDays;
    // Only schedule subjects that are NOT in conflict
    const schedulable = APP.selected.filter(sub => !APP.conflicts.some(c => c.code === sub.code));
    
    const subjectSections = schedulable.map(sub => {
        const available = sub.sections.filter(sec => {
            const days = [...new Set(sec.schedule.map(s => s.day))];
            return !days.some(d => leave.includes(d));
        });
        // If user forced skip, we might have empty available, so fallback to all sections (though theory says we filtered schedulable)
        return { subject: sub, sections: available.length > 0 ? available : sub.sections };
    });
    
    APP.allTimetables = [];
    
    function generateCombinations(idx, currentSelection) {
        if (idx === subjectSections.length) {
            const result = buildTimetable(currentSelection, leave);
            if (result.valid) APP.allTimetables.push(result);
            return;
        }
        if (APP.allTimetables.length >= 100) return;
        
        const { subject, sections } = subjectSections[idx];
        const preferred = APP.prefs.section[subject.code];
        
        // Sort sections: preferred first
        const sorted = [...sections].sort((a, b) => {
            if (preferred && a.code === preferred) return -1;
            if (preferred && b.code === preferred) return 1;
            return 0;
        });
        
        for (const section of sorted) {
            if (APP.allTimetables.length >= 100) break;
            generateCombinations(idx + 1, [...currentSelection, { subject, section }]);
        }
    }
    
    generateCombinations(0, []);
    
    if (APP.prefs.timePref !== 'none') {
        APP.allTimetables.sort((a, b) => b.timeScore - a.timeScore);
    }
    
    APP.currentIndex = 0;
    hideLoading();
    
    if (APP.allTimetables.length === 0) {
        toast('No valid timetables found. Please try changing your leave preferences.', 'error');
    } else {
        toast(`Found ${APP.allTimetables.length} timetables!`);
        updateNavigator();
        displayCurrentTimetable();
        goToStep(4);
    }
}

function buildTimetable(selection, leave) {
    const timetable = {};
    DAYS.forEach(d => { timetable[d] = {}; SLOTS.forEach(s => timetable[d][s.start] = null); });
    
    const usedSlots = new Set();
    const scheduled = [];
    let valid = true;
    let timeScore = 0;
    
    for (const { subject, section } of selection) {
        let hasClash = false;
        for (const slot of section.schedule) {
            const key = `${slot.day}-${slot.start}`;
            if (usedSlots.has(key)) { hasClash = true; break; }
        }
        if (hasClash) { valid = false; break; }
        
        for (const slot of section.schedule) {
            const key = `${slot.day}-${slot.start}`;
            usedSlots.add(key);
            timetable[slot.day][slot.start] = { 
                code: subject.code, 
                staff: section.staff, 
                section: section.code 
            };
            
            const hour = parseInt(slot.start);
            if (APP.prefs.timePref === 'dayscholar' && hour >= 8 && hour < 10) timeScore += 10;
            if (APP.prefs.timePref === 'hosteller' && hour >= 15 && hour < 17) timeScore += 10;
        }
        
        scheduled.push({ 
            code: subject.code, 
            section: section.code, 
            staff: section.staff,
            credits: subject.credits,
            slots: section.schedule.length 
        });
    }
    
    return { valid, timetable, scheduled, leaveDays: leave, timeScore };
}

function updateNavigator() {
    $('currentNum').textContent = APP.currentIndex + 1;
    $('totalNum').textContent = APP.allTimetables.length;
    $('prevTT').disabled = APP.currentIndex === 0;
    $('nextTT').disabled = APP.currentIndex >= APP.allTimetables.length - 1;
}

$('prevTT').onclick = () => {
    if (APP.currentIndex > 0) {
        APP.currentIndex--;
        updateNavigator();
        displayCurrentTimetable();
    }
};

$('nextTT').onclick = () => {
    if (APP.currentIndex < APP.allTimetables.length - 1) {
        APP.currentIndex++;
        updateNavigator();
        displayCurrentTimetable();
    }
};

function displayCurrentTimetable() {
    const result = APP.allTimetables[APP.currentIndex];
    if (!result) return;
    
    const { timetable, scheduled, leaveDays } = result;
    
    let totalClasses = 0;
    DAYS.forEach(d => {
        Object.values(timetable[d]).forEach(slot => { if (slot) totalClasses++; });
    });
    
    const scheduledCredits = scheduled.reduce((sum, c) => sum + (c.credits || 0), 0);
    
    $('statsRow').innerHTML = `
        <div class="stat-card"><span class="icon">📚</span><div class="value">${APP.selected.length}</div><div class="label">Selected</div></div>
        <div class="stat-card"><span class="icon">✅</span><div class="value">${scheduled.length}</div><div class="label">Scheduled</div></div>
        <div class="stat-card"><span class="icon">⭐</span><div class="value">${scheduledCredits}</div><div class="label">Credits</div></div>
        <div class="stat-card"><span class="icon">📅</span><div class="value">${totalClasses}</div><div class="label">Classes/Week</div></div>
    `;
    
    let messageHtml = '';
    if (scheduled.length > 0) {
        messageHtml += `<div class="message message-info"><h4>📋 Scheduled Subjects</h4><ul>
            ${scheduled.map(s => `<li><strong>${s.code}</strong>: ${s.section} | ${s.staff}</li>`).join('')}
        </ul></div>`;
    }
    if (APP.conflicts.length > 0) {
        messageHtml += `<div class="message message-warning"><h4>⚠ Skipped Subjects</h4><ul>
            ${APP.conflicts.map(c => `<li><strong>${c.code}</strong> (${c.credits} Credits)</li>`).join('')}
        </ul></div>`;
    }
    $('messageArea').innerHTML = messageHtml;
    
    let tableHtml = '<thead><tr><th>Time</th>';
    DAYS.forEach(day => {
        tableHtml += `<th class="${leaveDays.includes(day) ? 'leave-day' : ''}">${day}${leaveDays.includes(day) ? ' 🚫' : ''}</th>`;
    });
    tableHtml += '</tr></thead><tbody>';
    
    SLOTS.forEach(slot => {
        tableHtml += `<tr><td class="time-cell">${slot.label}</td>`;
        DAYS.forEach(day => {
            const classInfo = timetable[day][slot.start];
            if (classInfo) {
                tableHtml += `<td><div class="class-cell">
                    <div class="course-code">${classInfo.code}</div>
                    <div class="staff">${classInfo.staff}</div>
                    <div class="section">${classInfo.section}</div>
                </div></td>`;
            } else if (leaveDays.includes(day)) {
                tableHtml += `<td class="leave-cell">LEAVE</td>`;
            } else {
                tableHtml += `<td>-</td>`;
            }
        });
        tableHtml += '</tr>';
    });
    tableHtml += '</tbody>';
    $('ttTable').innerHTML = tableHtml;
}

$('back3').onclick = () => goToStep(3);
$('resetBtn').onclick = () => {
    APP.courses = [];
    APP.selected = [];
    APP.prefs = { section: {}, leaveDays: [], timePref: 'none' };
    APP.conflicts = [];
    APP.allTimetables = [];
    APP.currentIndex = 0;
    $('fileInput').value = '';
    $('fileChip').style.display = 'none';
    $('countBadge').textContent = '0';
    goToStep(1);
};

$('downloadBtn').onclick = () => {
    if (APP.allTimetables.length === 0) return;
    const { jsPDF } = window.jspdf;
    const doc = new jsPDF('landscape');
    
    APP.allTimetables.forEach((result, index) => {
        if (index > 0) doc.addPage();
        
        doc.setFillColor(233, 30, 99);
        doc.rect(0, 0, 297, 22, 'F');
        doc.setTextColor(255, 255, 255);
        doc.setFontSize(16);
        doc.setFont('helvetica', 'bold');
        doc.text('SEC CLASH PLANNER MAX', 148.5, 10, { align: 'center' });
        doc.setFontSize(10);
        doc.text(`Timetable ${index + 1} of ${APP.allTimetables.length}`, 148.5, 18, { align: 'center' });
        
        doc.setTextColor(50, 50, 50);
        doc.setFontSize(9);
        doc.setFont('helvetica', 'normal');
        const totalCredits = result.scheduled.reduce((s, c) => s + (c.credits || 0), 0);
        doc.text(`Credits: ${totalCredits} | Prepared by: MOHANRAJI D (ECE)`, 148.5, 30, { align: 'center' });
        
        const headers = ['Time', ...DAYS];
        const body = SLOTS.map(slot => {
            const row = [slot.label];
            DAYS.forEach(day => {
                const c = result.timetable[day][slot.start];
                row.push(c ? `${c.code}\n${c.staff}` : '-');
            });
            return row;
        });
        
        doc.autoTable({
            head: [headers],
            body,
            startY: 36,
            theme: 'grid',
            headStyles: { fillColor: [233, 30, 99], fontSize: 8 },
            bodyStyles: { fontSize: 7, halign: 'center' },
            columnStyles: { 0: { fontStyle: 'bold', fillColor: [245, 245, 245] } }
        });
        
        const pageHeight = doc.internal.pageSize.height;
        doc.setFillColor(13, 27, 42);
        doc.rect(0, pageHeight - 10, 297, 10, 'F');
        doc.setTextColor(0, 188, 212);
        doc.setFontSize(9);
        doc.text('SEC CLASH PLANNER MAX | Prepared by MOHANRAJI D (ECE) | "Even small tries create big changes."', 148.5, pageHeight - 4, { align: 'center' });
    });
    
    doc.save(`SEC-Clash-Planner-Timetables-${APP.allTimetables.length}.pdf`);
    toast(`Downloaded ${APP.allTimetables.length} timetables!`);
};

document.querySelectorAll('.tab-btn').forEach(tab => {
    tab.addEventListener('click', () => {
        const step = parseInt(tab.dataset.step);
        if (step === 1) goToStep(1);
        else if (step === 2 && APP.courses.length) goToStep(2);
        else if (step === 3 && APP.selected.length) goToStep(3);
        else if (step === 4 && APP.allTimetables.length) goToStep(4);
    });
});
</script>
</body>
</html>
