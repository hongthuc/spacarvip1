<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>SPA CARVIP - Chăm Sóc & Nâng Cấp Ô Tô Chuyên Nghiệp Đà Nẵng | spacarvip.com</title>
    <meta name="description" content="SPA CARVIP - 495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng. Chuyên màn hình Android ô tô, Camera 360, độ loa, bọc ghế da Nappa, độ đèn Bi Laser, dán phim cách nhiệt 3M chính hãng. Hotline: 0905.451.375.">

    <!-- Ảnh thumbnail là logo trang web khi chia sẻ liên kết lên Zalo, Facebook -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="SPA CARVIP">
    <meta property="og:title" content="SPA CARVIP - Trung Tâm Chăm Sóc & Nâng Cấp Ô Tô Đà Nẵng">
    <meta property="og:description" content="495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng | Hotline: 0905.451.375 | spacarvip.com - Chuyên đồ chơi xe hơi, màn hình Android, camera 360, độ đèn & chăm sóc xe chuyên nghiệp.">
    <meta property="og:url" content="https://spacarvip.com">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1HOClhYdeE-oWCoSvqzu_Zwy0Uvn7onQE=w1200">
    <meta property="og:image:alt" content="Logo SPA CARVIP Đà Nẵng">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="SPA CARVIP - Chăm Sóc & Nâng Cấp Ô Tô Đà Nẵng">
    <meta name="twitter:description" content="495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng | Hotline: 0905.451.375">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1HOClhYdeE-oWCoSvqzu_Zwy0Uvn7onQE=w1200">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1HOClhYdeE-oWCoSvqzu_Zwy0Uvn7onQE=w256">

    <!-- Font Inter chuẩn hiện đại, sắc nét trên mọi thiết bị -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            dark: '#14161A',
                            charcoal: '#1E2229',
                            gold: '#C59B38',
                            goldDark: '#A67E22',
                            goldLight: '#F8F3E6',
                            red: '#C82333',
                            border: '#E5E7EB',
                            bg: '#F7F8FA',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Reset chuẩn đảm bảo tuyệt đối không tràn viền ngang và không lệch phải */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #FFFFFF;
            color: #22252A;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }
        @media (min-width: 1024px) {
            .site-container {
                width: 98%;
                max-width: 98vw;
                padding-left: 16px;
                padding-right: 16px;
            }
        }

        /* Chuẩn thanh tiêu đề Flatsome UX Builder */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #ECEEF2;
            padding-bottom: 10px;
            margin-bottom: 18px;
            gap: 12px;
            flex-wrap: wrap;
        }
        .flatsome-section-title h2 {
            position: relative;
            font-size: 16px;
            font-weight: 700;
            text-transform: uppercase;
            color: #14161A;
            margin: 0;
            letter-spacing: 0.02em;
        }
        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 18px;
            }
        }
        .flatsome-section-title h2::after {
            content: "";
            position: absolute;
            left: 0;
            bottom: -12px;
            width: 100%;
            height: 2px;
            background-color: #C59B38;
        }

        /* Menu danh mục trên máy tính: chữ gọn, không bao giờ xuống dòng trong 1 tên danh mục */
        .desktop-nav-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 2px 4px;
            margin: 0;
            padding: 0;
            list-style: none;
        }
        .desktop-nav-item {
            position: relative;
            flex-shrink: 0;
        }
        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            white-space: nowrap;
            font-size: 12px;
            font-weight: 600;
            color: #F3F4F6;
            padding: 10px 8px;
            text-decoration: none;
            transition: color 0.2s ease, background-color 0.2s ease;
            border-radius: 4px;
        }
        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 12.5px;
                padding: 11px 10px;
            }
        }
        @media (min-width: 1440px) {
            .desktop-nav-link {
                font-size: 13px;
                padding: 11px 12px;
            }
        }
        .desktop-nav-link:hover,
        .desktop-nav-link.active {
            color: #E5BF5D;
            background-color: rgba(255, 255, 255, 0.06);
        }

        /* Dropdown menu chuẩn Flatsome */
        .desktop-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 245px;
            background: #FFFFFF;
            border: 1px solid #E5E7EB;
            border-top: 2px solid #C59B38;
            border-radius: 0 0 8px 8px;
            box-shadow: 0 12px 28px rgba(0, 0, 0, 0.14);
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 6px 0;
        }
        .desktop-nav-item:hover .desktop-dropdown,
        .desktop-nav-item:focus-within .desktop-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .desktop-dropdown a {
            display: block;
            padding: 8px 14px;
            font-size: 13px;
            color: #374151;
            text-decoration: none;
            transition: all 0.15s ease;
            white-space: nowrap;
        }
        .desktop-dropdown a:hover {
            background-color: #F8F3E6;
            color: #A67E22;
            padding-left: 18px;
        }

        /* Banner tự trượt: chuẩn tỷ lệ 300x250 trên điện thoại và 1920x1000 trên máy tính */
        .hero-slider-wrapper {
            position: relative;
            width: 100%;
            margin: 0 auto;
            overflow: hidden;
            border-radius: 10px;
            background-color: #14161A;
            aspect-ratio: 300 / 250;
        }
        @media (min-width: 768px) {
            .hero-slider-wrapper {
                aspect-ratio: 1920 / 1000;
            }
        }
        .hero-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .hero-slide.active {
            opacity: 1;
            visibility: visible;
            z-index: 2;
        }

        /* Thẻ sản phẩm Flatsome đơn giản, gọn gàng */
        .product-card {
            background: #FFFFFF;
            border: 1px solid #ECEEF2;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: box-shadow 0.25s ease, border-color 0.25s ease, transform 0.25s ease;
            position: relative;
        }
        .product-card:hover {
            border-color: #D9C082;
            box-shadow: 0 8px 22px rgba(20, 22, 26, 0.08);
            transform: translateY(-2px);
        }

        /* Nhãn % giảm giá chuẩn Flatsome nằm góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #C59B38;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
            letter-spacing: -0.02em;
        }
        @media (min-width: 768px) {
            .flatsome-sale-badge {
                width: 42px;
                height: 42px;
                font-size: 12px;
            }
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị trọn vẹn không bị cắt chữ */
        .product-title-flatsome {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 500;
            color: #1F2937;
            word-break: break-word;
            overflow-wrap: anywhere;
        }
        @media (min-width: 768px) {
            .product-title-flatsome {
                font-size: 13.5px;
            }
        }

        /* Ẩn thanh cuộn nhưng vẫn vuốt mượt cho thanh danh mục di động */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Hiệu ứng rung nhẹ cho nút liên hệ nổi */
        @keyframes pulseRing {
            0% { transform: scale(0.95); opacity: 0.75; }
            70% { transform: scale(1.28); opacity: 0; }
            100% { transform: scale(1.28); opacity: 0; }
        }
        .contact-pulse::before {
            content: "";
            position: absolute;
            inset: 0;
            border-radius: 9999px;
            background: inherit;
            z-index: -1;
            animation: pulseRing 2s infinite;
        }
    </style>
