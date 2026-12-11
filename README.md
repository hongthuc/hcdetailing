<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HC Detailing - Nâng Cấp &amp; Chăm Sóc Ô Tô Chuyên Nghiệp Đà Nẵng | hcdetailing.com</title>
  <meta name="description" content="HC Detailing - 185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng. Chuyên màn hình Android ô tô, Android Box, âm thanh, camera 360, bọc ghế da, phim cách nhiệt 3M, độ đèn và dịch vụ độ xe chuyên nghiệp. Hotline: 0355.236.301." />

  <!-- Meta Open Graph / Thumbnail chia sẻ link bằng Logo HC Detailing -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="HC Detailing - hcdetailing.com" />
  <meta property="og:url" content="https://hcdetailing.com" />
  <meta property="og:title" content="HC Detailing - Chăm Sóc &amp; Nâng Cấp Ô Tô Chuyên Nghiệp | hcdetailing.com" />
  <meta property="og:description" content="Trung tâm phụ kiện, đồ chơi xe hơi, nâng cấp nội ngoại thất ô tô uy tín tại 185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng. Hotline/Zalo: 0355.236.301." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh" />
  <meta property="og:image:alt" content="Logo HC Detailing - hcdetailing.com" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="HC Detailing - hcdetailing.com" />
  <meta name="twitter:description" content="Chăm sóc &amp; nâng cấp ô tô chuyên nghiệp tại 185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh" />

  <!-- Font Inter chuẩn giao diện hiện đại & Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              DEFAULT: '#C8102E', /* Đỏ đậm mạnh mẽ chuẩn nhận diện Detailing */
              dark: '#9E0B23',
              light: '#FDF2F4',
              carbon: '#14171A',  /* Đen carbon sang trọng */
              slate: '#23282D',
              gold: '#E5A93C',    /* Điểm nhấn ánh kim */
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Reset chuẩn chống tràn viền & đảm bảo hiển thị ổn định trên mọi trình duyệt */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      color: #222222;
      background-color: #FFFFFF;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Khung giao diện 98% chiều ngang màn hình máy tính */
    .hc-container {
      width: 94%;
      max-width: 94%;
      margin-left: auto;
      margin-right: auto;
    }
    @media (min-width: 1024px) {
      .hc-container {
        width: 98%;
        max-width: 98%;
      }
    }

    /* Thanh danh mục Desktop: chữ nhỏ gọn, viết liền không xuống dòng trong tên danh mục */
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
      font-size: 11.5px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.01em;
      padding: 10px 8px;
      color: #F3F4F6;
      transition: color 0.2s ease, background-color 0.2s ease;
      border-radius: 6px;
    }
    @media (min-width: 1280px) {
      .desktop-nav-link {
        font-size: 12px;
        padding: 11px 10px;
      }
    }
    @media (min-width: 1440px) {
      .desktop-nav-link {
        font-size: 12.5px;
        padding: 11px 12px;
      }
    }
    .desktop-nav-link:hover,
    .desktop-nav-item:hover > .desktop-nav-link {
      color: #FFFFFF;
      background-color: #C8102E;
    }

    /* Dropdown chuẩn Flatsome */
    .nav-dropdown {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 260px;
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-top: 2px solid #C8102E;
      border-radius: 0 0 10px 10px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.14);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }
    .desktop-nav-item:hover > .nav-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }
    /* Đảo chiều dropdown cho các mục nằm bên phải để không bao giờ tràn viền */
    .desktop-nav-item.dropdown-right > .nav-dropdown {
      left: auto;
      right: 0;
    }

    /* Banner Slider chuẩn tỷ lệ: Mobile 300x250 | Desktop 1920x1000 */
    .hero-banner-wrapper {
      position: relative;
      width: 100%;
      overflow: hidden;
      border-radius: 12px;
      background-color: #111315;
    }
    .hero-banner-stage {
      position: relative;
      width: 100%;
      /* Tỷ lệ điện thoại 300 x 250 */
      aspect-ratio: 300 / 250;
    }
    @media (min-width: 768px) {
      .hero-banner-stage {
        /* Tỷ lệ máy tính 1920 x 1000 */
        aspect-ratio: 1920 / 1000;
      }
    }
    .hero-slide {
      position: absolute;
      inset: 0;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }
    /* Vùng an toàn chữ trong banner: cách xa viền ở cả Mobile và Desktop */
    .hero-safe-box {
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 24px 36px;
    }
    @media (min-width: 768px) {
      .hero-safe-box {
        padding: 56px 96px;
      }
    }
    @media (min-width: 1280px) {
      .hero-safe-box {
        padding: 72px 130px;
      }
    }

    /* Tiêu đề danh mục chuẩn Flatsome Section Title */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      border-bottom: 2px solid #E5E7EB;
      margin-bottom: 16px;
      padding-bottom: 8px;
    }
    .flatsome-section-title h2 {
      position: relative;
      font-size: 14px;
      font-weight: 700;
      text-transform: uppercase;
      color: #14171A;
      margin: 0;
      padding-bottom: 0;
      line-height: 1.3;
    }
    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 16px;
      }
    }
    .flatsome-section-title h2::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      height: 2px;
      background-color: #C8102E;
    }

    /* Card sản phẩm chuẩn Flatsome */
    .flatsome-product-card {
      background: #FFFFFF;
      border: 1px solid #ECEEEF;
      border-radius: 10px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
      height: 100%;
    }
    .flatsome-product-card:hover {
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.08);
      border-color: #D1D5DB;
      transform: translateY(-2px);
    }
    /* Badge % giảm giá chuẩn Flatsome ở góc trên bên trái */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: #C8102E;
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      line-height: 1;
      padding: 5px 7px;
      border-radius: 9999px;
      box-shadow: 0 2px 6px rgba(200, 16, 46, 0.35);
    }
    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đủ không bị cắt hoặc tràn viền */
    .flatsome-product-title {
      font-size: 12px;
      line-height: 1.4;
      font-weight: 500;
      color: #222222;
      word-wrap: break-word;
      overflow-wrap: break-word;
      hyphens: auto;
    }
    @media (min-width: 768px) {
      .flatsome-product-title {
        font-size: 13px;
      }
    }
    .flatsome-product-card:hover .flatsome-product-title {
      color: #C8102E;
    }

    /* Nút liên hệ nổi Zalo, Facebook, Hotline */
    .floating-contact {
      position: fixed;
      right: 12px;
      bottom: 18px;
      z-index: 80;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    @media (min-width: 768px) {
      .floating-contact {
        right: 20px;
        bottom: 24px;
        gap: 12px;
      }
    }
    .float-btn {
      position: relative;
      width: 44px;
      height: 44px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #FFFFFF;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.22);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
    @media (min-width: 768px) {
      .float-btn {
        width: 48px;
        height: 48px;
      }
    }
    .float-btn:hover {
      transform: scale(1.08);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.28);
    }
    .float-pulse::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background: inherit;
      opacity: 0.45;
      z-index: -1;
      animation: hcPulse 1.8s infinite;
    }
    @keyframes hcPulse {
      0% { transform: scale(1); opacity: 0.55; }
      70% { transform: scale(1.42); opacity: 0; }
      100% { transform: scale(1.42); opacity: 0; }
    }

    /* Ẩn thanh cuộn phụ nhưng vẫn cuộn mượt trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>

<body class="bg-white text-gray-800 antialiased">

  <!-- ==================== HEADER (2 HÀNG CHUẨN FLATSOME) ==================== -->
  <!-- Hàng trên: Logo gọn nhỏ + Tìm kiếm + Giỏ hàng (KHÔNG để nút Gọi ngay tránh tràn viền) -->
  <!-- Hàng dưới: Danh mục chính 1 hàng gọn đẹp trên máy tính -->
  <header class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-200 w-full">
    <!-- HÀNG 1: LOGO - TÌM KIẾM - GIỎ HÀNG -->
    <div class="hc-container py-2.5 md:py-3">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu Mobile -->
        <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-gray-800 hover:bg-gray-100 shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo HC Detailing chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
          <img
            src="https://lh3.googleusercontent.com/d/1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh"
            data-gd-id="1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh"
            onerror="handleImgError(this, '1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh', 'HC DETAILING')"
            alt="Logo HC Detailing"
            class="h-9 sm:h-10 md:h-11 w-auto max-w-[125px] sm:max-w-[145px] object-contain rounded-md"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm md:text-[15px] font-extrabold tracking-tight text-brand-carbon group-hover:text-brand transition-colors">HC DETAILING</span>
            <span class="text-[11px] font-medium text-gray-500">hcdetailing.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm sản phẩm -->
        <div class="relative flex-1 max-w-xl mx-1 sm:mx-3">
          <form id="headerSearchForm" class="flex items-center w-full bg-gray-100 border border-gray-200 rounded-full focus-within:border-brand focus-within:bg-white transition-all overflow-hidden">
            <input
              id="searchInput"
              type="text"
              autocomplete="off"
              placeholder="Tìm màn hình, camera, phim 3M, bọc ghế da..."
              class="w-full bg-transparent px-3.5 sm:px-4 py-2 text-xs sm:text-sm text-gray-800 placeholder-gray-400 focus:outline-none"
            />
            <button type="submit" aria-label="Tìm kiếm"
              class="px-3.5 sm:px-4 py-2 bg-brand hover:bg-brand-dark text-white flex items-center justify-center transition-colors shrink-0">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 105.25 5.25a7.5 7.5 0 0011.4 11.4z" />
              </svg>
            </button>
          </form>
          <!-- Gợi ý tìm kiếm trực tiếp -->
          <div id="searchDropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto"></div>
        </div>

        <!-- Nút Giỏ hàng chuẩn Flatsome -->
        <button id="cartOpenBtn" type="button" aria-label="Giỏ hàng"
          class="relative flex items-center gap-2 px-3 sm:px-4 py-2 rounded-full border border-gray-200 hover:border-brand text-gray-800 hover:text-brand bg-white transition-colors shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
          </svg>
          <span class="hidden md:inline text-xs font-semibold uppercase">Giỏ hàng</span>
          <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold text-white bg-brand rounded-full">0</span>
        </button>
      </div>
    </div>

    <!-- HÀNG 2: THANH DANH MỤC TRÊN MÁY TÍNH (Chữ nhỏ gọn, không xuống dòng tên danh mục) -->
    <nav class="hidden lg:block bg-brand-carbon border-t border-gray-800 w-full" aria-label="Danh mục chính">
      <div class="hc-container py-1">
        <ul class="desktop-nav-list">
          <li class="desktop-nav-item">
            <a href="#trang-chu" class="desktop-nav-link">TRANG CHỦ</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#san-pham" class="desktop-nav-link">
              SẢN PHẨM
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="nav-dropdown">
              <a href="#sec-man-hinh" onclick="jumpToFilter('man-hinh', 'all')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Màn hình &amp; Âm thanh</a>
              <a href="#sec-camera" onclick="jumpToFilter('camera', 'all')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Camera &amp; Thiết bị an toàn</a>
              <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'all')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Nội thất &amp; Tiện nghi trong xe</a>
              <a href="#sec-do-den" onclick="jumpToFilter('do-den', 'all')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Độ đèn &amp; Ngoại thất</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#sec-man-hinh" onclick="jumpToFilter('man-hinh', 'all')" class="desktop-nav-link">
              Màn hình &amp; Âm thanh
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="nav-dropdown">
              <a href="#sec-man-hinh" onclick="jumpToFilter('man-hinh', 'Màn hình Android ô tô')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
              <a href="#sec-man-hinh" onclick="jumpToFilter('man-hinh', 'Android Box ô tô')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Android Box ô tô</a>
              <a href="#sec-man-hinh" onclick="jumpToFilter('man-hinh', 'Độ loa & Âm thanh')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Độ loa &amp; Âm thanh (Loa Sub, loa cánh, amply, cách âm)</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#sec-camera" onclick="jumpToFilter('camera', 'all')" class="desktop-nav-link">
              Camera &amp; Thiết bị an toàn
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="nav-dropdown">
              <a href="#sec-camera" onclick="jumpToFilter('camera', 'Camera hành trình')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Camera hành trình (Vietmap, 70mai...)</a>
              <a href="#sec-camera" onclick="jumpToFilter('camera', 'Camera 360 độ ô tô')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Camera 360 độ ô tô</a>
              <a href="#sec-camera" onclick="jumpToFilter('camera', 'Cảm biến áp suất lốp')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Cảm biến áp suất lốp (TPMS)</a>
              <a href="#sec-camera" onclick="jumpToFilter('camera', 'Cảm biến va chạm')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Cảm biến va chạm / Cảnh báo điểm mù</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'all')" class="desktop-nav-link">
              Nội thất &amp; Tiện nghi trong xe
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="nav-dropdown">
              <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'Bọc ghế da ô tô')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
              <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'Thảm lót sàn')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Thảm lót sàn (Thảm 360, thảm đúc TPE, thảm 5D/6D)</a>
              <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'Độ trần sao')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Độ trần sao / Bọc trần da lộn</a>
              <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'Cửa hít tự động')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Cửa hít tự động / Cốp điện tự động</a>
              <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'Đề nổ từ xa Smartkey')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Đề nổ từ xa Smartkey</a>
            </div>
          </li>
          <li class="desktop-nav-item dropdown-right">
            <a href="#sec-do-den" onclick="jumpToFilter('do-den', 'all')" class="desktop-nav-link">
              Độ đèn &amp; Ngoại thất
              <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <div class="nav-dropdown">
              <a href="#sec-do-den" onclick="jumpToFilter('do-den', 'Độ đèn tăng sáng')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
              <a href="#sec-do-den" onclick="jumpToFilter('do-den', 'Đèn LED nội thất')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Đèn LED nội thất (Ambient Light)</a>
              <a href="#sec-do-den" onclick="jumpToFilter('do-den', 'Dán phim cách nhiệt')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
              <a href="#sec-do-den" onclick="jumpToFilter('do-den', 'Phụ kiện trang trí')" class="block px-4 py-2 text-xs font-medium text-gray-700 hover:bg-brand-light hover:text-brand">Phụ kiện trang trí (Vè che mưa, bệ bước chân, ốp chống trầy...)</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#dich-vu" class="desktop-nav-link">Dịch vụ lắp đặt &amp; Độ xe</a>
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

    <!-- THANH DANH MỤC NHANH TRÊN ĐIỆN THOẠI (Lướt ngang gọn đẹp, không tràn trang) -->
    <div class="lg:hidden bg-brand-carbon border-t border-gray-800 w-full">
      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-3 py-2">
        <a href="#sec-man-hinh" class="shrink-0 px-2.5 py-1 rounded-md text-[11px] font-semibold text-white bg-white/10 hover:bg-brand whitespace-nowrap">Màn hình &amp; Âm thanh</a>
        <a href="#sec-camera" class="shrink-0 px-2.5 py-1 rounded-md text-[11px] font-semibold text-white bg-white/10 hover:bg-brand whitespace-nowrap">Camera &amp; An toàn</a>
        <a href="#sec-noi-that" class="shrink-0 px-2.5 py-1 rounded-md text-[11px] font-semibold text-white bg-white/10 hover:bg-brand whitespace-nowrap">Nội thất &amp; Tiện nghi</a>
        <a href="#sec-do-den" class="shrink-0 px-2.5 py-1 rounded-md text-[11px] font-semibold text-white bg-white/10 hover:bg-brand whitespace-nowrap">Độ đèn &amp; Ngoại thất</a>
        <a href="#dich-vu" class="shrink-0 px-2.5 py-1 rounded-md text-[11px] font-semibold text-white bg-white/10 hover:bg-brand whitespace-nowrap">Dịch vụ độ xe</a>
        <a href="#tin-tuc" class="shrink-0 px-2.5 py-1 rounded-md text-[11px] font-semibold text-white bg-white/10 hover:bg-brand whitespace-nowrap">Tin tức</a>
        <a href="#lien-he" class="shrink-0 px-2.5 py-1 rounded-md text-[11px] font-semibold text-white bg-white/10 hover:bg-brand whitespace-nowrap">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== MENU TRƯỢT MOBILE (OFF-CANVAS FLATSOME) ==================== -->
  <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/55 z-[90] hidden transition-opacity"></div>
  <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-[85%] max-w-[320px] bg-white z-[95] -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand-carbon text-white">
      <div class="flex items-center gap-2">
        <img
          src="https://lh3.googleusercontent.com/d/1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh"
          onerror="handleImgError(this, '1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh', 'HC')"
          alt="HC Detailing"
          class="h-8 w-auto object-contain rounded"
        />
        <span class="text-xs font-bold uppercase tracking-wide">Danh mục HC Detailing</span>
      </div>
      <button id="mobileDrawerClose" type="button" aria-label="Đóng menu" class="p-1.5 rounded-lg hover:bg-white/10">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-sm">
      <a href="#trang-chu" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-gray-800 hover:text-brand">TRANG CHỦ</a>
      <a href="#gioi-thieu" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-gray-800 hover:text-brand">GIỚI THIỆU</a>

      <!-- Accordion: Màn hình & Âm thanh -->
      <div>
        <button type="button" onclick="toggleMobileSub('mob-sub-1')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:text-brand">
          <span>Màn hình &amp; Âm thanh</span>
          <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-1" class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-600">
          <a href="#sec-man-hinh" onclick="jumpToFilter('man-hinh', 'Màn hình Android ô tô'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
          <a href="#sec-man-hinh" onclick="jumpToFilter('man-hinh', 'Android Box ô tô'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Android Box ô tô</a>
          <a href="#sec-man-hinh" onclick="jumpToFilter('man-hinh', 'Độ loa & Âm thanh'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Độ loa &amp; Âm thanh (Loa Sub, loa cánh, amply)</a>
        </div>
      </div>

      <!-- Accordion: Camera & Thiết bị an toàn -->
      <div>
        <button type="button" onclick="toggleMobileSub('mob-sub-2')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:text-brand">
          <span>Camera &amp; Thiết bị an toàn</span>
          <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-2" class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-600">
          <a href="#sec-camera" onclick="jumpToFilter('camera', 'Camera hành trình'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Camera hành trình (Vietmap, 70mai...)</a>
          <a href="#sec-camera" onclick="jumpToFilter('camera', 'Camera 360 độ ô tô'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Camera 360 độ ô tô</a>
          <a href="#sec-camera" onclick="jumpToFilter('camera', 'Cảm biến áp suất lốp'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Cảm biến áp suất lốp (TPMS)</a>
          <a href="#sec-camera" onclick="jumpToFilter('camera', 'Cảm biến va chạm'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Cảm biến va chạm / Cảnh báo điểm mù</a>
        </div>
      </div>

      <!-- Accordion: Nội thất & Tiện nghi -->
      <div>
        <button type="button" onclick="toggleMobileSub('mob-sub-3')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:text-brand">
          <span>Nội thất &amp; Tiện nghi trong xe</span>
          <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-3" class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-600">
          <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'Bọc ghế da ô tô'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
          <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'Thảm lót sàn'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Thảm lót sàn (Thảm 360, thảm đúc TPE, 5D/6D)</a>
          <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'Độ trần sao'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Độ trần sao / Bọc trần da lộn</a>
          <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'Cửa hít tự động'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Cửa hít tự động / Cốp điện tự động</a>
          <a href="#sec-noi-that" onclick="jumpToFilter('noi-that', 'Đề nổ từ xa Smartkey'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Đề nổ từ xa Smartkey</a>
        </div>
      </div>

      <!-- Accordion: Độ đèn & Ngoại thất -->
      <div>
        <button type="button" onclick="toggleMobileSub('mob-sub-4')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:text-brand">
          <span>Độ đèn &amp; Ngoại thất</span>
          <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
        </button>
        <div id="mob-sub-4" class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-600">
          <a href="#sec-do-den" onclick="jumpToFilter('do-den', 'Độ đèn tăng sáng'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
          <a href="#sec-do-den" onclick="jumpToFilter('do-den', 'Đèn LED nội thất'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Đèn LED nội thất (Ambient Light)</a>
          <a href="#sec-do-den" onclick="jumpToFilter('do-den', 'Dán phim cách nhiệt'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
          <a href="#sec-do-den" onclick="jumpToFilter('do-den', 'Phụ kiện trang trí'); closeMobileDrawer();" class="block py-1 hover:text-brand">• Phụ kiện trang trí (Vè che mưa, bệ bước chân...)</a>
        </div>
      </div>

      <a href="#dich-vu" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-gray-800 hover:text-brand">Dịch vụ lắp đặt &amp; Độ xe</a>
      <a href="#tin-tuc" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-gray-800 hover:text-brand">Tin tức</a>
      <a href="#lien-he" onclick="closeMobileDrawer()" class="block px-4 py-3 font-semibold text-gray-800 hover:text-brand">Liên hệ</a>
    </div>

    <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
      <p class="font-bold text-gray-900">HC DETAILING ĐÀ NẴNG</p>
      <p>185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng</p>
      <p>Hotline / Zalo: <a href="tel:0355236301" class="text-brand font-bold">0355.236.301</a></p>
    </div>
  </aside>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main id="trang-chu" class="w-full">

    <!-- ==================== 1. HAI BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC | 300x250 MOBILE) ==================== -->
    <section class="hc-container pt-3 pb-5 md:pt-4 md:pb-8">
      <div id="heroSlider" class="hero-banner-wrapper shadow-md">
        <div class="hero-banner-stage">

          <!-- BANNER 1 -->
          <div class="hero-slide active">
            <img
              src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
              onerror="handleImgError(this, '14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz', 'HC DETAILING')"
              alt="HC Detailing - Nâng cấp & Chăm sóc ô tô chuyên nghiệp Đà Nẵng"
              class="absolute inset-0 w-full h-full object-cover object-center"
            />
            <!-- Lớp phủ tối tạo độ tương phản chữ sắc nét -->
            <div class="absolute inset-0 bg-gradient-to-r from-black/85 via-black/65 to-black/35"></div>
            <!-- Vùng an toàn chữ cách xa viền ảnh banner -->
            <div class="hero-safe-box relative z-10">
              <div class="max-w-full md:max-w-2xl space-y-2 md:space-y-4">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.16em] text-brand-gold">
                  HC DETAILING • ĐÀ NẴNG
                </p>
                <h1 class="text-[18px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight">
                  NÂNG CẤP &amp; CHĂM SÓC Ô TÔ CHUYÊN NGHIỆP
                </h1>
                <p class="text-[11px] sm:text-xs md:text-base text-gray-200 leading-relaxed max-w-xl">
                  Màn hình Android chính hãng, Camera 360, Độ đèn Bi Laser, Dán phim cách nhiệt 3M &amp; Bọc ghế da Nappa chuẩn kỹ thuật tại 185 Huỳnh Tấn Phát.
                </p>
                <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#san-pham" class="inline-flex items-center px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide transition-colors">
                    Xem sản phẩm
                  </a>
                  <a href="#bao-gia" class="inline-flex items-center px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-wide backdrop-blur-sm transition-colors">
                    Nhận báo giá
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2 -->
          <div class="hero-slide">
            <img
              src="https://lh3.googleusercontent.com/d/1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F"
              onerror="handleImgError(this, '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', 'HC DETAILING')"
              alt="HC Detailing - Thi công lắp đặt đồ chơi & độ xe chuẩn zin"
              class="absolute inset-0 w-full h-full object-cover object-center"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-brand-carbon/90 via-black/70 to-black/35"></div>
            <div class="hero-safe-box relative z-10">
              <div class="max-w-full md:max-w-2xl space-y-2 md:space-y-4">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.16em] text-brand-gold">
                  LẮP ĐẶT CHUẨN ZIN • BẢO HÀNH CHÍNH HÃNG
                </p>
                <h2 class="text-[18px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight">
                  ĐỘ XE ĐẲNG CẤP — AN TOÀN MỌI HÀNH TRÌNH
                </h2>
                <p class="text-[11px] sm:text-xs md:text-base text-gray-200 leading-relaxed max-w-xl">
                  Đội ngũ kỹ thuật viên giàu kinh nghiệm, cắm giắc zin 100%, không ảnh hưởng hệ thống điện xe. Tư vấn tận tâm qua Hotline 0355.236.301.
                </p>
                <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#dich-vu" class="inline-flex items-center px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide transition-colors">
                    Dịch vụ độ xe
                  </a>
                  <a href="#lien-he" class="inline-flex items-center px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-wide backdrop-blur-sm transition-colors">
                    Đặt lịch lắp đặt
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Nút chuyển trái / phải gọn gàng sát mép, không che chữ -->
          <button id="bannerPrev" type="button" aria-label="Banner trước"
            class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/45 hover:bg-brand text-white flex items-center justify-center transition-colors">
            <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
          </button>
          <button id="bannerNext" type="button" aria-label="Banner tiếp theo"
            class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/45 hover:bg-brand text-white flex items-center justify-center transition-colors">
            <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
          </button>

          <!-- Chấm chỉ báo Slide -->
          <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToSlide(0)" class="banner-dot w-6 h-1.5 rounded-full bg-brand transition-all" aria-label="Slide 1"></button>
            <button type="button" onclick="goToSlide(1)" class="banner-dot w-2.5 h-1.5 rounded-full bg-white/60 transition-all" aria-label="Slide 2"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 2. GIỚI THIỆU HC DETAILING (BỐ CỤC 2 CỘT UX BUILDER) ==================== -->
    <section id="gioi-thieu" class="hc-container py-5 md:py-8">
      <div class="bg-gray-50 border border-gray-200 rounded-2xl p-4 sm:p-6 md:p-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-5">
            <div class="rounded-xl overflow-hidden shadow-sm border border-gray-200 aspect-[16/10] bg-gray-900">
              <img
                src="https://lh3.googleusercontent.com/d/1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG"
                onerror="handleImgError(this, '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', 'HC Detailing Workshop')"
                alt="Không gian xưởng HC Detailing Đà Nẵng"
                class="w-full h-full object-cover"
              />
            </div>
          </div>
          <div class="lg:col-span-7 space-y-3">
            <p class="text-xs font-bold uppercase tracking-wider text-brand">Về chúng tôi • hcdetailing.com</p>
            <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold text-brand-carbon">
              HC DETAILING — TRUNG TÂM CHĂM SÓC &amp; NÂNG CẤP Ô TÔ TẠI ĐÀ NẴNG
            </h2>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
              Tọa lạc tại <strong>185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng</strong>, <strong>HC Detailing</strong> là địa chỉ tin cậy dành cho các chủ xe mong muốn nâng cấp tiện nghi, tăng cường an toàn và làm đẹp toàn diện cho xế yêu. Chúng tôi phân phối và thi công chính hãng các thương hiệu hàng đầu như Zestech, OledPro, Gotech, Teyes, TexPad, Vietmap, 70mai, Audison, Rainbow, 3M, Kata, Kardo, X-Light...
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
              <div class="bg-white rounded-xl p-3 border border-gray-200 text-center">
                <p class="text-sm sm:text-base font-extrabold text-brand">100%</p>
                <p class="text-[11px] text-gray-600 mt-0.5">Hàng chính hãng</p>
              </div>
              <div class="bg-white rounded-xl p-3 border border-gray-200 text-center">
                <p class="text-sm sm:text-base font-extrabold text-brand">Cắm Zin</p>
                <p class="text-[11px] text-gray-600 mt-0.5">An toàn hệ thống điện</p>
              </div>
              <div class="bg-white rounded-xl p-3 border border-gray-200 text-center">
                <p class="text-sm sm:text-base font-extrabold text-brand">Bảo hành</p>
                <p class="text-[11px] text-gray-600 mt-0.5">Điện tử dài hạn</p>
              </div>
              <div class="bg-white rounded-xl p-3 border border-gray-200 text-center">
                <p class="text-sm sm:text-base font-extrabold text-brand">Kỹ thuật</p>
                <p class="text-[11px] text-gray-600 mt-0.5">Tay nghề chuyên sâu</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 3. KHU VỰC DANH MỤC SẢN PHẨM CHUẨN FLATSOME ==================== -->
    <div id="san-pham" class="space-y-8 md:space-y-12 py-4">

      <!-- DANH MỤC 1: MÀN HÌNH & ÂM THANH -->
      <section id="sec-man-hinh" class="hc-container scroll-mt-28">
        <div class="flatsome-section-title flex-wrap">
          <h2>Màn hình &amp; Âm thanh</h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar py-0.5" data-filter-bar="man-hinh">
            <button type="button" onclick="filterCategory('man-hinh', 'all', this)" class="filter-tab active px-2.5 py-1 rounded-md text-[11px] font-semibold bg-brand text-white whitespace-nowrap">Tất cả</button>
            <button type="button" onclick="filterCategory('man-hinh', 'Màn hình Android ô tô', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Màn hình Android ô tô</button>
            <button type="button" onclick="filterCategory('man-hinh', 'Android Box ô tô', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Android Box ô tô</button>
            <button type="button" onclick="filterCategory('man-hinh', 'Độ loa & Âm thanh', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Độ loa &amp; Âm thanh</button>
          </div>
        </div>
        <!-- Lưới sản phẩm: 2 cột trên điện thoại, 4-5 cột trên máy tính -->
        <div id="grid-man-hinh" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- DANH MỤC 2: CAMERA & THIẾT BỊ AN TOÀN -->
      <section id="sec-camera" class="hc-container scroll-mt-28">
        <div class="flatsome-section-title flex-wrap">
          <h2>Camera &amp; Thiết bị an toàn</h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar py-0.5" data-filter-bar="camera">
            <button type="button" onclick="filterCategory('camera', 'all', this)" class="filter-tab active px-2.5 py-1 rounded-md text-[11px] font-semibold bg-brand text-white whitespace-nowrap">Tất cả</button>
            <button type="button" onclick="filterCategory('camera', 'Camera hành trình', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Camera hành trình</button>
            <button type="button" onclick="filterCategory('camera', 'Camera 360 độ ô tô', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Camera 360 độ ô tô</button>
            <button type="button" onclick="filterCategory('camera', 'Cảm biến áp suất lốp', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Cảm biến áp suất lốp</button>
            <button type="button" onclick="filterCategory('camera', 'Cảm biến va chạm', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Cảm biến va chạm / Điểm mù</button>
          </div>
        </div>
        <div id="grid-camera" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- DANH MỤC 3: NỘI THẤT & TIỆN NGHI TRONG XE -->
      <section id="sec-noi-that" class="hc-container scroll-mt-28">
        <div class="flatsome-section-title flex-wrap">
          <h2>Nội thất &amp; Tiện nghi trong xe</h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar py-0.5" data-filter-bar="noi-that">
            <button type="button" onclick="filterCategory('noi-that', 'all', this)" class="filter-tab active px-2.5 py-1 rounded-md text-[11px] font-semibold bg-brand text-white whitespace-nowrap">Tất cả</button>
            <button type="button" onclick="filterCategory('noi-that', 'Bọc ghế da ô tô', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Bọc ghế da ô tô</button>
            <button type="button" onclick="filterCategory('noi-that', 'Thảm lót sàn', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Thảm lót sàn</button>
            <button type="button" onclick="filterCategory('noi-that', 'Độ trần sao', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Độ trần sao / Da lộn</button>
            <button type="button" onclick="filterCategory('noi-that', 'Cửa hít tự động', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Cửa hít / Cốp điện</button>
            <button type="button" onclick="filterCategory('noi-that', 'Đề nổ từ xa Smartkey', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Đề nổ Smartkey</button>
          </div>
        </div>
        <div id="grid-noi-that" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- DANH MỤC 4: ĐỘ ĐÈN & NGOẠI THẤT -->
      <section id="sec-do-den" class="hc-container scroll-mt-28">
        <div class="flatsome-section-title flex-wrap">
          <h2>Độ đèn &amp; Ngoại thất</h2>
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar py-0.5" data-filter-bar="do-den">
            <button type="button" onclick="filterCategory('do-den', 'all', this)" class="filter-tab active px-2.5 py-1 rounded-md text-[11px] font-semibold bg-brand text-white whitespace-nowrap">Tất cả</button>
            <button type="button" onclick="filterCategory('do-den', 'Độ đèn tăng sáng', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Độ đèn tăng sáng</button>
            <button type="button" onclick="filterCategory('do-den', 'Đèn LED nội thất', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Đèn LED nội thất</button>
            <button type="button" onclick="filterCategory('do-den', 'Dán phim cách nhiệt', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Dán phim cách nhiệt</button>
            <button type="button" onclick="filterCategory('do-den', 'Phụ kiện trang trí', this)" class="filter-tab px-2.5 py-1 rounded-md text-[11px] font-semibold bg-gray-100 text-gray-700 hover:bg-gray-200 whitespace-nowrap">Phụ kiện trang trí</button>
          </div>
        </div>
        <div id="grid-do-den" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </section>
    </div>

    <!-- ==================== 4. DỊCH VỤ LẮP ĐẶT & ĐỘ XE + HÌNH ẢNH THỰC TẾ ==================== -->
    <section id="dich-vu" class="hc-container py-8 md:py-10 scroll-mt-24">
      <div class="flatsome-section-title">
        <h2>Dịch vụ lắp đặt &amp; Độ xe thực tế tại HC Detailing</h2>
        <a href="#bao-gia" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt lịch ngay &rarr;</a>
      </div>

      <!-- Khối giới thiệu dịch vụ chính -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 mb-6">
        <div class="lg:col-span-6 rounded-2xl overflow-hidden border border-gray-200 shadow-sm bg-gray-900 aspect-[16/10]">
          <img
            src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
            onerror="handleImgError(this, '14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz', 'Dich vu lap dat & Do xe')"
            alt="Dịch vụ lắp đặt và độ xe chuyên nghiệp tại HC Detailing"
            class="w-full h-full object-cover cursor-pointer hover:scale-105 transition-transform duration-300"
            onclick="openLightbox('14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz', 'Dịch vụ lắp đặt & Độ xe chuyên nghiệp tại HC Detailing')"
          />
        </div>
        <div class="lg:col-span-6 bg-gray-50 border border-gray-200 rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
          <div class="space-y-3">
            <h3 class="text-base sm:text-lg font-extrabold text-brand-carbon">
              Quy Trình Lắp Đặt &amp; Độ Xe Chuẩn Kỹ Thuật
            </h3>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
              Mọi hạng mục nâng cấp tại HC Detailing đều được thực hiện trong phòng kỹ thuật sạch sẽ, kiểm tra hệ thống điện bằng thiết bị chuyên dụng trước và sau khi bàn giao xe.
            </p>
            <ul class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs sm:text-sm text-gray-700 pt-1">
              <li class="flex items-start gap-2">
                <span class="text-brand font-bold">✓</span>
                <span>Lắp màn hình Android, Android Box, Camera 360 cắm giắc zin</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="text-brand font-bold">✓</span>
                <span>Nâng cấp âm thanh loa Sub, loa cánh, cách âm chống ồn</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="text-brand font-bold">✓</span>
                <span>Độ đèn Bi Laser/Bi LED căn chỉnh máy laser chuẩn đăng kiểm</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="text-brand font-bold">✓</span>
                <span>Dán phim cách nhiệt 3M, Ceramax, Xpel phòng kín chống bụi</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="text-brand font-bold">✓</span>
                <span>May bọc ghế da Nappa, độ trần sao rơi, LED nội thất Ambient</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="text-brand font-bold">✓</span>
                <span>Lắp cửa hít Master Door, cốp điện, Smartkey đề nổ từ xa</span>
              </li>
            </ul>
          </div>
          <div class="pt-4 mt-4 border-t border-gray-200 flex flex-wrap gap-2.5">
            <a href="#bao-gia" class="px-4 py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs font-bold uppercase transition-colors">
              Yêu cầu tư vấn gói độ
            </a>
            <a href="https://zalo.me/0355236301" target="_blank" rel="noopener" class="px-4 py-2.5 rounded-lg bg-white border border-gray-300 hover:border-brand text-gray-800 hover:text-brand text-xs font-bold uppercase transition-colors">
              Chat Zalo: 0355.236.301
            </a>
          </div>
        </div>
      </div>

      <!-- Thư viện 10 ảnh thực tế thi công tại xưởng -->
      <div class="mb-2">
        <h3 class="text-xs sm:text-sm font-bold uppercase text-gray-700 mb-3">Hình ảnh thi công thực tế tại xưởng</h3>
        <div id="realGalleryGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 sm:gap-3"></div>
      </div>
    </section>

    <!-- ==================== 5. DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ ==================== -->
    <section id="tin-tuc" class="hc-container py-8 md:py-10 scroll-mt-24">
      <div class="flatsome-section-title">
        <h2>Tin tức &amp; Kinh nghiệm chăm sóc xe</h2>
        <span class="text-xs text-gray-500 hidden sm:inline">Cập nhật kiến thức nâng cấp ô tô</span>
      </div>
      <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
    </section>

    <!-- ==================== 6. FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ ==================== -->
    <section id="bao-gia" class="hc-container py-8 md:py-10 scroll-mt-24">
      <div class="bg-brand-carbon rounded-2xl overflow-hidden shadow-lg">
        <div class="grid grid-cols-1 lg:grid-cols-12">
          <!-- Cột thông tin hỗ trợ -->
          <div class="lg:col-span-5 p-6 sm:p-8 md:p-10 text-white flex flex-col justify-center space-y-4 bg-gradient-to-br from-brand-carbon via-brand-slate to-brand-carbon">
            <p class="text-xs font-bold uppercase tracking-widest text-brand-gold">Tư vấn &amp; Báo giá miễn phí</p>
            <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold leading-tight">
              ĐĂNG KÝ NHẬN BÁO GIÁ THEO DÒNG XE CỦA BẠN
            </h2>
            <p class="text-xs sm:text-sm text-gray-300 leading-relaxed">
              Để lại thông tin dòng xe và hạng mục bạn đang quan tâm. Kỹ thuật viên của <strong>HC Detailing</strong> sẽ liên hệ tư vấn cấu hình phù hợp và gửi báo giá ưu đãi nhất trong vòng 15 phút.
            </p>
            <div class="space-y-2.5 pt-2 text-xs sm:text-sm text-gray-200">
              <div class="flex items-start gap-2.5">
                <span class="text-brand-gold font-bold">📍</span>
                <span>185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng</span>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="text-brand-gold font-bold">📞</span>
                <span>Hotline / Zalo: <a href="tel:0355236301" class="font-bold text-white hover:text-brand-gold">0355.236.301</a></span>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="text-brand-gold font-bold">🌐</span>
                <span>Website: hcdetailing.com</span>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="text-brand-gold font-bold">⏰</span>
                <span>Giờ làm việc: 07:30 – 17:30 (Tất cả các ngày trong tuần)</span>
              </div>
            </div>
          </div>

          <!-- Cột Form gửi yêu cầu -->
          <div class="lg:col-span-7 bg-white p-6 sm:p-8 md:p-10">
            <form id="quoteForm" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1.5">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                    class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand focus:ring-1 focus:ring-brand" />
                </div>
                <div>
                  <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1.5">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="Ví dụ: 0355.236.301"
                    class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand focus:ring-1 focus:ring-brand" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="qCar" class="block text-xs font-semibold text-gray-700 mb-1.5">Dòng xe &amp; Đời xe</label>
                  <input id="qCar" type="text" placeholder="Ví dụ: Mazda CX-5 2024, VF3..."
                    class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand focus:ring-1 focus:ring-brand" />
                </div>
                <div>
                  <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1.5">Hạng mục quan tâm</label>
                  <select id="qService"
                    class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand focus:ring-1 focus:ring-brand">
                    <option value="Màn hình Android & Android Box">Màn hình Android &amp; Android Box</option>
                    <option value="Độ loa & Nâng cấp âm thanh">Độ loa &amp; Nâng cấp âm thanh</option>
                    <option value="Camera hành trình / Camera 360">Camera hành trình / Camera 360</option>
                    <option value="Cảm biến áp suất lốp / Cảm biến va chạm">Cảm biến áp suất lốp / Cảm biến va chạm</option>
                    <option value="Bọc ghế da / Thảm lót sàn / Trần sao">Bọc ghế da / Thảm lót sàn / Trần sao</option>
                    <option value="Cửa hít / Cốp điện / Smartkey">Cửa hít / Cốp điện / Smartkey</option>
                    <option value="Độ đèn tăng sáng / LED nội thất">Độ đèn tăng sáng / LED nội thất</option>
                    <option value="Dán phim cách nhiệt 3M / Phụ kiện">Dán phim cách nhiệt 3M / Phụ kiện</option>
                  </select>
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1.5">Nội dung yêu cầu chi tiết</label>
                <textarea id="qNote" rows="3" placeholder="Ghi chú sản phẩm hoặc nhu cầu lắp đặt của bạn..."
                  class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand focus:ring-1 focus:ring-brand"></textarea>
              </div>

              <button type="submit"
                class="w-full sm:w-auto px-7 py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-bold uppercase tracking-wide shadow-sm transition-colors">
                Gửi yêu cầu báo giá
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 7. BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ ==================== -->
    <section id="lien-he" class="hc-container py-8 md:py-10 scroll-mt-24">
      <div class="flatsome-section-title">
        <h2>Bản đồ chỉ đường &amp; Fanpage HC Detailing</h2>
        <span class="text-xs text-gray-500 hidden sm:inline">185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng</span>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
        <!-- Cột 1: Bản đồ Google Map -->
        <div class="lg:col-span-7 bg-white border border-gray-200 rounded-2xl overflow-hidden shadow-sm flex flex-col">
          <div class="px-4 py-3 bg-gray-50 border-b border-gray-200 flex items-center justify-between gap-2">
            <div>
              <h3 class="text-xs sm:text-sm font-bold text-gray-900">Vị trí HC Detailing trên Google Maps</h3>
              <p class="text-[11px] text-gray-500">185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng</p>
            </div>
            <a href="https://www.google.com/maps/search/?api=1&query=HC+Detailing+185+Huynh+Tan+Phat+Hai+Chau+Da+Nang"
              target="_blank" rel="noopener"
              class="shrink-0 px-3 py-1.5 rounded-lg bg-brand text-white text-[11px] font-semibold hover:bg-brand-dark transition-colors">
              Mở chỉ đường
            </a>
          </div>
          <div class="w-full h-[320px] sm:h-[360px] flex-1">
            <iframe
              title="Bản đồ HC Detailing - 185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng"
              src="https://maps.google.com/maps?q=HC+Detailing,+185+Hu%E1%BB%B3nh+T%E1%BA%A5n+Ph%C3%A1t,+H%E1%BA%A3i+Ch%C3%A2u,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

        <!-- Cột 2: Fanpage Facebook HC Detailing -->
        <div class="lg:col-span-5 bg-white border border-gray-200 rounded-2xl overflow-hidden shadow-sm flex flex-col">
          <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between gap-2">
            <div class="flex items-center gap-2.5">
              <img
                src="https://lh3.googleusercontent.com/d/1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh"
                onerror="handleImgError(this, '1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh', 'HC')"
                alt="HC Detailing Fanpage"
                class="w-9 h-9 rounded-full object-cover bg-white p-0.5 shrink-0"
              />
              <div class="leading-tight">
                <h3 class="text-xs sm:text-sm font-bold">HC Detailing - Đà Nẵng</h3>
                <p class="text-[11px] text-blue-100">Fanpage Facebook Chính Thức</p>
              </div>
            </div>
            <a href="https://www.facebook.com/profile.php?id=100090271003665"
              target="_blank" rel="noopener"
              class="shrink-0 px-3 py-1.5 rounded-lg bg-white text-[#1877F2] text-[11px] font-bold hover:bg-blue-50 transition-colors">
              Theo dõi Page
            </a>
          </div>

          <!-- Khung nhúng Fanpage + Giao diện bài đăng thực tế đảm bảo luôn đẹp mắt -->
          <div class="p-4 flex-1 flex flex-col justify-between bg-gray-50">
            <div class="w-full overflow-hidden rounded-xl border border-gray-200 bg-white mb-3">
              <iframe
                title="Fanpage Facebook HC Detailing"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100090271003665&tabs=timeline&width=500&height=210&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                width="100%"
                height="210"
                style="border:none;overflow:hidden;display:block;"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
              ></iframe>
            </div>

            <!-- Khối kết nối nhanh trực tiếp tới Fanpage -->
            <div class="bg-white rounded-xl p-3.5 border border-gray-200 space-y-2.5">
              <div class="flex items-center gap-3">
                <img
                  src="https://lh3.googleusercontent.com/d/1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8"
                  onerror="handleImgError(this, '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', 'HC Detailing')"
                  alt="Hoạt động thực tế HC Detailing"
                  class="w-16 h-12 rounded-lg object-cover shrink-0"
                />
                <div class="min-w-0">
                  <p class="text-xs font-bold text-gray-900">Cập nhật hình ảnh xe độ mỗi ngày</p>
                  <p class="text-[11px] text-gray-500">Xem video bàn giao xe, chương trình ưu đãi và nhắn tin trực tiếp với HC Detailing.</p>
                </div>
              </div>
              <a href="https://www.facebook.com/profile.php?id=100090271003665" target="_blank" rel="noopener"
                class="w-full inline-flex items-center justify-center gap-2 py-2.5 px-4 rounded-lg bg-[#1877F2] hover:bg-[#1465D1] text-white text-xs font-bold transition-colors">
                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.84 3.44 8.87 8 9.8V15H8v-3h2V9.5C10 7.57 11.57 6 13.5 6H16v3h-2c-.55 0-1 .45-1 1v2h3v3h-3v6.95c5.05-.5 9-4.76 9-9.95z"/></svg>
                Truy cập Fanpage Facebook HC Detailing
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-carbon text-gray-300 mt-8 border-t-4 border-brand w-full">
    <div class="hc-container py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh"
              onerror="handleImgError(this, '1MZW9b5pPhRS6NTaWoOmuWPE3EtIlDPGh', 'HC')"
              alt="Logo HC Detailing"
              class="h-10 w-auto object-contain rounded bg-white p-1"
            />
            <div>
              <p class="text-sm font-extrabold text-white">HC DETAILING</p>
              <p class="text-[11px] text-gray-400">hcdetailing.com</p>
            </div>
          </div>
          <p class="text-xs leading-relaxed text-gray-400">
            Trung tâm nâng cấp đồ chơi ô tô, màn hình Android, âm thanh, camera an toàn, nội ngoại thất và chăm sóc xe chuyên nghiệp hàng đầu tại Đà Nẵng.
          </p>
          <div class="text-xs space-y-1.5 pt-1">
            <p><strong class="text-white">Địa chỉ:</strong> 185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng</p>
            <p><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0355236301" class="text-brand-gold font-bold hover:underline">0355.236.301</a></p>
            <p><strong class="text-white">Website:</strong> hcdetailing.com</p>
          </div>
        </div>

        <!-- Cột 2: Danh mục sản phẩm -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-2 border-b border-gray-700">Danh mục sản phẩm</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#sec-man-hinh" class="hover:text-white transition-colors">Màn hình &amp; Âm thanh</a></li>
            <li><a href="#sec-camera" class="hover:text-white transition-colors">Camera &amp; Thiết bị an toàn</a></li>
            <li><a href="#sec-noi-that" class="hover:text-white transition-colors">Nội thất &amp; Tiện nghi trong xe</a></li>
            <li><a href="#sec-do-den" class="hover:text-white transition-colors">Độ đèn &amp; Ngoại thất</a></li>
            <li><a href="#dich-vu" class="hover:text-white transition-colors">Dịch vụ lắp đặt &amp; Độ xe</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-2 border-b border-gray-700">Chính sách &amp; Hỗ trợ</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#gioi-thieu" class="hover:text-white transition-colors">Giới thiệu HC Detailing</a></li>
            <li><a href="#bao-gia" class="hover:text-white transition-colors">Báo giá lắp đặt theo dòng xe</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition-colors">Tin tức &amp; Kinh nghiệm độ xe</a></li>
            <li><a href="#lien-he" class="hover:text-white transition-colors">Chính sách bảo hành điện tử</a></li>
            <li><a href="#lien-he" class="hover:text-white transition-colors">Hướng dẫn đặt lịch thi công</a></li>
          </ul>
        </div>

        <!-- Cột 4: Kết nối mạng xã hội -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-2 border-b border-gray-700">Kết nối với chúng tôi</h4>
          <p class="text-xs text-gray-400 mb-3 leading-relaxed">
            Liên hệ trực tiếp qua Hotline, Zalo hoặc Fanpage để được kỹ thuật viên tư vấn nhanh nhất.
          </p>
          <div class="flex flex-wrap gap-2">
            <a href="tel:0355236301" class="px-3.5 py-2 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs font-bold transition-colors">
              Gọi 0355.236.301
            </a>
            <a href="https://zalo.me/0355236301" target="_blank" rel="noopener" class="px-3.5 py-2 rounded-lg bg-[#0068FF] hover:bg-[#0055D4] text-white text-xs font-bold transition-colors">
              Chat Zalo
            </a>
            <a href="https://www.facebook.com/profile.php?id=100090271003665" target="_blank" rel="noopener" class="px-3.5 py-2 rounded-lg bg-[#1877F2] hover:bg-[#1465D1] text-white text-xs font-bold transition-colors">
              Facebook
            </a>
          </div>
        </div>
      </div>
    </div>
    <div class="border-t border-gray-800 py-4 text-center text-[11px] text-gray-400 px-4">
      © 2026 <strong class="text-white">HC Detailing</strong> (hcdetailing.com) — 185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng. Hotline: 0355.236.301.
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE ==================== -->
  <div class="floating-contact" aria-label="Liên hệ nhanh">
    <!-- Zalo -->
    <a href="https://zalo.me/0355236301" target="_blank" rel="noopener" title="Chat Zalo: 0355.236.301"
      class="float-btn bg-[#0068FF] group">
      <span class="hidden md:block absolute right-14 bg-gray-900 text-white text-[11px] font-semibold px-2.5 py-1 rounded-md whitespace-nowrap opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none">
        Zalo: 0355.236.301
      </span>
      <span class="font-extrabold text-[13px] tracking-tight">Zalo</span>
    </a>

    <!-- Facebook -->
    <a href="https://www.facebook.com/profile.php?id=100090271003665" target="_blank" rel="noopener" title="Fanpage Facebook HC Detailing"
      class="float-btn bg-[#1877F2] group">
      <span class="hidden md:block absolute right-14 bg-gray-900 text-white text-[11px] font-semibold px-2.5 py-1 rounded-md whitespace-nowrap opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none">
        Fanpage HC Detailing
      </span>
      <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
        <path d="M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.84 3.44 8.87 8 9.8V15H8v-3h2V9.5C10 7.57 11.57 6 13.5 6H16v3h-2c-.55 0-1 .45-1 1v2h3v3h-3v6.95c5.05-.5 9-4.76 9-9.95z"/>
      </svg>
    </a>

    <!-- Hotline -->
    <a href="tel:0355236301" title="Gọi Hotline: 0355.236.301"
      class="float-btn float-pulse bg-brand group">
      <span class="hidden md:block absolute right-14 bg-gray-900 text-white text-[11px] font-semibold px-2.5 py-1 rounded-md whitespace-nowrap opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none">
        Hotline: 0355.236.301
      </span>
      <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
      </svg>
    </a>
  </div>

  <!-- ==================== MODAL XEM NHANH SẢN PHẨM (FLATSOME QUICK VIEW) ==================== -->
  <div id="productModal" class="fixed inset-0 z-[100] hidden items-center justify-center bg-black/60 p-3 sm:p-4">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeProductModal()" aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 flex items-center justify-center text-gray-700">
        ✕
      </button>
      <div id="productModalBody" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
  <div id="newsModal" class="fixed inset-0 z-[100] hidden items-center justify-center bg-black/60 p-3 sm:p-4">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeNewsModal()" aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 flex items-center justify-center text-gray-700">
        ✕
      </button>
      <div id="newsModalBody" class="p-5 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== MODAL PHÓNG TO ẢNH THỰC TẾ (LIGHTBOX) ==================== -->
  <div id="lightboxModal" class="fixed inset-0 z-[105] hidden items-center justify-center bg-black/85 p-4" onclick="closeLightbox()">
    <div class="max-w-4xl w-full relative" onclick="event.stopPropagation()">
      <button type="button" onclick="closeLightbox()" aria-label="Đóng ảnh"
        class="absolute -top-10 right-0 text-white text-sm font-bold px-3 py-1 rounded bg-white/15 hover:bg-brand">
        Đóng ✕
      </button>
      <img id="lightboxImg" src="" alt="" class="w-full max-h-[80vh] object-contain rounded-xl bg-black" />
      <p id="lightboxCaption" class="text-center text-xs sm:text-sm text-gray-200 mt-3"></p>
    </div>
  </div>

  <!-- ==================== NGĂN KÉO GIỎ HÀNG (CART DRAWER) ==================== -->
  <div id="cartBackdrop" class="fixed inset-0 bg-black/55 z-[95] hidden"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[100] translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand-carbon text-white">
      <h3 class="text-sm font-bold uppercase">Giỏ hàng của bạn</h3>
      <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng" class="p-1.5 rounded-lg hover:bg-white/10">✕</button>
    </div>
    <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-gray-700">Tạm tính:</span>
        <span id="cartTotalPrice" class="font-extrabold text-brand text-base">0₫</span>
      </div>
      <button type="button" onclick="checkoutCart()" class="w-full py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs font-bold uppercase tracking-wide transition-colors">
        Gửi đơn đặt lịch lắp đặt
      </button>
    </div>
  </aside>

  <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
  <div id="toastBox" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[120] hidden bg-brand-carbon text-white text-xs sm:text-sm font-medium px-5 py-3 rounded-xl shadow-2xl border border-gray-700 max-w-[92%] text-center"></div>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    /* ================================================================
       1. HÀM XỬ LÝ ẢNH GOOGLE DRIVE CÓ FALLBACK AN TOÀN
    ================================================================ */
    function gdUrl(id) {
      return `https://lh3.googleusercontent.com/d/${id}`;
    }

    function handleImgError(img, id, fallbackText) {
      const step = parseInt(img.dataset.errStep || '0', 10);
      if (step === 0) {
        img.dataset.errStep = '1';
        img.src = `https://drive.google.com/thumbnail?id=${id}&sz=w1000`;
      } else if (step === 1) {
        img.dataset.errStep = '2';
        img.src = `https://drive.google.com/uc?export=view&id=${id}`;
      } else {
        img.onerror = null;
        const label = encodeURIComponent((fallbackText || 'HC Detailing').slice(0, 24));
        img.src = `https://placehold.co/600x600/f3f4f6/374151?text=${label}`;
      }
    }

    /* Định dạng tiền VNĐ chuẩn WooCommerce / Flatsome */
    function formatVND(num) {
      return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
    }

    /* ================================================================
       2. DỮ LIỆU SẢN PHẨM CHÍNH XÁC THEO DANH MỤC & ẢNH THỰC TẾ
    ================================================================ */
    const PRODUCTS = [
      /* --- NHÓM 1: MÀN HÌNH & ÂM THANH --- */
      {
        id: 'sp-1',
        group: 'man-hinh',
        sub: 'Màn hình Android ô tô',
        name: 'Màn Hình Z100 Zestech',
        imgId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
        oldPrice: 8400000,
        price: 7400000,
        desc: 'Màn hình Android ô tô Zestech Z100 chính hãng, giao diện mượt mà, điều khiển giọng nói Kiki thông minh, hỗ trợ dẫn đường cảnh báo tốc độ và lắp đặt cắm giắc zin 100%.'
      },
      {
        id: 'sp-2',
        group: 'man-hinh',
        sub: 'Màn hình Android ô tô',
        name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
        imgId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
        oldPrice: 4500000,
        price: 2990000,
        desc: 'Màn hình DVD Android OledPro A3 Platinum cấu hình ổn định trong tầm giá phổ thông, màn hình QLED sắc nét, kết nối 4G, Bluetooth và ra lệnh giọng nói tiện lợi.'
      },
      {
        id: 'sp-3',
        group: 'man-hinh',
        sub: 'Màn hình Android ô tô',
        name: 'Màn hình ô tô thông minh Gotech G3',
        imgId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
        oldPrice: 6200000,
        price: 5500000,
        desc: 'Màn hình ô tô thông minh Gotech G3 tích hợp trợ lý ảo Gotech Assistant, chia đôi màn hình đa nhiệm mượt mà, bảo hành điện tử chính hãng.'
      },
      {
        id: 'sp-4',
        group: 'man-hinh',
        sub: 'Màn hình Android ô tô',
        name: 'Màn Hình Teyes CC4 Pro',
        imgId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
        oldPrice: 26990000,
        price: 23990000,
        desc: 'Siêu phẩm màn hình Android cao cấp Teyes CC4 Pro với độ phân giải siêu nét, hiệu năng cực mạnh, giao diện 3D sống động và hệ thống xử lý âm thanh DSP cao cấp.'
      },
      {
        id: 'sp-5',
        group: 'man-hinh',
        sub: 'Android Box ô tô',
        name: 'Android Box Texpad TP650 Plus',
        imgId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
        oldPrice: 7800000,
        price: 6500000,
        desc: 'Android Box Texpad TP650 Plus biến màn hình zin có Apple CarPlay thành màn hình Android thông minh chỉ với 1 dây cắm USB, giữ nguyên bảo hành hãng.'
      },
      {
        id: 'sp-6',
        group: 'man-hinh',
        sub: 'Độ loa & Âm thanh',
        name: 'Loa Sub ô tô Audison APBX 10DS',
        imgId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
        oldPrice: 10000000,
        price: 8500000,
        desc: 'Loa Sub hơi cao cấp thương hiệu Audison (Ý) cho dải âm trầm sâu, uy lực và gọn gàng, tối ưu không gian khoang xe và nâng tầm trải nghiệm âm thanh.'
      },
      {
        id: 'sp-7',
        group: 'man-hinh',
        sub: 'Độ loa & Âm thanh',
        name: 'Loa cánh Rainbow SL C6.2',
        imgId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
        oldPrice: 7000000,
        price: 6600000,
        desc: 'Loa cánh 2-way phân tần Rainbow SL C6.2 chuẩn công nghệ Đức, tái tạo giọng hát trong trẻo, chi tiết sắc nét cho không gian giải trí đẳng cấp trên ô tô.'
      },

      /* --- NHÓM 2: CAMERA & THIẾT BỊ AN TOÀN --- */
      {
        id: 'sp-8',
        group: 'camera',
        sub: 'Camera hành trình',
        name: 'Camera hành trình Vietmap S720',
        imgId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
        oldPrice: 3990000,
        price: 3490000,
        desc: 'Camera hành trình Vietmap S720 ghi hình siêu nét 4K trước & Full HD sau, cảnh báo biển báo giao thông bằng giọng nói tiếng Việt và kết nối Wi-Fi 6 tốc độ cao.'
      },
      {
        id: 'sp-9',
        group: 'camera',
        sub: 'Camera hành trình',
        name: 'Camera hành trình 70mai A800SE SpeedEye',
        imgId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
        oldPrice: 3990000,
        price: 3190000,
        desc: 'Camera hành trình 70mai A800SE SpeedEye ghi hình chuẩn 4K UHD sắc nét ngày và đêm, hỗ trợ giám sát đỗ xe 24h và cảnh báo an toàn ADAS.'
      },
      {
        id: 'sp-10',
        group: 'camera',
        sub: 'Camera 360 độ ô tô',
        name: 'Camera 360 ô tô TexPad Zone 4 Plus',
        imgId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
        oldPrice: 16560000,
        price: 13800000,
        desc: 'Hệ thống Camera 360 độ ô tô TexPad Zone 4 Plus hiển thị toàn cảnh xóa tan điểm mù, mắt camera Sony sắc nét, tự động bật theo xi-nhan và hỗ trợ ghi hình hành trình 4 phía.'
      },
      {
        id: 'sp-11',
        group: 'camera',
        sub: 'Cảm biến áp suất lốp',
        name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
        imgId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
        oldPrice: 3000000,
        price: 2700000,
        desc: 'Cảm biến áp suất lốp TPMS TexPad TX900 van trong sử dụng chip Đức đo chính xác áp suất & nhiệt độ lốp theo thời gian thực, bảo hành chính hãng 3 năm.'
      },
      {
        id: 'sp-12',
        group: 'camera',
        sub: 'Cảm biến va chạm',
        name: 'Cảm biến lùi TexPad Zone 3 Sensor',
        imgId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
        oldPrice: 4500000,
        price: 3900000,
        desc: 'Cảm biến va chạm & hỗ trợ lùi đỗ TexPad Zone 3 Sensor độ nhạy cao, hiển thị khoảng cách trực quan giúp đỗ xe an toàn trong không gian hẹp.'
      },

      /* --- NHÓM 3: NỘI THẤT & TIỆN NGHI TRONG XE --- */
      {
        id: 'sp-13',
        group: 'noi-that',
        sub: 'Bọc ghế da ô tô',
        name: 'Bọc Ghế Da Ô Tô Nappa',
        imgId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
        oldPrice: 9500000,
        price: 8000000,
        desc: 'Dịch vụ may đo và bọc ghế da Nappa cao cấp mềm mịn, thoáng khí, không mùi, đường chỉ may sắc sảo ôm sát form ghế nguyên bản theo từng dòng xe.'
      },
      {
        id: 'sp-14',
        group: 'noi-that',
        sub: 'Bọc ghế da ô tô',
        name: 'Bọc ghế da công nghiệp cho ô tô',
        imgId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
        oldPrice: 5500000,
        price: 4800000,
        desc: 'Bọc ghế da công nghiệp cao cấp chống bám bẩn, dễ vệ sinh, bền màu theo thời gian với đa dạng tùy chọn màu sắc phối hợp theo nội thất xe.'
      },
      {
        id: 'sp-15',
        group: 'noi-that',
        sub: 'Thảm lót sàn',
        name: 'Thảm Lót Sàn ô tô Kata',
        imgId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
        oldPrice: 2390000,
        price: 1990000,
        desc: 'Thảm lót sàn ô tô KATA làm từ PVC nguyên sinh an toàn, không mùi, chống thấm nước tuyệt đối, cắt CNC chuẩn xác cho từng đời xe.'
      },
      {
        id: 'sp-16',
        group: 'noi-that',
        sub: 'Thảm lót sàn',
        name: 'Thảm lót sàn ô tô Kardo',
        imgId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
        oldPrice: 2500000,
        price: 2090000,
        desc: 'Thảm lót sàn nhựa đúc khuôn TPE Kardo cao cấp thành cao giữ bụi nước tối ưu, bề mặt chống trượt, dễ tháo rửa và độ bền vượt trội.'
      },
      {
        id: 'sp-17',
        group: 'noi-that',
        sub: 'Độ trần sao',
        name: 'Led trần sao rơi (360 bóng)',
        imgId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
        oldPrice: 5200000,
        price: 4500000,
        desc: 'Độ trần sao rơi 360 điểm sợi quang kết hợp hiệu ứng sao băng lung linh như xe siêu sang, đổi màu linh hoạt và điều khiển trực tiếp qua ứng dụng điện thoại.'
      },
      {
        id: 'sp-18',
        group: 'noi-that',
        sub: 'Cửa hít tự động',
        name: 'Cửa hít ô tô tự động Master Door',
        imgId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
        oldPrice: 16500000,
        price: 14000000,
        desc: 'Cửa hít tự động Master Door lắp đặt Plug & Play chuẩn zin, đóng cửa nhẹ nhàng êm ái, tích hợp cảm biến chống kẹt thông minh an toàn cho gia đình.'
      },
      {
        id: 'sp-19',
        group: 'noi-that',
        sub: 'Đề nổ từ xa Smartkey',
        name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
        imgId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
        oldPrice: 6500000,
        price: 5500000,
        desc: 'Bộ chìa khóa thông minh Smartkey DSmart tích hợp đề nổ từ xa làm mát khoang xe trước khi lên xe, tự động khóa/mở cửa khi lại gần hoặc rời xa.'
      },

      /* --- NHÓM 4: ĐỘ ĐÈN & NGOẠI THẤT --- */
      {
        id: 'sp-20',
        group: 'do-den',
        sub: 'Độ đèn tăng sáng',
        name: 'Đèn bi Laser Mini Xlight F+ Ultra',
        imgId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
        oldPrice: 11500000,
        price: 10500000,
        desc: 'Module đèn Bi Laser Mini X-Light F+ Ultra thiết kế nhỏ gọn chuyên trị chóa đèn hẹp, ánh sáng Cos rộng mịn và pha Laser chiếu xa vượt trội, bám đường cực tốt.'
      },
      {
        id: 'sp-21',
        group: 'do-den',
        sub: 'Đèn LED nội thất',
        name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
        imgId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
        oldPrice: 4200000,
        price: 3500000,
        desc: 'Bộ đèn LED viền nội thất Ambient Light V3 64 màu chạy đuổi mượt mà, đồng bộ nháy theo điệu nhạc và tùy chỉnh hiệu ứng qua app điện thoại.'
      },
      {
        id: 'sp-22',
        group: 'do-den',
        sub: 'Dán phim cách nhiệt',
        name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
        imgId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
        oldPrice: 2600000,
        price: 2000000,
        desc: 'Phim cách nhiệt 3M Crystalline CR20 chính hãng công nghệ quang học 200 lớp, cản tia UV 99.9%, cách nhiệt vượt trội, đảm bảo sự riêng tư và bảo hành điện tử 10 năm.'
      },
      {
        id: 'sp-23',
        group: 'do-den',
        sub: 'Phụ kiện trang trí',
        name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
        imgId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
        oldPrice: 450000,
        price: 350000,
        desc: 'Bộ vè che mưa nhựa ABS cao cấp phối chỉ viền Inox sáng bóng dành cho Chevrolet Aveo (2011–2025), chắn mưa hiệu quả, tăng nét thể thao cho ngoại thất.'
      }
    ];

    /* 10 Hình ảnh thi công thực tế tại xưởng HC Detailing */
    const REAL_GALLERY = [
      { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', title: 'Thi công chăm sóc & nâng cấp xe tại HC Detailing #1' },
      { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', title: 'Không gian lắp đặt chuyên nghiệp HC Detailing #2' },
      { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', title: 'Nâng cấp nội ngoại thất ô tô thực tế #3' },
      { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', title: 'Lắp đặt phụ kiện chuẩn zin tại xưởng #4' },
      { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', title: 'Kỹ thuật viên HC Detailing hoàn thiện xe khách #5' },
      { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', title: 'Chi tiết hoàn thiện nâng cấp tại HC Detailing #6' },
      { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', title: 'Dịch vụ chăm sóc & độ xe Đà Nẵng #7' },
      { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', title: 'Bàn giao xe sau khi lắp đặt phụ kiện #8' },
      { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', title: 'Thi công tỉ mỉ từng hạng mục xe hơi #9' },
      { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', title: 'Thực tế nâng cấp tại 185 Huỳnh Tấn Phát #10' }
    ];

    /* Danh mục các bài viết trang chủ */
    const NEWS_POSTS = [
      {
        id: 'post-1',
        imgId: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8',
        date: '10/12/2026',
        title: 'Kinh nghiệm chọn màn hình Android ô tô phù hợp: Zestech, OledPro, Gotech hay Teyes?',
        excerpt: 'So sánh chi tiết hiệu năng, chất lượng hiển thị và chế độ bảo hành giúp chủ xe dễ dàng chọn mẫu màn hình tối ưu nhu cầu.',
        content: 'Khi nâng cấp màn hình Android ô tô, yếu tố quan trọng nhất là độ tương thích mặt dưỡng, giắc cắm zin và nhu cầu sử dụng thực tế. Nếu cần mức chi phí tiết kiệm, OledPro A3 Platinum là lựa chọn hợp lý; phân khúc tầm trung có Gotech G3 và Zestech Z100 rất ổn định; còn nếu yêu cầu đồ họa 3D và âm thanh DSP đỉnh cao, Teyes CC4 Pro là lựa chọn hàng đầu tại HC Detailing Đà Nẵng.'
      },
      {
        id: 'post-2',
        imgId: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3',
        date: '06/12/2026',
        title: 'Có nên dán phim cách nhiệt 3M Crystalline cho xe tại Đà Nẵng không?',
        excerpt: 'Tìm hiểu công nghệ quang học 200 lớp của 3M CR20 giúp giảm nhiệt khoang cabin hiệu quả dưới nắng gắt miền Trung.',
        content: 'Khí hậu nắng nóng tại Đà Nẵng khiến nội thất xe nhanh xuống cấp và điều hòa phải hoạt động hết công suất. Phim cách nhiệt 3M Crystalline (như mã CR20 cho kính sườn) không chứa kim loại nên không cản sóng GPS/5G, chặn tới 99.9% tia UV và mang lại sự thoải mái rõ rệt ngay khi di chuyển giữa trưa.'
      },
      {
        id: 'post-3',
        imgId: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ',
        date: '01/12/2026',
        title: 'Lắp Camera 360 TexPad Zone 4 Plus & Cảm biến áp suất lốp TX900: Combo an toàn toàn diện',
        excerpt: 'Giải pháp xóa điểm mù khi đi phố đông và kiểm soát tình trạng lốp xe liên tục trên mọi cung đường cao tốc.',
        content: 'Kết hợp Camera 360 TexPad Zone 4 Plus cùng Cảm biến áp suất lốp van trong TX900 giúp người lái quan sát toàn cảnh xung quanh xe khi lùi chuồng, qua ngõ hẹp và nhận cảnh báo tức thì nếu lốp bị dính đinh hoặc tụt áp bất thường.'
      },
      {
        id: 'post-4',
        imgId: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv',
        date: '25/11/2026',
        title: 'Bọc ghế da Nappa kết hợp LED nội thất Ambient Light V3 và Trần sao rơi 360 bóng',
        excerpt: 'Biến khoang lái phổ thông trở nên sang trọng, êm ái và giàu cảm xúc với bộ ba nâng cấp nội thất được ưa chuộng nhất.',
        content: 'Tại HC Detailing (185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng), combo bọc ghế da Nappa mềm mịn, độ trần sao rơi 360 bóng và LED nội thất Ambient Light V3 được thi công tỉ mỉ theo đúng form xe, giữ trọn thẩm mỹ sang trọng và dễ dàng vệ sinh.'
      }
    ];

    /* ================================================================
       3. RENDER CARD SẢN PHẨM CHUẨN FLATSOME (2 CỘT MOBILE, % GÓC TRÁI TRÊN)
    ================================================================ */
    function calcDiscount(oldPrice, price) {
      if (!oldPrice || oldPrice <= price) return 0;
      return Math.round(((oldPrice - price) / oldPrice) * 100);
    }

    function createProductCardHTML(p) {
      const pct = calcDiscount(p.oldPrice, p.price);
      return `
        <article class="flatsome-product-card">
          <div class="relative aspect-square bg-white overflow-hidden cursor-pointer border-b border-gray-100" onclick="openProductModal('${p.id}')">
            ${pct > 0 ? `<span class="flatsome-sale-badge">-${pct}%</span>` : ''}
            <img
              src="${gdUrl(p.imgId)}"
              onerror="handleImgError(this, '${p.imgId}', '${p.name.replace(/'/g, '')}')"
              alt="${p.name}"
              loading="lazy"
              class="w-full h-full object-contain p-2 sm:p-3 transition-transform duration-300 hover:scale-105"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between gap-2">
            <div>
              <p class="text-[10px] text-gray-400 uppercase tracking-wide mb-1">${p.sub}</p>
              <h3 class="flatsome-product-title cursor-pointer" onclick="openProductModal('${p.id}')">
                ${p.name}
              </h3>
            </div>
            <div class="space-y-2 pt-1">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                ${p.oldPrice > p.price ? `<span class="text-[11px] text-gray-400 line-through">${formatVND(p.oldPrice)}</span>` : ''}
                <span class="text-[13px] sm:text-sm font-bold text-brand">${formatVND(p.price)}</span>
              </div>
              <button type="button" onclick="addToCart('${p.id}')"
                class="w-full py-1.5 sm:py-2 px-2 rounded-lg border border-brand text-brand hover:bg-brand hover:text-white text-[11px] font-semibold uppercase transition-colors">
                Thêm vào giỏ
              </button>
            </div>
          </div>
        </article>
      `;
    }

    function renderGroupProducts(groupKey, subFilter = 'all') {
      const container = document.getElementById(`grid-${groupKey}`);
      if (!container) return;
      const list = PRODUCTS.filter(p => p.group === groupKey && (subFilter === 'all' || p.sub === subFilter));
      container.innerHTML = list.map(createProductCardHTML).join('');
    }

    /* Lọc theo danh mục con trong từng section */
    function filterCategory(groupKey, subFilter, btnEl) {
      const bar = document.querySelector(`[data-filter-bar="${groupKey}"]`);
      if (bar) {
        bar.querySelectorAll('.filter-tab').forEach(btn => {
          btn.classList.remove('bg-brand', 'text-white', 'active');
          btn.classList.add('bg-gray-100', 'text-gray-700');
        });
        if (btnEl) {
          btnEl.classList.remove('bg-gray-100', 'text-gray-700');
          btnEl.classList.add('bg-brand', 'text-white', 'active');
        }
      }
      renderGroupProducts(groupKey, subFilter);
    }

    /* Khi bấm từ thanh menu dropdown sẽ tự kích hoạt đúng tab lọc */
    function jumpToFilter(groupKey, subFilter) {
      const bar = document.querySelector(`[data-filter-bar="${groupKey}"]`);
      if (bar) {
        const tabs = Array.from(bar.querySelectorAll('.filter-tab'));
        const matched = tabs.find(t => {
          const onClickAttr = t.getAttribute('onclick') || '';
          return onClickAttr.includes(`'${subFilter}'`);
        }) || tabs[0];
        filterCategory(groupKey, subFilter, matched);
      } else {
        renderGroupProducts(groupKey, subFilter);
      }
    }

    /* ================================================================
       4. RENDER THƯ VIỆN 10 ẢNH THỰC TẾ & BÀI VIẾT TIN TỨC
    ================================================================ */
    function renderGallery() {
      const grid = document.getElementById('realGalleryGrid');
      if (!grid) return;
      grid.innerHTML = REAL_GALLERY.map(item => `
        <div class="group relative rounded-xl overflow-hidden border border-gray-200 aspect-[4/3] bg-gray-100 cursor-pointer"
          onclick="openLightbox('${item.id}', '${item.title.replace(/'/g, '')}')">
          <img
            src="${gdUrl(item.id)}"
            onerror="handleImgError(this, '${item.id}', 'HC Detailing')"
            alt="${item.title}"
            loading="lazy"
            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
          />
        </div>
      `).join('');
    }

    function renderNews() {
      const grid = document.getElementById('newsGrid');
      if (!grid) return;
      grid.innerHTML = NEWS_POSTS.map(post => `
        <article class="bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col">
          <div class="aspect-[16/10] bg-gray-100 overflow-hidden cursor-pointer" onclick="openNewsModal('${post.id}')">
            <img
              src="${gdUrl(post.imgId)}"
              onerror="handleImgError(this, '${post.imgId}', 'Tin tuc HC')"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-3.5 sm:p-4 flex-1 flex flex-col justify-between gap-2">
            <div>
              <p class="text-[11px] text-gray-400 mb-1">${post.date}</p>
              <h3 class="text-xs sm:text-sm font-bold text-gray-900 hover:text-brand leading-snug cursor-pointer" onclick="openNewsModal('${post.id}')">
                ${post.title}
              </h3>
              <p class="text-xs text-gray-600 mt-1.5 leading-relaxed">${post.excerpt}</p>
            </div>
            <button type="button" onclick="openNewsModal('${post.id}')" class="self-start text-xs font-bold text-brand hover:underline pt-1">
              Đọc chi tiết &rarr;
            </button>
          </div>
        </article>
      `).join('');
    }

    /* ================================================================
       5. SLIDER 2 BANNER TỰ TRƯỢT MỖI 3 GIÂY
    ================================================================ */
    let currentSlide = 0;
    let slideTimer = null;
    const slides = document.querySelectorAll('.hero-slide');
    const dots = document.querySelectorAll('.banner-dot');

    function updateSlider() {
      slides.forEach((s, idx) => s.classList.toggle('active', idx === currentSlide));
      dots.forEach((d, idx) => {
        if (idx === currentSlide) {
          d.classList.remove('w-2.5', 'bg-white/60');
          d.classList.add('w-6', 'bg-brand');
        } else {
          d.classList.remove('w-6', 'bg-brand');
          d.classList.add('w-2.5', 'bg-white/60');
        }
      });
    }

    function goToSlide(index) {
      currentSlide = (index + slides.length) % slides.length;
      updateSlider();
      resetSlideTimer();
    }

    function resetSlideTimer() {
      if (slideTimer) clearInterval(slideTimer);
      slideTimer = setInterval(() => {
        currentSlide = (currentSlide + 1) % slides.length;
        updateSlider();
      }, 3000); /* Tự trượt đúng 3 giây */
    }

    document.getElementById('bannerPrev').addEventListener('click', () => goToSlide(currentSlide - 1));
    document.getElementById('bannerNext').addEventListener('click', () => goToSlide(currentSlide + 1));

    const heroSliderEl = document.getElementById('heroSlider');
    heroSliderEl.addEventListener('mouseenter', () => clearInterval(slideTimer));
    heroSliderEl.addEventListener('mouseleave', resetSlideTimer);

    /* Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner */
    let touchStartX = 0;
    heroSliderEl.addEventListener('touchstart', (e) => {
      touchStartX = e.changedTouches[0].screenX;
      clearInterval(slideTimer);
    }, { passive: true });
    heroSliderEl.addEventListener('touchend', (e) => {
      const diff = e.changedTouches[0].screenX - touchStartX;
      if (Math.abs(diff) > 40) {
        goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
      } else {
        resetSlideTimer();
      }
    }, { passive: true });

    /* ================================================================
       6. TÌM KIẾM SẢN PHẨM TRỰC TIẾP TRÊN HEADER
    ================================================================ */
    const searchInput = document.getElementById('searchInput');
    const searchDropdown = document.getElementById('searchDropdown');

    function performLiveSearch(query) {
      const q = query.trim().toLowerCase();
      if (!q) {
        searchDropdown.classList.add('hidden');
        searchDropdown.innerHTML = '';
        return;
      }
      const matches = PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(q) || p.sub.toLowerCase().includes(q)
      );
      if (matches.length === 0) {
        searchDropdown.innerHTML = `<div class="p-4 text-xs text-gray-500 text-center">Không tìm thấy sản phẩm phù hợp với "${query}".</div>`;
      } else {
        searchDropdown.innerHTML = matches.map(p => `
          <button type="button" onclick="openProductModal('${p.id}'); searchDropdown.classList.add('hidden');"
            class="w-full flex items-center gap-3 p-2.5 hover:bg-gray-50 border-b border-gray-100 text-left transition-colors">
            <img src="${gdUrl(p.imgId)}" onerror="handleImgError(this, '${p.imgId}', 'SP')" alt="${p.name}" class="w-11 h-11 object-contain rounded border border-gray-100 shrink-0" />
            <div class="min-w-0 flex-1">
              <p class="text-xs font-semibold text-gray-800 leading-snug">${p.name}</p>
              <p class="text-xs font-bold text-brand mt-0.5">${formatVND(p.price)}</p>
            </div>
          </button>
        `).join('');
      }
      searchDropdown.classList.remove('hidden');
    }

    searchInput.addEventListener('input', (e) => performLiveSearch(e.target.value));
    document.getElementById('headerSearchForm').addEventListener('submit', (e) => {
      e.preventDefault();
      performLiveSearch(searchInput.value);
    });
    document.addEventListener('click', (e) => {
      if (!e.target.closest('#headerSearchForm') && !e.target.closest('#searchDropdown')) {
        searchDropdown.classList.add('hidden');
      }
    });

    /* ================================================================
       7. GIỎ HÀNG & MODAL CHI TIẾT SẢN PHẨM / BÀI VIẾT / LIGHTBOX
    ================================================================ */
    let cart = [];

    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => box.classList.add('hidden'), 3200);
    }

    function addToCart(productId) {
      const prod = PRODUCTS.find(p => p.id === productId);
      if (!prod) return;
      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...prod, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${prod.name}" vào giỏ hàng!`);
    }

    function updateCartQty(productId, delta) {
      const item = cart.find(c => c.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(c => c.id !== productId);
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cartCountBadge');
      const container = document.getElementById('cartItemsContainer');
      const totalEl = document.getElementById('cartTotalPrice');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalPrice);

      if (cart.length === 0) {
        container.innerHTML = `<p class="text-xs text-gray-500 text-center py-10">Chưa có sản phẩm nào trong giỏ hàng.</p>`;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex items-start gap-3 p-2.5 border border-gray-200 rounded-xl bg-white">
          <img src="${gdUrl(item.imgId)}" onerror="handleImgError(this, '${item.imgId}', 'SP')" alt="${item.name}" class="w-14 h-14 object-contain rounded border border-gray-100 shrink-0" />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-gray-800 leading-snug">${item.name}</p>
            <p class="text-xs font-bold text-brand mt-1">${formatVND(item.price)}</p>
            <div class="flex items-center gap-2 mt-2">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
              <span class="text-xs font-bold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function checkoutCart() {
      if (cart.length === 0) {
        showToast('Giỏ hàng đang trống. Vui lòng chọn sản phẩm trước!');
        return;
      }
      const names = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
      closeCartDrawer();
      const noteEl = document.getElementById('qNote');
      if (noteEl) {
        noteEl.value = `Tôi muốn đặt mua & lắp đặt: ${names}.`;
      }
      document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã chuyển danh sách sản phẩm xuống Form báo giá. Vui lòng điền SĐT để xác nhận!');
    }

    function openProductModal(productId) {
      const p = PRODUCTS.find(x => x.id === productId);
      if (!p) return;
      const pct = calcDiscount(p.oldPrice, p.price);
      const body = document.getElementById('productModalBody');
      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative aspect-square rounded-xl border border-gray-200 bg-white overflow-hidden">
            ${pct > 0 ? `<span class="flatsome-sale-badge">-${pct}%</span>` : ''}
            <img src="${gdUrl(p.imgId)}" onerror="handleImgError(this, '${p.imgId}', '${p.name.replace(/'/g, '')}')" alt="${p.name}" class="w-full h-full object-contain p-3" />
          </div>
          <div class="space-y-3">
            <p class="text-[11px] font-bold uppercase text-gray-400">${p.sub}</p>
            <h3 class="text-base sm:text-lg font-extrabold text-gray-900 leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2.5">
              ${p.oldPrice > p.price ? `<span class="text-xs text-gray-400 line-through">${formatVND(p.oldPrice)}</span>` : ''}
              <span class="text-lg font-extrabold text-brand">${formatVND(p.price)}</span>
            </div>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
            <div class="bg-gray-50 rounded-xl p-3 border border-gray-200 text-xs text-gray-700 space-y-1">
              <p>✓ Lắp đặt hoàn thiện tại 185 Huỳnh Tấn Phát, Hải Châu, Đà Nẵng</p>
              <p>✓ Sản phẩm chính hãng, bảo hành điện tử dài hạn</p>
            </div>
            <div class="flex flex-col sm:flex-row gap-2 pt-1">
              <button type="button" onclick="addToCart('${p.id}'); closeProductModal();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs font-bold uppercase transition-colors">
                Thêm vào giỏ hàng
              </button>
              <a href="https://zalo.me/0355236301" target="_blank" rel="noopener" class="flex-1 py-2.5 px-4 rounded-lg bg-[#0068FF] hover:bg-[#0055D4] text-white text-xs font-bold uppercase text-center transition-colors">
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

    function openNewsModal(postId) {
      const post = NEWS_POSTS.find(n => n.id === postId);
      if (!post) return;
      document.getElementById('newsModalBody').innerHTML = `
        <div class="space-y-3">
          <img src="${gdUrl(post.imgId)}" onerror="handleImgError(this, '${post.imgId}', 'HC Detailing')" alt="${post.title}" class="w-full max-h-72 object-cover rounded-xl" />
          <p class="text-xs text-gray-400">Đăng ngày ${post.date} • HC Detailing Đà Nẵng</p>
          <h3 class="text-base sm:text-xl font-extrabold text-gray-900 leading-snug">${post.title}</h3>
          <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${post.content}</p>
          <div class="pt-3 border-t border-gray-200 flex items-center justify-between gap-2 flex-wrap">
            <span class="text-xs font-semibold text-gray-600">Hotline tư vấn: 0355.236.301</span>
            <a href="#bao-gia" onclick="closeNewsModal()" class="px-4 py-2 rounded-lg bg-brand text-white text-xs font-bold uppercase">Nhận báo giá ngay</a>
          </div>
        </div>
      `;
      const modal = document.getElementById('newsModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeNewsModal() {
      const modal = document.getElementById('newsModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openLightbox(imgId, caption) {
      const img = document.getElementById('lightboxImg');
      img.dataset.errStep = '0';
      img.src = gdUrl(imgId);
      img.onerror = () => handleImgError(img, imgId, 'HC Detailing');
      document.getElementById('lightboxCaption').textContent = caption;
      const modal = document.getElementById('lightboxModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLightbox() {
      const modal = document.getElementById('lightboxModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* ================================================================
       8. ĐIỀU KHIỂN MENU MOBILE, GIỎ HÀNG & FORM BÁO GIÁ
    ================================================================ */
    const mobileDrawer = document.getElementById('mobileDrawer');
    const mobileBackdrop = document.getElementById('mobileDrawerBackdrop');

    function openMobileDrawer() {
      mobileDrawer.classList.remove('-translate-x-full');
      mobileBackdrop.classList.remove('hidden');
    }
    function closeMobileDrawer() {
      mobileDrawer.classList.add('-translate-x-full');
      mobileBackdrop.classList.add('hidden');
    }
    function toggleMobileSub(id) {
      document.getElementById(id).classList.toggle('hidden');
    }

    document.getElementById('mobileMenuBtn').addEventListener('click', openMobileDrawer);
    document.getElementById('mobileDrawerClose').addEventListener('click', closeMobileDrawer);
    mobileBackdrop.addEventListener('click', closeMobileDrawer);

    const cartDrawer = document.getElementById('cartDrawer');
    const cartBackdrop = document.getElementById('cartBackdrop');

    function openCartDrawer() {
      cartDrawer.classList.remove('translate-x-full');
      cartBackdrop.classList.remove('hidden');
    }
    function closeCartDrawer() {
      cartDrawer.classList.add('translate-x-full');
      cartBackdrop.classList.add('hidden');
    }

    document.getElementById('cartOpenBtn').addEventListener('click', openCartDrawer);
    document.getElementById('cartCloseBtn').addEventListener('click', closeCartDrawer);
    cartBackdrop.addEventListener('click', closeCartDrawer);

    /* Xử lý gửi Form Báo Giá */
    document.getElementById('quoteForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      if (!name || !phone) {
        showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại!');
        return;
      }
      showToast(`Cảm ơn ${name}! HC Detailing đã nhận yêu cầu và sẽ gọi lại số ${phone} sớm nhất.`);
      this.reset();
    });

    /* Đóng modal khi bấm nền ngoài */
    document.getElementById('productModal').addEventListener('click', (e) => {
      if (e.target.id === 'productModal') closeProductModal();
    });
    document.getElementById('newsModal').addEventListener('click', (e) => {
      if (e.target.id === 'newsModal') closeNewsModal();
    });

    /* ================================================================
       9. KHỞI TẠO TOÀN BỘ DỮ LIỆU KHI TẢI TRANG
    ================================================================ */
    window.addEventListener('DOMContentLoaded', () => {
      renderGroupProducts('man-hinh');
      renderGroupProducts('camera');
      renderGroupProducts('noi-that');
      renderGroupProducts('do-den');
      renderGallery();
      renderNews();
      renderCart();
      updateSlider();
      resetSlideTimer();
    });
  </script>
</body>
</html>
