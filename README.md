<!DOCTYPE html>
<html lang="vi" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>StudyFlow VN — Làm được, phải làm được, chắc chắn làm được.</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <style>
    :root {
      --primary: #2563EB;
      --primary-hover: #1D4ED8;
      --primary-light: #EFF6FF;
      --accent: #0EA5E9;
      --navy: #0F172A;
      --bg: #F1F5F9;
      --surface: #FFFFFF;
      --surface-2: #F8FAFC;
      --text: #0F172A;
      --text-muted: #475569;
      --border: #E2E8F0;
      --success: #10B981;
      --warning: #F59E0B;
      --danger: #EF4444;
      --shadow: 0 4px 20px -2px rgba(15, 23, 42, 0.06);
      --radius: 14px;
    }

    [data-theme="dark"] {
      --primary: #3B82F6;
      --primary-hover: #2563EB;
      --primary-light: rgba(59, 130, 246, 0.16);
      --accent: #38BDF8;
      --bg: #090E1A;
      --surface: #0F172A;
      --surface-2: #1E293B;
      --text: #F8FAFC;
      --text-muted: #94A3B8;
      --border: #1E293B;
      --shadow: 0 8px 28px -4px rgba(0, 0, 0, 0.45);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Be Vietnam Pro', sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.55;
      min-height: 100vh;
      transition: background 0.25s, color 0.25s;
    }
    .mono { font-family: 'JetBrains Mono', monospace; }

    /* Global System Banner */
    .sys-banner {
      padding: 10px 20px;
      text-align: center;
      font-size: 0.88rem;
      font-weight: 600;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      background: linear-gradient(90deg, #1E3A8A, #2563EB, #0284C7);
      color: #fff;
    }
    .sys-banner.warning { background: linear-gradient(90deg, #B45309, #D97706); }
    .sys-banner.urgent { background: linear-gradient(90deg, #991B1B, #DC2626); }

    /* Buttons & Inputs */
    button {
      font-family: inherit;
      cursor: pointer;
      border: none;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.88rem;
      padding: 9px 15px;
      transition: all 0.18s ease;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }
    button:active { transform: scale(0.98); }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-primary:hover { background: var(--primary-hover); }
    .btn-ocean { background: linear-gradient(135deg, #2563EB, #0EA5E9); color: #fff; }
    .btn-ocean:hover { opacity: 0.94; }
    .btn-outline {
      background: var(--surface);
      color: var(--text);
      border: 1px solid var(--border);
    }
    .btn-outline:hover { border-color: var(--primary); color: var(--primary); }
    .btn-soft { background: var(--primary-light); color: var(--primary); }
    .btn-soft:hover { background: var(--primary); color: #fff; }
    .btn-success { background: #10B981; color: #fff; }
    .btn-warning { background: #F59E0B; color: #fff; }
    .btn-danger { background: #EF4444; color: #fff; }
    .btn-sm { padding: 6px 11px; font-size: 0.8rem; border-radius: 8px; }

    input, select, textarea {
      font-family: inherit;
      font-size: 0.9rem;
      padding: 10px 13px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      width: 100%;
      outline: none;
      transition: border-color 0.18s;
    }
    input:focus, select:focus, textarea:focus { border-color: var(--primary); }

    /* Auth Screen */
    .auth-wrapper {
      min-height: calc(100vh - 42px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      background: radial-gradient(circle at top right, rgba(14,165,233,0.16), transparent 45%),
                  radial-gradient(circle at bottom left, rgba(37,99,235,0.16), transparent 45%);
    }
    .auth-card {
      width: 100%;
      max-width: 470px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 32px;
      box-shadow: var(--shadow);
    }
    .brand-logo {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 10px;
    }
    .brand-icon {
      width: 46px;
      height: 46px;
      border-radius: 14px;
      background: linear-gradient(135deg, #2563EB, #0EA5E9);
      color: #fff;
      display: grid;
      place-items: center;
      font-size: 1.4rem;
      font-weight: 800;
      box-shadow: 0 6px 16px rgba(37,99,235,0.35);
    }
    .slogan-pill {
      display: inline-block;
      background: var(--primary-light);
      color: var(--primary);
      font-weight: 700;
      font-size: 0.84rem;
      padding: 6px 12px;
      border-radius: 999px;
      margin-bottom: 18px;
      border: 1px solid rgba(37,99,235,0.2);
    }
    .auth-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      background: var(--surface-2);
      padding: 5px;
      border-radius: 12px;
      margin-bottom: 18px;
    }
    .auth-tab {
      background: transparent;
      color: var(--text-muted);
      padding: 8px;
      border-radius: 9px;
    }
    .auth-tab.active {
      background: var(--surface);
      color: var(--primary);
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
    }
    .form-group { margin-bottom: 14px; }
    .form-group label {
      display: block;
      font-size: 0.83rem;
      font-weight: 600;
      margin-bottom: 5px;
      color: var(--text-muted);
    }

    /* App Layout */
    .app-header {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      padding: 12px 24px;
      position: sticky;
      top: 0;
      z-index: 40;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
    }
    .header-left {
      display: flex;
      align-items: center;
      gap: 14px;
    }
    .user-chip {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 5px 12px 5px 6px;
      background: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 999px;
      cursor: pointer;
    }
    .avatar-img {
      width: 36px;
      height: 36px;
      border-radius: 50%;
      object-fit: cover;
      background: var(--primary-light);
      border: 2px solid var(--primary);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 1.2rem;
    }
    .header-right {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .nav-bar {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      padding: 8px 24px;
      display: flex;
      gap: 8px;
      overflow-x: auto;
    }
    .nav-btn {
      background: transparent;
      color: var(--text-muted);
      padding: 9px 14px;
      border-radius: 10px;
      white-space: nowrap;
    }
    .nav-btn:hover { background: var(--surface-2); color: var(--text); }
    .nav-btn.active {
      background: var(--primary);
      color: #fff;
    }

    .container {
      max-width: 1320px;
      margin: 0 auto;
      padding: 22px 20px 60px;
    }

    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(360px, 1fr)); gap: 18px; }
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 18px; }
    .grid-4 { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 14px; }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--shadow);
    }
    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }
    .card-title { font-size: 1.04rem; font-weight: 700; display: flex; align-items: center; gap: 8px; }

    .stat-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    .stat-val { font-size: 1.65rem; font-weight: 800; color: var(--primary); }
    .stat-lbl { font-size: 0.82rem; color: var(--text-muted); font-weight: 600; }

    /* Pomodoro Timer */
    .timer-display {
      font-size: 4.2rem;
      font-weight: 800;
      text-align: center;
      letter-spacing: -2px;
      color: var(--primary);
      margin: 14px 0;
    }
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
    }
    .badge-blue { background: var(--primary-light); color: var(--primary); }
    .badge-green { background: rgba(16, 185, 129, 0.14); color: #059669; }
    .badge-amber { background: rgba(245, 158, 11, 0.16); color: #D97706; }
    .badge-red { background: rgba(239, 68, 68, 0.14); color: #DC2626; }

    /* Task & List Items */
    .list-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 14px;
      border: 1px solid var(--border);
      border-radius: 12px;
      background: var(--surface-2);
      margin-bottom: 10px;
    }
    .list-item.done { opacity: 0.65; }
    .list-item.done .item-title { text-decoration: line-through; }

    /* Streak Milestones */
    .milestone-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
      gap: 10px;
    }
    .milestone-card {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 10px;
      text-align: center;
      background: var(--surface-2);
      opacity: 0.55;
      transition: 0.2s;
    }
    .milestone-card.unlocked {
      opacity: 1;
      border-color: var(--primary);
      background: linear-gradient(180deg, var(--primary-light), var(--surface));
      box-shadow: 0 4px 12px rgba(37,99,235,0.14);
    }

    /* 365-Day Heatmap */
    .heatmap-wrap { overflow-x: auto; padding-bottom: 8px; }
    .heatmap-grid {
      display: grid;
      grid-template-rows: repeat(7, 13px);
      grid-auto-flow: column;
      gap: 3px;
      width: max-content;
    }
    .hm-cell {
      width: 13px;
      height: 13px;
      border-radius: 3px;
      background: var(--border);
      cursor: pointer;
    }
    .hm-l1 { background: #BAE6FD; }
    .hm-l2 { background: #38BDF8; }
    .hm-l3 { background: #2563EB; }
    .hm-l4 { background: #1E3A8A; }
    .hm-shield { outline: 2px solid #F59E0B; }

    /* Flashcard 3D */
    .fc-box {
      min-height: 190px;
      border: 2px solid var(--primary);
      border-radius: 16px;
      padding: 24px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      background: linear-gradient(135deg, var(--surface), var(--primary-light));
      cursor: pointer;
      margin: 14px 0;
    }

    /* Avatar Picker Grid */
    .avatar-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(84px, 1fr));
      gap: 10px;
    }
    .avatar-option {
      border: 2px solid var(--border);
      border-radius: 12px;
      padding: 10px 6px;
      text-align: center;
      cursor: pointer;
      background: var(--surface-2);
    }
    .avatar-option.selected {
      border-color: var(--primary);
      background: var(--primary-light);
    }

    /* Zen Mode Overlay */
    .zen-overlay {
      position: fixed;
      inset: 0;
      z-index: 100;
      background: radial-gradient(circle at center, #0F172A, #020617);
      color: #F8FAFC;
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px;
      text-align: center;
    }
    .zen-overlay.active { display: flex; }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.65);
      z-index: 90;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .modal-backdrop.active { display: flex; }
    .modal-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      width: 100%;
      max-width: 560px;
      max-height: 90vh;
      overflow-y: auto;
      padding: 24px;
      box-shadow: var(--shadow);
    }

    /* Admin Table */
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 0.86rem; }
    th, td {
      padding: 11px 12px;
      border-bottom: 1px solid var(--border);
      text-align: left;
      vertical-align: middle;
    }
    th { background: var(--surface-2); font-weight: 700; color: var(--text-muted); }

    .hidden { display: none !important; }
    .text-muted { color: var(--text-muted); font-size: 0.85rem; }
    .mt-2 { margin-top: 8px; }
    .mt-3 { margin-top: 14px; }
    .mb-2 { margin-bottom: 8px; }
    .mb-3 { margin-bottom: 14px; }
    .flex-row { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    .progress-track {
      width: 100%;
      height: 10px;
      background: var(--border);
      border-radius: 999px;
      overflow: hidden;
    }
    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, #2563EB, #0EA5E9);
      transition: width 0.3s ease;
    }
  </style>
</head>
<body>

  <!-- Global System Banner -->
  <div id="globalBanner" class="sys-banner">
    <span>🌊 StudyFlow VN — <strong>Làm được, phải làm được, chắc chắn làm được.</strong></span>
  </div>

  <!-- ==================== AUTH VIEW ==================== -->
  <div id="authView" class="auth-wrapper">
    <div class="auth-card">
      <div class="brand-logo">
        <div class="brand-icon">SF</div>
        <div>
          <h1 style="font-size: 1.45rem; font-weight: 800; color: var(--primary);">StudyFlow VN</h1>
          <p class="text-muted">Không gian kỷ luật & học tập thực tế cho sinh viên</p>
        </div>
      </div>
      <div class="slogan-pill">🔥 Làm được, phải làm được, chắc chắn làm được.</div>

      <div id="maintenanceNotice" class="hidden" style="background: rgba(239,68,68,0.12); color: #DC2626; padding: 10px 12px; border-radius: 10px; font-size: 0.85rem; font-weight: 600; margin-bottom: 14px;">
        🚧 Hệ thống đang trong chế độ bảo trì. Chỉ Quản trị viên mới có thể đăng nhập.
      </div>

      <div class="auth-tabs">
        <button id="tabLoginBtn" class="auth-tab active" onclick="switchAuthTab('login')">Đăng nhập</button>
        <button id="tabRegBtn" class="auth-tab" onclick="switchAuthTab('register')">Đăng ký tài khoản thật</button>
      </div>

      <!-- Login Form -->
      <form id="loginForm" onsubmit="handleLogin(event)">
        <div class="form-group">
          <label>Email tài khoản</label>
          <input type="email" id="loginEmail" placeholder="Nhập email của bạn..." required />
        </div>
        <div class="form-group">
          <label>Mật khẩu</label>
          <input type="password" id="loginPassword" placeholder="Nhập mật khẩu..." required />
        </div>
        <button type="submit" class="btn-ocean" style="width: 100%; padding: 11px;">🚀 Vào bàn học ngay</button>
      </form>

      <!-- Register Form -->
      <form id="registerForm" class="hidden" onsubmit="handleRegister(event)">
        <div class="form-group">
          <label>Họ và tên hiển thị</label>
          <input type="text" id="regName" placeholder="VD: Nguyễn Lê Hưng" required />
        </div>
        <div class="form-group">
          <label>Email đăng ký</label>
          <input type="email" id="regEmail" placeholder="email@example.com" required />
        </div>
        <div class="form-group">
          <label>Mật khẩu (tối thiểu 4 ký tự)</label>
          <input type="password" id="regPassword" minlength="4" placeholder="Tạo mật khẩu..." required />
        </div>
        <button type="submit" class="btn-ocean" style="width: 100%; padding: 11px;">✨ Tạo tài khoản & Bắt đầu từ 0</button>
      </form>

      <div style="margin-top: 18px; padding-top: 14px; border-top: 1px solid var(--border); display: flex; justify-content: space-between; gap: 8px; flex-wrap: wrap;">
        <button type="button" class="btn-outline btn-sm" onclick="openCloudModal()">☁️ Kết nối Cloud / Khôi phục JSON</button>
        <button type="button" class="btn-outline btn-sm" onclick="toggleTheme()">🌓 Giao diện Sáng/Tối</button>
      </div>
      <p class="text-muted mt-2" style="font-size: 0.78rem;">
        * Cam kết 100% không người dùng ảo, không số liệu ảo. Tài khoản mới bắt đầu từ dữ liệu thực tế của chính bạn.
      </p>
    </div>
  </div>

  <!-- ==================== MAIN APP VIEW ==================== -->
  <div id="appView" class="hidden">
    <!-- Top Header -->
    <header class="app-header">
      <div class="header-left">
        <div class="user-chip" onclick="switchTab('profile')" title="Mở Trang cá nhân">
          <span id="headerAvatar" class="avatar-img">🐱</span>
          <div>
            <div style="font-weight: 700; font-size: 0.9rem; display: flex; align-items: center; gap: 6px;">
              <span id="headerUserName">Sinh viên</span>
              <span id="headerAdminBadge" class="badge badge-blue hidden">👑 Admin</span>
            </div>
            <div class="text-muted" style="font-size: 0.75rem;" id="headerSlogan">Làm được, phải làm được, chắc chắn làm được.</div>
          </div>
        </div>
      </div>

      <div class="header-right">
        <span class="badge badge-blue mono" id="headerStreakBadge">🔥 Chuỗi: 0 ngày</span>
        <span class="badge badge-green mono" id="headerFocusBadge">⏱️ Hôm nay: 0p</span>
        <button class="btn-outline btn-sm" onclick="openCloudModal()">☁️ Cloud & Sao lưu</button>
        <button class="btn-outline btn-sm" onclick="toggleTheme()">🌓</button>
        <button class="btn-danger btn-sm" onclick="handleLogout()">Đăng xuất</button>
      </div>
    </header>

    <!-- Navigation Tabs -->
    <nav class="nav-bar">
      <button class="nav-btn active" data-tab="workspace" onclick="switchTab('workspace')">⏱️ Bàn Học & Pomodoro</button>
      <button class="nav-btn" data-tab="tools" onclick="switchTab('tools')">📚 Công Cụ Học Tập & AI</button>
      <button class="nav-btn" data-tab="groups" onclick="switchTab('groups')">🔥 Nhóm & Chuỗi Live</button>
      <button class="nav-btn" data-tab="analytics" onclick="switchTab('analytics')">📈 Bảng Nhiệt 365 & Thẻ Thành Tích</button>
      <button class="nav-btn" data-tab="profile" onclick="switchTab('profile')">👤 Trang Cá Nhân</button>
      <button class="nav-btn" data-tab="support" onclick="switchTab('support')">💬 Hỗ Trợ & Góp Ý</button>
      <button id="adminNavBtn" class="nav-btn hidden" data-tab="admin" onclick="switchTab('admin')">👑 Quản Trị Viên</button>
    </nav>

    <main class="container">
      <!-- ==================== TAB 1: WORKSPACE & POMODORO ==================== -->
      <section id="tab-workspace" class="tab-section">
        <div class="grid-4 mb-3">
          <div class="stat-box">
            <span class="stat-lbl">🔥 Chuỗi Kỷ Luật Cá Nhân</span>
            <span class="stat-val mono" id="wsStreakVal">0 ngày</span>
            <span class="text-muted" id="wsNextMilestone">Mốc tiếp theo: 3 ngày</span>
          </div>
          <div class="stat-box">
            <span class="stat-lbl">⏱️ Tập Trung Hôm Nay</span>
            <span class="stat-val mono" id="wsTodayMins">0 / 150p</span>
            <div class="progress-track mt-2"><div id="wsGoalBar" class="progress-fill" style="width: 0%;"></div></div>
          </div>
          <div class="stat-box">
            <span class="stat-lbl">🛡️ Lá Chắn Bảo Vệ Tuần</span>
            <span class="stat-val mono" id="wsShieldVal">1 lá chắn</span>
            <span class="text-muted">Tự động bảo vệ khi lỡ 1 ngày</span>
          </div>
          <div class="stat-box">
            <span class="stat-lbl">⏳ Kỳ Thi Gần Nhất</span>
            <span class="stat-val mono" id="wsNextExamVal">Chưa đặt</span>
            <span class="text-muted" id="wsNextExamName">Thêm lịch thi bên dưới</span>
          </div>
        </div>

        <div class="grid-2">
          <!-- Pomodoro + Strict Lock + Audio -->
          <div class="card">
            <div class="card-header">
              <div class="card-title">⏱️ Đồng Hồ Tập Trung Khoa Học</div>
              <div class="flex-row">
                <button class="btn-soft btn-sm" onclick="setTimerPreset(50, 10)">50/10 Chuẩn</button>
                <button class="btn-soft btn-sm" onclick="setTimerPreset(25, 5)">25/5 Nhanh</button>
                <button class="btn-soft btn-sm" onclick="setTimerPreset(45, 15)">45/15 Sâu</button>
              </div>
            </div>

            <div style="text-align: center;">
              <span id="timerPhaseBadge" class="badge badge-blue">🎯 Phiên Tập Trung (50 phút)</span>
              <div id="timerDisplay" class="timer-display mono">50:00</div>
              <p class="text-muted mb-2" style="font-weight: 600;">“Làm được, phải làm được, chắc chắn làm được.”</p>
            </div>

            <div class="flex-row" style="justify-content: center; margin-bottom: 14px;">
              <button id="timerStartBtn" class="btn-ocean" onclick="toggleTimer()">▶️ Bắt đầu học</button>
              <button class="btn-outline" onclick="requestResetTimer()">🔄 Đặt lại</button>
              <button class="btn-soft" onclick="completeSessionEarly()">✅ Hoàn thành & Ghi nhận</button>
              <button class="btn-outline" onclick="openZenMode()">🧘 Zen Mode</button>
            </div>

            <div class="list-item" style="margin-bottom: 12px;">
              <div>
                <div style="font-weight: 700; font-size: 0.88rem;">🔒 Chế độ Khóa Tập Trung Nghiêm Túc</div>
                <div class="text-muted" style="font-size: 0.78rem;">Cảnh báo nếu rời tab quá 15 giây & yêu cầu lý do nếu dừng sớm</div>
              </div>
              <input type="checkbox" id="strictLockToggle" style="width: 20px; height: 20px;" checked />
            </div>

            <!-- Ambient Sound Mixer -->
            <div style="border-top: 1px solid var(--border); padding-top: 12px; margin-top: 12px;">
              <div class="card-title mb-2" style="font-size: 0.92rem;">🎧 Bộ Trộn Âm Thanh Không Gian (Offline Web Audio)</div>
              <div class="flex-row mb-2">
                <button id="rainBtn" class="btn-outline btn-sm" onclick="toggleAmbient('rain')">🌧️ Tiếng Mưa Rơi</button>
                <button id="brownBtn" class="btn-outline btn-sm" onclick="toggleAmbient('brown')">🌊 Sóng Biển / Brown Noise</button>
                <button class="btn-outline btn-sm" onclick="stopAllAmbient()">🔇 Tắt âm</button>
              </div>
              <div class="flex-row">
                <input type="text" id="ytUrlInput" placeholder="Dán link YouTube nhạc Lo-fi / Study With Me..." style="flex: 1;" />
                <button class="btn-primary btn-sm" onclick="loadYouTubeAudio()">▶️ Phát</button>
              </div>
              <div id="ytPlayerWrap" class="hidden mt-2" style="border-radius: 10px; overflow: hidden;">
                <iframe id="ytIframe" width="100%" height="150" src="" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>
              </div>
            </div>
          </div>

          <!-- Tasks & Schedule + Exam Countdown -->
          <div class="card">
            <div class="card-header">
              <div class="card-title">📋 Kế Hoạch Ca Học & Nhiệm Vụ Hôm Nay</div>
              <button class="btn-soft btn-sm" onclick="rescheduleUnfinishedTomorrow()">⏩ Dời việc chưa xong sang mai</button>
            </div>

            <form onsubmit="addTask(event)" class="flex-row mb-3">
              <input type="text" id="taskTitleInput" placeholder="VD: Giải 2 đề Xác suất thống kê..." style="flex: 2;" required />
              <input type="time" id="taskTimeInput" value="19:30" style="width: 115px;" />
              <select id="taskEnergyInput" style="width: 130px;">
                <option value="Cao độ">🔥 Cao độ</option>
                <option value="Nhẹ nhàng">🌿 Nhẹ nhàng</option>
              </select>
              <button type="submit" class="btn-primary">+ Thêm</button>
            </form>

            <div id="taskListContainer"></div>

            <!-- Exam Countdown -->
            <div style="border-top: 1px solid var(--border); padding-top: 14px; margin-top: 16px;">
              <div class="card-header mb-2">
                <div class="card-title" style="font-size: 0.94rem;">⏳ Đếm Ngược Ngày Thi</div>
                <button class="btn-outline btn-sm" onclick="exportTasksICS()">📆 Xuất lịch .ICS</button>
              </div>
              <form onsubmit="addExam(event)" class="flex-row mb-2">
                <input type="text" id="examSubjectInput" placeholder="Tên môn thi..." style="flex: 2;" required />
                <input type="date" id="examDateInput" style="width: 150px;" required />
                <button type="submit" class="btn-ocean btn-sm">+ Môn thi</button>
              </form>
              <div id="examListContainer"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- ==================== TAB 2: ACADEMIC TOOLS & AI ==================== -->
      <section id="tab-tools" class="tab-section hidden">
        <div class="grid-2 mb-3">
          <!-- PDF Extractor & Quiz -->
          <div class="card">
            <div class="card-header">
              <div class="card-title">📄 Đọc PDF / Tài Liệu & Tạo Quiz Ôn Tập</div>
            </div>
            <div class="form-group">
              <label>Tải lên tệp .PDF hoặc .TXT (trích xuất thật bằng PDF.js)</label>
              <input type="file" id="pdfFileInput" accept=".pdf,.txt" onchange="handleDocUpload(event)" />
            </div>
            <div class="form-group">
              <label>Nội dung tài liệu / Đề cương</label>
              <textarea id="docTextArea" rows="4" placeholder="Nội dung trích xuất từ PDF sẽ hiện ở đây hoặc bạn có thể dán trực tiếp văn bản bài học..."></textarea>
            </div>
            <div class="flex-row mb-3">
              <button class="btn-ocean btn-sm" onclick="generateQuizFromDoc()">⚡ Tạo Trắc Nghiệm Ôn Tập</button>
              <button class="btn-soft btn-sm" onclick="generateFlashcardsFromDoc()">🃏 Chuyển thành Flashcard</button>
            </div>
            <div id="quizContainer"></div>
          </div>

          <!-- Knowledge Gap Detector & AI Feynman -->
          <div class="card">
            <div class="card-header">
              <div class="card-title">🎯 Điểm Mù Kiến Thức & Luyện Giảng Feynman</div>
            </div>
            <p class="text-muted mb-2">Giải thích lại kiến thức vừa học bằng lời của bạn (gõ hoặc bật micro nói) để kiểm tra độ hiểu sâu:</p>
            <div class="form-group">
              <input type="text" id="feynmanTopicInput" placeholder="Chủ đề vừa học (VD: Quy luật giá trị thặng dư)..." />
            </div>
            <div class="form-group">
              <textarea id="feynmanExplainInput" rows="3" placeholder="Hãy giải thích khái niệm này một cách đơn giản nhất..."></textarea>
            </div>
            <div class="flex-row mb-3">
              <button class="btn-outline btn-sm" onclick="startVoiceFeynman()">🎙️ Bật Micro Nói</button>
              <button class="btn-primary btn-sm" onclick="evaluateFeynman()">🧠 Chấm độ mạch lạc</button>
            </div>
            <div id="feynmanResultBox" class="hidden list-item" style="flex-direction: column; align-items: flex-start;"></div>

            <div style="border-top: 1px solid var(--border); padding-top: 12px; margin-top: 12px;">
              <div class="card-title mb-2" style="font-size: 0.92rem;">🚨 Danh Sách Điểm Mù Cần Vá (Từ câu sai & thẻ khó)</div>
              <div id="knowledgeGapList"></div>
            </div>
          </div>
        </div>

        <div class="grid-2">
          <!-- Retrieval-First 3D Flashcards -->
          <div class="card">
            <div class="card-header">
              <div class="card-title">🃏 Flashcard Chủ Động (Retrieval-First)</div>
              <button class="btn-outline btn-sm" onclick="speakCurrentCard()">🔊 Phát âm</button>
            </div>
            <form onsubmit="addFlashcard(event)" class="flex-row mb-2">
              <input type="text" id="fcFrontInput" placeholder="Câu hỏi / Thuật ngữ..." required />
              <input type="text" id="fcBackInput" placeholder="Đáp án / Định nghĩa..." required />
              <button type="submit" class="btn-primary btn-sm">+ Thêm thẻ</button>
            </form>
            <div class="form-group mt-2">
              <input type="text" id="fcRecallInput" placeholder="✍️ Thử gõ nhanh ý bạn nhớ trước khi lật đáp án..." />
            </div>
            <div id="flashcardBox" class="fc-box" onclick="flipFlashcard()">
              <span class="badge badge-blue mb-2" id="fcSideLabel">MẶT TRƯỚC</span>
              <div id="fcContentText" style="font-size: 1.15rem; font-weight: 700;">Chưa có thẻ nào. Hãy thêm thẻ ở trên!</div>
              <span class="text-muted mt-2" style="font-size: 0.78rem;">Nhấp vào thẻ để lật</span>
            </div>
            <div class="flex-row" style="justify-content: space-between;">
              <button class="btn-outline btn-sm" onclick="prevFlashcard()">⬅️ Trước</button>
              <div class="flex-row">
                <button class="btn-danger btn-sm" onclick="markCardDifficulty(true)">😓 Còn khó (Lưu điểm mù)</button>
                <button class="btn-success btn-sm" onclick="markCardDifficulty(false)">✅ Đã thuộc</button>
              </div>
              <button class="btn-outline btn-sm" onclick="nextFlashcard()">Sau ➡️</button>
            </div>
          </div>

          <!-- GPA & Minimum Exam Score Simulator -->
          <div class="card">
            <div class="card-header">
              <div class="card-title">🎓 Mô Phỏng GPA & Điểm Thi Cần Đạt</div>
            </div>
            <p class="text-muted mb-2">Tính chính xác bài thi cuối kỳ cần tối thiểu bao nhiêu điểm để đạt mục tiêu (hệ 10):</p>
            <div class="grid-3 mb-2" style="grid-template-columns: 1fr 1fr 1fr; gap: 8px;">
              <div>
                <label class="text-muted">Điểm quá trình</label>
                <input type="number" id="gpaMidScore" step="0.1" min="0" max="10" value="8.0" />
              </div>
              <div>
                <label class="text-muted">% Quá trình</label>
                <input type="number" id="gpaMidWeight" min="10" max="90" value="40" />
              </div>
              <div>
                <label class="text-muted">Mục tiêu tổng</label>
                <input type="number" id="gpaTargetScore" step="0.1" min="4" max="10" value="8.5" />
              </div>
            </div>
            <button class="btn-ocean btn-sm mb-3" onclick="calculateRequiredFinal()">🧮 Tính điểm cuối kỳ tối thiểu</button>
            <div id="gpaCalcResult" class="list-item" style="font-weight: 600;">
              Nhập điểm quá trình và mục tiêu để xem kết quả phân tích.
            </div>
          </div>
        </div>
      </section>

      <!-- ==================== TAB 3: GROUPS & INFINITE STREAK ==================== -->
      <section id="tab-groups" class="tab-section hidden">
        <!-- Infinite Personal Milestones -->
        <div class="card mb-3">
          <div class="card-header">
            <div class="card-title">🔥 Hệ Thống Chuỗi Kỷ Luật Mở Rộng Vô Hạn (3 → 10 → 14 → 30 → 50 → 100 → 130 → 150 → 200 → +50...)</div>
            <span class="badge badge-blue mono" id="streakSummaryTag">Hiện tại: 0 ngày</span>
          </div>
          <div id="milestoneGridContainer" class="milestone-grid"></div>
        </div>

        <div class="grid-2">
          <!-- Real Study Group & Live Cheer -->
          <div class="card">
            <div class="card-header">
              <div class="card-title">🤝 Nhóm Học Tập & Chuỗi Đồng Đội (100% Thành Viên Thật)</div>
              <button class="btn-soft btn-sm" onclick="openJitsiRoom()">🎥 Mở Phòng Cam Jitsi</button>
            </div>

            <!-- Create / Join Group -->
            <div id="noGroupPanel">
              <p class="text-muted mb-2">Bạn chưa tham gia nhóm nào. Tạo nhóm mới hoặc nhập mã mời từ bạn học:</p>
              <form onsubmit="createStudyGroup(event)" class="flex-row mb-2">
                <input type="text" id="newGroupName" placeholder="Tên nhóm (VD: Nhóm Ôn Thi K26)..." required />
                <button type="submit" class="btn-ocean btn-sm">+ Tạo nhóm</button>
              </form>
              <form onsubmit="joinStudyGroup(event)" class="flex-row">
                <input type="text" id="joinGroupCode" placeholder="Nhập mã mời nhóm (VD: SF-AB12)..." required />
                <button type="submit" class="btn-outline btn-sm">🔑 Tham gia</button>
              </form>
            </div>

            <!-- Active Group Panel -->
            <div id="activeGroupPanel" class="hidden">
              <div class="list-item" style="background: var(--primary-light); border-color: var(--primary);">
                <div>
                  <div style="font-weight: 800; font-size: 1.05rem; display: flex; align-items: center; gap: 8px;">
                    <span id="grpNameDisplay">Tên nhóm</span>
                    <span id="grpFeaturedBadge" class="badge badge-amber hidden">⭐ Nhóm Tiêu Biểu</span>
                  </div>
                  <div class="text-muted mono" style="font-size: 0.8rem;">
                    Mã mời: <strong id="grpCodeDisplay">SF-0000</strong> • Chuỗi nhóm: <strong id="grpStreakDisplay">0 ngày</strong>
                  </div>
                </div>
                <div class="flex-row">
                  <button class="btn-ocean btn-sm" onclick="cheerWholeGroup()">⚡ Cổ vũ cả nhóm</button>
                  <button class="btn-outline btn-sm" onclick="leaveStudyGroup()">Rời nhóm</button>
                </div>
              </div>

              <!-- Daily Check-in -->
              <form onsubmit="groupCheckIn(event)" class="flex-row mb-3">
                <input type="text" id="grpGoalInput" placeholder="Mục tiêu hôm nay của bạn trong nhóm..." required />
                <button type="submit" class="btn-success btn-sm">✅ Điểm danh giữ chuỗi</button>
              </form>

              <div class="card-title mb-2" style="font-size: 0.92rem;">👥 Trạng Thái Trực Tiếp & Bảng Xếp Hạng Thành Viên</div>
              <div id="groupMembersList"></div>
            </div>
          </div>

          <!-- Community Feed -->
          <div class="card">
            <div class="card-header">
              <div class="card-title">📢 Bảng Tin Cộng Đồng & Cổ Vũ Kỷ Luật</div>
            </div>
            <form onsubmit="createCommunityPost(event)" class="flex-row mb-3">
              <input type="text" id="postContentInput" placeholder="Chia sẻ mục tiêu, tiến độ hoặc động viên đồng đội..." required />
              <button type="submit" class="btn-primary btn-sm">Đăng bài</button>
            </form>
            <div id="communityFeedList"></div>
          </div>
        </div>
      </section>

      <!-- ==================== TAB 4: 365 HEATMAP & PNG CARD ==================== -->
      <section id="tab-analytics" class="tab-section hidden">
        <div class="card mb-3">
          <div class="card-header">
            <div class="card-title">🟩 Bảng Nhiệt Kỷ Luật 365 Ngày (Sắc Độ Xanh Đại Dương)</div>
            <span class="text-muted" id="heatmapInspector">Di chuột hoặc nhấp vào từng ô ngày để xem chi tiết</span>
          </div>
          <div class="heatmap-wrap">
            <div id="heatmapGrid" class="heatmap-grid"></div>
          </div>
          <div class="flex-row mt-2" style="justify-content: flex-end; font-size: 0.78rem;">
            <span class="text-muted">Ít</span>
            <span class="hm-cell"></span>
            <span class="hm-cell hm-l1"></span>
            <span class="hm-cell hm-l2"></span>
            <span class="hm-cell hm-l3"></span>
            <span class="hm-cell hm-l4"></span>
            <span class="text-muted">Nhiều • Viền vàng = Lá chắn bảo vệ</span>
          </div>
        </div>

        <div class="grid-2">
          <!-- Bar Chart -->
          <div class="card">
            <div class="card-header">
              <div class="card-title">📊 Thời Gian Tập Trung 14 Ngày Gần Nhất (Phút)</div>
            </div>
            <canvas id="focusBarChart" height="190"></canvas>
          </div>

          <!-- Shareable PNG Milestone Card -->
          <div class="card">
            <div class="card-header">
              <div class="card-title">🏅 Thẻ Thành Tích Đồ Họa PNG (1200×630)</div>
              <div class="flex-row">
                <select id="cardThemeSelect" onchange="renderAchievementCard()" style="width: auto; padding: 6px 10px;">
                  <option value="ocean">Royal Ocean Blue</option>
                  <option value="navy">Deep Navy Midnight</option>
                  <option value="gold">Blue & Championship Gold</option>
                </select>
                <button class="btn-ocean btn-sm" onclick="downloadAchievementCard()">⬇️ Tải ảnh PNG</button>
              </div>
            </div>
            <canvas id="milestoneCanvas" width="1200" height="630" style="width: 100%; border-radius: 12px; border: 1px solid var(--border);"></canvas>
          </div>
        </div>
      </section>

      <!-- ==================== TAB 5: PERSONAL PROFILE & AVATAR ==================== -->
      <section id="tab-profile" class="tab-section hidden">
        <div class="grid-2">
          <div class="card">
            <div class="card-header">
              <div class="card-title">👤 Hồ Sơ Cá Nhân & Mục Tiêu Học Tập</div>
            </div>
            <div class="flex-row mb-3">
              <span id="profileBigAvatar" class="avatar-img" style="width: 72px; height: 72px; font-size: 2.3rem;">🐱</span>
              <div>
                <h2 id="profileDisplayName" style="font-size: 1.25rem; font-weight: 800;">Tên người dùng</h2>
                <div class="text-muted mono" id="profileDisplayEmail">email@example.com</div>
                <span class="badge badge-blue mt-2">Làm được, phải làm được, chắc chắn làm được.</span>
              </div>
            </div>

            <form onsubmit="saveUserProfile(event)">
              <div class="form-group">
                <label>Tên hiển thị</label>
                <input type="text" id="profNameInput" required />
              </div>
              <div class="form-group">
                <label>Trường / Ngành học / Kỳ thi mục tiêu</label>
                <input type="text" id="profMajorInput" placeholder="VD: Báo chí & Truyền thông - ĐHQG TP.HCM" />
              </div>
              <div class="form-group">
                <label>Mục tiêu phút tập trung mỗi ngày</label>
                <input type="number" id="profGoalInput" min="15" max="720" value="150" />
              </div>
              <div class="form-group">
                <label>Khẩu hiệu cam kết cá nhân</label>
                <input type="text" id="profBioInput" placeholder="Làm được, phải làm được, chắc chắn làm được." />
              </div>
              <button type="submit" class="btn-ocean">💾 Lưu hồ sơ cá nhân</button>
            </form>
          </div>

          <div class="card">
            <div class="card-header">
              <div class="card-title">🎨 Đổi Ảnh Đại Diện Dễ Thương Hoặc Ảnh Của Chính Mình</div>
            </div>

            <div class="form-group">
              <label>📸 Tải lên ảnh đại diện từ ảnh của chính mình (tự động cắt vuông & tối ưu)</label>
              <input type="file" accept="image/*" onchange="handleCustomAvatarUpload(event)" />
            </div>

            <label class="text-muted mb-2" style="display: block; font-weight: 600;">🐾 Hoặc chọn 1 trong 12 linh vật học tập dễ thương:</label>
            <div id="cuteAvatarGrid" class="avatar-grid"></div>
          </div>
        </div>
      </section>

      <!-- ==================== TAB 6: USER SUPPORT & FEEDBACK (FEATURE 3) ==================== -->
      <section id="tab-support" class="tab-section hidden">
        <div class="grid-2">
          <div class="card">
            <div class="card-header">
              <div class="card-title">📩 Gửi Phản Hồi, Báo Lỗi Hoặc Xin Hỗ Trợ Chuỗi</div>
            </div>
            <p class="text-muted mb-3">Tin nhắn của bạn sẽ được gửi trực tiếp tới Trung tâm Quản trị viên để xử lý và phản hồi ngay tại đây.</p>
            <form onsubmit="submitSupportTicket(event)">
              <div class="form-group">
                <label>Phân loại yêu cầu</label>
                <select id="ticketCategoryInput">
                  <option value="Xin cứu chuỗi oan">🛡️ Xin cứu chuỗi / Bù lá chắn (do sự cố mạng)</option>
                  <option value="Báo lỗi kỹ thuật">🐞 Báo lỗi kỹ thuật trang web</option>
                  <option value="Góp ý tính năng">💡 Góp ý nâng cấp tính năng</option>
                  <option value="Khác">💬 Hỗ trợ khác</option>
                </select>
              </div>
              <div class="form-group">
                <label>Tiêu đề ngắn gọn</label>
                <input type="text" id="ticketSubjectInput" placeholder="VD: Hôm qua mình học xong nhưng mất mạng chưa đồng bộ..." required />
              </div>
              <div class="form-group">
                <label>Nội dung chi tiết</label>
                <textarea id="ticketMessageInput" rows="4" placeholder="Mô tả rõ tình huống để Admin hỗ trợ nhanh nhất..." required></textarea>
              </div>
              <button type="submit" class="btn-ocean">🚀 Gửi yêu cầu tới Quản trị viên</button>
            </form>
          </div>

          <div class="card">
            <div class="card-header">
              <div class="card-title">📬 Lịch Sử Yêu Cầu & Phản Hồi Từ Quản Trị Viên</div>
            </div>
            <div id="userTicketList"></div>
          </div>
        </div>
      </section>

      <!-- ==================== TAB 7: ADMIN DASHBOARD (FEATURES 1, 3, 4) ==================== -->
      <section id="tab-admin" class="tab-section hidden">
        <!-- Admin Overview KPIs -->
        <div class="grid-4 mb-3">
          <div class="stat-box">
            <span class="stat-lbl">👥 Tổng Tài Khoản Thật</span>
            <span class="stat-val mono" id="admTotalUsers">0</span>
          </div>
          <div class="stat-box">
            <span class="stat-lbl">🤝 Nhóm Học Đang Hoạt Động</span>
            <span class="stat-val mono" id="admTotalGroups">0</span>
          </div>
          <div class="stat-box">
            <span class="stat-lbl">📩 Phiếu Hỗ Trợ Chờ Xử Lý</span>
            <span class="stat-val mono" id="admPendingTickets">0</span>
          </div>
          <div class="stat-box">
            <span class="stat-lbl">📜 Nhật Ký Kiểm Toán</span>
            <span class="stat-val mono" id="admAuditCount">0</span>
          </div>
        </div>

        <!-- System Configuration -->
        <div class="card mb-3">
          <div class="card-header">
            <div class="card-title">⚙️ Điều Hành Hệ Thống Toàn Sàn</div>
          </div>
          <div class="grid-2">
            <div>
              <div class="form-group">
                <label>Thông báo Banner toàn trang</label>
                <input type="text" id="admBannerText" />
              </div>
              <div class="flex-row">
                <select id="admBannerLevel" style="width: 170px;">
                  <option value="info">🔵 Xanh Đại Dương</option>
                  <option value="warning">🟠 Cảnh báo Vàng</option>
                  <option value="urgent">🔴 Khẩn cấp Đỏ</option>
                </select>
                <button class="btn-primary" onclick="saveAdminSystemConfig()">💾 Cập nhật hệ thống</button>
              </div>
            </div>
            <div class="flex-row" style="align-items: flex-start; flex-direction: column; gap: 10px;">
              <label style="display: flex; align-items: center; gap: 8px; cursor: pointer; font-weight: 600;">
                <input type="checkbox" id="admMaintenanceToggle" style="width: 18px; height: 18px;" />
                🚧 Bật chế độ Bảo trì (chỉ Admin được truy cập)
              </label>
              <label style="display: flex; align-items: center; gap: 8px; cursor: pointer; font-weight: 600;">
                <input type="checkbox" id="admAllowRegToggle" style="width: 18px; height: 18px;" />
                📝 Cho phép đăng ký tài khoản mới
              </label>
            </div>
          </div>
        </div>

        <!-- FEATURE 1: User Search, Filter & Streak/Shield Adjustment with Audit -->
        <div class="card mb-3">
          <div class="card-header">
            <div class="card-title">👥 Quản Lý Người Dùng, Tìm Kiếm & Điều Chỉnh Chuỗi Kỷ Luật (Có Kiểm Toán)</div>
            <div class="flex-row">
              <input type="text" id="admUserSearchInput" oninput="renderAdminUsers()" placeholder="🔍 Tìm tên hoặc email..." style="width: 220px;" />
              <select id="admUserFilterSelect" onchange="renderAdminUsers()" style="width: 170px;">
                <option value="all">Tất cả trạng thái</option>
                <option value="active">Đang hoạt động</option>
                <option value="locked">Bị khóa</option>
                <option value="admin">Quản trị viên</option>
              </select>
            </div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Người dùng</th>
                  <th>Vai trò & Trạng thái</th>
                  <th>Chỉ số thật</th>
                  <th>Hành động & Hỗ trợ chuỗi</th>
                </tr>
              </thead>
              <tbody id="admUserTableBody"></tbody>
            </table>
          </div>
        </div>

        <!-- FEATURE 3: Support Tickets Inbox -->
        <div class="card mb-3">
          <div class="card-header">
            <div class="card-title">📬 Trung Tâm Hỗ Trợ & Phản Hồi Người Dùng</div>
            <select id="admTicketFilterSelect" onchange="renderAdminTickets()" style="width: 180px;">
              <option value="all">Tất cả phiếu</option>
              <option value="Chờ xử lý">⏳ Chờ xử lý</option>
              <option value="Đang sửa">🔧 Đang sửa</option>
              <option value="Đã phản hồi">✅ Đã phản hồi</option>
            </select>
          </div>
          <div id="admTicketList"></div>
        </div>

        <!-- FEATURE 4: Groups Oversight -->
        <div class="card mb-3">
          <div class="card-header">
            <div class="card-title">🤝 Quản Lý Các Nhóm Học Tập Toàn Hệ Thống</div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Tên nhóm & Mã mời</th>
                  <th>Trưởng nhóm</th>
                  <th>Thành viên & Chuỗi nhóm</th>
                  <th>Trạng thái</th>
                  <th>Điều hành nhóm</th>
                </tr>
              </thead>
              <tbody id="admGroupTableBody"></tbody>
            </table>
          </div>
        </div>

        <!-- Audit Log -->
        <div class="card">
          <div class="card-header">
            <div class="card-title">📜 Nhật Ký Kiểm Toán Hệ Thống (Audit Log)</div>
          </div>
          <div id="admAuditList"></div>
        </div>
      </section>
    </main>
  </div>

  <!-- ==================== ZEN FOCUS OVERLAY ==================== -->
  <div id="zenOverlay" class="zen-overlay">
    <span class="badge badge-blue mb-2">🧘 ZEN FOCUS MODE</span>
    <p style="font-weight: 700; color: #38BDF8; font-size: 1.05rem;">“Làm được, phải làm được, chắc chắn làm được.”</p>
    <div id="zenTimerDisplay" class="mono" style="font-size: 5.5rem; font-weight: 800; margin: 18px 0;">50:00</div>
    <div style="width: 100%; max-width: 480px; margin-bottom: 18px;">
      <textarea id="zenBrainDump" rows="3" placeholder="🧠 Brain Dump: Ghi nhanh ý nghĩ chợt nảy ra để không xao nhãng..." style="background: rgba(255,255,255,0.08); color: #fff; border-color: rgba(255,255,255,0.2);"></textarea>
    </div>
    <div class="flex-row">
      <button class="btn-ocean" onclick="toggleTimer()">⏯️ Tạm dừng / Tiếp tục</button>
      <button class="btn-outline" style="background: transparent; color: #fff; border-color: rgba(255,255,255,0.3);" onclick="closeZenMode()">⬅️ Thoát Zen Mode</button>
    </div>
  </div>

  <!-- ==================== CLOUD & BACKUP MODAL ==================== -->
  <div id="cloudModal" class="modal-backdrop">
    <div class="modal-card">
      <div class="card-header">
        <div class="card-title">☁️ Kết Nối Firebase Cloud, Gemini AI & Sao Lưu JSON</div>
        <button class="btn-outline btn-sm" onclick="closeModal('cloudModal')">✕</button>
      </div>
      <div class="form-group">
        <label>Dán đoạn mã firebaseConfig (JSON hoặc JS object) để đồng bộ đa thiết bị</label>
        <textarea id="firebaseConfigInput" rows="4" placeholder='{"apiKey": "...", "authDomain": "...", "projectId": "..."}'></textarea>
      </div>
      <div class="form-group">
        <label>Gemini API Key (tùy chọn để AI phân tích sâu hơn)</label>
        <input type="password" id="geminiKeyInput" placeholder="AIza..." />
      </div>
      <div class="flex-row mb-3">
        <button class="btn-ocean btn-sm" onclick="saveCloudConfig()">💾 Lưu cấu hình Cloud & AI</button>
        <button class="btn-outline btn-sm" onclick="exportBackupJSON()">⬇️ Xuất sao lưu .JSON</button>
        <label class="btn-soft btn-sm" style="cursor: pointer; margin: 0;">
          ⬆️ Nhập / Khôi phục .JSON
          <input type="file" accept=".json" onchange="importBackupJSON(event)" class="hidden" />
        </label>
      </div>
      <p class="text-muted" style="font-size: 0.78rem;">
        Dữ liệu tài khoản và tiến độ học tập được lưu độc lập với phiên đăng nhập. Khi bạn đăng xuất, toàn bộ tài khoản và dữ liệu đều được bảo toàn 100%.
      </p>
    </div>
  </div>

  <!-- ==================== ADMIN STREAK ADJUSTMENT MODAL (FEATURE 1) ==================== -->
  <div id="streakAdjustModal" class="modal-backdrop">
    <div class="modal-card">
      <div class="card-header">
        <div class="card-title">🛠️ Điều Chỉnh Chuỗi Kỷ Luật & Lá Chắn (Có Kiểm Toán)</div>
        <button class="btn-outline btn-sm" onclick="closeModal('streakAdjustModal')">✕</button>
      </div>
      <p class="text-muted mb-3">Người dùng: <strong id="adjTargetLabel">email</strong></p>
      <input type="hidden" id="adjTargetEmail" />
      <div class="grid-2 mb-2" style="grid-template-columns: 1fr 1fr;">
        <div class="form-group">
          <label>Đặt tổng số ngày chuỗi mới</label>
          <input type="number" id="adjNewStreakInput" min="0" max="5000" required />
        </div>
        <div class="form-group">
          <label>Số lá chắn bảo vệ hiện có</label>
          <input type="number" id="adjNewShieldInput" min="0" max="20" required />
        </div>
      </div>
      <div class="form-group">
        <label>Lý do điều chỉnh (Bắt buộc — ghi vào Nhật ký kiểm toán)</label>
        <input type="text" id="adjReasonInput" placeholder="VD: Khôi phục chuỗi do mất kết nối mạng ngày hôm qua (Ticket #102)" required />
      </div>
      <div class="flex-row" style="justify-content: flex-end;">
        <button class="btn-outline" onclick="closeModal('streakAdjustModal')">Hủy</button>
        <button class="btn-ocean" onclick="applyAdminStreakAdjustment()">✅ Xác nhận & Ghi kiểm toán</button>
      </div>
    </div>
  </div>

  <script>
    // ==================== CONSTANTS & STORAGE KEYS ====================
    const OWNER_EMAIL = 'hungff25@gmail.com';
    const SLOGAN = 'Làm được, phải làm được, chắc chắn làm được.';
    const KEYS = {
      ACCOUNTS: 'studyflow_accounts',
      SESSION: 'studyflow_active_session',
      SYS_CONFIG: 'studyflow_system_config',
      COMMUNITY: 'studyflow_shared_community',
      TICKETS: 'studyflow_support_tickets',
      AUDIT: 'studyflow_audit_logs',
      DATA_PREFIX: 'studyflow_data_'
    };

    const CUTE_AVATARS = [
      { id: 'cat', icon: '🐱', name: 'Mèo Cày Đề' },
      { id: 'dog', icon: '🐶', name: 'Cún Chăm Chỉ' },
      { id: 'panda', icon: '🐼', name: 'Gấu Trúc Học Bài' },
      { id: 'rabbit', icon: '🐰', name: 'Thỏ Chạy Deadline' },
      { id: 'fox', icon: '🦊', name: 'Cáo Thông Thái' },
      { id: 'penguin', icon: '🐧', name: 'Chim Cánh Cụt' },
      { id: 'frog', icon: '🐸', name: 'Ếch Cố Lên' },
      { id: 'duck', icon: '🐥', name: 'Vịt Đậu Đại Học' },
      { id: 'astro', icon: '🧑‍🚀', name: 'Phi Hành Gia' },
      { id: 'boba', icon: '🧋', name: 'Trà Sữa Ôn Thi' },
      { id: 'star', icon: '🌟', name: 'Ngôi Sao Kỷ Luật' },
      { id: 'owl', icon: '🦉', name: 'Cú Đêm Tri Thức' }
    ];

    // ==================== STATE ====================
    let currentUserEmail = null;
    let timerSeconds = 50 * 60;
    let timerWorkMins = 50;
    let timerBreakMins = 10;
    let isBreakPhase = false;
    let timerInterval = null;
    let tabHiddenTimestamp = null;
    let fcIndex = 0;
    let fcFlipped = false;
    let barChartInstance = null;
    let audioCtx = null;
    let activeAmbientNode = null;

    // ==================== STORAGE HELPERS (100% ZERO FAKE DATA) ====================
    function readJSON(key, fallback) {
      try {
        const raw = localStorage.getItem(key);
        return raw ? JSON.parse(raw) : fallback;
      } catch (e) {
        return fallback;
      }
    }
    function writeJSON(key, val) {
      localStorage.setItem(key, JSON.stringify(val));
    }

    function getSysConfig() {
      return Object.assign({
        bannerText: `🌊 StudyFlow VN — ${SLOGAN}`,
        bannerLevel: 'info',
        maintenanceMode: false,
        allowRegistration: true,
        featuredGroupCode: '',
        firebaseConfig: '',
        geminiKey: ''
      }, readJSON(KEYS.SYS_CONFIG, {}));
    }

    function getAccounts() {
      return readJSON(KEYS.ACCOUNTS, {});
    }

    function getDefaultUserData(email, name) {
      return {
        email,
        name,
        avatar: '🐱',
        major: '',
        bio: SLOGAN,
        dailyGoalMins: 150,
        theme: 'light',
        focusLogs: {},        // { 'YYYY-MM-DD': minutes }
        shieldDates: [],      // ['YYYY-MM-DD']
        shieldsAvailable: 1,
        adminStreakBonus: 0,  // Adjusted only via Admin Audit Log
        tasks: [],
        exams: [],
        flashcards: [],
        knowledgeGaps: [],
        groupCode: ''
      };
    }

    function getUserData(email) {
      const accs = getAccounts();
      const name = accs[email]?.name || email.split('@')[0];
      return Object.assign(getDefaultUserData(email, name), readJSON(KEYS.DATA_PREFIX + email, {}));
    }

    function saveUserData(email, data) {
      writeJSON(KEYS.DATA_PREFIX + email, data);
    }

    function getCommunity() {
      return Object.assign({ posts: [], groups: {} }, readJSON(KEYS.COMMUNITY, {}));
    }

    function saveCommunity(comm) {
      writeJSON(KEYS.COMMUNITY, comm);
    }

    function getTickets() {
      return readJSON(KEYS.TICKETS, []);
    }

    function saveTickets(list) {
      writeJSON(KEYS.TICKETS, list);
    }

    function addAuditLog(actor, action, target, reason) {
      const logs = readJSON(KEYS.AUDIT, []);
      logs.unshift({
        id: 'AUD-' + Date.now(),
        time: new Date().toLocaleString('vi-VN'),
        actor,
        action,
        target,
        reason
      });
      writeJSON(KEYS.AUDIT, logs.slice(0, 200));
    }

    function todayKey(offsetDays = 0) {
      const d = new Date();
      d.setDate(d.getDate() + offsetDays);
      return d.toISOString().slice(0, 10);
    }

    // ==================== INFINITE STREAK ENGINE ====================
    function getStreakMilestones(currentStreak) {
      const base = [3, 10, 14, 30, 50, 100, 130, 150, 200];
      let next = 250;
      while (next <= Math.max(200, currentStreak + 50)) {
        base.push(next);
        next += 50;
      }
      return base;
    }

    function computeUserStreak(uData) {
      let consecutive = 0;
      for (let i = 0; i < 3650; i++) {
        const key = todayKey(-i);
        const mins = uData.focusLogs[key] || 0;
        const shielded = (uData.shieldDates || []).includes(key);
        if (mins > 0 || shielded) {
          consecutive++;
        } else {
          if (i === 0) continue; // Today hasn't finished yet, check from yesterday
          break;
        }
      }
      const total = Math.max(0, consecutive + (uData.adminStreakBonus || 0));
      return total;
    }

    // ==================== INITIALIZATION & AUTH ====================
    function initApp() {
      applySystemBanner();
      const savedSession = localStorage.getItem(KEYS.SESSION);
      const accs = getAccounts();
      if (savedSession && accs[savedSession]) {
        if (accs[savedSession].locked && savedSession !== OWNER_EMAIL) {
          localStorage.removeItem(KEYS.SESSION);
          showAuthView();
          return;
        }
        currentUserEmail = savedSession;
        showWorkspaceView();
      } else {
        showAuthView();
      }
    }

    function applySystemBanner() {
      const cfg = getSysConfig();
      const banner = document.getElementById('globalBanner');
      banner.className = 'sys-banner ' + (cfg.bannerLevel === 'warning' ? 'warning' : cfg.bannerLevel === 'urgent' ? 'urgent' : '');
      banner.innerHTML = `<span>${cfg.bannerText || `🌊 StudyFlow VN — ${SLOGAN}`}</span>`;
      const maintEl = document.getElementById('maintenanceNotice');
      if (maintEl) maintEl.classList.toggle('hidden', !cfg.maintenanceMode);
    }

    function switchAuthTab(mode) {
      document.getElementById('tabLoginBtn').classList.toggle('active', mode === 'login');
      document.getElementById('tabRegBtn').classList.toggle('active', mode === 'register');
      document.getElementById('loginForm').classList.toggle('hidden', mode !== 'login');
      document.getElementById('registerForm').classList.toggle('hidden', mode !== 'register');
    }

    function handleRegister(e) {
      e.preventDefault();
      const cfg = getSysConfig();
      if (!cfg.allowRegistration) {
        alert('Quản trị viên hiện đang tạm khóa chức năng đăng ký tài khoản mới.');
        return;
      }
      const name = document.getElementById('regName').value.trim();
      const email = document.getElementById('regEmail').value.trim().toLowerCase();
      const password = document.getElementById('regPassword').value;
      const accs = getAccounts();
      if (accs[email]) {
        alert('Email này đã tồn tại! Vui lòng chuyển sang tab Đăng nhập.');
        return;
      }
      accs[email] = {
        email,
        name,
        password,
        role: email === OWNER_EMAIL ? 'admin' : 'student',
        locked: false,
        createdAt: new Date().toLocaleDateString('vi-VN')
      };
      writeJSON(KEYS.ACCOUNTS, accs);
      saveUserData(email, getDefaultUserData(email, name));
      localStorage.setItem(KEYS.SESSION, email);
      currentUserEmail = email;
      showWorkspaceView();
    }

    function handleLogin(e) {
      e.preventDefault();
      const email = document.getElementById('loginEmail').value.trim().toLowerCase();
      const password = document.getElementById('loginPassword').value;
      const accs = getAccounts();
      const acc = accs[email];
      if (!acc || acc.password !== password) {
        alert('Email hoặc mật khẩu chưa đúng. Nếu chưa có tài khoản thật, hãy bấm "Đăng ký tài khoản thật".');
        return;
      }
      const cfg = getSysConfig();
      if (cfg.maintenanceMode && acc.role !== 'admin' && email !== OWNER_EMAIL) {
        alert('Hệ thống đang bảo trì. Vui lòng quay lại sau!');
        return;
      }
      if (acc.locked && email !== OWNER_EMAIL) {
        alert('Tài khoản của bạn đang tạm khóa bởi Quản trị viên. Vui lòng liên hệ hỗ trợ.');
        return;
      }
      localStorage.setItem(KEYS.SESSION, email);
      currentUserEmail = email;
      showWorkspaceView();
    }

    function handleLogout() {
      // Only remove active session; all accounts & user data remain 100% preserved
      localStorage.removeItem(KEYS.SESSION);
      currentUserEmail = null;
      if (timerInterval) clearInterval(timerInterval);
      showAuthView();
    }

    function showAuthView() {
      document.getElementById('authView').classList.remove('hidden');
      document.getElementById('appView').classList.add('hidden');
      applySystemBanner();
    }

    function showWorkspaceView() {
      document.getElementById('authView').classList.add('hidden');
      document.getElementById('appView').classList.remove('hidden');
      const accs = getAccounts();
      const acc = accs[currentUserEmail];
      const uData = getUserData(currentUserEmail);
      document.documentElement.setAttribute('data-theme', uData.theme || 'light');

      const isAdmin = acc.role === 'admin' || currentUserEmail === OWNER_EMAIL;
      document.getElementById('adminNavBtn').classList.toggle('hidden', !isAdmin);
      document.getElementById('headerAdminBadge').classList.toggle('hidden', !isAdmin);

      renderAll();
    }

    function switchTab(tabName) {
      document.querySelectorAll('.tab-section').forEach(el => el.classList.add('hidden'));
      document.getElementById('tab-' + tabName).classList.remove('hidden');
      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.tab === tabName);
      });
      if (tabName === 'analytics') {
        renderHeatmap();
        renderFocusChart();
        renderAchievementCard();
      }
      if (tabName === 'admin') {
        renderAdminDashboard();
      }
    }

    function toggleTheme() {
      const cur = document.documentElement.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
      document.documentElement.setAttribute('data-theme', cur);
      if (currentUserEmail) {
        const uData = getUserData(currentUserEmail);
        uData.theme = cur;
        saveUserData(currentUserEmail, uData);
      }
    }

    function renderAvatarHTML(avatarStr, size = 36) {
      if (avatarStr && avatarStr.startsWith('data:image')) {
        return `<img src="${avatarStr}" class="avatar-img" style="width:${size}px;height:${size}px;" alt="avatar" />`;
      }
      return `<span class="avatar-img" style="width:${size}px;height:${size}px;font-size:${Math.round(size * 0.55)}px;">${avatarStr || '🐱'}</span>`;
    }

    // ==================== RENDER ALL ====================
    function renderAll() {
      if (!currentUserEmail) return;
      const uData = getUserData(currentUserEmail);
      const streak = computeUserStreak(uData);
      const todayMins = uData.focusLogs[todayKey()] || 0;
      const goal = uData.dailyGoalMins || 150;
      const milestones = getStreakMilestones(streak);
      const nextMs = milestones.find(m => m > streak) || (streak + 50);

      // Header
      document.getElementById('headerUserName').textContent = uData.name;
      document.getElementById('headerSlogan').textContent = uData.bio || SLOGAN;
      document.getElementById('headerAvatar').outerHTML = renderAvatarHTML(uData.avatar, 36).replace('class="avatar-img"', 'id="headerAvatar" class="avatar-img"');
      document.getElementById('headerStreakBadge').textContent = `🔥 Chuỗi: ${streak} ngày`;
      document.getElementById('headerFocusBadge').textContent = `⏱️ Hôm nay: ${todayMins}p`;

      // Workspace Stats
      document.getElementById('wsStreakVal').textContent = `${streak} ngày`;
      document.getElementById('wsNextMilestone').textContent = `Mốc tiếp theo: ${nextMs} ngày`;
      document.getElementById('wsTodayMins').textContent = `${todayMins} / ${goal}p`;
      document.getElementById('wsGoalBar').style.width = `${Math.min(100, Math.round((todayMins / goal) * 100))}%`;
      document.getElementById('wsShieldVal').textContent = `${uData.shieldsAvailable} lá chắn`;

      renderTasks();
      renderExams();
      renderFlashcardView();
      renderKnowledgeGaps();
      renderMilestones(streak);
      renderGroupsSection();
      renderCommunityFeed();
      renderProfileSection();
      renderUserTickets();
    }

    // ==================== POMODORO, ZEN & AUDIO ====================
    function formatMMSS(sec) {
      const m = Math.floor(sec / 60).toString().padStart(2, '0');
      const s = (sec % 60).toString().padStart(2, '0');
      return `${m}:${s}`;
    }

    function updateTimerUI() {
      const str = formatMMSS(timerSeconds);
      document.getElementById('timerDisplay').textContent = str;
      document.getElementById('zenTimerDisplay').textContent = str;
      document.getElementById('timerPhaseBadge').textContent = isBreakPhase
        ? `☕ Nghỉ ngơi phục hồi (${timerBreakMins} phút)`
        : `🎯 Phiên Tập Trung (${timerWorkMins} phút)`;
    }

    function setTimerPreset(work, brk) {
      if (timerInterval) {
        clearInterval(timerInterval);
        timerInterval = null;
        document.getElementById('timerStartBtn').textContent = '▶️ Bắt đầu học';
      }
      timerWorkMins = work;
      timerBreakMins = brk;
      isBreakPhase = false;
      timerSeconds = work * 60;
      updateTimerUI();
    }

    function toggleTimer() {
      if (timerInterval) {
        clearInterval(timerInterval);
        timerInterval = null;
        document.getElementById('timerStartBtn').textContent = '▶️ Tiếp tục';
        updateMemberLiveStatus('⏸️ Đang tạm dừng');
      } else {
        document.getElementById('timerStartBtn').textContent = '⏸️ Tạm dừng';
        updateMemberLiveStatus(isBreakPhase ? `☕ Đang nghỉ ${timerBreakMins}p` : `🟢 Đang trong ca ${timerWorkMins}p`);
        timerInterval = setInterval(() => {
          if (timerSeconds > 0) {
            timerSeconds--;
            updateTimerUI();
          } else {
            clearInterval(timerInterval);
            timerInterval = null;
            playChime();
            if (!isBreakPhase) {
              logFocusMinutes(timerWorkMins);
              isBreakPhase = true;
              timerSeconds = timerBreakMins * 60;
              alert(`🎉 Xuất sắc! Bạn vừa hoàn thành ca ${timerWorkMins} phút. Nghỉ ngơi ${timerBreakMins} phút nhé!`);
            } else {
              isBreakPhase = false;
              timerSeconds = timerWorkMins * 60;
              alert('🔔 Hết giờ nghỉ! Sẵn sàng cho ca tập trung tiếp theo.');
            }
            document.getElementById('timerStartBtn').textContent = '▶️ Bắt đầu';
            updateTimerUI();
          }
        }, 1000);
      }
    }

    function requestResetTimer() {
      const strict = document.getElementById('strictLockToggle').checked;
      if (strict && timerInterval && !isBreakPhase) {
        const reason = prompt('🔒 Chế độ Khóa Tập Trung đang bật. Nhập lý do chính đáng để dừng/đặt lại ca học:');
        if (!reason || reason.trim().length < 3) return;
      }
      if (timerInterval) clearInterval(timerInterval);
      timerInterval = null;
      isBreakPhase = false;
      timerSeconds = timerWorkMins * 60;
      document.getElementById('timerStartBtn').textContent = '▶️ Bắt đầu học';
      updateTimerUI();
    }

    function completeSessionEarly() {
      const elapsedMins = Math.max(1, Math.round((timerWorkMins * 60 - timerSeconds) / 60));
      if (!confirm(`Ghi nhận ${elapsedMins} phút tập trung thực tế vào nhật ký hôm nay?`)) return;
      logFocusMinutes(elapsedMins);
      if (timerInterval) clearInterval(timerInterval);
      timerInterval = null;
      timerSeconds = timerWorkMins * 60;
      document.getElementById('timerStartBtn').textContent = '▶️ Bắt đầu học';
      updateTimerUI();
    }

    function logFocusMinutes(mins) {
      if (!currentUserEmail || mins <= 0) return;
      const uData = getUserData(currentUserEmail);
      const tKey = todayKey();
      uData.focusLogs[tKey] = (uData.focusLogs[tKey] || 0) + mins;
      saveUserData(currentUserEmail, uData);
      updateMemberLiveStatus(`✅ Đã tích lũy ${uData.focusLogs[tKey]}p hôm nay`);
      renderAll();
    }

    // Strict Focus tab visibility warning
    document.addEventListener('visibilitychange', () => {
      const strict = document.getElementById('strictLockToggle')?.checked;
      if (!strict || !timerInterval || isBreakPhase) return;
      if (document.hidden) {
        tabHiddenTimestamp = Date.now();
      } else if (tabHiddenTimestamp) {
        const awaySec = Math.round((Date.now() - tabHiddenTimestamp) / 1000);
        tabHiddenTimestamp = null;
        if (awaySec > 15) {
          playChime();
          alert(`⚠️ Cảnh báo Khóa Tập Trung: Bạn vừa rời bàn học ${awaySec} giây! Quay lại mạch tập trung ngay nhé.`);
        }
      }
    });

    function openZenMode() {
      document.getElementById('zenOverlay').classList.add('active');
    }

    function closeZenMode() {
      const dump = document.getElementById('zenBrainDump').value.trim();
      if (dump && currentUserEmail) {
        const uData = getUserData(currentUserEmail);
        uData.tasks.push({ id: Date.now(), title: `[Brain Dump] ${dump}`, time: '21:00', energy: 'Nhẹ nhàng', done: false });
        saveUserData(currentUserEmail, uData);
        document.getElementById('zenBrainDump').value = '';
        renderTasks();
      }
      document.getElementById('zenOverlay').classList.remove('active');
    }

    // Web Audio API Chime & Ambient Noise
    function ensureAudioCtx() {
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    }

    function playChime() {
      try {
        ensureAudioCtx();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(587.33, audioCtx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(880, audioCtx.currentTime + 0.35);
        gain.gain.setValueAtTime(0.18, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.8);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + 0.8);
      } catch (e) {}
    }

    function toggleAmbient(type) {
      stopAllAmbient();
      ensureAudioCtx();
      const bufferSize = 2 * audioCtx.sampleRate;
      const noiseBuffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
      const output = noiseBuffer.getChannelData(0);
      let lastOut = 0.0;
      for (let i = 0; i < bufferSize; i++) {
        const white = Math.random() * 2 - 1;
        if (type === 'brown') {
          output[i] = (lastOut + (0.02 * white)) / 1.02;
          lastOut = output[i];
          output[i] *= 2.8;
        } else {
          output[i] = white * 0.12;
        }
      }
      const whiteNoise = audioCtx.createBufferSource();
      whiteNoise.buffer = noiseBuffer;
      whiteNoise.loop = true;

      const filter = audioCtx.createBiquadFilter();
      filter.type = 'lowpass';
      filter.frequency.value = type === 'rain' ? 950 : 320;

      whiteNoise.connect(filter);
      filter.connect(audioCtx.destination);
      whiteNoise.start(0);
      activeAmbientNode = whiteNoise;
      document.getElementById(type === 'rain' ? 'rainBtn' : 'brownBtn').classList.add('btn-primary');
    }

    function stopAllAmbient() {
      if (activeAmbientNode) {
        try { activeAmbientNode.stop(); } catch (e) {}
        activeAmbientNode = null;
      }
      document.getElementById('rainBtn').classList.remove('btn-primary');
      document.getElementById('brownBtn').classList.remove('btn-primary');
    }

    function loadYouTubeAudio() {
      const url = document.getElementById('ytUrlInput').value.trim();
      const match = url.match(/(?:v=|youtu\.be\/|embed\/)([a-zA-Z0-9_-]{11})/);
      if (!match) {
        alert('Vui lòng dán đúng link video YouTube (VD: https://www.youtube.com/watch?v=...)');
        return;
      }
      document.getElementById('ytIframe').src = `https://www.youtube.com/embed/${match[1]}?autoplay=1`;
      document.getElementById('ytPlayerWrap').classList.remove('hidden');
    }

    // ==================== TASKS & EXAMS ====================
    function addTask(e) {
      e.preventDefault();
      const title = document.getElementById('taskTitleInput').value.trim();
      const time = document.getElementById('taskTimeInput').value;
      const energy = document.getElementById('taskEnergyInput').value;
      const uData = getUserData(currentUserEmail);
      uData.tasks.push({ id: Date.now(), title, time, energy, done: false, date: todayKey() });
      saveUserData(currentUserEmail, uData);
      document.getElementById('taskTitleInput').value = '';
      renderTasks();
    }

    function toggleTask(id) {
      const uData = getUserData(currentUserEmail);
      const t = uData.tasks.find(x => x.id === id);
      if (t) t.done = !t.done;
      saveUserData(currentUserEmail, uData);
      renderTasks();
    }

    function deleteTask(id) {
      const uData = getUserData(currentUserEmail);
      uData.tasks = uData.tasks.filter(x => x.id !== id);
      saveUserData(currentUserEmail, uData);
      renderTasks();
    }

    function rescheduleUnfinishedTomorrow() {
      const uData = getUserData(currentUserEmail);
      const tmr = todayKey(1);
      let count = 0;
      uData.tasks.forEach(t => {
        if (!t.done) {
          t.date = tmr;
          count++;
        }
      });
      saveUserData(currentUserEmail, uData);
      renderTasks();
      alert(count > 0 ? `⏩ Đã dời ${count} nhiệm vụ chưa hoàn thành sang ngày mai (${tmr})!` : 'Tất cả nhiệm vụ đều đã hoàn thành!');
    }

    function renderTasks() {
      const uData = getUserData(currentUserEmail);
      const box = document.getElementById('taskListContainer');
      if (!uData.tasks.length) {
        box.innerHTML = '<p class="text-muted">Chưa có ca học nào hôm nay. Thêm mục tiêu đầu tiên của bạn!</p>';
        return;
      }
      box.innerHTML = uData.tasks.map(t => `
        <div class="list-item ${t.done ? 'done' : ''}">
          <div style="display:flex; align-items:center; gap:10px;">
            <input type="checkbox" ${t.done ? 'checked' : ''} onchange="toggleTask(${t.id})" style="width:18px; height:18px;" />
            <div>
              <div class="item-title" style="font-weight:600;">${escapeHTML(t.title)}</div>
              <div class="text-muted" style="font-size:0.76rem;">⏰ ${t.time || '08:00'} • ${t.energy} • Ngày ${t.date || todayKey()}</div>
            </div>
          </div>
          <button class="btn-outline btn-sm" onclick="deleteTask(${t.id})">✕</button>
        </div>
      `).join('');
    }

    function addExam(e) {
      e.preventDefault();
      const subject = document.getElementById('examSubjectInput').value.trim();
      const date = document.getElementById('examDateInput').value;
      const uData = getUserData(currentUserEmail);
      uData.exams.push({ id: Date.now(),