</head>
<body class="bg-white text-gray-800">

    <!-- ==================== HEADER (2 HÀNG CHUẨN FLATSOME) ==================== -->
    <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-200 w-full">
        <!-- HÀNG TRÊN: LOGO GỌN NHỎ + TÌM KIẾM + GIỎ HÀNG (KHÔNG CÓ NÚT GỌI NGAY) -->
        <div class="site-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-6">
                <!-- Nút mở menu trên điện thoại + Logo -->
                <div class="flex items-center gap-2.5 shrink-0">
                    <button type="button" id="mobileMenuBtn" aria-label="Mở danh mục" class="lg:hidden w-9 h-9 rounded-lg border border-gray-200 flex items-center justify-center text-gray-700 hover:bg-gray-100 active:scale-95 transition">
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>
                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group" title="SPA CARVIP - spacarvip.com">
                        <img
                            src="https://lh3.googleusercontent.com/d/1HOClhYdeE-oWCoSvqzu_Zwy0Uvn7onQE=w400"
                            alt="Logo SPA CARVIP"
                            data-drive-id="1HOClhYdeE-oWCoSvqzu_Zwy0Uvn7onQE"
                            onerror="handleDriveImageError(this, 'SPA+CARVIP')"
                            class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] md:max-w-[135px] object-contain rounded"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-sm md:text-base font-extrabold tracking-wide text-brand-dark group-hover:text-brand-gold transition">SPA CARVIP</span>
                            <span class="text-[10px] font-medium text-gray-500">spacarvip.com</span>
                        </div>
                    </a>
                </div>

                <!-- Thanh tìm kiếm sản phẩm (Hàng trên) -->
                <div class="flex-1 max-w-xl mx-1 sm:mx-2">
                    <form id="headerSearchForm" class="relative flex items-center w-full" onsubmit="handleSearchSubmit(event)">
                        <input
                            type="text"
                            id="searchInput"
                            placeholder="Tìm màn hình Zestech, Camera 360, đèn Bi Laser..."
                            autocomplete="off"
                            class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-brand-gold focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 w-7 h-7 md:w-8 md:h-8 rounded-full bg-brand-dark text-brand-gold hover:bg-brand-gold hover:text-white flex items-center justify-center transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                </div>

                <!-- Giỏ hàng (Hàng trên - gọn gàng, không tràn viền) -->
                <div class="flex items-center shrink-0">
                    <button type="button" onclick="openCartDrawer()" class="relative flex items-center gap-2 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-full border border-gray-200 bg-white hover:border-brand-gold hover:bg-brand-goldLight transition active:scale-95">
                        <i class="fa-solid fa-cart-shopping text-brand-dark text-sm md:text-base"></i>
                        <span class="hidden md:inline text-xs font-semibold text-brand-dark">Giỏ hàng</span>
                        <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold text-white bg-brand-gold rounded-full">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- HÀNG DƯỚI (MÁY TÍNH): DANH MỤC GỌN 1 HÀNG, KHÔNG XUỐNG DÒNG TÊN DANH MỤC -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-dark border-t border-gray-800 w-full">
            <div class="site-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" class="desktop-nav-link active">TRANG CHỦ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#san-pham" class="desktop-nav-link">SẢN PHẨM <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i></a>
                        <div class="desktop-dropdown">
                            <a href="#man-hinh-am-thanh">Màn hình &amp; Âm thanh</a>
                            <a href="#camera-an-toan">Camera &amp; Thiết bị an toàn</a>
                            <a href="#noi-that-tien-nghi">Nội thất &amp; Tiện nghi trong xe</a>
                            <a href="#do-den-ngoai-that">Độ đèn &amp; Ngoại thất</a>
                            <a href="#dich-vu-lap-dat">Dịch vụ lắp đặt &amp; Độ xe</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#man-hinh-am-thanh" class="desktop-nav-link">Màn hình &amp; Âm thanh <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i></a>
                        <div class="desktop-dropdown">
                            <a href="#man-hinh-am-thanh" onclick="filterSection('man-hinh-am-thanh', 'Màn hình Android ô tô')">Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes)</a>
                            <a href="#man-hinh-am-thanh" onclick="filterSection('man-hinh-am-thanh', 'Android Box ô tô')">Android Box ô tô</a>
                            <a href="#man-hinh-am-thanh" onclick="filterSection('man-hinh-am-thanh', 'Độ loa & Âm thanh')">Độ loa &amp; Âm thanh (Loa Sub, loa cánh, amply)</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#camera-an-toan" class="desktop-nav-link">Camera &amp; Thiết bị an toàn <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i></a>
                        <div class="desktop-dropdown">
                            <a href="#camera-an-toan" onclick="filterSection('camera-an-toan', 'Camera hành trình')">Camera hành trình (Vietmap, 70mai)</a>
                            <a href="#camera-an-toan" onclick="filterSection('camera-an-toan', 'Camera 360 độ ô tô')">Camera 360 độ ô tô</a>
                            <a href="#camera-an-toan" onclick="filterSection('camera-an-toan', 'Cảm biến áp suất lốp')">Cảm biến áp suất lốp (TPMS)</a>
                            <a href="#camera-an-toan" onclick="filterSection('camera-an-toan', 'Cảm biến va chạm')">Cảm biến va chạm / Cảnh báo điểm mù</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#noi-that-tien-nghi" class="desktop-nav-link">Nội thất &amp; Tiện nghi trong xe <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i></a>
                        <div class="desktop-dropdown">
                            <a href="#noi-that-tien-nghi" onclick="filterSection('noi-that-tien-nghi', 'Bọc ghế da ô tô')">Bọc ghế da ô tô (Da Nappa, da công nghiệp)</a>
                            <a href="#noi-that-tien-nghi" onclick="filterSection('noi-that-tien-nghi', 'Thảm lót sàn')">Thảm lót sàn (Kata, Kardo, 360, TPE)</a>
                            <a href="#noi-that-tien-nghi" onclick="filterSection('noi-that-tien-nghi', 'Độ trần sao')">Độ trần sao / Bọc trần da lộn</a>
                            <a href="#noi-that-tien-nghi" onclick="filterSection('noi-that-tien-nghi', 'Cửa hít tự động')">Cửa hít tự động / Cốp điện tự động</a>
                            <a href="#noi-that-tien-nghi" onclick="filterSection('noi-that-tien-nghi', 'Đề nổ từ xa Smartkey')">Đề nổ từ xa Smartkey</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#do-den-ngoai-that" class="desktop-nav-link">Độ đèn &amp; Ngoại thất <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i></a>
                        <div class="desktop-dropdown">
                            <a href="#do-den-ngoai-that" onclick="filterSection('do-den-ngoai-that', 'Độ đèn tăng sáng')">Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
                            <a href="#do-den-ngoai-that" onclick="filterSection('do-den-ngoai-that', 'Đèn LED nội thất')">Đèn LED nội thất (Ambient Light)</a>
                            <a href="#do-den-ngoai-that" onclick="filterSection('do-den-ngoai-that', 'Dán phim cách nhiệt')">Dán phim cách nhiệt (3M, Llumar, Xpel)</a>
                            <a href="#do-den-ngoai-that" onclick="filterSection('do-den-ngoai-that', 'Phụ kiện trang trí')">Phụ kiện trang trí (Vè che mưa, bệ bước...)</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#dich-vu-lap-dat" class="desktop-nav-link">Dịch vụ lắp đặt &amp; Độ xe</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- HÀNG DƯỚI (ĐIỆN THOẠI): THANH DANH MỤC CUỘN NGANG NHỎ GỌN, ĐẸP MẮT -->
        <div class="lg:hidden bg-brand-dark border-t border-gray-800 w-full">
            <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-3 py-2">
                <a href="#trang-chu" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded bg-brand-gold text-white">Trang chủ</a>
                <a href="#man-hinh-am-thanh" class="shrink-0 whitespace-nowrap text-[11.5px] font-medium px-2.5 py-1 rounded bg-white/10 text-gray-100 hover:bg-brand-gold transition">Màn hình &amp; Âm thanh</a>
                <a href="#camera-an-toan" class="shrink-0 whitespace-nowrap text-[11.5px] font-medium px-2.5 py-1 rounded bg-white/10 text-gray-100 hover:bg-brand-gold transition">Camera &amp; An toàn</a>
                <a href="#noi-that-tien-nghi" class="shrink-0 whitespace-nowrap text-[11.5px] font-medium px-2.5 py-1 rounded bg-white/10 text-gray-100 hover:bg-brand-gold transition">Nội thất &amp; Tiện nghi</a>
                <a href="#do-den-ngoai-that" class="shrink-0 whitespace-nowrap text-[11.5px] font-medium px-2.5 py-1 rounded bg-white/10 text-gray-100 hover:bg-brand-gold transition">Độ đèn &amp; Ngoại thất</a>
                <a href="#dich-vu-lap-dat" class="shrink-0 whitespace-nowrap text-[11.5px] font-medium px-2.5 py-1 rounded bg-white/10 text-gray-100 hover:bg-brand-gold transition">Dịch vụ lắp đặt</a>
                <a href="#tin-tuc" class="shrink-0 whitespace-nowrap text-[11.5px] font-medium px-2.5 py-1 rounded bg-white/10 text-gray-100 hover:bg-brand-gold transition">Tin tức</a>
                <a href="#lien-he" class="shrink-0 whitespace-nowrap text-[11.5px] font-medium px-2.5 py-1 rounded bg-white/10 text-gray-100 hover:bg-brand-gold transition">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MENU TRƯỢT DI ĐỘNG (MOBILE DRAWER) ==================== -->
    <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/60 z-[70] hidden transition-opacity" onclick="closeMobileMenu()"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-[80] shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 bg-brand-dark text-white">
            <div class="flex items-center gap-2">
                <img
                    src="https://lh3.googleusercontent.com/d/1HOClhYdeE-oWCoSvqzu_Zwy0Uvn7onQE=w256"
                    alt="SPA CARVIP"
                    data-drive-id="1HOClhYdeE-oWCoSvqzu_Zwy0Uvn7onQE"
                    onerror="handleDriveImageError(this, 'SPA+CARVIP')"
                    class="h-8 w-auto object-contain rounded"
                >
                <span class="font-bold text-sm text-brand-gold">SPA CARVIP</span>
            </div>
            <button type="button" onclick="closeMobileMenu()" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center text-white">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2">
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-2.5 text-sm font-semibold text-brand-dark border-b border-gray-100">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-2.5 text-sm font-semibold text-brand-dark border-b border-gray-100">GIỚI THIỆU</a>

            <!-- Nhóm danh mục con di động -->
            <div class="border-b border-gray-100">
                <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-2.5 text-sm font-semibold text-brand-dark">
                    <span>Màn hình &amp; Âm thanh</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400 transition-transform"></i>
                </button>
                <div class="hidden bg-gray-50 px-5 pb-2 space-y-1.5 text-xs text-gray-700">
                    <a href="#man-hinh-am-thanh" onclick="filterSection('man-hinh-am-thanh', 'Màn hình Android ô tô'); closeMobileMenu()" class="block py-1">• Màn hình Android ô tô</a>
                    <a href="#man-hinh-am-thanh" onclick="filterSection('man-hinh-am-thanh', 'Android Box ô tô'); closeMobileMenu()" class="block py-1">• Android Box ô tô</a>
                    <a href="#man-hinh-am-thanh" onclick="filterSection('man-hinh-am-thanh', 'Độ loa & Âm thanh'); closeMobileMenu()" class="block py-1">• Độ loa &amp; Âm thanh</a>
                </div>
            </div>

            <div class="border-b border-gray-100">
                <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-2.5 text-sm font-semibold text-brand-dark">
                    <span>Camera &amp; Thiết bị an toàn</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400 transition-transform"></i>
                </button>
                <div class="hidden bg-gray-50 px-5 pb-2 space-y-1.5 text-xs text-gray-700">
                    <a href="#camera-an-toan" onclick="filterSection('camera-an-toan', 'Camera hành trình'); closeMobileMenu()" class="block py-1">• Camera hành trình</a>
                    <a href="#camera-an-toan" onclick="filterSection('camera-an-toan', 'Camera 360 độ ô tô'); closeMobileMenu()" class="block py-1">• Camera 360 độ ô tô</a>
                    <a href="#camera-an-toan" onclick="filterSection('camera-an-toan', 'Cảm biến áp suất lốp'); closeMobileMenu()" class="block py-1">• Cảm biến áp suất lốp (TPMS)</a>
                    <a href="#camera-an-toan" onclick="filterSection('camera-an-toan', 'Cảm biến va chạm'); closeMobileMenu()" class="block py-1">• Cảm biến va chạm / Điểm mù</a>
                </div>
            </div>

            <div class="border-b border-gray-100">
                <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-2.5 text-sm font-semibold text-brand-dark">
                    <span>Nội thất &amp; Tiện nghi trong xe</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400 transition-transform"></i>
                </button>
                <div class="hidden bg-gray-50 px-5 pb-2 space-y-1.5 text-xs text-gray-700">
                    <a href="#noi-that-tien-nghi" onclick="filterSection('noi-that-tien-nghi', 'Bọc ghế da ô tô'); closeMobileMenu()" class="block py-1">• Bọc ghế da ô tô</a>
                    <a href="#noi-that-tien-nghi" onclick="filterSection('noi-that-tien-nghi', 'Thảm lót sàn'); closeMobileMenu()" class="block py-1">• Thảm lót sàn Kata, Kardo</a>
                    <a href="#noi-that-tien-nghi" onclick="filterSection('noi-that-tien-nghi', 'Độ trần sao'); closeMobileMenu()" class="block py-1">• Độ trần sao / Bọc trần da lộn</a>
                    <a href="#noi-that-tien-nghi" onclick="filterSection('noi-that-tien-nghi', 'Cửa hít tự động'); closeMobileMenu()" class="block py-1">• Cửa hít tự động / Cốp điện</a>
                    <a href="#noi-that-tien-nghi" onclick="filterSection('noi-that-tien-nghi', 'Đề nổ từ xa Smartkey'); closeMobileMenu()" class="block py-1">• Đề nổ từ xa Smartkey</a>
                </div>
            </div>

            <div class="border-b border-gray-100">
                <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-2.5 text-sm font-semibold text-brand-dark">
                    <span>Độ đèn &amp; Ngoại thất</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400 transition-transform"></i>
                </button>
                <div class="hidden bg-gray-50 px-5 pb-2 space-y-1.5 text-xs text-gray-700">
                    <a href="#do-den-ngoai-that" onclick="filterSection('do-den-ngoai-that', 'Độ đèn tăng sáng'); closeMobileMenu()" class="block py-1">• Độ đèn tăng sáng (Bi Laser, Bi LED)</a>
                    <a href="#do-den-ngoai-that" onclick="filterSection('do-den-ngoai-that', 'Đèn LED nội thất'); closeMobileMenu()" class="block py-1">• Đèn LED nội thất Ambient Light</a>
                    <a href="#do-den-ngoai-that" onclick="filterSection('do-den-ngoai-that', 'Dán phim cách nhiệt'); closeMobileMenu()" class="block py-1">• Dán phim cách nhiệt 3M</a>
                    <a href="#do-den-ngoai-that" onclick="filterSection('do-den-ngoai-that', 'Phụ kiện trang trí'); closeMobileMenu()" class="block py-1">• Phụ kiện trang trí</a>
                </div>
            </div>

            <a href="#dich-vu-lap-dat" onclick="closeMobileMenu()" class="block px-4 py-2.5 text-sm font-semibold text-brand-dark border-b border-gray-100">Dịch vụ lắp đặt &amp; Độ xe</a>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-2.5 text-sm font-semibold text-brand-dark border-b border-gray-100">Tin tức</a>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-2.5 text-sm font-semibold text-brand-dark border-b border-gray-100">Liên hệ</a>
        </div>
        <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
            <p class="font-semibold text-brand-dark">495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng</p>
            <p>Hotline: <a href="tel:0905451375" class="font-bold text-brand-goldDark">0905.451.375</a></p>
        </div>
    </aside>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- ==================== 2 BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC / 300x250 MOBILE) ==================== -->
        <section class="site-container pt-3 pb-4 md:pt-4 md:pb-6">
            <div id="heroSlider" class="hero-slider-wrapper shadow-md">
                <!-- Banner 1 -->
                <div class="hero-slide active">
                    <img
                        src="https://lh3.googleusercontent.com/d/15Sr4G7ndoksp2MJyHMhu3yUV5_URU88M=w1920"
                        alt="SPA CARVIP - Trung Tâm Chăm Sóc & Nâng Cấp Ô Tô Đà Nẵng"
                        data-drive-id="15Sr4G7ndoksp2MJyHMhu3yUV5_URU88M"
                        onerror="handleDriveImageError(this, 'SPA+CARVIP+DA+NANG')"
                        class="absolute inset-0 w-full h-full object-cover object-center"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-[#101216]/90 via-[#101216]/70 to-[#101216]/45"></div>
                    <!-- Vùng chữ an toàn cách xa 4 viền banner trên cả điện thoại (300x250) và máy tính (1920x1000) -->
                    <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-6 sm:px-12 md:px-20 lg:px-28">
                        <div class="max-w-full md:max-w-[60%] text-left space-y-1.5 sm:space-y-2.5 md:space-y-4">
                            <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-[0.18em] text-[#E5BF5D]">
                                SPACARVIP.COM • 495 MINH MẠNG, ĐÀ NẴNG
                            </p>
                            <h1 class="text-base sm:text-xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug">
                                SPA CARVIP — CHĂM SÓC &amp; NÂNG CẤP Ô TÔ CHUYÊN NGHIỆP
                            </h1>
                            <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-200 leading-relaxed max-w-xl">
                                Màn hình Android, Camera 360, Độ đèn Bi Laser, Bọc ghế da Nappa, Phim cách nhiệt 3M lắp đặt chuẩn zin 100%.
                            </p>
                            <div class="pt-1 md:pt-3 flex flex-wrap items-center gap-2 md:gap-3">
                                <a href="#san-pham" class="inline-flex items-center justify-center px-3.5 py-1.5 md:px-6 md:py-3 rounded-md bg-brand-gold hover:bg-brand-goldDark text-white font-semibold text-[11px] md:text-sm transition">
                                    Xem sản phẩm
                                </a>
                                <a href="#bao-gia" class="inline-flex items-center justify-center px-3.5 py-1.5 md:px-6 md:py-3 rounded-md border border-white/70 text-white hover:bg-white hover:text-brand-dark font-semibold text-[11px] md:text-sm transition">
                                    Nhận báo giá
                                </a>
                            </div>
                        </div>
                        <!-- Khung ảnh thực tế nằm gọn bên trong banner trên máy tính -->
                        <div class="hidden md:flex items-center justify-end w-[36%]">
                            <div class="w-full max-w-[420px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-brand-gold/60 shadow-2xl bg-brand-dark">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F=w900"
                                    alt="Thi công nâng cấp ô tô tại SPA CARVIP"
                                    data-drive-id="1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F"
                                    onerror="handleDriveImageError(this, 'SPA+CARVIP')"
                                    class="w-full h-full object-cover"
                                >
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Banner 2 -->
                <div class="hero-slide">
                    <img
                        src="https://lh3.googleusercontent.com/d/167zJPPYOwL2W82FzMERQnNkQhFrThNeF=w1920"
                        alt="Ưu đãi phụ kiện đồ chơi ô tô chính hãng SPA CARVIP"
                        data-drive-id="167zJPPYOwL2W82FzMERQnNkQhFrThNeF"
                        onerror="handleDriveImageError(this, 'UU+DAI+SPA+CARVIP')"
                        class="absolute inset-0 w-full h-full object-cover object-center"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-[#14161A]/90 via-[#14161A]/75 to-[#14161A]/45"></div>
                    <!-- Vùng chữ an toàn cách xa viền ảnh banner -->
                    <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-6 sm:px-12 md:px-20 lg:px-28">
                        <div class="max-w-full md:max-w-[60%] text-left space-y-1.5 sm:space-y-2.5 md:space-y-4">
                            <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-[0.18em] text-[#E5BF5D]">
                                PHỤ KIỆN CHÍNH HÃNG • BẢO HÀNH ĐIỆN TỬ
                            </p>
                            <h2 class="text-base sm:text-xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug">
                                ƯU ĐÃI NÂNG CẤP XẾ YÊU GIẢM ĐẾN 34% TẠI ĐÀ NẴNG
                            </h2>
                            <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-200 leading-relaxed max-w-xl">
                                Phân phối chính hãng Zestech, OledPro, Gotech, Teyes, Vietmap, 70mai, Audison, TexPad. Tư vấn tận tâm 0905.451.375.
                            </p>
                            <div class="pt-1 md:pt-3 flex flex-wrap items-center gap-2 md:gap-3">
                                <a href="#man-hinh-am-thanh" class="inline-flex items-center justify-center px-3.5 py-1.5 md:px-6 md:py-3 rounded-md bg-brand-gold hover:bg-brand-goldDark text-white font-semibold text-[11px] md:text-sm transition">
                                    Khám phá ưu đãi
                                </a>
                                <a href="#dich-vu-lap-dat" class="inline-flex items-center justify-center px-3.5 py-1.5 md:px-6 md:py-3 rounded-md border border-white/70 text-white hover:bg-white hover:text-brand-dark font-semibold text-[11px] md:text-sm transition">
                                    Dịch vụ độ xe
                                </a>
                            </div>
                        </div>
                        <!-- Khung ảnh thực tế nằm gọn bên trong banner trên máy tính -->
                        <div class="hidden md:flex items-center justify-end w-[36%]">
                            <div class="w-full max-w-[420px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-brand-gold/60 shadow-2xl bg-brand-dark">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1oLyglmCh-6zOjZ25XdjTiMWqp9_-9AhW=w900"
                                    alt="Không gian xưởng dịch vụ SPA CARVIP"
                                    data-drive-id="1oLyglmCh-6zOjZ25XdjTiMWqp9_-9AhW"
                                    onerror="handleDriveImageError(this, 'SPA+CARVIP')"
                                    class="w-full h-full object-cover"
                                >
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút điều hướng slider trái/phải gọn gàng -->
                <button type="button" onclick="prevSlide()" aria-label="Banner trước" class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-gold text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
                </button>
                <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo" class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-gold text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
                </button>

                <!-- Chấm chỉ báo 2 slide -->
                <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToSlide(0)" aria-label="Slide 1" class="slider-dot w-5 h-1.5 md:w-7 md:h-2 rounded-full bg-brand-gold transition-all"></button>
                    <button type="button" onclick="goToSlide(1)" aria-label="Slide 2" class="slider-dot w-2 h-1.5 md:w-2.5 md:h-2 rounded-full bg-white/60 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- ==================== KẾT QUẢ TÌM KIẾM (ẨN MẶC ĐỊNH, HIỆN KHI NGƯỜI DÙNG TÌM) ==================== -->
        <section id="searchResultsSection" class="site-container py-4 hidden">
            <div class="flatsome-section-title">
                <h2 id="searchResultsHeading">Kết quả tìm kiếm</h2>
                <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-brand-goldDark hover:underline">
                    <i class="fa-solid fa-xmark mr-1"></i>Đóng tìm kiếm
                </button>
            </div>
            <div id="searchResultsGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-3 md:gap-4"></div>
        </section>

        <!-- ==================== DANH MỤC SẢN PHẨM TRANG CHỦ (CHUẨN FLATSOME) ==================== -->
        <div id="san-pham" class="space-y-8 md:space-y-11 py-3 md:py-5">

            <!-- 1. MÀN HÌNH & ÂM THANH -->
            <section id="man-hinh-am-thanh" class="site-container scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>Màn hình &amp; Âm thanh</h2>
                    <div class="flex items-center gap-1.5 flex-wrap" data-filter-group="man-hinh-am-thanh">
                        <button type="button" onclick="filterSection('man-hinh-am-thanh', 'all')" class="filter-btn active text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-brand-dark text-white transition">Tất cả</button>
                        <button type="button" onclick="filterSection('man-hinh-am-thanh', 'Màn hình Android ô tô')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Màn hình Android</button>
                        <button type="button" onclick="filterSection('man-hinh-am-thanh', 'Android Box ô tô')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Android Box</button>
                        <button type="button" onclick="filterSection('man-hinh-am-thanh', 'Độ loa & Âm thanh')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Độ loa &amp; Âm thanh</button>
                    </div>
                </div>
                <div id="grid-man-hinh-am-thanh" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-3 md:gap-4"></div>
            </section>

            <!-- 2. CAMERA & THIẾT BỊ AN TOÀN -->
            <section id="camera-an-toan" class="site-container scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>Camera &amp; Thiết bị an toàn</h2>
                    <div class="flex items-center gap-1.5 flex-wrap" data-filter-group="camera-an-toan">
                        <button type="button" onclick="filterSection('camera-an-toan', 'all')" class="filter-btn active text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-brand-dark text-white transition">Tất cả</button>
                        <button type="button" onclick="filterSection('camera-an-toan', 'Camera hành trình')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Camera hành trình</button>
                        <button type="button" onclick="filterSection('camera-an-toan', 'Camera 360 độ ô tô')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Camera 360 độ</button>
                        <button type="button" onclick="filterSection('camera-an-toan', 'Cảm biến áp suất lốp')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Áp suất lốp TPMS</button>
                        <button type="button" onclick="filterSection('camera-an-toan', 'Cảm biến va chạm')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Cảm biến lùi</button>
                    </div>
                </div>
                <div id="grid-camera-an-toan" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-3 md:gap-4"></div>
            </section>

            <!-- 3. NỘI THẤT & TIỆN NGHI TRONG XE -->
            <section id="noi-that-tien-nghi" class="site-container scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>Nội thất &amp; Tiện nghi trong xe</h2>
                    <div class="flex items-center gap-1.5 flex-wrap" data-filter-group="noi-that-tien-nghi">
                        <button type="button" onclick="filterSection('noi-that-tien-nghi', 'all')" class="filter-btn active text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-brand-dark text-white transition">Tất cả</button>
                        <button type="button" onclick="filterSection('noi-that-tien-nghi', 'Bọc ghế da ô tô')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Bọc ghế da</button>
                        <button type="button" onclick="filterSection('noi-that-tien-nghi', 'Thảm lót sàn')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Thảm lót sàn</button>
                        <button type="button" onclick="filterSection('noi-that-tien-nghi', 'Độ trần sao')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Trần sao</button>
                        <button type="button" onclick="filterSection('noi-that-tien-nghi', 'Cửa hít tự động')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Cửa hít</button>
                        <button type="button" onclick="filterSection('noi-that-tien-nghi', 'Đề nổ từ xa Smartkey')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Smartkey</button>
                    </div>
                </div>
                <div id="grid-noi-that-tien-nghi" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-3 md:gap-4"></div>
            </section>

            <!-- 4. ĐỘ ĐÈN & NGOẠI THẤT -->
            <section id="do-den-ngoai-that" class="site-container scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>Độ đèn &amp; Ngoại thất</h2>
                    <div class="flex items-center gap-1.5 flex-wrap" data-filter-group="do-den-ngoai-that">
                        <button type="button" onclick="filterSection('do-den-ngoai-that', 'all')" class="filter-btn active text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-brand-dark text-white transition">Tất cả</button>
                        <button type="button" onclick="filterSection('do-den-ngoai-that', 'Độ đèn tăng sáng')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Độ đèn tăng sáng</button>
                        <button type="button" onclick="filterSection('do-den-ngoai-that', 'Đèn LED nội thất')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">LED Ambient Light</button>
                        <button type="button" onclick="filterSection('do-den-ngoai-that', 'Dán phim cách nhiệt')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Phim cách nhiệt 3M</button>
                        <button type="button" onclick="filterSection('do-den-ngoai-that', 'Phụ kiện trang trí')" class="filter-btn text-[11.5px] md:text-xs font-medium px-2.5 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-goldLight transition">Phụ kiện trang trí</button>
                    </div>
                </div>
                <div id="grid-do-den-ngoai-that" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-3 md:gap-4"></div>
            </section>
        </div>

        <!-- ==================== DỊCH VỤ LẮP ĐẶT & ĐỘ XE ==================== -->
        <section id="dich-vu-lap-dat" class="bg-brand-bg py-8 md:py-12 mt-4 scroll-mt-24">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2>Dịch vụ lắp đặt &amp; Độ xe</h2>
                    <a href="#bao-gia" class="text-xs font-semibold text-brand-goldDark hover:underline">Đặt lịch thi công &rarr;</a>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-7 items-center bg-white border border-gray-200 rounded-xl p-4 md:p-6">
                    <div class="lg:col-span-5">
                        <div class="aspect-[4/3] w-full rounded-lg overflow-hidden bg-gray-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w1000"
                                alt="Dịch vụ lắp đặt và độ xe chuyên nghiệp tại SPA CARVIP Đà Nẵng"
                                data-drive-id="14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
                                onerror="handleDriveImageError(this, 'DICH+VU+LAP+DAT')"
                                class="w-full h-full object-cover"
                            >
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-4">
                        <h3 class="text-lg md:text-2xl font-bold text-brand-dark">
                            Thi Công Lắp Đặt Chuẩn Zin — Chăm Sóc Xe Toàn Diện Tại Đà Nẵng
                        </h3>
                        <p class="text-sm text-gray-600 leading-relaxed">
                            Tại <strong>SPA CARVIP (495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng)</strong>, mọi hạng mục nâng cấp đồ chơi xe hơi đều sử dụng giắc cắm zin theo từng dòng xe, không cắt trích dây điện, đảm bảo an toàn hệ thống và giữ nguyên chế độ bảo hành hãng.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm">
                            <div class="p-3 rounded-lg bg-brand-bg border border-gray-100">
                                <p class="font-semibold text-brand-dark mb-1"><i class="fa-solid fa-wrench text-brand-gold mr-1.5"></i>Lắp đặt phụ kiện điện tử</p>
                                <p class="text-xs text-gray-600">Màn hình Android, Camera 360, Android Box, Cảm biến áp suất lốp, Smartkey.</p>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-bg border border-gray-100">
                                <p class="font-semibold text-brand-dark mb-1"><i class="fa-solid fa-lightbulb text-brand-gold mr-1.5"></i>Độ đèn &amp; Dán phim cách nhiệt</p>
                                <p class="text-xs text-gray-600">Canh chỉnh ánh sáng Bi Laser, Bi LED bằng máy cân đèn chuẩn đăng kiểm, dán phim 3M.</p>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-bg border border-gray-100">
                                <p class="font-semibold text-brand-dark mb-1"><i class="fa-solid fa-couch text-brand-gold mr-1.5"></i>Nâng cấp nội thất &amp; Âm thanh</p>
                                <p class="text-xs text-gray-600">Bọc ghế da Nappa, trần sao rơi, thảm sàn đúc, độ loa Sub &amp; cách âm chống ồn.</p>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-bg border border-gray-100">
                                <p class="font-semibold text-brand-dark mb-1"><i class="fa-solid fa-car-side text-brand-gold mr-1.5"></i>Spa chăm sóc xe Detailing</p>
                                <p class="text-xs text-gray-600">Rửa xe chi tiết, vệ sinh khoang máy, khử mùi nội thất, đánh bóng &amp; phủ Ceramic.</p>
                            </div>
                        </div>
                        <div class="pt-1 flex flex-wrap gap-2.5">
                            <a href="#bao-gia" class="inline-flex items-center px-5 py-2.5 rounded-lg bg-brand-dark hover:bg-brand-gold text-white text-xs md:text-sm font-semibold transition">
                                Đăng ký tư vấn lắp đặt
                            </a>
                            <a href="tel:0905451375" class="inline-flex items-center px-5 py-2.5 rounded-lg border border-brand-dark text-brand-dark hover:bg-brand-dark hover:text-white text-xs md:text-sm font-semibold transition">
                                <i class="fa-solid fa-phone mr-2"></i>0905.451.375
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== GIỚI THIỆU, HÌNH ẢNH CỬA HÀNG & THI CÔNG THỰC TẾ ==================== -->
        <section id="gioi-thieu" class="site-container py-8 md:py-12 scroll-mt-24">
            <div class="flatsome-section-title">
                <h2>Giới thiệu SPA CARVIP &amp; Hình ảnh cửa hàng</h2>
                <span class="text-xs text-gray-500">495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng</span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6 mb-8 items-start">
                <div class="lg:col-span-5 space-y-3">
                    <h3 class="text-lg md:text-xl font-bold text-brand-dark">Trung Tâm Chăm Sóc &amp; Độ Xe Uy Tín Tại Đà Nẵng</h3>
                    <p class="text-sm text-gray-600 leading-relaxed">
                        <strong>SPA CARVIP</strong> là địa chỉ tin cậy của đông đảo chủ xe tại Đà Nẵng và khu vực Miền Trung. Với không gian xưởng rộng rãi tại mặt tiền <strong>495 Minh Mạng, Ngũ Hành Sơn</strong>, trang thiết bị hiện đại cùng đội ngũ kỹ thuật viên giàu kinh nghiệm, chúng tôi mang đến giải pháp nâng cấp tiện nghi, an toàn và thẩm mỹ tối ưu cho mọi dòng xe.
                    </p>
                    <ul class="space-y-2 text-sm text-gray-700 pt-1">
                        <li class="flex items-start gap-2"><i class="fa-solid fa-check text-brand-gold mt-1"></i><span>Sản phẩm chính hãng từ Zestech, OledPro, Gotech, Teyes, Vietmap, 70mai, 3M, Audison...</span></li>
                        <li class="flex items-start gap-2"><i class="fa-solid fa-check text-brand-gold mt-1"></i><span>Quy trình thi công tỉ mỉ, sạch sẽ, bảo hành điện tử rõ ràng.</span></li>
                        <li class="flex items-start gap-2"><i class="fa-solid fa-check text-brand-gold mt-1"></i><span>Giá niêm yết minh bạch, tư vấn đúng nhu cầu và ngân sách từng khách hàng.</span></li>
                    </ul>
                </div>

                <!-- 4 ảnh cửa hàng thực tế -->
                <div class="lg:col-span-7 grid grid-cols-2 gap-3">
                    <div class="aspect-[4/3] rounded-lg overflow-hidden border border-gray-200 cursor-pointer group" onclick="openLightbox('15Sr4G7ndoksp2MJyHMhu3yUV5_URU88M', 'Không gian mặt tiền cửa hàng SPA CARVIP - 495 Minh Mạng')">
                        <img src="https://lh3.googleusercontent.com/d/15Sr4G7ndoksp2MJyHMhu3yUV5_URU88M=w800" data-drive-id="15Sr4G7ndoksp2MJyHMhu3yUV5_URU88M" onerror="handleDriveImageError(this, 'CUA+HANG+1')" alt="Cửa hàng SPA CARVIP 1" class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="aspect-[4/3] rounded-lg overflow-hidden border border-gray-200 cursor-pointer group" onclick="openLightbox('167zJPPYOwL2W82FzMERQnNkQhFrThNeF', 'Khu vực thi công & chăm sóc xe SPA CARVIP')">
                        <img src="https://lh3.googleusercontent.com/d/167zJPPYOwL2W82FzMERQnNkQhFrThNeF=w800" data-drive-id="167zJPPYOwL2W82FzMERQnNkQhFrThNeF" onerror="handleDriveImageError(this, 'CUA+HANG+2')" alt="Cửa hàng SPA CARVIP 2" class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="aspect-[4/3] rounded-lg overflow-hidden border border-gray-200 cursor-pointer group" onclick="openLightbox('1oLyglmCh-6zOjZ25XdjTiMWqp9_-9AhW', 'Khu vực trưng bày phụ kiện ô tô SPA CARVIP')">
                        <img src="https://lh3.googleusercontent.com/d/1oLyglmCh-6zOjZ25XdjTiMWqp9_-9AhW=w800" data-drive-id="1oLyglmCh-6zOjZ25XdjTiMWqp9_-9AhW" onerror="handleDriveImageError(this, 'CUA+HANG+3')" alt="Cửa hàng SPA CARVIP 3" class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                    <div class="aspect-[4/3] rounded-lg overflow-hidden border border-gray-200 cursor-pointer group" onclick="openLightbox('1D2iktkwJggBjrwMXQHxs0fcj9LRZ928B', 'Xưởng dịch vụ chăm sóc ô tô SPA CARVIP Đà Nẵng')">
                        <img src="https://lh3.googleusercontent.com/d/1D2iktkwJggBjrwMXQHxs0fcj9LRZ928B=w800" data-drive-id="1D2iktkwJggBjrwMXQHxs0fcj9LRZ928B" onerror="handleDriveImageError(this, 'CUA+HANG+4')" alt="Cửa hàng SPA CARVIP 4" class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    </div>
                </div>
            </div>

            <!-- 10 ảnh thi công thực tế -->
            <div class="flatsome-section-title mt-6">
                <h2>Hình ảnh thi công thực tế tại SPA CARVIP</h2>
                <span class="text-xs text-gray-500">Bấm vào ảnh để phóng to</span>
            </div>
            <div id="realGalleryGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 md:gap-3.5"></div>
        </section>

        <!-- ==================== DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) ==================== -->
        <section id="tin-tuc" class="bg-brand-bg py-8 md:py-12 scroll-mt-24">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2>Tin tức &amp; Kinh nghiệm chăm sóc xe</h2>
                    <span class="text-xs text-gray-500">Cập nhật kiến thức độ xe thực tế</span>
                </div>
                <div id="articlesGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-5"></div>
            </div>
        </section>

        <!-- ==================== FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="bao-gia" class="site-container py-8 md:py-12 scroll-mt-24">
            <div class="bg-brand-dark rounded-xl overflow-hidden shadow-lg grid grid-cols-1 lg:grid-cols-12">
                <div class="lg:col-span-5 p-6 md:p-8 flex flex-col justify-center space-y-4 text-white border-b lg:border-b-0 lg:border-r border-white/10">
                    <p class="text-xs uppercase tracking-widest text-brand-gold font-semibold">Hỗ trợ nhanh 24/7</p>
                    <h2 class="text-xl md:text-2xl font-bold leading-snug">Yêu Cầu Tư Vấn &amp; Nhận Báo Giá Chi Tiết Theo Dòng Xe</h2>
                    <p class="text-xs md:text-sm text-gray-300 leading-relaxed">
                        Để lại thông tin dòng xe và hạng mục bạn đang quan tâm, kỹ thuật viên SPA CARVIP sẽ liên hệ tư vấn cấu hình phù hợp nhất cùng mức giá ưu đãi tại Đà Nẵng.
                    </p>
                    <div class="space-y-2.5 pt-2 text-xs md:text-sm text-gray-200">
                        <p class="flex items-center gap-2.5"><i class="fa-solid fa-location-dot text-brand-gold w-4"></i><span>495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng</span></p>
                        <p class="flex items-center gap-2.5"><i class="fa-solid fa-phone text-brand-gold w-4"></i><a href="tel:0905451375" class="hover:text-brand-gold font-semibold">0905.451.375</a></p>
                        <p class="flex items-center gap-2.5"><i class="fa-solid fa-globe text-brand-gold w-4"></i><span>spacarvip.com</span></p>
                        <p class="flex items-center gap-2.5"><i class="fa-regular fa-clock text-brand-gold w-4"></i><span>T2 – T7: 07:30 – 18:05 | CN: 07:30 – 11:05</span></p>
                    </div>
                </div>
                <div class="lg:col-span-7 p-6 md:p-8 bg-white">
                    <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                <input type="text" id="qName" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-gold">
                            </div>
                            <div>
                                <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                <input type="tel" id="qPhone" required placeholder="VD: 0905 xxx xxx" class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-gold">
                            </div>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="qCar" class="block text-xs font-semibold text-gray-700 mb-1">Dòng xe &amp; Đời xe</label>
                                <input type="text" id="qCar" placeholder="VD: Mazda CX-5 2023, Xpander..." class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-gold">
                            </div>
                            <div>
                                <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Danh mục quan tâm</label>
                                <select id="qService" class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand-gold">
                                    <option value="Màn hình & Âm thanh">Màn hình &amp; Âm thanh</option>
                                    <option value="Camera & Thiết bị an toàn">Camera &amp; Thiết bị an toàn</option>
                                    <option value="Nội thất & Tiện nghi trong xe">Nội thất &amp; Tiện nghi trong xe</option>
                                    <option value="Độ đèn & Ngoại thất">Độ đèn &amp; Ngoại thất</option>
                                    <option value="Dịch vụ lắp đặt & Độ xe">Dịch vụ lắp đặt &amp; Độ xe</option>
                                </select>
                            </div>
                        </div>
                        <div>
                            <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu báo giá</label>
                            <textarea id="qNote" rows="3" placeholder="Ghi chú sản phẩm hoặc gói dịch vụ cần tư vấn..." class="w-full p-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-gold"></textarea>
                        </div>
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <button type="submit" class="px-6 py-2.5 rounded-lg bg-brand-gold hover:bg-brand-goldDark text-white font-semibold text-sm transition active:scale-95">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                            </button>
                            <span id="quoteStatusMsg" class="text-xs font-medium text-green-700 hidden"></span>
                        </div>
                    </form>
                </div>
            </div>
        </section>

        <!-- ==================== BẢN ĐỒ GOOGLE MAPS & FANPAGE FACEBOOK TRÊN TRANG CHỦ ==================== -->
        <section id="lien-he" class="bg-brand-bg py-8 md:py-12 scroll-mt-24">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2>Bản đồ chỉ đường &amp; Fanpage SPA CARVIP</h2>
                    <span class="text-xs text-gray-500">495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng</span>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6">
                    <!-- Bản đồ Google Maps ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white border border-gray-200 rounded-xl overflow-hidden flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between gap-2 flex-wrap">
                            <div class="flex items-center gap-2">
                                <i class="fa-solid fa-map-location-dot text-brand-gold"></i>
                                <span class="text-sm font-bold text-brand-dark">Vị trí SPA CARVIP trên Google Maps</span>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=495+Minh+M%E1%BA%A1ng%2C+Ng%C5%A9+H%C3%A0nh+S%C6%A1n%2C+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-brand-goldDark hover:underline">
                                Mở chỉ đường &rarr;
                            </a>
                        </div>
                        <div class="w-full h-[320px] md:h-[380px] bg-gray-100">
                            <iframe
                                title="Bản đồ SPA CARVIP - 495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng"
                                src="https://maps.google.com/maps?q=495%20Minh%20M%E1%BA%A1ng,%20Ng%C5%A9%20H%C3%A0nh%20S%C6%A1n,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                            ></iframe>
                        </div>
                    </div>

                    <!-- Fanpage Facebook ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white border border-gray-200 rounded-xl overflow-hidden flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                                <span class="text-sm font-bold text-brand-dark">Fanpage chính thức SPA CARVIP</span>
                            </div>
                            <a href="https://www.facebook.com/thich.pham.22827" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-[#1877F2] hover:underline">
                                Xem trên Facebook &rarr;
                            </a>
                        </div>

                        <!-- Khối hiển thị Fanpage trực quan kết hợp Facebook Page Plugin -->
                        <div class="p-4 flex-1 flex flex-col justify-between space-y-4">
                            <!-- Card bìa Fanpage luôn hiển thị đẹp trên mọi trình duyệt -->
                            <div class="rounded-lg border border-gray-200 overflow-hidden bg-white">
                                <div class="relative h-32 w-full bg-brand-dark">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/15Sr4G7ndoksp2MJyHMhu3yUV5_URU88M=w800"
                                        alt="Ảnh bìa Fanpage SPA CARVIP"
                                        data-drive-id="15Sr4G7ndoksp2MJyHMhu3yUV5_URU88M"
                                        onerror="handleDriveImageError(this, 'FANPAGE+SPA+CARVIP')"
                                        class="w-full h-full object-cover opacity-80"
                                    >
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                                    <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                                        <img
                                            src="https://lh3.googleusercontent.com/d/1HOClhYdeE-oWCoSvqzu_Zwy0Uvn7onQE=w256"
                                            alt="Avatar SPA CARVIP"
                                            data-drive-id="1HOClhYdeE-oWCoSvqzu_Zwy0Uvn7onQE"
                                            onerror="handleDriveImageError(this, 'LOGO')"
                                            class="w-12 h-12 rounded-lg object-contain bg-white p-1 border border-white/80 shrink-0"
                                        >
                                        <div class="min-w-0 text-white">
                                            <h3 class="text-sm font-bold truncate">A.Thích Chăm Sóc Ô Tô - SPA CARVIP</h3>
                                            <p class="text-[11px] text-gray-200 truncate">facebook.com/thich.pham.22827</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="p-3.5 space-y-3">
                                    <p class="text-xs text-gray-600 leading-relaxed">
                                        Theo dõi Fanpage để cập nhật hình ảnh xe thi công mỗi ngày, video test thực tế màn hình Android, đèn Bi Laser và các chương trình khuyến mãi mới nhất tại 495 Minh Mạng, Đà Nẵng.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2">
                                        <a href="https://www.facebook.com/thich.pham.22827" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-[#1877F2] hover:bg-[#1465D1] text-white text-xs font-semibold transition">
                                            <i class="fa-brands fa-facebook-f"></i> Theo dõi Fanpage
                                        </a>
                                        <a href="https://zalo.me/0905451375" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-[#0068FF] hover:bg-[#0054CC] text-white text-xs font-semibold transition">
                                            <i class="fa-solid fa-comment-dots"></i> Nhắn tin Zalo
                                        </a>
                                    </div>
                                </div>
                            </div>

                            <!-- Nhúng iframe Fanpage Facebook chuẩn -->
                            <div class="w-full overflow-hidden rounded-lg border border-gray-200 bg-gray-50">
                                <iframe
                                    title="Fanpage SPA CARVIP Facebook"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fthich.pham.22827&tabs=&width=500&height=130&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    class="w-full h-[130px] border-0 overflow-hidden"
                                    scrolling="no"
                                    allow="encrypted-media"
                                    loading="lazy"
                                ></iframe>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-dark text-gray-300 pt-10 pb-6 border-t-4 border-brand-gold w-full">
        <div class="site-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/10">
                <!-- Cột 1: Thương hiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://lh3.googleusercontent.com/d/1HOClhYdeE-oWCoSvqzu_Zwy0Uvn7onQE=w300"
                            alt="Logo SPA CARVIP"
                            data-drive-id="1HOClhYdeE-oWCoSvqzu_Zwy0Uvn7onQE"
                            onerror="handleDriveImageError(this, 'SPA+CARVIP')"
                            class="h-10 w-auto object-contain rounded bg-white p-1"
                        >
                        <div>
                            <p class="font-extrabold text-base text-white">SPA CARVIP</p>
                            <p class="text-[11px] text-brand-gold">spacarvip.com</p>
                        </div>
                    </div>
                    <p class="text-xs leading-relaxed text-gray-400">
                        Trung tâm chăm sóc, lắp đặt phụ kiện &amp; nâng cấp đồ chơi ô tô chuyên nghiệp tại Đà Nẵng. Cam kết hàng chính hãng, thi công tỉ mỉ chuẩn zin.
                    </p>
                </div>

                <!-- Cột 2: Liên hệ -->
                <div class="space-y-2.5">
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white border-b border-brand-gold/50 pb-1.5 inline-block">Thông tin liên hệ</h4>
                    <ul class="space-y-2 text-xs text-gray-300">
                        <li class="flex items-start gap-2"><i class="fa-solid fa-location-dot text-brand-gold mt-0.5"></i><span>495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng</span></li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-phone text-brand-gold"></i><a href="tel:0905451375" class="hover:text-brand-gold font-semibold">0905.451.375</a></li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-globe text-brand-gold"></i><a href="https://spacarvip.com" class="hover:text-brand-gold">spacarvip.com</a></li>
                        <li class="flex items-center gap-2"><i class="fa-brands fa-facebook text-brand-gold"></i><a href="https://www.facebook.com/thich.pham.22827" target="_blank" rel="noopener noreferrer" class="hover:text-brand-gold">Fanpage SPA CARVIP</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục chính -->
                <div class="space-y-2.5">
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white border-b border-brand-gold/50 pb-1.5 inline-block">Danh mục sản phẩm</h4>
                    <ul class="space-y-1.5 text-xs text-gray-400">
                        <li><a href="#man-hinh-am-thanh" class="hover:text-brand-gold transition">Màn hình &amp; Âm thanh</a></li>
                        <li><a href="#camera-an-toan" class="hover:text-brand-gold transition">Camera &amp; Thiết bị an toàn</a></li>
                        <li><a href="#noi-that-tien-nghi" class="hover:text-brand-gold transition">Nội thất &amp; Tiện nghi trong xe</a></li>
                        <li><a href="#do-den-ngoai-that" class="hover:text-brand-gold transition">Độ đèn &amp; Ngoại thất</a></li>
                        <li><a href="#dich-vu-lap-dat" class="hover:text-brand-gold transition">Dịch vụ lắp đặt &amp; Độ xe</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Giờ làm việc -->
                <div class="space-y-2.5">
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white border-b border-brand-gold/50 pb-1.5 inline-block">Giờ phục vụ</h4>
                    <ul class="space-y-1.5 text-xs text-gray-400">
                        <li>Thứ 2 – Thứ 7: <span class="text-gray-200 font-medium">07:30 – 18:05</span></li>
                        <li>Chủ Nhật: <span class="text-gray-200 font-medium">07:30 – 11:05</span></li>
                        <li class="pt-1 text-gray-300">Hỗ trợ đặt lịch lắp đặt tận tâm, tư vấn miễn phí qua Zalo &amp; Hotline.</li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-gray-500">
                <p>&copy; 2026 SPA CARVIP (spacarvip.com). Bảo lưu mọi quyền.</p>
                <p>495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng • Hotline: 0905.451.375</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
    <div class="fixed right-3 bottom-4 md:right-5 md:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0905451375" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo SPA CARVIP" class="group flex items-center gap-2">
            <span class="hidden md:inline-block px-2.5 py-1 rounded-full bg-brand-dark/90 text-white text-xs font-semibold shadow opacity-0 group-hover:opacity-100 transition pointer-events-none">Chat Zalo</span>
            <span class="relative contact-pulse w-11 h-11 md:w-12 md:h-12 rounded-full bg-[#0068FF] text-white shadow-lg flex items-center justify-center font-extrabold text-[13px] tracking-tight hover:scale-105 transition">
                Zalo
            </span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/thich.pham.22827" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook SPA CARVIP" class="group flex items-center gap-2">
            <span class="hidden md:inline-block px-2.5 py-1 rounded-full bg-brand-dark/90 text-white text-xs font-semibold shadow opacity-0 group-hover:opacity-100 transition pointer-events-none">Facebook</span>
            <span class="w-11 h-11 md:w-12 md:h-12 rounded-full bg-[#1877F2] text-white shadow-lg flex items-center justify-center text-lg hover:scale-105 transition">
                <i class="fa-brands fa-facebook-f"></i>
            </span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0905451375" aria-label="Gọi Hotline 0905.451.375" class="group flex items-center gap-2">
            <span class="hidden md:inline-block px-3 py-1.5 rounded-full bg-brand-red text-white text-xs font-bold shadow-md">0905.451.375</span>
            <span class="relative contact-pulse w-11 h-11 md:w-12 md:h-12 rounded-full bg-brand-red text-white shadow-lg flex items-center justify-center text-base hover:scale-105 transition">
                <i class="fa-solid fa-phone-volume"></i>
            </span>
        </a>

        <!-- Nút lên đầu trang -->
        <button type="button" id="scrollTopBtn" onclick="window.scrollTo({top: 0, behavior: 'smooth'})" aria-label="Lên đầu trang" class="hidden w-10 h-10 rounded-full bg-brand-dark/85 hover:bg-brand-gold text-white shadow-md items-center justify-center transition">
            <i class="fa-solid fa-arrow-up text-xs"></i>
        </button>
    </div>

    <!-- ==================== GIỎ HÀNG TRƯỢT (CART DRAWER) ==================== -->
    <div id="cartBackdrop" class="fixed inset-0 bg-black/55 z-[85] hidden" onclick="closeCartDrawer()"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-[90] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-dark text-white">
            <h3 class="text-sm font-bold uppercase tracking-wide"><i class="fa-solid fa-cart-shopping text-brand-gold mr-2"></i>Giỏ hàng của bạn</h3>
            <button type="button" onclick="closeCartDrawer()" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center hover:bg-white/20">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-medium text-gray-600">Tạm tính:</span>
                <span id="cartTotalPrice" class="font-bold text-base text-brand-red">0₫</span>
            </div>
            <button type="button" onclick="checkoutFromCart()" class="w-full py-2.5 rounded-lg bg-brand-gold hover:bg-brand-goldDark text-white font-semibold text-sm transition">
                Gửi yêu cầu đặt lắp đặt
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL XEM NHANH SẢN PHẨM (QUICK VIEW FLATSOME) ==================== -->
    <div id="productModal" class="fixed inset-0 bg-black/65 z-[95] hidden items-center justify-center p-3 md:p-6" onclick="if(event.target===this) closeProductModal()">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeProductModal()" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="productModalBody" class="p-4 md:p-6"></div>
        </div>
    </div>

    <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
    <div id="articleModal" class="fixed inset-0 bg-black/65 z-[95] hidden items-center justify-center p-3 md:p-6" onclick="if(event.target===this) closeArticleModal()">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeArticleModal()" aria-label="Đóng bài viết" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="articleModalBody" class="p-5 md:p-7"></div>
        </div>
    </div>

    <!-- ==================== LIGHTBOX XEM ẢNH THỰC TẾ ==================== -->
    <div id="lightboxModal" class="fixed inset-0 bg-black/85 z-[100] hidden items-center justify-center p-4" onclick="if(event.target===this) closeLightbox()">
        <button type="button" onclick="closeLightbox()" aria-label="Đóng ảnh" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-white/30 text-white flex items-center justify-center">
            <i class="fa-solid fa-xmark text-lg"></i>
        </button>
        <div class="max-w-4xl w-full flex flex-col items-center gap-3">
            <img id="lightboxImg" src="" alt="Ảnh thực tế SPA CARVIP" class="max-h-[80vh] max-w-full rounded-lg object-contain shadow-2xl">
            <p id="lightboxCaption" class="text-white text-xs md:text-sm text-center font-medium"></p>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
    <div id="toastBox" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[110] hidden px-4 py-2.5 rounded-full bg-brand-dark text-white text-xs md:text-sm font-medium shadow-xl border border-brand-gold/50"></div>

    <!-- ==================== JAVASCRIPT QUẢN LÝ DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        /**
         * Hàm tạo URL ảnh trực tiếp từ Google Drive ID với cơ chế dự phòng đa tầng
         */
        function getDriveImgUrl(id, width = 800) {
            return `https://lh3.googleusercontent.com/d/${id}=w${width}`;
        }

        function handleDriveImageError(imgEl, fallbackLabel) {
            try {
                const step = parseInt(imgEl.dataset.fallbackStep || '0', 10);
                const driveId = imgEl.dataset.driveId;
                if (step === 0 && driveId) {
                    imgEl.dataset.fallbackStep = '1';
                    imgEl.src = `https://drive.google.com/thumbnail?id=${driveId}&sz=w1000`;
                } else if (step === 1) {
                    imgEl.dataset.fallbackStep = '2';
                    imgEl.src = `https://placehold.co/600x600/181B20/C59B38?text=${encodeURIComponent(fallbackLabel || 'SPA CARVIP')}`;
                }
            } catch (err) {
                console.error('Lỗi tải ảnh dự phòng:', err);
            }
        }

        /**
         * Định dạng tiền tệ chuẩn Việt Nam (Flatsome)
         */
        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }

        /**
         * Tính phần trăm giảm giá chuẩn Flatsome
         */
        function calcDiscountPercent(original, sale) {
            if (!original || original <= sale) return 0;
            return Math.round(((original - sale) / original) * 100);
        }

        /**
         * Danh sách sản phẩm đầy đủ theo từng danh mục và link ảnh Google Drive chính xác
         */
        const PRODUCTS = [
            // === MÀN HÌNH & ÂM THANH ===
            {
                id: 'p1',
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                name: 'Màn Hình Z100 Zestech',
                driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                originalPrice: 8400000,
                salePrice: 7400000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                specs: 'Màn hình HD sắc nét, trợ lý giọng nói AI Kiki, định vị quản lý xe từ xa, cảnh báo phạt nguội, cập nhật OTA tự động.'
            },
            {
                id: 'p2',
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
                driveId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
                originalPrice: 4500000,
                salePrice: 2990000,
                warranty: 'Bảo hành chính hãng 18 tháng',
                specs: 'Màn hình QLED 1280x720, kết nối Apple CarPlay, SIM 4G tốc độ cao, chạy đa nhiệm mượt mà, tặng bản đồ dẫn đường.'
            },
            {
                id: 'p3',
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                name: 'Màn hình ô tô thông minh Gotech G3',
                driveId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
                originalPrice: 6500000,
                salePrice: 5700000,
                warranty: 'Bảo hành 2 năm 1 đổi 1',
                specs: 'CPU 8 nhân ARM Cortex-A55, RAM 2GB / ROM 64GB, trợ lý Gotech Assistant thông minh, lắp đặt cắm giắc zin 100%.'
            },
            {
                id: 'p4',
                category: 'man-hinh-am-thanh',
                subCategory: 'Màn hình Android ô tô',
                name: 'Màn Hình Teyes CC4 Pro',
                driveId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
                originalPrice: 25990000,
                salePrice: 23990000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                specs: 'Phân khúc cao cấp màn hình 2K siêu nét, hiệu ứng 3D mô phỏng trực quan, âm thanh DSP chuyên sâu, xử lý siêu mượt.'
            },
            {
                id: 'p5',
                category: 'man-hinh-am-thanh',
                subCategory: 'Android Box ô tô',
                name: 'Android Box Texpad TP650 Plus',
                driveId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
                originalPrice: 7800000,
                salePrice: 6500000,
                warranty: 'Bảo hành 24 tháng 1 đổi 1',
                specs: 'Biến màn hình zin có CarPlay thành màn hình Android thông minh chỉ sau 30 giây, giữ nguyên hoàn toàn màn hình gốc.'
            },
            {
                id: 'p6',
                category: 'man-hinh-am-thanh',
                subCategory: 'Độ loa & Âm thanh',
                name: 'Loa Sub ô tô Audison APBX 10DS',
                driveId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
                originalPrice: 10000000,
                salePrice: 8500000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                specs: 'Loa siêu trầm thương hiệu Ý danh tiếng, âm bass sâu chắc uy lực, thiết kế hộp gọn gàng tối ưu không gian cốp xe.'
            },
            {
                id: 'p7',
                category: 'man-hinh-am-thanh',
                subCategory: 'Độ loa & Âm thanh',
                name: 'Loa cánh Rainbow SL C6.2',
                driveId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
                originalPrice: 7500000,
                salePrice: 6600000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                specs: 'Thương hiệu âm thanh Đức, chất âm chi tiết, dải trung và treble sáng rõ, nâng tầm trải nghiệm nghe nhạc trong xe.'
            },

            // === CAMERA & THIẾT BỊ AN TOÀN ===
            {
                id: 'p8',
                category: 'camera-an-toan',
                subCategory: 'Camera hành trình',
                name: 'Camera hành trình Vietmap S720',
                driveId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
                originalPrice: 3990000,
                salePrice: 3690000,
                warranty: 'Bảo hành chính hãng 12 tháng',
                specs: 'Ghi hình kép trước 4K Ultra HD & sau Full HD, kết nối Wifi truyền tải video nhanh chóng, cảnh báo giao thông chuẩn xác.'
            },
            {
                id: 'p9',
                category: 'camera-an-toan',
                subCategory: 'Camera hành trình',
                name: 'Camera hành trình 70mai A800SE SpeedEye',
                driveId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
                originalPrice: 3690000,
                salePrice: 3190000,
                warranty: 'Bảo hành chính hãng 12 tháng',
                specs: 'Độ phân giải 4K UHD sắc nét ngày và đêm, tích hợp GPS hiển thị tốc độ, cảnh báo ADAS hỗ trợ lái xe an toàn.'
            },
            {
                id: 'p10',
                category: 'camera-an-toan',
                subCategory: 'Camera 360 độ ô tô',
                name: 'Camera 360 ô tô TexPad Zone 4 Plus',
                driveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
                originalPrice: 16560000,
                salePrice: 13800000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                specs: '4 mắt camera góc rộng siêu nét xóa tan điểm mù, ghi hình hành trình 4 phía, cắm giắc zin an toàn cho mọi dòng xe.'
            },
            {
                id: 'p11',
                category: 'camera-an-toan',
                subCategory: 'Cảm biến áp suất lốp',
                name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
                driveId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
                originalPrice: 3000000,
                salePrice: 2700000,
                warranty: 'Bảo hành chính hãng 36 tháng',
                specs: 'Chip cảm biến Infineon của Đức, 4 van cảm biến trong bền bỉ, cảnh báo kịp thời khi lốp non hơi hoặc quá nhiệt.'
            },
            {
                id: 'p12',
                category: 'camera-an-toan',
                subCategory: 'Cảm biến va chạm',
                name: 'Cảm biến lùi TexPad Zone 3 Sensor',
                driveId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
                originalPrice: 4800000,
                salePrice: 4200000,
                warranty: 'Bảo hành chính hãng 36 tháng',
                specs: 'Độ nhạy cao, phát hiện chướng ngại vật chính xác khi lùi đỗ trong ngõ hẹp, tích hợp hiển thị trực quan trên màn hình.'
            },

            // === NỘI THẤT & TIỆN NGHI TRONG XE ===
            {
                id: 'p13',
                category: 'noi-that-tien-nghi',
                subCategory: 'Bọc ghế da ô tô',
                name: 'Bọc Ghế Da Ô Tô Nappa',
                driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                originalPrice: 11500000,
                salePrice: 9500000,
                warranty: 'Bảo hành đường may & bề mặt da 36 tháng',
                specs: 'Chất liệu da Nappa cao cấp siêu mềm mịn, thoáng khí, không mùi, may đo chuẩn phom ôm sát từng dòng ghế xe.'
            },
            {
                id: 'p14',
                category: 'noi-that-tien-nghi',
                subCategory: 'Bọc ghế da ô tô',
                name: 'Bọc ghế da công nghiệp cho ô tô',
                driveId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
                originalPrice: 6000000,
                salePrice: 5000000,
                warranty: 'Bảo hành 24 tháng',
                specs: 'Độ bền cao, chống thấm nước, dễ dàng vệ sinh lau chùi, đa dạng màu sắc sang trọng giúp làm mới hoàn toàn khoang nội thất.'
            },
            {
                id: 'p15',
                category: 'noi-that-tien-nghi',
                subCategory: 'Thảm lót sàn',
                name: 'Thảm Lót Sàn ô tô Kata',
                driveId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
                originalPrice: 2490000,
                salePrice: 1990000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                specs: 'Nhựa PVC nguyên sinh cao cấp đạt chuẩn an toàn SGS, không mùi, chống trơn trượt, cắt CNC chính xác theo từng mẫu xe.'
            },
            {
                id: 'p16',
                category: 'noi-that-tien-nghi',
                subCategory: 'Thảm lót sàn',
                name: 'Thảm lót sàn ô tô Kardo',
                driveId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
                originalPrice: 2600000,
                salePrice: 2090000,
                warranty: 'Bảo hành chính hãng 18 tháng',
                specs: 'Thảm nhựa đúc TPE khuôn 3D tràn viền giữ bụi bẩn và nước cực tốt, dễ xịt rửa sạch sẽ chỉ trong vài phút.'
            },
            {
                id: 'p17',
                category: 'noi-that-tien-nghi',
                subCategory: 'Độ trần sao',
                name: 'Led trần sao rơi (360 bóng)',
                driveId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
                originalPrice: 5800000,
                salePrice: 4800000,
                warranty: 'Bảo hành 24 tháng',
                specs: '360 điểm sao sợi quang kết hợp hiệu ứng sao băng rơi lung linh, đổi màu linh hoạt qua app điện thoại sang trọng như xe siêu sang.'
            },
            {
                id: 'p18',
                category: 'noi-that-tien-nghi',
                subCategory: 'Cửa hít tự động',
                name: 'Cửa hít ô tô tự động Master Door',
                driveId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
                originalPrice: 16500000,
                salePrice: 14000000,
                warranty: 'Bảo hành chính hãng 36 tháng',
                specs: 'Đóng cửa êm ái nhẹ nhàng, chống kẹt an toàn cho trẻ nhỏ, lắp đặt Plug & Play 100% zin không ảnh hưởng đăng kiểm.'
            },
            {
                id: 'p19',
                category: 'noi-that-tien-nghi',
                subCategory: 'Đề nổ từ xa Smartkey',
                name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
                driveId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
                originalPrice: 6200000,
                salePrice: 5000000,
                warranty: 'Bảo hành 24 tháng',
                specs: 'Đề nổ từ xa làm mát xe trước khi lên, tự động lock/unlock khi lại gần hoặc rời xa, điều khiển thông minh qua điện thoại.'
            },

            // === ĐỘ ĐÈN & NGOẠI THẤT ===
            {
                id: 'p20',
                category: 'do-den-ngoai-that',
                subCategory: 'Độ đèn tăng sáng',
                name: 'Đèn bi Laser Mini Xlight F+ Ultra',
                driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                originalPrice: 12000000,
                salePrice: 10500000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                specs: 'Module Mini 1.8 inch tương thích xe chóa hẹp, Cos 45W – Pha Laser 55W chiếu xa vượt trội, mặt cắt sắc nét không gây chói.'
            },
            {
                id: 'p21',
                category: 'do-den-ngoai-that',
                subCategory: 'Đèn LED nội thất',
                name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
                driveId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
                originalPrice: 6800000,
                salePrice: 5500000,
                warranty: 'Bảo hành 18 tháng',
                specs: 'Hiệu ứng LED ma trận chạy đuổi đa màu sắc, đồng bộ nhịp điệu theo âm nhạc, điều khiển tinh chỉnh dễ dàng qua ứng dụng.'
            },
            {
                id: 'p22',
                category: 'do-den-ngoai-that',
                subCategory: 'Dán phim cách nhiệt',
                name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
                driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                originalPrice: 3400000,
                salePrice: 2800000,
                warranty: 'Bảo hành điện tử 3M 10 năm',
                specs: 'Dòng 3M Crystalline quang học đa lớp chính hãng, cản tia UV 99.9%, cách nhiệt vượt trội, đảm bảo riêng tư mà vẫn rõ tầm nhìn.'
            },
            {
                id: 'p23',
                category: 'do-den-ngoai-that',
                subCategory: 'Phụ kiện trang trí',
                name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
                driveId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
                originalPrice: 590000,
                salePrice: 450000,
                warranty: 'Bảo hành keo dán 12 tháng',
                specs: 'Nhựa ABS nguyên khối bền bỉ kết hợp chỉ viền Inox sáng bóng, giảm hắt mưa khi hé kính và tăng điểm nhấn ngoại thất.'
            }
        ];

        /**
         * 10 Ảnh thi công thực tế tại SPA CARVIP (từ Google Drive khách cung cấp)
         */
        const REAL_GALLERY = [
            { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', title: 'Nâng cấp & chăm sóc xe thực tế tại SPA CARVIP' },
            { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', title: 'Lắp đặt phụ kiện chuẩn zin cho khách hàng Đà Nẵng' },
            { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', title: 'Thi công màn hình & tiện nghi nội thất xe hơi' },
            { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', title: 'Hoàn thiện gói chăm sóc & nâng cấp tại 495 Minh Mạng' },
            { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', title: 'Đội ngũ kỹ thuật kiểm tra chi tiết trước khi bàn giao' },
            { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', title: 'Nâng cấp ánh sáng & ngoại thất xe tại SPA CARVIP' },
            { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', title: 'Thi công nội thất sạch đẹp, tỉ mỉ từng đường nét' },
            { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', title: 'Cài đặt và test tính năng an toàn trên xe thực tế' },
            { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', title: 'Spa chăm sóc toàn diện bề mặt sơn & nội thất' },
            { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', title: 'Bàn giao xe hoàn thiện cho khách hàng tại Đà Nẵng' }
        ];

        /**
         * Danh mục các bài viết trang chủ (Tin tức & Kinh nghiệm)
         */
        const ARTICLES = [
            {
                id: 'a1',
                date: '10/12/2026',
                driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                title: 'Kinh nghiệm chọn màn hình Android ô tô phù hợp nhu cầu: Zestech, OledPro, Gotech hay Teyes?',
                excerpt: 'So sánh nhanh cấu hình, tính năng ra lệnh giọng nói, bản đồ dẫn đường và mức giá để chủ xe dễ dàng chọn mẫu màn hình tối ưu.',
                content: 'Nâng cấp màn hình Android là hạng mục được nhiều chủ xe lựa chọn nhất khi mới nhận xe. Nếu bạn cần cấu hình bền bỉ, dễ dùng với mức giá hợp lý, OledPro A3 Platinum hay Gotech G3 là lựa chọn rất đáng cân nhắc. Trong khi đó, Zestech Z100 nổi bật với hệ sinh thái cập nhật OTA và cảnh báo phạt nguội, còn Teyes CC4 Pro hướng đến người dùng yêu cầu màn hình 2K và âm thanh DSP chuyên sâu. Tại SPA CARVIP (495 Minh Mạng, Đà Nẵng), khách hàng được trải nghiệm trực tiếp từng dòng màn hình trước khi quyết định lắp đặt.'
            },
            {
                id: 'a2',
                date: '06/12/2026',
                driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                title: 'Độ đèn Bi Laser tăng sáng ô tô: Những lưu ý quan trọng về mặt cắt ánh sáng và đăng kiểm',
                excerpt: 'Tìm hiểu lý do đèn Bi Laser Mini Xlight F+ Ultra được ưa chuộng trên các dòng xe chóa hẹp và quy trình canh chỉnh chuẩn.',
                content: 'Ánh sáng đèn nguyên bản trên nhiều dòng xe phổ thông thường chưa đủ tầm nhìn khi di chuyển đường đèo hoặc trời mưa đêm tại Miền Trung. Việc nâng cấp cặp đèn Bi Laser Mini như Xlight F+ Ultra mang lại đường cắt Cos sắc nét, không gây chói mắt xe đối diện và pha chiếu xa vượt trội. Quan trọng nhất là quy trình thi công sử dụng pat chuyên dụng, không đục khoét chóa đèn và canh chỉnh tâm sáng đúng tiêu chuẩn kỹ thuật tại SPA CARVIP.'
            },
            {
                id: 'a3',
                date: '02/12/2026',
                driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                title: 'Nên bọc ghế da Nappa hay da công nghiệp cho ô tô? So sánh độ bền và cảm giác ngồi',
                excerpt: 'Phân tích ưu nhược điểm giữa da Nappa cao cấp và da công nghiệp giúp khoang nội thất luôn sạch thoáng, sang trọng.',
                content: 'Với khí hậu nắng nóng đặc trưng tại Đà Nẵng, ghế nỉ nguyên bản rất dễ bám mùi và thấm mồ hôi. Bọc ghế da công nghiệp là giải pháp tiết kiệm, chống thấm tốt và dễ lau chùi. Nếu bạn mong muốn cảm giác ngồi êm ái, thoáng khí vượt trội và vẻ đẹp đẳng cấp như xe hạng sang, da Nappa mềm mịn chính là lựa chọn hoàn hảo. Tại SPA CARVIP, toàn bộ ghế da đều được may đo tỉ mỉ theo đúng phom zin từng dòng xe.'
            },
            {
                id: 'a4',
                date: '28/11/2026',
                driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                title: 'Lợi ích khi dán phim cách nhiệt 3M chính hãng cho ô tô tại khí hậu nắng gắt Đà Nẵng',
                excerpt: 'Giảm nhiệt khoang lái, bảo vệ da khỏi tia UV 99.9% và tiết kiệm nhiên liệu điều hòa nhờ công nghệ phim quang học 3M.',
                content: 'Phim cách nhiệt 3M Crystalline (như mã CR20 cho kính sườn) sử dụng công nghệ quang học đa lớp không chứa kim loại, giúp cản nhiệt vượt trội mà không gây nhiễu sóng GPS hay thẻ thu phí tự động ETC. Đặc biệt, chế độ bảo hành điện tử chính hãng lên đến 10 năm giúp chủ xe hoàn toàn an tâm trong suốt quá trình sử dụng.'
            }
        ];

        // Trạng thái giỏ hàng
        let cart = [];

        /**
         * Render 1 thẻ sản phẩm chuẩn theme Flatsome:
         * - Nhãn % giảm giá ở góc trái bên trên
         * - Tên sản phẩm chữ nhỏ gọn, hiển thị đủ 100% không cắt chữ
         * - Giá gốc gạch ngang + giá khuyến mãi nổi bật
         */
        function createProductCardHTML(p) {
            const discount = calcDiscountPercent(p.originalPrice, p.salePrice);
            return `
                <article class="product-card group">
                    ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                    <div class="relative aspect-square w-full bg-white overflow-hidden cursor-pointer border-b border-gray-100" onclick="openProductModal('${p.id}')">
                        <img
                            src="${getDriveImgUrl(p.driveId, 700)}"
                            alt="${p.name}"
                            loading="lazy"
                            data-drive-id="${p.driveId}"
                            onerror="handleDriveImageError(this, 'SPA+CARVIP')"
                            class="w-full h-full object-contain p-2 group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-2.5 md:p-3 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <p class="text-[10.5px] text-gray-400 uppercase tracking-wide mb-0.5">${p.subCategory}</p>
                            <h3 class="product-title-flatsome cursor-pointer hover:text-brand-goldDark transition" onclick="openProductModal('${p.id}')">
                                ${p.name}
                            </h3>
                        </div>
                        <div class="space-y-2 pt-1">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[11px] md:text-xs text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                                <span class="text-[13px] md:text-[14.5px] font-bold text-brand-red">${formatVND(p.salePrice)}</span>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')" class="flex-1 py-1.5 px-2 rounded bg-brand-dark hover:bg-brand-gold text-white text-[11px] md:text-xs font-semibold transition active:scale-95">
                                    <i class="fa-solid fa-cart-plus mr-1"></i>Thêm giỏ
                                </button>
                                <button type="button" onclick="openProductModal('${p.id}')" class="py-1.5 px-2.5 rounded border border-gray-200 hover:border-brand-gold text-gray-700 hover:text-brand-goldDark text-[11px] md:text-xs font-medium transition">
                                    Chi tiết
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        /**
         * Render toàn bộ các khu vực sản phẩm theo danh mục
         */
        function renderCategoryGrid(categoryKey, subFilter = 'all') {
            const container = document.getElementById(`grid-${categoryKey}`);
            if (!container) return;

            const filtered = PRODUCTS.filter(p => {
                if (p.category !== categoryKey) return false;
                if (subFilter === 'all') return true;
                return p.subCategory === subFilter;
            });

            if (filtered.length === 0) {
                container.innerHTML = `<p class="col-span-full text-sm text-gray-500 py-4">Chưa có sản phẩm trong mục này.</p>`;
                return;
            }
            container.innerHTML = filtered.map(createProductCardHTML).join('');
        }

        /**
         * Xử lý lọc danh mục con trong từng nhóm sản phẩm
         */
        function filterSection(categoryKey, subFilter) {
            renderCategoryGrid(categoryKey, subFilter);
            const group = document.querySelector(`[data-filter-group="${categoryKey}"]`);
            if (group) {
                const buttons = group.querySelectorAll('.filter-btn');
                buttons.forEach(btn => {
                    const isMatch = (subFilter === 'all' && btn.textContent.trim() === 'Tất cả') ||
                        btn.getAttribute('onclick')?.includes(`'${subFilter}'`);
                    if (isMatch) {
                        btn.classList.remove('bg-gray-100', 'text-gray-700');
                        btn.classList.add('bg-brand-dark', 'text-white', 'active');
                    } else {
                        btn.classList.remove('bg-brand-dark', 'text-white', 'active');
                        btn.classList.add('bg-gray-100', 'text-gray-700');
                    }
                });
            }
        }

        /**
         * Render 10 ảnh thi công thực tế
         */
        function renderRealGallery() {
            const grid = document.getElementById('realGalleryGrid');
            if (!grid) return;
            grid.innerHTML = REAL_GALLERY.map(item => `
                <div class="aspect-square rounded-lg overflow-hidden border border-gray-200 bg-gray-100 cursor-pointer group" onclick="openLightbox('${item.id}', '${item.title.replace(/'/g, "\\'")}')">
                    <img
                        src="${getDriveImgUrl(item.id, 700)}"
                        alt="${item.title}"
                        loading="lazy"
                        data-drive-id="${item.id}"
                        onerror="handleDriveImageError(this, 'SPA+CARVIP')"
                        class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                    >
                </div>
            `).join('');
        }

        /**
         * Render 4 bài viết tin tức trang chủ
         */
        function renderArticles() {
            const grid = document.getElementById('articlesGrid');
            if (!grid) return;
            grid.innerHTML = ARTICLES.map(a => `
                <article class="bg-white border border-gray-200 rounded-lg overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer group" onclick="openArticleModal('${a.id}')">
                    <div class="aspect-[16/10] w-full bg-gray-100 overflow-hidden">
                        <img
                            src="${getDriveImgUrl(a.driveId, 700)}"
                            alt="${a.title}"
                            loading="lazy"
                            data-drive-id="${a.driveId}"
                            onerror="handleDriveImageError(this, 'TIN+TUC')"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-3 md:p-4 flex-1 flex flex-col justify-between gap-2">
                        <div>
                            <p class="text-[11px] text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${a.date}</p>
                            <h3 class="text-xs md:text-sm font-bold text-brand-dark leading-snug group-hover:text-brand-goldDark transition">${a.title}</h3>
                            <p class="hidden sm:block text-xs text-gray-600 mt-1.5 leading-relaxed">${a.excerpt}</p>
                        </div>
                        <span class="text-xs font-semibold text-brand-goldDark">Đọc tiếp &rarr;</span>
                    </div>
                </article>
            `).join('');
        }

        /**
         * Tìm kiếm sản phẩm trực tiếp trên trang
         */
        function handleSearchSubmit(e) {
            e.preventDefault();
            const keyword = (document.getElementById('searchInput').value || '').trim().toLowerCase();
            const section = document.getElementById('searchResultsSection');
            const grid = document.getElementById('searchResultsGrid');
            const heading = document.getElementById('searchResultsHeading');

            if (!keyword) {
                clearSearch();
                return;
            }

            const matches = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(keyword) ||
                p.subCategory.toLowerCase().includes(keyword) ||
                p.specs.toLowerCase().includes(keyword)
            );

            heading.textContent = `Kết quả cho "${keyword}" (${matches.length} sản phẩm)`;
            if (matches.length === 0) {
                grid.innerHTML = `<p class="col-span-full text-sm text-gray-600 py-4">Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác hoặc gọi <strong>0905.451.375</strong> để được tư vấn.</p>`;
            } else {
                grid.innerHTML = matches.map(createProductCardHTML).join('');
            }
            section.classList.remove('hidden');
            section.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function clearSearch() {
            document.getElementById('searchInput').value = '';
            document.getElementById('searchResultsSection').classList.add('hidden');
        }

        /**
         * Slider 2 Banner tự trượt mỗi 3 giây (3000ms)
         */
        let currentSlide = 0;
        let slideInterval = null;

        function showSlide(index) {
            const slides = document.querySelectorAll('#heroSlider .hero-slide');
            const dots = document.querySelectorAll('#heroSlider .slider-dot');
            if (!slides.length) return;

            currentSlide = (index + slides.length) % slides.length;
            slides.forEach((s, i) => s.classList.toggle('active', i === currentSlide));
            dots.forEach((d, i) => {
                if (i === currentSlide) {
                    d.classList.remove('bg-white/60', 'w-2', 'md:w-2.5');
                    d.classList.add('bg-brand-gold', 'w-5', 'md:w-7');
                } else {
                    d.classList.remove('bg-brand-gold', 'w-5', 'md:w-7');
                    d.classList.add('bg-white/60', 'w-2', 'md:w-2.5');
                }
            });
        }

        function nextSlide() {
            showSlide(currentSlide + 1);
            resetSlideTimer();
        }

        function prevSlide() {
            showSlide(currentSlide - 1);
            resetSlideTimer();
        }

        function goToSlide(idx) {
            showSlide(idx);
            resetSlideTimer();
        }

        function resetSlideTimer() {
            if (slideInterval) clearInterval(slideInterval);
            slideInterval = setInterval(() => showSlide(currentSlide + 1), 3000);
        }

        /**
         * Quản lý Giỏ hàng (Cart Drawer)
         */
        function addToCart(productId) {
            const prod = PRODUCTS.find(p => p.id === productId);
            if (!prod) return;
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...prod, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${prod.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const item = cart.find(c => c.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(c => c.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const count = cart.reduce((sum, item) => sum + item.qty, 0);
            const total = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);
            document.getElementById('cartCountBadge').textContent = count;
            document.getElementById('cartTotalPrice').textContent = formatVND(total);

            const listEl = document.getElementById('cartItemsList');
            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-12 text-gray-400 space-y-2">
                        <i class="fa-solid fa-cart-shopping text-3xl opacity-40"></i>
                        <p class="text-sm">Giỏ hàng đang trống</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 border border-gray-100 rounded-lg bg-white">
                    <img src="${getDriveImgUrl(item.driveId, 200)}" data-drive-id="${item.driveId}" onerror="handleDriveImageError(this, 'SP')" alt="${item.name}" class="w-16 h-16 rounded object-contain bg-gray-50 border border-gray-100 shrink-0">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-gray-800 leading-snug">${item.name}</p>
                        <p class="text-xs font-bold text-brand-red mt-1">${formatVND(item.salePrice)}</p>
                        <div class="flex items-center gap-2 mt-2">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs flex items-center justify-center hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs flex items-center justify-center hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCartDrawer() {
            document.getElementById('cartBackdrop').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }

        function closeCartDrawer() {
            document.getElementById('cartBackdrop').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        function checkoutFromCart() {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi yêu cầu.');
                return;
            }
            const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
            document.getElementById('qNote').value = `Yêu cầu tư vấn & lắp đặt các sản phẩm: ${summary}`;
            closeCartDrawer();
            document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách giỏ hàng vào form báo giá!');
        }

        /**
         * Modal chi tiết sản phẩm (Flatsome Quick View)
         */
        function openProductModal(productId) {
            const p = PRODUCTS.find(item => item.id === productId);
            if (!p) return;
            const discount = calcDiscountPercent(p.originalPrice, p.salePrice);

            document.getElementById('productModalBody').innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative aspect-square rounded-lg border border-gray-200 bg-white overflow-hidden">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img src="${getDriveImgUrl(p.driveId, 900)}" data-drive-id="${p.driveId}" onerror="handleDriveImageError(this, 'SPA+CARVIP')" alt="${p.name}" class="w-full h-full object-contain p-3">
                    </div>
                    <div class="space-y-3">
                        <p class="text-xs font-semibold uppercase text-brand-goldDark">${p.subCategory}</p>
                        <h3 class="text-base md:text-lg font-bold text-brand-dark leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5">
                            <span class="text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                            <span class="text-xl font-extrabold text-brand-red">${formatVND(p.salePrice)}</span>
                        </div>
                        <p class="text-xs md:text-sm text-gray-600 leading-relaxed">${p.specs}</p>
                        <div class="p-3 rounded-lg bg-brand-bg border border-gray-200 text-xs text-gray-700 space-y-1">
                            <p><i class="fa-solid fa-shield-halved text-brand-gold mr-1.5"></i>${p.warranty}</p>
                            <p><i class="fa-solid fa-location-dot text-brand-gold mr-1.5"></i>Lắp đặt trực tiếp tại 495 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng</p>
                        </div>
                        <div class="flex flex-wrap gap-2 pt-2">
                            <button type="button" onclick="addToCart('${p.id}'); closeProductModal();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand-dark hover:bg-brand-gold text-white text-xs md:text-sm font-semibold transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
                            </button>
                            <a href="https://zalo.me/0905451375" target="_blank" rel="noopener noreferrer" class="flex-1 py-2.5 px-4 rounded-lg bg-[#0068FF] hover:bg-[#0054CC] text-white text-xs md:text-sm font-semibold text-center transition">
                                Tư vấn Zalo
                            </a>
                        </div>
                    </div>
                </div>
            `;
            const modal = document.getElementById('productModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeProductModal() {
            const modal = document.getElementById('productModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /**
         * Modal đọc bài viết tin tức
         */
        function openArticleModal(articleId) {
            const a = ARTICLES.find(item => item.id === articleId);
            if (!a) return;
            document.getElementById('articleModalBody').innerHTML = `
                <div class="space-y-4">
                    <p class="text-xs text-gray-500"><i class="fa-regular fa-calendar mr-1"></i>${a.date} • SPA CARVIP Đà Nẵng</p>
                    <h3 class="text-lg md:text-xl font-bold text-brand-dark leading-snug">${a.title}</h3>
                    <div class="aspect-[16/9] rounded-lg overflow-hidden bg-gray-100">
                        <img src="${getDriveImgUrl(a.driveId, 900)}" data-drive-id="${a.driveId}" onerror="handleDriveImageError(this, 'SPA+CARVIP')" alt="${a.title}" class="w-full h-full object-cover">
                    </div>
                    <p class="text-sm text-gray-700 leading-relaxed">${a.content}</p>
                    <div class="pt-2 border-t border-gray-200 flex items-center justify-between flex-wrap gap-2">
                        <span class="text-xs text-gray-500">Hotline tư vấn: <strong class="text-brand-dark">0905.451.375</strong></span>
                        <a href="#bao-gia" onclick="closeArticleModal()" class="px-4 py-2 rounded-lg bg-brand-gold text-white text-xs font-semibold hover:bg-brand-goldDark transition">Nhận báo giá ngay</a>
                    </div>
                </div>
            `;
            const modal = document.getElementById('articleModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('articleModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /**
         * Lightbox xem ảnh thực tế
         */
        function openLightbox(driveId, caption) {
            const img = document.getElementById('lightboxImg');
            img.dataset.driveId = driveId;
            img.dataset.fallbackStep = '0';
            img.src = getDriveImgUrl(driveId, 1400);
            img.onerror = function () { handleDriveImageError(this, 'SPA+CARVIP'); };
            document.getElementById('lightboxCaption').textContent = caption || '';
            const modal = document.getElementById('lightboxModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeLightbox() {
            const modal = document.getElementById('lightboxModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /**
         * Xử lý Form yêu cầu & báo giá trang chủ (không dùng alert)
         */
        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            const statusEl = document.getElementById('quoteStatusMsg');

            if (!name || !phone) {
                showToast('Vui lòng nhập họ tên và số điện thoại.');
                return;
            }

            statusEl.textContent = `Cảm ơn ${name}! SPA CARVIP đã tiếp nhận yêu cầu và sẽ gọi lại số ${phone} trong ít phút.`;
            statusEl.classList.remove('hidden');
            showToast('Gửi yêu cầu báo giá thành công!');
            document.getElementById('quoteForm').reset();
        }

        /**
         * Điều khiển Menu di động
         */
        function openMobileMenu() {
            document.getElementById('mobileDrawerBackdrop').classList.remove('hidden');
            document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
        }

        function closeMobileMenu() {
            document.getElementById('mobileDrawerBackdrop').classList.add('hidden');
            document.getElementById('mobileDrawer').classList.add('-translate-x-full');
        }

        function toggleMobileSub(btn) {
            const sub = btn.nextElementSibling;
            const icon = btn.querySelector('i');
            if (!sub) return;
            sub.classList.toggle('hidden');
            if (icon) icon.classList.toggle('rotate-180');
        }

        /**
         * Hiển thị thông báo nhỏ (Toast)
         */
        let toastTimer = null;
        function showToast(message) {
            const box = document.getElementById('toastBox');
            box.textContent = message;
            box.classList.remove('hidden');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => box.classList.add('hidden'), 2800);
        }

        /**
         * Khởi chạy ứng dụng khi tải xong trang
         */
        window.addEventListener('DOMContentLoaded', () => {
            try {
                // Render toàn bộ danh mục sản phẩm
                renderCategoryGrid('man-hinh-am-thanh');
                renderCategoryGrid('camera-an-toan');
                renderCategoryGrid('noi-that-tien-nghi');
                renderCategoryGrid('do-den-ngoai-that');

                // Render ảnh thực tế, tin tức và giỏ hàng
                renderRealGallery();
                renderArticles();
                updateCartUI();

                // Khởi chạy slider banner tự trượt mỗi 3 giây
                showSlide(0);
                resetSlideTimer();

                // Nút mở menu di động
                const mobileBtn = document.getElementById('mobileMenuBtn');
                if (mobileBtn) mobileBtn.addEventListener('click', openMobileMenu);

                // Ẩn/hiện nút cuộn lên đầu trang
                const scrollTopBtn = document.getElementById('scrollTopBtn');
                window.addEventListener('scroll', () => {
                    if (window.scrollY > 360) {
                        scrollTopBtn.classList.remove('hidden');
                        scrollTopBtn.classList.add('flex');
                    } else {
                        scrollTopBtn.classList.add('hidden');
                        scrollTopBtn.classList.remove('flex');
                    }
                });
            } catch (err) {
                console.error('Lỗi khởi tạo trang SPA CARVIP:', err);
            }
        });
    </script>
</body>
</html>
