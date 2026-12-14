<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DUC LOI STORE - DNS Locket Gold & Dịch Vụ Số</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <style>
        :root {
            --primary: #f59e0b;
            --primary-dark: #d97706;
            --bg-dark: #090d16;
            --bg-sec: #0f172a;
            --bg-card: #162033;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --success: #10b981;
            --danger: #ef4444;
            --border: #28364f;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            line-height: 1.6;
        }

        /* Header */
        header {
            background: rgba(9, 13, 22, 0.92);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid var(--border);
            position: sticky;
            top: 0;
            z-index: 100;
            padding: 14px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 15px;
        }

        .logo {
            font-size: 1.35rem;
            font-weight: 800;
            color: var(--primary);
            display: flex;
            align-items: center;
            gap: 10px;
            text-decoration: none;
            letter-spacing: 0.5px;
        }

        .nav-links {
            display: flex;
            gap: 20px;
            align-items: center;
        }

        .nav-links a {
            color: #cbd5e1;
            text-decoration: none;
            font-weight: 600;
            font-size: 0.92rem;
            transition: color 0.2s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-actions {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .btn {
            padding: 9px 16px;
            border-radius: 8px;
            border: none;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-size: 0.9rem;
            text-decoration: none;
        }

        .btn-sm {
            padding: 6px 11px;
            font-size: 0.8rem;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: #090d16;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 18px rgba(245, 158, 11, 0.35);
        }

        .btn-outline {
            background: transparent;
            border: 1px solid var(--border);
            color: var(--text-main);
        }

        .btn-outline:hover {
            border-color: var(--primary);
            color: var(--primary);
        }

        .btn-success { background: var(--success); color: #fff; }
        .btn-danger { background: var(--danger); color: #fff; }
        .btn-info { background: #0284c7; color: #fff; }

        /* Hero */
        .hero {
            padding: 55px 5%;
            display: grid;
            grid-template-columns: 1.15fr 1fr;
            gap: 36px;
            align-items: center;
            background: radial-gradient(circle at 80% 20%, rgba(245, 158, 11, 0.14), transparent 45%), var(--bg-sec);
            border-bottom: 1px solid var(--border);
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 7px;
            background: rgba(245, 158, 11, 0.15);
            color: var(--primary);
            padding: 6px 14px;
            border-radius: 999px;
            font-size: 0.82rem;
            font-weight: 700;
            margin-bottom: 14px;
            border: 1px solid rgba(245, 158, 11, 0.35);
        }

        .hero h1 {
            font-size: 2.5rem;
            line-height: 1.2;
            margin-bottom: 16px;
        }

        .hero h1 span {
            color: var(--primary);
        }

        .hero p {
            color: var(--text-muted);
            font-size: 1rem;
            margin-bottom: 24px;
        }

        .hero-gallery {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 14px;
        }

        .hero-gallery img.main-shot {
            grid-column: span 2;
            width: 100%;
            height: 230px;
            object-fit: cover;
            border-radius: 14px;
            border: 1px solid var(--border);
        }

        .hero-gallery img.sub-shot {
            width: 100%;
            height: 130px;
            object-fit: cover;
            border-radius: 12px;
            border: 1px solid var(--border);
        }

        /* Features Strip */
        .features-strip {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
            gap: 18px;
            padding: 26px 5%;
            background: rgba(22, 32, 51, 0.65);
            border-bottom: 1px solid var(--border);
        }

        .feature-item {
            display: flex;
            align-items: center;
            gap: 14px;
        }

        .feature-icon {
            width: 44px;
            height: 44px;
            border-radius: 10px;
            background: rgba(245, 158, 11, 0.14);
            color: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.15rem;
            flex-shrink: 0;
        }

        /* Container & Sections */
        .container {
            padding: 46px 5%;
            max-width: 1280px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            margin-bottom: 32px;
        }

        .section-title h2 {
            font-size: 1.95rem;
            margin-bottom: 8px;
        }

        .section-title p {
            color: var(--text-muted);
        }

        .filter-bar {
            display: flex;
            justify-content: center;
            gap: 10px;
            flex-wrap: wrap;
            margin-bottom: 28px;
        }

        .filter-btn {
            background: var(--bg-card);
            border: 1px solid var(--border);
            color: var(--text-muted);
            padding: 8px 16px;
            border-radius: 999px;
            cursor: pointer;
            font-weight: 600;
            font-size: 0.88rem;
            transition: all 0.2s;
        }

        .filter-btn.active, .filter-btn:hover {
            background: var(--primary);
            color: #090d16;
            border-color: var(--primary);
        }

        /* Packages Grid */
        .packages-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(295px, 1fr));
            gap: 24px;
        }

        .package-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 16px;
            overflow: hidden;
            transition: all 0.25s;
            display: flex;
            flex-direction: column;
            position: relative;
        }

        .package-card:hover {
            transform: translateY(-5px);
            border-color: var(--primary);
            box-shadow: 0 14px 30px rgba(0, 0, 0, 0.45);
        }

        .package-card.popular {
            border: 2px solid var(--primary);
        }

        .tag-badge {
            position: absolute;
            top: 12px;
            left: 12px;
            background: rgba(9, 13, 22, 0.82);
            color: #f8fafc;
            font-size: 0.75rem;
            font-weight: 700;
            padding: 4px 10px;
            border-radius: 999px;
            border: 1px solid var(--border);
        }

        .popular-tag {
            position: absolute;
            top: 12px;
            right: 12px;
            background: var(--primary);
            color: #090d16;
            font-size: 0.75rem;
            font-weight: 800;
            padding: 4px 10px;
            border-radius: 999px;
        }

        .package-img {
            width: 100%;
            height: 175px;
            object-fit: cover;
            border-bottom: 1px solid var(--border);
        }

        .package-body {
            padding: 22px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
        }

        .package-title {
            font-size: 1.22rem;
            font-weight: 700;
            margin-bottom: 6px;
        }

        .package-price {
            font-size: 1.8rem;
            font-weight: 800;
            color: var(--primary);
            margin-bottom: 14px;
        }

        .package-price span {
            font-size: 0.88rem;
            color: var(--text-muted);
            font-weight: 400;
        }

        .package-features {
            list-style: none;
            margin-bottom: 20px;
            flex-grow: 1;
        }

        .package-features li {
            margin-bottom: 8px;
            color: #cbd5e1;
            font-size: 0.92rem;
            display: flex;
            align-items: flex-start;
            gap: 9px;
        }

        .package-features li i {
            color: var(--success);
            margin-top: 4px;
        }

        /* History & Orders Box */
        .history-box {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 24px;
            margin-top: 42px;
        }

        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 12px;
        }

        th, td {
            padding: 12px 14px;
            text-align: left;
            border-bottom: 1px solid var(--border);
            font-size: 0.9rem;
        }

        th {
            color: var(--text-muted);
            font-weight: 600;
        }

        .badge {
            padding: 4px 10px;
            border-radius: 12px;
            font-size: 0.78rem;
            font-weight: 700;
            display: inline-block;
        }

        .badge-pending { background: rgba(245, 158, 11, 0.2); color: var(--primary); }
        .badge-paid { background: rgba(16, 185, 129, 0.2); color: var(--success); }

        /* Modals */
        .modal {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.82);
            backdrop-filter: blur(5px);
            z-index: 1000;
            align-items: center;
            justify-content: center;
            padding: 18px;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 16px;
            width: 100%;
            max-width: 500px;
            padding: 26px;
            position: relative;
            max-height: 90vh;
            overflow-y: auto;
        }

        .modal-lg {
            max-width: 960px;
        }

        .close-modal {
            position: absolute;
            top: 16px;
            right: 18px;
            background: none;
            border: none;
            color: var(--text-muted);
            font-size: 1.45rem;
            cursor: pointer;
        }

        .form-group {
            margin-bottom: 14px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-size: 0.88rem;
            color: #cbd5e1;
        }

        .form-control {
            width: 100%;
            padding: 10px 12px;
            border-radius: 8px;
            border: 1px solid var(--border);
            background: var(--bg-dark);
            color: #fff;
            font-size: 0.92rem;
        }

        .form-control:focus {
            outline: none;
            border-color: var(--primary);
        }

        /* QR Payment */
        .qr-container {
            text-align: center;
            background: #fff;
            color: #0f172a;
            padding: 18px;
            border-radius: 12px;
            margin: 14px 0;
        }

        .qr-container img {
            max-width: 230px;
            width: 100%;
            border-radius: 8px;
        }

        .bank-details {
            background: var(--bg-dark);
            padding: 14px;
            border-radius: 10px;
            border: 1px dashed var(--primary);
            margin-bottom: 14px;
            font-size: 0.9rem;
        }

        .bank-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 7px;
            gap: 10px;
        }

        .copy-tag {
            color: var(--primary);
            font-weight: 700;
            cursor: pointer;
            text-align: right;
        }

        /* Floating Contact & AI Assistant */
        .floating-stack {
            position: fixed;
            bottom: 22px;
            right: 22px;
            display: flex;
            flex-direction: column;
            gap: 11px;
            z-index: 95;
        }

        .float-btn {
            width: 52px;
            height: 52px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #fff;
            font-size: 1.35rem;
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.45);
            text-decoration: none;
            border: none;
            cursor: pointer;
            transition: transform 0.2s;
        }

        .float-btn:hover { transform: scale(1.08); }
        .ai-btn { background: linear-gradient(135deg, #f59e0b, #ea580c); color: #090d16; }
        .zalo-btn { background: #0068ff; font-weight: 800; font-size: 0.85rem; }
        .tele-btn { background: #26a5e4; }

        /* AI Chat Drawer */
        .ai-drawer {
            display: none;
            position: fixed;
            bottom: 90px;
            right: 22px;
            width: 360px;
            max-width: calc(100vw - 36px);
            background: var(--bg-card);
            border: 1px solid var(--primary);
            border-radius: 16px;
            box-shadow: 0 18px 40px rgba(0, 0, 0, 0.65);
            z-index: 120;
            overflow: hidden;
            flex-direction: column;
        }

        .ai-drawer.open {
            display: flex;
        }

        .ai-header {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: #090d16;
            padding: 12px 16px;
            font-weight: 800;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .ai-messages {
            padding: 14px;
            height: 300px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 10px;
            font-size: 0.88rem;
        }

        .ai-msg {
            padding: 10px 12px;
            border-radius: 12px;
            max-width: 88%;
            white-space: pre-line;
        }

        .ai-msg.bot {
            background: var(--bg-dark);
            border: 1px solid var(--border);
            align-self: flex-start;
        }

        .ai-msg.user {
            background: rgba(245, 158, 11, 0.2);
            border: 1px solid rgba(245, 158, 11, 0.4);
            align-self: flex-end;
        }

        .ai-quick-prompts {
            padding: 0 12px 8px;
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
        }

        .ai-chip {
            background: var(--bg-dark);
            border: 1px solid var(--border);
            color: var(--primary);
            font-size: 0.75rem;
            padding: 4px 9px;
            border-radius: 999px;
            cursor: pointer;
        }

        .ai-input-row {
            display: flex;
            border-top: 1px solid var(--border);
            padding: 8px;
            gap: 6px;
            background: var(--bg-dark);
        }

        .ai-input-row input {
            flex: 1;
            background: var(--bg-card);
            border: 1px solid var(--border);
            color: #fff;
            border-radius: 8px;
            padding: 8px 10px;
            font-size: 0.88rem;
        }

        /* Tabs */
        .tabs {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
            margin-bottom: 18px;
            border-bottom: 1px solid var(--border);
            padding-bottom: 10px;
        }

        .tab-btn {
            background: var(--bg-dark);
            border: 1px solid var(--border);
            color: var(--text-muted);
            font-weight: 600;
            padding: 7px 14px;
            cursor: pointer;
            border-radius: 8px;
            font-size: 0.85rem;
        }

        .tab-btn.active {
            background: var(--primary);
            color: #090d16;
            border-color: var(--primary);
        }

        footer {
            background: #060911;
            border-top: 1px solid var(--border);
            padding: 36px 5%;
            text-align: center;
            color: var(--text-muted);
            margin-top: 50px;
        }

        @media (max-width: 820px) {
            .nav-links { display: none; }
            .hero { grid-template-columns: 1fr; text-align: center; }
            .hero h1 { font-size: 2rem; }
            .hero-badge, .feature-item { justify-content: center; }
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <a href="#" class="logo"><i class="fa-solid fa-crown"></i> DUC LOI STORE</a>
        <nav class="nav-links">
            <a href="#packages">Bảng Gói DNS & Dịch Vụ</a>
            <a href="#historySection">Lịch Sử Tài Khoản & Đơn</a>
        </nav>
        <div class="nav-actions" id="authHeaderArea"></div>
    </header>

    <!-- Hero -->
    <section class="hero">
        <div>
            <span class="hero-badge"><i class="fa-solid fa-shield-bolt"></i> CẤU HÌNH DNS LOCKET GOLD & DỊCH VỤ SỐ</span>
            <h1>Nâng Cấp <span>DNS Locket Gold</span> Nhanh Chóng & Ổn Định</h1>
            <p>Cung cấp cấu hình DNS Locket Gold (30k/1 năm, 70k/vĩnh viễn), sản phẩm dịch vụ số phụ trợ, thanh toán VietQR tự động chống trùng nội dung và cấp file cấu hình ngay khi duyệt chuyển khoản.</p>
            <div style="display: flex; gap: 12px; flex-wrap: wrap;">
                <a href="#packages" class="btn btn-primary"><i class="fa-solid fa-cart-shopping"></i> Xem Gói Dịch Vụ</a>
                <button class="btn btn-outline" onclick="toggleAiDrawer(true)"><i class="fa-solid fa-robot"></i> Hỏi AI Về Locket</button>
                <a href="https://zalo.me/0862470305" target="_blank" class="btn btn-outline"><i class="fa-solid fa-phone"></i> Zalo 0862470305</a>
            </div>
        </div>
        <div class="hero-gallery">
            <img src="https://images.unsplash.com/photo-1611162617474-5b21e879e113?auto=format&fit=crop&w=900&q=80" alt="Dịch vụ Locket Gold" class="main-shot">
            <img src="https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=600&q=80" alt="Cài đặt DNS trên iPhone" class="sub-shot">
            <img src="https://images.unsplash.com/photo-1616469829581-73993eb86b02?auto=format&fit=crop&w=600&q=80" alt="Gói nâng cấp dịch vụ số" class="sub-shot">
        </div>
    </section>

    <!-- Features -->
    <div class="features-strip">
        <div class="feature-item">
            <div class="feature-icon"><i class="fa-solid fa-lock"></i></div>
            <div>
                <strong>Không Cần Mật Khẩu Apple ID</strong>
                <div style="font-size: 0.84rem; color: var(--text-muted);">Cài đặt cấu hình DNS an toàn trên iOS</div>
            </div>
        </div>
        <div class="feature-item">
            <div class="feature-icon"><i class="fa-solid fa-qrcode"></i></div>
            <div>
                <strong>VietQR VietinBank 105888812951</strong>
                <div style="font-size: 0.84rem; color: var(--text-muted);">Mã nội dung tự động chống trùng lặp</div>
            </div>
        </div>
        <div class="feature-item">
            <div class="feature-icon"><i class="fa-solid fa-file-arrow-down"></i></div>
            <div>
                <strong>Nhận File DNS Tự Động</strong>
                <div style="font-size: 0.84rem; color: var(--text-muted);">Mở khóa tải file ngay khi duyệt tiền</div>
            </div>
        </div>
        <div class="feature-item">
            <div class="feature-icon"><i class="fa-solid fa-robot"></i></div>
            <div>
                <strong>Tư Vấn AI Chuyên Ngành</strong>
                <div style="font-size: 0.84rem; color: var(--text-muted);">Giải đáp đầy đủ gói & cách dùng Locket</div>
            </div>
        </div>
    </div>

    <!-- Packages -->
    <div class="container" id="packages">
        <div class="section-title">
            <h2>Danh Sách Gói DNS & Sản Phẩm Dịch Vụ</h2>
            <p>Chọn gói phù hợp và thanh toán qua VietQR để nhận file cấu hình ngay sau khi xác nhận</p>
        </div>

        <div class="filter-bar">
            <button class="filter-btn active" onclick="setCategoryFilter('all', this)">Tất Cả Gói</button>
            <button class="filter-btn" onclick="setCategoryFilter('dns', this)">DNS Locket Gold</button>
            <button class="filter-btn" onclick="setCategoryFilter('addon', this)">Sản Phẩm Phụ</button>
        </div>

        <div class="packages-grid" id="packagesGrid"></div>

        <!-- Mục Lịch Sử Tài Khoản & Mua Hàng Riêng Biệt -->
        <div class="history-box" id="historySection">
            <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px;">
                <div>
                    <h3><i class="fa-solid fa-clock-rotate-left" style="color: var(--primary);"></i> Lịch Sử Tạo Tài Khoản & Mua Hàng</h3>
                    <p style="font-size: 0.86rem; color: var(--text-muted);">Lưu trữ lịch sử tạo tài khoản, đơn hàng đã đặt và nút tải file DNS sau khi thanh toán thành công</p>
                </div>
                <div style="display: flex; gap: 8px;">
                    <button class="tab-btn active" id="histTabOrdersBtn" onclick="switchHistoryTab('orders')">Lịch Sử Mua Hàng & File DNS</button>
                    <button class="tab-btn" id="histTabAccountsBtn" onclick="switchHistoryTab('accounts')">Lịch Sử Tạo Tài Khoản</button>
                </div>
            </div>

            <div id="historyOrdersView" class="table-responsive" style="margin-top: 12px;">
                <table>
                    <thead>
                        <tr>
                            <th>Mã Nội Dung CK</th>
                            <th>Tài Khoản Mua</th>
                            <th>Gói Dịch Vụ</th>
                            <th>Số Tiền</th>
                            <th>Trạng Thái</th>
                            <th>File DNS / Hành Động</th>
                        </tr>
                    </thead>
                    <tbody id="historyOrdersBody"></tbody>
                </table>
            </div>

            <div id="historyAccountsView" class="table-responsive" style="display: none; margin-top: 12px;">
                <table>
                    <thead>
                        <tr>
                            <th>Tên Tài Khoản</th>
                            <th>Gmail Đăng Ký</th>
                            <th>Thời Gian Tạo</th>
                        </tr>
                    </thead>
                    <tbody id="historyAccountsBody"></tbody>
                </table>
            </div>
        </div>
    </div>

    <!-- Floating Buttons -->
    <div class="floating-stack" id="floatingStack">
        <button class="float-btn ai-btn" onclick="toggleAiDrawer()" title="Trợ lý AI tư vấn Locket Gold"><i class="fa-solid fa-robot"></i></button>
        <a href="https://zalo.me/0862470305" target="_blank" class="float-btn zalo-btn" title="Zalo 0862470305">Zalo</a>
        <a href="https://t.me/ducloi_admin" target="_blank" class="float-btn tele-btn" title="Telegram @ducloi_admin"><i class="fa-brands fa-telegram"></i></a>
    </div>

    <!-- AI Assistant Drawer -->
    <div class="ai-drawer" id="aiDrawer">
        <div class="ai-header">
            <span><i class="fa-solid fa-robot"></i> AI Chuyên Ngành Locket Gold</span>
            <button onclick="toggleAiDrawer(false)" style="background:none; border:none; color:#090d16; font-size:1.2rem; cursor:pointer; font-weight:800;">&times;</button>
        </div>
        <div class="ai-messages" id="aiMessages">
            <div class="ai-msg bot">Xin chào! Mình là trợ lý AI chuyên về dịch vụ <strong>DNS Locket Gold</strong> và các gói dịch vụ của shop. Bạn cần hỏi giá gói, cách nhận file DNS hay cách thanh toán VietQR?</div>
        </div>
        <div class="ai-quick-prompts">
            <button class="ai-chip" onclick="sendQuickAi('Bảng giá DNS Locket Gold bao nhiêu?')">Giá gói Locket</button>
            <button class="ai-chip" onclick="sendQuickAi('Thanh toán và nhận file DNS thế nào?')">Cách nhận file DNS</button>
            <button class="ai-chip" onclick="sendQuickAi('Có sản phẩm phụ nào không?')">Sản phẩm phụ</button>
        </div>
        <form class="ai-input-row" onsubmit="handleAiSubmit(event)">
            <input type="text" id="aiInput" placeholder="Nhập câu hỏi về Locket Gold..." required>
            <button type="submit" class="btn btn-primary btn-sm"><i class="fa-solid fa-paper-plane"></i></button>
        </form>
    </div>

    <!-- Footer -->
    <footer>
        <h3 style="color: #fff; margin-bottom: 8px;">DUC LOI STORE - DNS LOCKET GOLD & DỊCH VỤ SỐ</h3>
        <p>Hỗ trợ trực tiếp: <strong>Zalo 0862470305</strong> | <strong>Telegram @ducloi_admin</strong></p>
    </footer>

    <!-- ================= MODAL KHÁCH HÀNG ================= -->
    <div class="modal" id="authModal">
        <div class="modal-content">
            <button class="close-modal" onclick="closeModal('authModal')">&times;</button>
            <div class="tabs">
                <button class="tab-btn active" id="tabLoginBtn" onclick="switchAuthTab('login')">Đăng Nhập</button>
                <button class="tab-btn" id="tabRegisterBtn" onclick="switchAuthTab('register')">Tạo Tài Khoản</button>
            </div>

            <form id="loginForm" onsubmit="handleLogin(event)">
                <div class="form-group">
                    <label>Tên đăng nhập</label>
                    <input type="text" id="loginUsername" class="form-control" required placeholder="Nhập tên đăng nhập">
                </div>
                <div class="form-group">
                    <label>Mật khẩu</label>
                    <input type="password" id="loginPassword" class="form-control" required placeholder="Nhập mật khẩu">
                </div>
                <div id="securityAlertBox" style="display: none; background: rgba(239, 68, 68, 0.15); border: 1px solid var(--danger); padding: 12px; border-radius: 8px; margin-bottom: 14px; font-size: 0.86rem;">
                    <strong style="color: var(--danger);"><i class="fa-solid fa-triangle-exclamation"></i> Cảnh báo bảo mật máy chủ:</strong>
                    <p style="margin: 5px 0;">Nhập sai mật khẩu 3 lần! Bạn có thể mở Gmail để gửi cảnh báo bảo mật tới email đăng ký.</p>
                    <a id="gmailAlertLink" href="#" target="_blank" class="btn btn-danger btn-sm"><i class="fa-solid fa-envelope"></i> Mở Gmail Cảnh Báo</a>
                </div>
                <button type="submit" class="btn btn-primary" style="width: 100%; justify-content: center;">Đăng Nhập</button>
            </form>

            <form id="registerForm" style="display: none;" onsubmit="handleRegister(event)">
                <div class="form-group">
                    <label>Tên đăng nhập (viết liền không dấu)</label>
                    <input type="text" id="regUsername" class="form-control" required placeholder="Ví dụ: duc_loi_01">
                </div>
                <div class="form-group">
                    <label>Gmail bảo mật</label>
                    <input type="email" id="regEmail" class="form-control" required placeholder="name@gmail.com">
                </div>
                <div class="form-group">
                    <label>Mật khẩu</label>
                    <input type="password" id="regPassword" class="form-control" required minlength="4" placeholder="Tối thiểu 4 ký tự">
                </div>
                <div class="form-group">
                    <label>Nhập lại mật khẩu</label>
                    <input type="password" id="regConfirmPassword" class="form-control" required placeholder="Nhập lại mật khẩu">
                </div>
                <button type="submit" class="btn btn-primary" style="width: 100%; justify-content: center;">Đăng Ký Tài Khoản</button>
            </form>
        </div>
    </div>

    <!-- Modal Thanh Toán VietQR -->
    <div class="modal" id="paymentModal">
        <div class="modal-content">
            <button class="close-modal" onclick="closeModal('paymentModal')">&times;</button>
            <h3 style="margin-bottom: 8px;"><i class="fa-solid fa-qrcode" style="color: var(--primary);"></i> Thanh Toán VietQR VietinBank</h3>
            <p style="font-size: 0.88rem; color: var(--text-muted);">Chuyển khoản đúng số tiền và nội dung tự động để hệ thống đối soát và mở file DNS sau khi xác nhận.</p>

            <div class="qr-container">
                <img id="vietqrImage" src="" alt="QR VietinBank">
                <div style="font-size: 0.84rem; font-weight: 800; margin-top: 8px; color: #0054a6;">VIETINBANK - NGUYEN DUC LOI</div>
            </div>

            <div class="bank-details">
                <div class="bank-row"><span>Ngân hàng:</span><strong>VietinBank</strong></div>
                <div class="bank-row"><span>Số tài khoản:</span><span class="copy-tag" onclick="copyText('105888812951')">105888812951 <i class="fa-regular fa-copy"></i></span></div>
                <div class="bank-row"><span>Số tiền:</span><strong id="payAmountText" style="color: var(--success);">0đ</strong></div>
                <div class="bank-row"><span>Nội dung CK:</span><span class="copy-tag" id="payMemoText" onclick="copyText(this.innerText)">...</span></div>
            </div>

            <button class="btn btn-success" style="width: 100%; justify-content: center;" onclick="confirmCustomerTransferred()">
                <i class="fa-solid fa-check-circle"></i> Tôi Đã Chuyển Khoản
            </button>
        </div>
    </div>

    <!-- ================= MODAL ADMIN BÍ MẬT ================= -->
    <div class="modal" id="adminLoginModal">
        <div class="modal-content">
            <button class="close-modal" onclick="closeModal('adminLoginModal')">&times;</button>
            <h3 style="color: var(--primary); margin-bottom: 14px;"><i class="fa-solid fa-shield-halved"></i> Xác Thực Quản Trị Viên</h3>
            <div id="adminLockNotice" style="display: none; background: rgba(239,68,68,0.15); border: 1px solid var(--danger); padding: 10px; border-radius: 8px; margin-bottom: 12px; font-size: 0.85rem; color: #fca5a5;"></div>
            <form onsubmit="handleAdminLogin(event)">
                <div class="form-group">
                    <label>Tài khoản quản trị</label>
                    <input type="text" id="adminUser" class="form-control" required autocomplete="off">
                </div>
                <div class="form-group">
                    <label>Mật khẩu quản trị</label>
                    <input type="password" id="adminPass" class="form-control" required autocomplete="off">
                </div>
                <div class="form-group">
                    <label>Mã PIN bảo vệ lớp 2</label>
                    <input type="password" id="adminPin" class="form-control" required autocomplete="off" placeholder="Nhập mã PIN">
                </div>
                <button type="submit" class="btn btn-primary" style="width: 100%; justify-content: center;">Đăng Nhập Hệ Thống</button>
            </form>
        </div>
    </div>

    <div class="modal" id="adminDashboardModal">
        <div class="modal-content modal-lg">
            <button class="close-modal" onclick="closeModal('adminDashboardModal')">&times;</button>
            <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-bottom: 14px;">
                <h2 style="color: var(--primary);"><i class="fa-solid fa-sliders"></i> Bảng Điều Khiển Quản Trị</h2>
                <button class="btn btn-danger btn-sm" onclick="logoutAdmin()">Thoát Phiên Admin</button>
            </div>

            <div class="tabs">
                <button class="tab-btn active" onclick="switchAdminTab('orders', this)">1. Xác Minh Chuyển Tiền</button>
                <button class="tab-btn" onclick="switchAdminTab('packages', this)">2. Thêm / Sửa Gói DNS & Phụ</button>
                <button class="tab-btn" onclick="switchAdminTab('dns', this)">3. File DNS Tự Động</button>
                <button class="tab-btn" onclick="switchAdminTab('settings', this)">4. Tùy Chỉnh Web & AI</button>
            </div>

            <!-- Tab 1: Duyệt chuyển tiền -->
            <div id="adminTabOrders">
                <p style="font-size: 0.88rem; color: var(--text-muted); margin-bottom: 10px;">Xác nhận chuyển tiền thành công để tự động mở khóa tải file DNS cho khách hàng.</p>
                <div class="table-responsive">
                    <table>
                        <thead>
                            <tr>
                                <th>Mã CK</th>
                                <th>Khách Hàng</th>
                                <th>Gói Mua</th>
                                <th>Số Tiền</th>
                                <th>Trạng Thái</th>
                                <th>Thao Tác</th>
                            </tr>
                        </thead>
                        <tbody id="adminOrdersTableBody"></tbody>
                    </table>
                </div>
            </div>

            <!-- Tab 2: Thêm / Sửa Gói DNS & Sản Phẩm Phụ -->
            <div id="adminTabPackages" style="display: none;">
                <form onsubmit="handleSavePackage(event)" style="background: var(--bg-dark); padding: 16px; border-radius: 12px; border: 1px solid var(--border); margin-bottom: 20px;">
                    <input type="hidden" id="editPkgId">
                    <h4 id="pkgFormTitle" style="margin-bottom: 12px; color: var(--primary);">+ Thêm Gói DNS / Sản Phẩm Mới</h4>
                    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 12px;">
                        <div class="form-group">
                            <label>Tên gói / sản phẩm</label>
                            <input type="text" id="pkgName" class="form-control" required placeholder="VD: DNS Locket Gold 1 Năm">
                        </div>
                        <div class="form-group">
                            <label>Loại sản phẩm</label>
                            <select id="pkgCategory" class="form-control">
                                <option value="dns">DNS Locket Gold</option>
                                <option value="addon">Sản Phẩm Phụ</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Giá tiền (VNĐ)</label>
                            <input type="number" id="pkgPrice" class="form-control" required placeholder="30000">
                        </div>
                        <div class="form-group">
                            <label>Thời hạn / đơn vị</label>
                            <input type="text" id="pkgDuration" class="form-control" required placeholder="/ 1 năm hoặc / vĩnh viễn">
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Link hình ảnh minh họa bán hàng</label>
                        <input type="url" id="pkgImage" class="form-control" required placeholder="https://...">
                    </div>
                    <div class="form-group">
                        <label>Danh sách tính năng (mỗi dòng 1 ý)</label>
                        <textarea id="pkgFeatures" class="form-control" rows="3" required></textarea>
                    </div>
                    <div style="display:flex; align-items:center; gap:14px; margin-bottom:14px;">
                        <label style="display:flex; align-items:center; gap:6px; margin:0; cursor:pointer;">
                            <input type="checkbox" id="pkgPopular"> Đánh dấu "Bán chạy nhất"
                        </label>
                    </div>
                    <div style="display: flex; gap: 10px;">
                        <button type="submit" class="btn btn-primary" id="pkgSubmitBtn">Lưu Gói Lên Web</button>
                        <button type="button" class="btn btn-outline" onclick="resetPackageForm()">Hủy Sửa</button>
                    </div>
                </form>

                <h4 style="margin-bottom: 10px;">Danh sách gói hiện tại (Bấm Sửa để chỉnh sửa):</h4>
                <div id="adminPackagesList"></div>
            </div>

            <!-- Tab 3: Chỉnh sửa file DNS -->
            <div id="adminTabDns" style="display: none;">
                <div class="form-group">
                    <label>Tên file DNS xuất tự động</label>
                    <input type="text" id="dnsFileNameInput" class="form-control">
                </div>
                <div class="form-group">
                    <label>Nội dung cấu hình DNS</label>
                    <textarea id="dnsFileContentInput" class="form-control" rows="11" style="font-family: monospace; font-size: 0.84rem;"></textarea>
                </div>
                <button class="btn btn-success" onclick="saveDnsConfig()"><i class="fa-solid fa-floppy-disk"></i> Lưu File DNS</button>
            </div>

            <!-- Tab 4: Tùy chỉnh tính năng web & AI -->
            <div id="adminTabSettings" style="display: none;">
                <div style="background: var(--bg-dark); padding: 16px; border-radius: 12px; border: 1px solid var(--border); margin-bottom: 16px;">
                    <h4 style="color: var(--primary); margin-bottom: 10px;">Bật / Tắt Tính Năng Trên Website</h4>
                    <label style="display:flex; align-items:center; gap:8px; margin-bottom:10px; cursor:pointer;">
                        <input type="checkbox" id="toggleAiFeature"> Bật trợ lý AI tư vấn chuyên ngành Locket Gold
                    </label>
                    <label style="display:flex; align-items:center; gap:8px; margin-bottom:10px; cursor:pointer;">
                        <input type="checkbox" id="toggleHistoryFeature"> Hiển thị mục Lịch sử tài khoản & mua hàng trên trang chủ
                    </label>
                    <label style="display:flex; align-items:center; gap:8px; cursor:pointer;">
                        <input type="checkbox" id="toggleFloatingContact"> Hiển thị nút liên hệ nhanh Zalo / Telegram
                    </label>
                </div>

                <div style="background: var(--bg-dark); padding: 16px; border-radius: 12px; border: 1px solid var(--border);">
                    <h4 style="color: var(--primary); margin-bottom: 10px;">Kết Nối AI Nâng Cao (Tùy Chọn)</h4>
                    <p style="font-size: 0.84rem; color: var(--text-muted); margin-bottom: 10px;">Nếu để trống, AI vẫn trả lời tự động dựa trên toàn bộ dữ liệu sản phẩm/DNS của shop. Nếu nhập Gemini API Key, AI sẽ kết hợp dữ liệu shop để trả lời linh hoạt hơn.</p>
                    <div class="form-group">
                        <label>Gemini API Key (nếu dùng)</label>
                        <input type="password" id="geminiApiKeyInput" class="form-control" placeholder="AIza...">
                    </div>
                    <button class="btn btn-primary" onclick="saveWebSettings()"><i class="fa-solid fa-check"></i> Lưu Cài Đặt Web</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // ================= BẢO MẬT ADMIN =================
        const ADMIN_SECURITY = {
            username: "ducloi_admin",
            password: "Loi@2026#Admin",
            pin: "2026",
            maxAttempts: 3,
            lockMinutes: 5
        };

        // ================= DỮ LIỆU MẶC ĐỊNH =================
        const defaultPackages = [
            {
                id: "pkg_dns_1y",
                category: "dns",
                name: "DNS Locket Gold - Gói 1 Năm",
                price: 30000,
                duration: "/ 1 năm",
                popular: false,
                image: "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80",
                features: [
                    "Kích hoạt Locket Gold trên iOS qua cấu hình DNS",
                    "Đăng ảnh thư viện, quay video dài, huy hiệu Gold",
                    "Nhận file cấu hình ngay sau khi duyệt chuyển khoản",
                    "Hỗ trợ cài đặt & bảo hành 12 tháng"
                ]
            },
            {
                id: "pkg_dns_life",
                category: "dns",
                name: "DNS Locket Gold - Gói Vĩnh Viễn",
                price: 70000,
                duration: "/ vĩnh viễn",
                popular: true,
                image: "https://images.unsplash.com/photo-1616469829581-73993eb86b02?auto=format&fit=crop&w=800&q=80",
                features: [
                    "Sử dụng lâu dài không giới hạn thời gian",
                    "Ưu tiên tốc độ DNS ổn định cao",
                    "Cập nhật cấu hình khi có thay đổi hệ thống",
                    "Hỗ trợ 1-1 qua Zalo 0862470305 & Telegram @ducloi_admin"
                ]
            },
            {
                id: "pkg_addon_boost",
                category: "addon",
                name: "Gói Phụ Trợ Tương Tác Mạng Xã Hội",
                price: 50000,
                duration: "/ gói",
                popular: false,
                image: "https://images.unsplash.com/photo-1611162616305-c69b3fa7fbe0?auto=format&fit=crop&w=800&q=80",
                features: [
                    "Hỗ trợ tăng tương tác cho tài khoản cá nhân / bán hàng",
                    "Thao tác nhanh, quy trình rõ ràng",
                    "Tư vấn gói phù hợp từng nhu cầu"
                ]
            }
        ];

        const defaultDnsContent = `<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>PayloadContent</key>
    <array>
        <dict>
            <key>DNSSettings</key>
            <dict>
                <key>DNSProtocol</key>
                <string>HTTPS</string>
                <key>ServerURL</key>
                <string>https://dns.nextdns.io/locketgold-ducloi</string>
            </dict>
            <key>PayloadDescription</key>
            <string>Cau hinh DNS Locket Gold - Duc Loi Store (Zalo: 0862470305)</string>
            <key>PayloadDisplayName</key>
            <string>Locket Gold DNS</string>
            <key>PayloadIdentifier</key>
            <string>com.ducloistore.dns.locketgold</string>
            <key>PayloadType</key>
            <string>com.apple.dnsSettings.managed</string>
            <key>PayloadUUID</key>
            <string>8F3A2B1C-9D4E-4F5A-8B7C-1234567890AB</string>
            <key>PayloadVersion</key>
            <integer>1</integer>
        </dict>
    </array>
    <key>PayloadDisplayName</key>
    <string>DNS Locket Gold - Duc Loi Store</string>
    <key>PayloadIdentifier</key>
    <string>com.ducloistore.profile</string>
    <key>PayloadType</key>
    <string>Configuration</string>
    <key>PayloadUUID</key>
    <string>1A2B3C4D-5E6F-7A8B-9C0D-ABCDEF123456</string>
    <key>PayloadVersion</key>
    <integer>1</integer>
</dict>
</plist>`;

        const defaultSettings = {
            enableAi: true,
            enableHistory: true,
            enableFloatingContact: true,
            geminiApiKey: ""
        };

        function getStorage(key, fallback) {
            try {
                const raw = localStorage.getItem(key);
                return raw ? JSON.parse(raw) : fallback;
            } catch (e) {
                return fallback;
            }
        }

        function setStorage(key, val) {
            localStorage.setItem(key, JSON.stringify(val));
        }

        if (!localStorage.getItem("dl_packages_v2")) setStorage("dl_packages_v2", defaultPackages);
        if (!localStorage.getItem("dl_dns_config_v2")) {
            setStorage("dl_dns_config_v2", {
                fileName: "LocketGold_DucLoiStore.mobileconfig",
                content: defaultDnsContent
            });
        }
        if (!localStorage.getItem("dl_web_settings_v2")) setStorage("dl_web_settings_v2", defaultSettings);

        let activeCategory = "all";
        let currentPendingOrder = null;
        let failedUserAttempts = {};

        // ================= ÁP DỤNG CÀI ĐẶT TÍNH NĂNG WEB =================
        function applyWebSettings() {
            const s = getStorage("dl_web_settings_v2", defaultSettings);
            document.getElementById("historySection").style.display = s.enableHistory ? "block" : "none";
            document.getElementById("floatingStack").style.display = s.enableFloatingContact ? "flex" : "none";
            const aiBtn = document.querySelector(".ai-btn");
            if (aiBtn) aiBtn.style.display = s.enableAi ? "flex" : "none";
            if (!s.enableAi) toggleAiDrawer(false);
        }

        // ================= TÀI KHOẢN KHÁCH HÀNG =================
        function renderAuthHeader() {
            const area = document.getElementById("authHeaderArea");
            const currentUser = getStorage("dl_current_user_v2", null);

            if (currentUser) {
                area.innerHTML = `
                    <span style="font-size:0.88rem; color:#e2e8f0;"><i class="fa-solid fa-user-check" style="color:var(--primary);"></i> <strong>${currentUser.username}</strong></span>
                    <button class="btn btn-outline btn-sm" onclick="handleLogout()">Đăng xuất</button>
                `;
            } else {
                area.innerHTML = `
                    <button class="btn btn-outline btn-sm" onclick="openAuthModal('login')">Đăng nhập</button>
                    <button class="btn btn-primary btn-sm" onclick="openAuthModal('register')">Tạo tài khoản</button>
                `;
            }
            renderHistoryTables();
        }

        function openAuthModal(tab) {
            switchAuthTab(tab);
            document.getElementById("securityAlertBox").style.display = "none";
            document.getElementById("authModal").classList.add("active");
        }

        function switchAuthTab(tab) {
            const isLogin = tab === "login";
            document.getElementById("loginForm").style.display = isLogin ? "block" : "none";
            document.getElementById("registerForm").style.display = isLogin ? "none" : "block";
            document.getElementById("tabLoginBtn").classList.toggle("active", isLogin);
            document.getElementById("tabRegisterBtn").classList.toggle("active", !isLogin);
        }

        function handleRegister(e) {
            e.preventDefault();
            const username = document.getElementById("regUsername").value.trim().toLowerCase();
            const email = document.getElementById("regEmail").value.trim();
            const password = document.getElementById("regPassword").value;
            const confirmPassword = document.getElementById("regConfirmPassword").value;

            if (!/^[a-zA-Z0-9_.-]+$/.test(username)) {
                alert("Tên đăng nhập chỉ dùng chữ không dấu, số, dấu gạch dưới hoặc chấm!");
                return;
            }
            if (password !== confirmPassword) {
                alert("Mật khẩu nhập lại không khớp!");
                return;
            }

            const users = getStorage("dl_users_v2", []);
            if (users.some(u => u.username === username)) {
                alert("Tên đăng nhập đã tồn tại!");
                return;
            }

            const newUser = {
                username,
                email,
                password,
                createdAt: new Date().toLocaleString("vi-VN")
            };
            users.unshift(newUser);
            setStorage("dl_users_v2", users);
            setStorage("dl_current_user_v2", newUser);

            document.getElementById("registerForm").reset();
            closeModal("authModal");
            renderAuthHeader();
            alert("Tạo tài khoản thành công! Lịch sử tài khoản đã được lưu.");
        }

        function handleLogin(e) {
            e.preventDefault();
            const username = document.getElementById("loginUsername").value.trim().toLowerCase();
            const password = document.getElementById("loginPassword").value;
            const users = getStorage("dl_users_v2", []);
            const user = users.find(u => u.username === username);

            if (!user) {
                alert("Không tìm thấy tài khoản! Hãy tạo tài khoản mới ở tab bên cạnh.");
                return;
            }

            if (user.password !== password) {
                failedUserAttempts[username] = (failedUserAttempts[username] || 0) + 1;
                if (failedUserAttempts[username] >= 3) {
                    const box = document.getElementById("securityAlertBox");
                    const link = document.getElementById("gmailAlertLink");
                    const sub = encodeURIComponent("[CẢNH BÁO BẢO MẬT] Đăng nhập sai mật khẩu tại DUC LOI STORE");
                    const body = encodeURIComponent(`Tài khoản ${user.username} bị nhập sai mật khẩu 3 lần lúc ${new Date().toLocaleString("vi-VN")}. Nếu không phải bạn, hãy liên hệ Zalo 0862470305.`);
                    link.href = `https://mail.google.com/mail/?view=cm&fs=1&to=${encodeURIComponent(user.email)}&su=${sub}&body=${body}`;
                    box.style.display = "block";
                } else {
                    alert(`Sai mật khẩu (${failedUserAttempts[username]}/3).`);
                }
                return;
            }

            failedUserAttempts[username] = 0;
            setStorage("dl_current_user_v2", user);
            document.getElementById("loginForm").reset();
            closeModal("authModal");
            renderAuthHeader();
        }

        function handleLogout() {
            localStorage.removeItem("dl_current_user_v2");
            renderAuthHeader();
        }

        // ================= SẢN PHẨM & THANH TOÁN VIETQR =================
        function setCategoryFilter(cat, btn) {
            activeCategory = cat;
            document.querySelectorAll(".filter-btn").forEach(b => b.classList.remove("active"));
            btn.classList.add("active");
            renderPackages();
        }

        function renderPackages() {
            const packages = getStorage("dl_packages_v2", defaultPackages);
            const filtered = activeCategory === "all" ? packages : packages.filter(p => p.category === activeCategory);
            const grid = document.getElementById("packagesGrid");

            grid.innerHTML = filtered.map(pkg => `
                <div class="package-card ${pkg.popular ? 'popular' : ''}">
                    <span class="tag-badge">${pkg.category === 'addon' ? 'Sản Phẩm Phụ' : 'DNS Locket Gold'}</span>
                    ${pkg.popular ? '<span class="popular-tag">BÁN CHẠY</span>' : ''}
                    <img src="${pkg.image}" alt="${pkg.name}" class="package-img">
                    <div class="package-body">
                        <div class="package-title">${pkg.name}</div>
                        <div class="package-price">${Number(pkg.price).toLocaleString("vi-VN")}đ <span>${pkg.duration}</span></div>
                        <ul class="package-features">
                            ${pkg.features.map(f => `<li><i class="fa-solid fa-check"></i> ${f}</li>`).join("")}
                        </ul>
                        <button class="btn btn-primary" style="width:100%; justify-content:center;" onclick="initiatePurchase('${pkg.id}')">
                            <i class="fa-solid fa-qrcode"></i> Mua & Tạo Mã VietQR
                        </button>
                    </div>
                </div>
            `).join("");
        }

        function generateUniqueMemo() {
            const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
            let code = "";
            for (let i = 0; i < 5; i++) code += chars.charAt(Math.floor(Math.random() * chars.length));
            return `LOCKETGOLD ${code}${String(Date.now()).slice(-4)}`;
        }

        function initiatePurchase(pkgId) {
            const currentUser = getStorage("dl_current_user_v2", null);
            if (!currentUser) {
                alert("Vui lòng tạo tài khoản hoặc đăng nhập trước khi mua hàng để lưu lịch sử và nhận file DNS.");
                openAuthModal("register");
                return;
            }

            const packages = getStorage("dl_packages_v2", defaultPackages);
            const pkg = packages.find(p => p.id === pkgId);
            if (!pkg) return;

            const memo = generateUniqueMemo();
            currentPendingOrder = {
                id: "ORD_" + Date.now(),
                memo,
                username: currentUser.username,
                userEmail: currentUser.email,
                packageName: pkg.name,
                category: pkg.category || "dns",
                amount: Number(pkg.price),
                status: "pending",
                createdAt: new Date().toLocaleString("vi-VN")
            };

            const qrUrl = `https://img.vietqr.io/image/ICB-105888812951-compact2.png?amount=${pkg.price}&addInfo=${encodeURIComponent(memo)}&accountName=${encodeURIComponent("NGUYEN DUC LOI")}`;
            document.getElementById("vietqrImage").src = qrUrl;
            document.getElementById("payAmountText").innerText = Number(pkg.price).toLocaleString("vi-VN") + "đ";
            document.getElementById("payMemoText").innerText = memo;
            document.getElementById("paymentModal").classList.add("active");
        }

        function confirmCustomerTransferred() {
            if (!currentPendingOrder) return;
            const orders = getStorage("dl_orders_v2", []);
            orders.unshift(currentPendingOrder);
            setStorage("dl_orders_v2", orders);

            closeModal("paymentModal");
            renderHistoryTables();
            alert(`Đã lưu đơn ${currentPendingOrder.memo} vào mục Lịch Sử! Sau khi xác nhận chuyển tiền thành công, nút tải file DNS sẽ xuất hiện.`);
            currentPendingOrder = null;
        }

        // ================= MỤC LỊCH SỬ RIÊNG BIỆT =================
        function switchHistoryTab(tab) {
            const isOrders = tab === "orders";
            document.getElementById("historyOrdersView").style.display = isOrders ? "block" : "none";
            document.getElementById("historyAccountsView").style.display = isOrders ? "none" : "block";
            document.getElementById("histTabOrdersBtn").classList.toggle("active", isOrders);
            document.getElementById("histTabAccountsBtn").classList.toggle("active", !isOrders);
        }

        function renderHistoryTables() {
            const currentUser = getStorage("dl_current_user_v2", null);
            const orders = getStorage("dl_orders_v2", []);
            const users = getStorage("dl_users_v2", []);

            const visibleOrders = currentUser ? orders.filter(o => o.username === currentUser.username) : orders;
            const ordersBody = document.getElementById("historyOrdersBody");

            if (visibleOrders.length === 0) {
                ordersBody.innerHTML = `<tr><td colspan="6" style="text-align:center; color:var(--text-muted);">Chưa có lịch sử mua hàng nào.</td></tr>`;
            } else {
                ordersBody.innerHTML = visibleOrders.map(o => `
                    <tr>
                        <td><strong>${o.memo}</strong><br><small style="color:var(--text-muted)">${o.createdAt}</small></td>
                        <td>${o.username}</td>
                        <td>${o.packageName}</td>
                        <td style="color:var(--primary); font-weight:700;">${Number(o.amount).toLocaleString("vi-VN")}đ</td>
                        <td>
                            ${o.status === "paid"
                                ? '<span class="badge badge-paid">Đã xác nhận chuyển tiền</span>'
                                : '<span class="badge badge-pending">Chờ xác nhận</span>'}
                        </td>
                        <td>
                            ${o.status === "paid"
                                ? `<button class="btn btn-success btn-sm" onclick="downloadDnsFile()"><i class="fa-solid fa-download"></i> Tải File DNS</button>`
                                : `<span style="font-size:0.8rem; color:var(--text-muted);">Chờ duyệt</span>`}
                        </td>
                    </tr>
                `).join("");
            }

            const accountsBody = document.getElementById("historyAccountsBody");
            const visibleUsers = currentUser ? users.filter(u => u.username === currentUser.username) : users;

            if (visibleUsers.length === 0) {
                accountsBody.innerHTML = `<tr><td colspan="3" style="text-align:center; color:var(--text-muted);">Chưa có tài khoản nào được tạo.</td></tr>`;
            } else {
                accountsBody.innerHTML = visibleUsers.map(u => `
                    <tr>
                        <td><strong>${u.username}</strong></td>
                        <td>${u.email}</td>
                        <td>${u.createdAt}</td>
                    </tr>
                `).join("");
            }
        }

        function downloadDnsFile() {
            const dnsConfig = getStorage("dl_dns_config_v2", {
                fileName: "LocketGold_DucLoiStore.mobileconfig",
                content: defaultDnsContent
            });
            const blob = new Blob([dnsConfig.content], { type: "application/x-apple-aspen-config" });
            const url = URL.createObjectURL(blob);
            const a = document.createElement("a");
            a.href = url;
            a.download = dnsConfig.fileName;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

        // ================= TRỢ LÝ AI CHUYÊN NGÀNH LOCKET & DỮ LIỆU SHOP =================
        function toggleAiDrawer(forceState) {
            const s = getStorage("dl_web_settings_v2", defaultSettings);
            if (!s.enableAi) return;
            const drawer = document.getElementById("aiDrawer");
            if (typeof forceState === "boolean") {
                drawer.classList.toggle("open", forceState);
            } else {
                drawer.classList.toggle("open");
            }
        }

        function buildShopKnowledgeBase() {
            const pkgs = getStorage("dl_packages_v2", defaultPackages);
            const pkgLines = pkgs.map(p => `- ${p.name} [${p.category === 'addon' ? 'Sản phẩm phụ' : 'DNS Locket Gold'}]: ${Number(p.price).toLocaleString("vi-VN")}đ ${p.duration} (${p.features.join("; ")})`).join("\n");
            return `Cửa hàng DUC LOI STORE chuyên cung cấp cấu hình DNS Locket Gold và các gói dịch vụ số/sản phẩm phụ.
Danh sách gói hiện tại của shop:
${pkgLines}
Thanh toán: VietQR ngân hàng VietinBank, STK 105888812951, nội dung tự động chống trùng lặp dạng LOCKETGOLD [MÃ].
Sau khi chuyển khoản và được xác nhận thanh toán thành công, hệ thống mở nút tải file cấu hình DNS (.mobileconfig).
Liên hệ hỗ trợ: Zalo 0862470305, Telegram @ducloi_admin.`;
        }

        function appendAiMessage(text, sender) {
            const box = document.getElementById("aiMessages");
            const div = document.createElement("div");
            div.className = `ai-msg ${sender}`;
            div.textContent = text;
            box.appendChild(div);
            box.scrollTop = box.scrollHeight;
        }

        function sendQuickAi(q) {
            appendAiMessage(q, "user");
            respondAi(q);
        }

        function handleAiSubmit(e) {
            e.preventDefault();
            const input = document.getElementById("aiInput");
            const q = input.value.trim();
            if (!q) return;
            input.value = "";
            appendAiMessage(q, "user");
            respondAi(q);
        }

        async function respondAi(question) {
            const settings = getStorage("dl_web_settings_v2", defaultSettings);
            const kb = buildShopKnowledgeBase();

            if (settings.geminiApiKey) {
                try {
                    const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${encodeURIComponent(settings.geminiApiKey)}`, {
                        method: "POST",
                        headers: { "Content-Type": "application/json" },
                        body: JSON.stringify({
                            contents: [{
                                parts: [{
                                    text: `Bạn là trợ lý tư vấn của shop DUC LOI STORE. Chỉ trả lời đúng chuyên ngành của shop dựa trên dữ liệu sau:\n${kb}\n\nKhách hỏi: ${question}`
                                }]
                            }]
                        })
                    });
                    const data = await res.json();
                    const reply = data?.candidates?.[0]?.content?.parts?.[0]?.text;
                    if (reply) {
                        appendAiMessage(reply.trim(), "bot");
                        return;
                    }
                } catch (err) {
                    // Fallback về trả lời theo dữ liệu nội bộ của shop
                }
            }

            const lower = question.toLowerCase();
            const pkgs = getStorage("dl_packages_v2", defaultPackages);

            if (lower.includes("giá") || lower.includes("bao nhiêu") || lower.includes("gói") || lower.includes("locket")) {
                const summary = pkgs.map(p => `• ${p.name}: ${Number(p.price).toLocaleString("vi-VN")}đ ${p.duration}`).join("\n");
                appendAiMessage(`Các gói hiện có tại shop:\n${summary}\n\nBạn có thể bấm "Mua & Tạo Mã VietQR" trên gói muốn chọn.`, "bot");
            } else if (lower.includes("file") || lower.includes("dns") || lower.includes("thanh toán") || lower.includes("qr")) {
                appendAiMessage(`Quy trình thanh toán & nhận file DNS:\n1. Chọn gói và quét mã VietQR VietinBank STK 105888812951 với nội dung tự động chống trùng.\n2. Bấm "Tôi Đã Chuyển Khoản".\n3. Sau khi xác nhận chuyển tiền thành công, nút Tải File DNS sẽ tự động hiển thị trong mục Lịch Sử.\nCần hỗ trợ nhanh liên hệ Zalo 0862470305 hoặc Telegram @ducloi_admin.`, "bot");
            } else if (lower.includes("phụ") || lower.includes("khác")) {
                const addons = pkgs.filter(p => p.category === "addon");
                if (addons.length) {
                    appendAiMessage(`Các sản phẩm phụ hiện có:\n` + addons.map(a => `• ${a.name}: ${Number(a.price).toLocaleString("vi-VN")}đ`).join("\n"), "bot");
                } else {
                    appendAiMessage(`Hiện shop đang tập trung các gói DNS Locket Gold. Bạn có thể liên hệ Zalo 0862470305 để hỏi thêm dịch vụ khác.`, "bot");
                }
            } else {
                appendAiMessage(`Mình hỗ trợ giải đáp mọi thông tin chuyên ngành của shop:\n` + pkgs.map(p => `• ${p.name} (${Number(p.price).toLocaleString("vi-VN")}đ)`).join("\n") + `\n\nLiên hệ Zalo 0862470305 / Telegram @ducloi_admin để được hỗ trợ trực tiếp.`, "bot");
            }
        }

        // ================= QUẢN TRỊ VIÊN BÍ MẬT & CHỐNG XÂM NHẬP =================
        document.addEventListener("keydown", function(e) {
            if (e.ctrlKey && e.shiftKey && (e.key === "A" || e.key === "a")) {
                e.preventDefault();
                openSecretAdmin();
            }
        });

        window.addEventListener("hashchange", function() {
            if (window.location.hash === "#admin") openSecretAdmin();
        });

        function checkAdminLockout() {
            const lockUntil = Number(sessionStorage.getItem("dl_admin_lock_until") || 0);
            const now = Date.now();
            const notice = document.getElementById("adminLockNotice");
            if (now < lockUntil) {
                const remainSec = Math.ceil((lockUntil - now) / 1000);
                notice.style.display = "block";
                notice.textContent = `Đã nhập sai quá ${ADMIN_SECURITY.maxAttempts} lần. Tạm khóa đăng nhập Admin trong ${remainSec} giây để chống xâm nhập.`;
                return true;
            }
            notice.style.display = "none";
            return false;
        }

        function openSecretAdmin() {
            if (sessionStorage.getItem("dl_admin_session") === "verified") {
                openAdminDashboard();
            } else {
                checkAdminLockout();
                document.getElementById("adminLoginModal").classList.add("active");
            }
        }

        function handleAdminLogin(e) {
            e.preventDefault();
            if (checkAdminLockout()) return;

            const u = document.getElementById("adminUser").value.trim();
            const p = document.getElementById("adminPass").value;
            const pin = document.getElementById("adminPin").value.trim();

            if (u === ADMIN_SECURITY.username && p === ADMIN_SECURITY.password && pin === ADMIN_SECURITY.pin) {
                sessionStorage.setItem("dl_admin_session", "verified");
                sessionStorage.removeItem("dl_admin_fail_count");
                document.getElementById("adminUser").value = "";
                document.getElementById("adminPass").value = "";
                document.getElementById("adminPin").value = "";
                closeModal("adminLoginModal");
                openAdminDashboard();
            } else {
                const fails = Number(sessionStorage.getItem("dl_admin_fail_count") || 0) + 1;
                sessionStorage.setItem("dl_admin_fail_count", String(fails));
                if (fails >= ADMIN_SECURITY.maxAttempts) {
                    sessionStorage.setItem("dl_admin_lock_until", String(Date.now() + ADMIN_SECURITY.lockMinutes * 60 * 1000));
                    sessionStorage.setItem("dl_admin_fail_count", "0");
                    checkAdminLockout();
                } else {
                    alert(`Thông tin quản trị không chính xác (${fails}/${ADMIN_SECURITY.maxAttempts}).`);
                }
            }
        }

        function logoutAdmin() {
            sessionStorage.removeItem("dl_admin_session");
            if (window.location.hash === "#admin") history.replaceState(null, null, " ");
            closeModal("adminDashboardModal");
        }

        function openAdminDashboard() {
            renderAdminOrders();
            renderAdminPackages();
            const dns = getStorage("dl_dns_config_v2", {
                fileName: "LocketGold_DucLoiStore.mobileconfig",
                content: defaultDnsContent
            });
            document.getElementById("dnsFileNameInput").value = dns.fileName;
            document.getElementById("dnsFileContentInput").value = dns.content;

            const s = getStorage("dl_web_settings_v2", defaultSettings);
            document.getElementById("toggleAiFeature").checked = s.enableAi;
            document.getElementById("toggleHistoryFeature").checked = s.enableHistory;
            document.getElementById("toggleFloatingContact").checked = s.enableFloatingContact;
            document.getElementById("geminiApiKeyInput").value = s.geminiApiKey || "";

            document.getElementById("adminDashboardModal").classList.add("active");
        }

        function switchAdminTab(tab, btn) {
            document.querySelectorAll("#adminDashboardModal .tab-btn").forEach(b => b.classList.remove("active"));
            btn.classList.add("active");
            document.getElementById("adminTabOrders").style.display = tab === "orders" ? "block" : "none";
            document.getElementById("adminTabPackages").style.display = tab === "packages" ? "block" : "none";
            document.getElementById("adminTabDns").style.display = tab === "dns" ? "block" : "none";
            document.getElementById("adminTabSettings").style.display = tab === "settings" ? "block" : "none";
        }

        function renderAdminOrders() {
            const orders = getStorage("dl_orders_v2", []);
            const tbody = document.getElementById("adminOrdersTableBody");
            if (orders.length === 0) {
                tbody.innerHTML = `<tr><td colspan="6" style="text-align:center; color:var(--text-muted);">Chưa có đơn hàng nào.</td></tr>`;
                return;
            }
            tbody.innerHTML = orders.map(o => `
                <tr>
                    <td><strong>${o.memo}</strong><br><small style="color:var(--text-muted)">${o.createdAt}</small></td>
                    <td>${o.username}<br><small style="color:var(--text-muted)">${o.userEmail || ""}</small></td>
                    <td>${o.packageName}</td>
                    <td style="color:var(--primary); font-weight:700;">${Number(o.amount).toLocaleString("vi-VN")}đ</td>
                    <td>${o.status === "paid" ? '<span class="badge badge-paid">Đã xác nhận</span>' : '<span class="badge badge-pending">Chờ duyệt</span>'}</td>
                    <td>
                        ${o.status === "pending"
                            ? `<button class="btn btn-success btn-sm" onclick="approveOrder('${o.id}')">Xác Nhận Chuyển Tiền</button>`
                            : `<button class="btn btn-outline btn-sm" onclick="deleteOrder('${o.id}')">Xóa</button>`}
                    </td>
                </tr>
            `).join("");
        }

        function approveOrder(orderId) {
            const orders = getStorage("dl_orders_v2", []);
            const idx = orders.findIndex(o => o.id === orderId);
            if (idx !== -1) {
                orders[idx].status = "paid";
                setStorage("dl_orders_v2", orders);
                renderAdminOrders();
                renderHistoryTables();
                alert("Đã xác nhận chuyển tiền thành công! Nút tải file DNS đã mở cho khách hàng.");
            }
        }

        function deleteOrder(orderId) {
            const orders = getStorage("dl_orders_v2", []).filter(o => o.id !== orderId);
            setStorage("dl_orders_v2", orders);
            renderAdminOrders();
            renderHistoryTables();
        }

        function renderAdminPackages() {
            const packages = getStorage("dl_packages_v2", defaultPackages);
            const list = document.getElementById("adminPackagesList");
            list.innerHTML = packages.map(p => `
                <div style="display:flex; justify-content:space-between; align-items:center; gap:10px; flex-wrap:wrap; background:var(--bg-dark); padding:12px; border-radius:10px; margin-bottom:8px; border:1px solid var(--border);">
                    <div>
                        <span class="badge badge-pending" style="margin-right:6px;">${p.category === 'addon' ? 'Sản Phẩm Phụ' : 'DNS'}</span>
                        <strong>${p.name}</strong> - <span style="color:var(--primary);">${Number(p.price).toLocaleString("vi-VN")}đ ${p.duration}</span>
                    </div>
                    <div style="display:flex; gap:6px;">
                        <button class="btn btn-info btn-sm" onclick="startEditPackage('${p.id}')"><i class="fa-solid fa-pen"></i> Sửa</button>
                        <button class="btn btn-danger btn-sm" onclick="deletePackage('${p.id}')"><i class="fa-solid fa-trash"></i> Xóa</button>
                    </div>
                </div>
            `).join("");
        }

        function startEditPackage(id) {
            const packages = getStorage("dl_packages_v2", defaultPackages);
            const pkg = packages.find(p => p.id === id);
            if (!pkg) return;

            document.getElementById("editPkgId").value = pkg.id;
            document.getElementById("pkgFormTitle").textContent = "✎ Chỉnh Sửa Gói / Sản Phẩm";
            document.getElementById("pkgName").value = pkg.name;
            document.getElementById("pkgCategory").value = pkg.category || "dns";
            document.getElementById("pkgPrice").value = pkg.price;
            document.getElementById("pkgDuration").value = pkg.duration;
            document.getElementById("pkgImage").value = pkg.image;
            document.getElementById("pkgFeatures").value = (pkg.features || []).join("\n");
            document.getElementById("pkgPopular").checked = Boolean(pkg.popular);
            document.getElementById("pkgSubmitBtn").textContent = "Cập Nhật Thay Đổi";
        }

        function resetPackageForm() {
            document.getElementById("editPkgId").value = "";
            document.getElementById("pkgFormTitle").textContent = "+ Thêm Gói DNS / Sản Phẩm Mới";
            document.getElementById("pkgName").value = "";
            document.getElementById("pkgCategory").value = "dns";
            document.getElementById("pkgPrice").value = "";
            document.getElementById("pkgDuration").value = "";
            document.getElementById("pkgImage").value = "";
            document.getElementById("pkgFeatures").value = "";
            document.getElementById("pkgPopular").checked = false;
            document.getElementById("pkgSubmitBtn").textContent = "Lưu Gói Lên Web";
        }

        function handleSavePackage(e) {
            e.preventDefault();
            const editId = document.getElementById("editPkgId").value;
            const name = document.getElementById("pkgName").value.trim();
            const category = document.getElementById("pkgCategory").value;
            const price = Number(document.getElementById("pkgPrice").value);
            const duration = document.getElementById("pkgDuration").value.trim();
            const image = document.getElementById("pkgImage").value.trim();
            const features = document.getElementById("pkgFeatures").value.split("\n").map(s => s.trim()).filter(Boolean);
            const popular = document.getElementById("pkgPopular").checked;

            const packages = getStorage("dl_packages_v2", defaultPackages);

            if (editId) {
                const idx = packages.findIndex(p => p.id === editId);
                if (idx !== -1) {
                    packages[idx] = { ...packages[idx], name, category, price, duration, image, features, popular };
                }
                alert("Đã cập nhật gói thành công!");
            } else {
                packages.push({
                    id: "pkg_" + Date.now(),
                    name,
                    category,
                    price,
                    duration,
                    image,
                    features,
                    popular
                });
                alert("Đã thêm gói mới lên website!");
            }

            setStorage("dl_packages_v2", packages);
            resetPackageForm();
            renderPackages();
            renderAdminPackages();
        }

        function deletePackage(id) {
            if (!confirm("Xóa gói này khỏi website?")) return;
            const packages = getStorage("dl_packages_v2", defaultPackages).filter(p => p.id !== id);
            setStorage("dl_packages_v2", packages);
            renderPackages();
            renderAdminPackages();
        }

        function saveDnsConfig() {
            const fileName = document.getElementById("dnsFileNameInput").value.trim() || "LocketGold_DucLoiStore.mobileconfig";
            const content = document.getElementById("dnsFileContentInput").value;
            setStorage("dl_dns_config_v2", { fileName, content });
            alert("Đã lưu cấu hình file DNS tự động!");
        }

        function saveWebSettings() {
            const settings = {
                enableAi: document.getElementById("toggleAiFeature").checked,
                enableHistory: document.getElementById("toggleHistoryFeature").checked,
                enableFloatingContact: document.getElementById("toggleFloatingContact").checked,
                geminiApiKey: document.getElementById("geminiApiKeyInput").value.trim()
            };
            setStorage("dl_web_settings_v2", settings);
            applyWebSettings();
            alert("Đã lưu cài đặt tính năng website!");
        }

        function closeModal(id) {
            document.getElementById(id).classList.remove("active");
        }

        function copyText(text) {
            navigator.clipboard.writeText(text);
            alert("Đã sao chép: " + text);
        }

        // Khởi tạo
        applyWebSettings();
        renderAuthHeader();
        renderPackages();
        renderHistoryTables();
        if (window.location.hash === "#admin") openSecretAdmin();
    </script>
</body>
</html>
