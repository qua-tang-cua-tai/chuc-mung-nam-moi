<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Chúc Mừng Năm Mới 2027 - Trải Nghiệm 3D</title>

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Three.js r128 cho không gian 3D WebGL -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

    <!-- Google Fonts: Sang trọng & Nghệ thuật -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&family=Dancing+Script:wght@600;700&family=Playfair+Display:ital,wght@0,600;0,700;0,800;1,600&display=swap" rel="stylesheet">

    <style>
        :root {
            --gold-light: #fff3c4;
            --gold-mid: #f7c948;
            --gold-deep: #c98a12;
            --crimson: #b91c1c;
            --midnight: #05030a;
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: radial-gradient(circle at 50% 25%, #1d0c2e 0%, #0d0618 45%, #040208 100%);
            font-family: 'Be Vietnam Pro', sans-serif;
            color: #fff7ed;
            user-select: none;
        }

        .font-luxury {
            font-family: 'Playfair Display', serif;
        }

        .font-script {
            font-family: 'Dancing Script', cursive;
        }

        /* Canvas 3D toàn màn hình */
        #bg-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            display: block;
            z-index: 0;
        }

        /* Ánh sáng cực quang nền mềm mại */
        .aurora-glow {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 1;
            background:
                radial-gradient(ellipse 65% 40% at 20% 15%, rgba(234, 179, 8, 0.12), transparent 70%),
                radial-gradient(ellipse 55% 45% at 82% 80%, rgba(225, 29, 72, 0.16), transparent 70%),
                radial-gradient(ellipse 50% 35% at 50% 50%, rgba(168, 85, 247, 0.08), transparent 75%);
        }

        /* Chữ vàng ánh kim sang trọng */
        .text-champagne {
            background: linear-gradient(180deg, #fffbe6 0%, #fde047 45%, #f59e0b 85%, #d97706 100%);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .text-glow-gold {
            filter: drop-shadow(0 0 18px rgba(251, 191, 36, 0.45));
        }

        .text-glow-script {
            text-shadow: 0 0 24px rgba(251, 113, 133, 0.65), 0 0 42px rgba(251, 191, 36, 0.4);
        }

        /* Thẻ kính pha lê cao cấp */
        .crystal-card {
            background: linear-gradient(145deg, rgba(24, 12, 38, 0.72), rgba(12, 6, 22, 0.84));
            border: 1px solid rgba(253, 224, 71, 0.28);
            box-shadow:
                0 20px 60px rgba(0, 0, 0, 0.65),
                inset 0 1px 0 rgba(255, 255, 255, 0.15),
                0 0 45px rgba(245, 158, 11, 0.12);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border-radius: 1.75rem;
        }

        /* Nút bấm hiệu ứng ánh sáng chạy qua */
        .btn-magic {
            position: relative;
            overflow: hidden;
            background: linear-gradient(135deg, #d97706 0%, #e11d48 52%, #b45309 100%);
            background-size: 200% 200%;
            box-shadow: 0 10px 28px rgba(225, 29, 72, 0.4), inset 0 1px 0 rgba(255, 255, 255, 0.35);
            transition: transform 0.22s ease, box-shadow 0.22s ease, background-position 0.4s ease;
        }

        .btn-magic::after {
            content: "";
            position: absolute;
            top: -50%;
            left: -75%;
            width: 55%;
            height: 200%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.45), transparent);
            transform: rotate(24deg);
            animation: shimmerSweep 3.2s infinite ease-in-out;
        }

        .btn-magic:hover {
            transform: translateY(-2px) scale(1.02);
            background-position: 100% 0;
            box-shadow: 0 14px 36px rgba(251, 191, 36, 0.45);
        }

        .btn-magic:active {
            transform: scale(0.98);
        }

        @keyframes shimmerSweep {
            0% { left: -75%; }
            45%, 100% { left: 135%; }
        }

        /* Các lớp giai đoạn */
        .stage-layer {
            position: fixed;
            inset: 0;
            z-index: 10;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 1.25rem;
            transition: opacity 0.85s ease, transform 0.85s ease;
        }

        .stage-hidden {
            opacity: 0;
            pointer-events: none;
            transform: scale(1.03);
            visibility: hidden;
        }

        /* Khung đếm ngược */
        .time-box {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(251, 191, 36, 0.28);
            box-shadow: inset 0 0 18px rgba(251, 191, 36, 0.08);
            border-radius: 1rem;
        }

        /* Ổ khóa phát sáng */
        .lock-halo {
            animation: pulseHalo 2.8s infinite ease-in-out;
        }

        @keyframes pulseHalo {
            0%, 100% {
                box-shadow: 0 0 22px rgba(251, 191, 36, 0.35), inset 0 0 12px rgba(251, 191, 36, 0.25);
                transform: scale(1);
            }
            50% {
                box-shadow: 0 0 42px rgba(251, 191, 36, 0.65), inset 0 0 22px rgba(251, 191, 36, 0.45);
                transform: scale(1.05);
            }
        }

        /* Nút icon tròn góc trên phải */
        .top-icon-btn {
            width: 2.65rem;
            height: 2.65rem;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #fde68a;
            background: rgba(15, 7, 28, 0.55);
            border: 1px solid rgba(253, 224, 71, 0.32);
            backdrop-filter: blur(12px);
            transition: all 0.25s ease;
            cursor: pointer;
        }

        .top-icon-btn:hover {
            background: rgba(245, 158, 11, 0.22);
            border-color: rgba(253, 224, 71, 0.75);
            transform: scale(1.08);
        }

        /* Các phân cảnh điện ảnh 3D */
        .cinema-scene {
            position: fixed;
            inset: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 1.5rem;
            opacity: 0;
            transform: translateY(22px) scale(0.97);
            transition: opacity 1.15s ease, transform 1.15s cubic-bezier(0.22, 1, 0.36, 1);
            pointer-events: none;
        }

        .cinema-scene.active {
            opacity: 1;
            transform: translateY(0) scale(1);
        }

        .cinema-scene.exit {
            opacity: 0;
            transform: translateY(-20px) scale(1.03);
        }

        /* Thẻ giải mã chữ cái tên */
        .acrostic-card {
            background: rgba(18, 9, 32, 0.62);
            border: 1px solid rgba(253, 224, 71, 0.26);
            backdrop-filter: blur(10px);
            border-radius: 1rem;
            padding: 0.75rem 1rem;
            display: flex;
            align-items: center;
            gap: 0.85rem;
            opacity: 0;
            transform: translateY(18px);
            transition: opacity 0.65s ease, transform 0.65s ease;
        }

        .acrostic-card.revealed {
            opacity: 1;
            transform: translateY(0);
        }

        /* Toast thông báo nhỏ */
        #toast-msg {
            position: fixed;
            top: 1.25rem;
            left: 50%;
            transform: translateX(-50%) translateY(-140%);
            z-index: 60;
            transition: transform 0.35s ease, opacity 0.35s ease;
            opacity: 0;
        }

        #toast-msg.show {
            transform: translateX(-50%) translateY(0);
            opacity: 1;
        }
    </style>
</head>
<body>

    <!-- Canvas 3D WebGL -->
    <canvas id="bg-canvas"></canvas>
    <div class="aurora-glow"></div>

    <!-- Thông báo nổi (thay cho alert) -->
    <div id="toast-msg" class="px-5 py-2.5 rounded-full bg-amber-950/90 border border-amber-300/45 text-amber-100 text-xs sm:text-sm shadow-2xl backdrop-blur-md pointer-events-none">
        Đã tải nhạc thành công!
    </div>

    <!-- =====================================================================
         GIAI ĐOẠN 1: KHÓA THỜI GIAN ĐẾN 00:00:00 NGÀY 01/01/2027
         ===================================================================== -->
    <section id="stage-lock" class="stage-layer">
        <div class="crystal-card p-7 sm:p-10 max-w-lg w-full text-center space-y-6">
            <!-- Biểu tượng ổ khóa vàng phát sáng -->
            <div class="mx-auto w-20 h-20 rounded-full bg-amber-500/15 border border-amber-300/50 flex items-center justify-center lock-halo">
                <svg class="w-9 h-9 text-amber-300" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M16.5 10.5V6.75a4.5 4.5 0 10-9 0v3.75m-.75 11.25h10.5a2.25 2.25 0 002.25-2.25v-6.75a2.25 2.25 0 00-2.25-2.25H6.75a2.25 2.25 0 00-2.25 2.25v6.75a2.25 2.25 0 002.25 2.25z" />
                </svg>
            </div>

            <div class="space-y-2">
                <p class="text-amber-300/85 uppercase tracking-[0.3em] text-[11px] sm:text-xs font-semibold">
                    ✦ Món Quà Bí Mật Năm Mới ✦
                </p>
                <h1 class="font-luxury text-2xl sm:text-4xl font-bold text-champagne text-glow-gold leading-snug">
                    Chưa Đến Giờ Mở Khóa
                </h1>
                <p class="text-rose-100/80 text-sm sm:text-base leading-relaxed">
                    Cánh cổng phép màu 3D sẽ tự động mở ra đúng khoảnh khắc <strong class="text-amber-200">00:00 — 01/01/2027</strong>.
                </p>
            </div>

            <!-- Đồng hồ đếm ngược -->
            <div class="grid grid-cols-4 gap-2.5 sm:gap-3 pt-1">
                <div class="time-box py-3 px-2">
                    <div id="cd-days" class="font-luxury text-2xl sm:text-3xl font-bold text-champagne">00</div>
                    <div class="text-[10px] sm:text-xs uppercase tracking-wider text-amber-200/70 mt-1">Ngày</div>
                </div>
                <div class="time-box py-3 px-2">
                    <div id="cd-hours" class="font-luxury text-2xl sm:text-3xl font-bold text-champagne">00</div>
                    <div class="text-[10px] sm:text-xs uppercase tracking-wider text-amber-200/70 mt-1">Giờ</div>
                </div>
                <div class="time-box py-3 px-2">
                    <div id="cd-minutes" class="font-luxury text-2xl sm:text-3xl font-bold text-champagne">00</div>
                    <div class="text-[10px] sm:text-xs uppercase tracking-wider text-amber-200/70 mt-1">Phút</div>
                </div>
                <div class="time-box py-3 px-2">
                    <div id="cd-seconds" class="font-luxury text-2xl sm:text-3xl font-bold text-champagne">00</div>
                    <div class="text-[10px] sm:text-xs uppercase tracking-wider text-amber-200/70 mt-1">Giây</div>
                </div>
            </div>

            <p class="text-xs text-amber-200/65 italic">
                Giữ nguyên trang này để đón khoảnh khắc bùng nổ ánh sáng lúc 00:00:00
            </p>
        </div>

        <!-- Nút nhỏ tinh tế góc dưới phải cho chủ web test trước 00:00 -->
        <button id="btn-preview-now" class="fixed bottom-4 right-4 z-30 text-xs text-amber-200/70 hover:text-amber-200 bg-black/45 hover:bg-black/70 border border-amber-300/25 hover:border-amber-300/60 px-4 py-2 rounded-full backdrop-blur-md transition cursor-pointer">
            Xem thử trước 00:00 ✨
        </button>
    </section>

    <!-- =====================================================================
         GIAI ĐOẠN 2: MÀN HÌNH NHẬP TÊN BẮT MẮT
         ===================================================================== -->
    <section id="stage-input" class="stage-layer stage-hidden">
        <div class="crystal-card p-7 sm:p-10 max-w-md w-full text-center space-y-6">
            <div class="space-y-2">
                <span class="inline-block px-3.5 py-1 rounded-full bg-amber-400/15 border border-amber-300/35 text-amber-200 text-[11px] uppercase tracking-[0.28em] font-semibold">
                    ✦ Chào Xuân 2027 ✦
                </span>
                <h1 class="font-luxury text-3xl sm:text-4xl font-bold text-champagne text-glow-gold leading-tight pt-1">
                    Quà Năm Mới Dành Cho Bạn
                </h1>
                <p class="text-rose-100/80 text-sm sm:text-base">
                    Hãy nhập tên của bạn để mở khóa thước phim 3D cùng những lời chúc đặc biệt nhất.
                </p>
            </div>

            <form id="name-form" class="space-y-4" novalidate>
                <div class="text-left space-y-1.5">
                    <label for="user-name-input" class="block text-xs uppercase tracking-[0.22em] text-amber-200/85 pl-1">
                        Nhập tên của bạn
                    </label>
                    <input
                        id="user-name-input"
                        type="text"
                        maxlength="32"
                        autocomplete="off"
                        placeholder="Ví dụ: Minh Anh, Hoàng Nam..."
                        class="w-full px-5 py-3.5 rounded-2xl bg-black/45 border border-amber-300/35 focus:border-amber-300 focus:ring-2 focus:ring-amber-300/30 text-amber-50 placeholder-amber-100/35 text-base outline-none transition"
                    >
                    <p id="input-error" class="text-xs text-rose-300 pl-1 hidden">
                        Vui lòng nhập tên của bạn trước khi gửi nhé ✨
                    </p>
                </div>

                <button type="submit" class="btn-magic w-full py-3.5 px-6 rounded-2xl text-white font-semibold text-base tracking-wide cursor-pointer flex items-center justify-center gap-2">
                    <span>Gửi</span>
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3" />
                    </svg>
                </button>
            </form>
        </div>
    </section>

    <!-- =====================================================================
         GIAI ĐOẠN 3: TRÌNH CHIẾU VIDEO 3D ĐIỆN ẢNH 60 GIÂY (KHÔNG CÓ THANH TIẾN ĐỘ)
         ===================================================================== -->
    <section id="stage-video" class="stage-layer stage-hidden pointer-events-none">

        <!-- Input ẩn để người dùng có thể tự chọn file MP3 Tết Đong Đầy Remix từ máy -->
        <input type="file" id="music-file-input" accept="audio/*" class="hidden">

        <!-- 3 nút icon tròn nhỏ tinh tế ở góc trên bên phải -->
        <div class="fixed top-4 right-4 z-40 flex items-center gap-2.5 pointer-events-auto">
            <button id="btn-toggle-sound" class="top-icon-btn" title="Bật / Tắt âm thanh" aria-label="Âm thanh">
                <!-- Icon loa bật -->
                <svg id="icon-sound-on" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M19.114 5.636a9 9 0 010 12.728M16.463 8.288a5.25 5.25 0 010 7.424M6.75 8.25l4.72-4.72a.75.75 0 011.28.53v15.88a.75.75 0 01-1.28.53l-4.72-4.72H4.51c-.88 0-1.704-.507-1.938-1.354A9.01 9.01 0 012.25 12c0-.83.112-1.633.322-2.396C2.806 8.756 3.63 8.25 4.51 8.25H6.75z" />
                </svg>
                <!-- Icon loa tắt -->
                <svg id="icon-sound-off" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M17.25 9.75L19.5 12m0 0l2.25 2.25M19.5 12l2.25-2.25M19.5 12l-2.25 2.25m-10.5-6l4.72-4.72a.75.75 0 011.28.53v15.88a.75.75 0 01-1.28.53l-4.72-4.72H4.51c-.88 0-1.704-.507-1.938-1.354A9.01 9.01 0 012.25 12c0-.83.112-1.633.322-2.396C2.806 8.756 3.63 8.25 4.51 8.25H6.75z" />
                </svg>
            </button>

            <button id="btn-upload-music" class="top-icon-btn" title="Tải file MP3 Tết Đong Đầy Remix từ máy" aria-label="Tải nhạc MP3">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 9l10.5-3m0 6.553v3.75a2.25 2.25 0 01-1.632 2.163l-1.32.377a1.803 1.803 0 11-.99-3.467l2.31-.66a2.25 2.25 0 001.632-2.163zm0 0V2.25L9 5.25v10.303m0 0v3.75a2.25 2.25 0 01-1.632 2.163l-1.32.377a1.803 1.803 0 01-.99-3.467l2.31-.66A2.25 2.25 0 009 15.553z" />
                </svg>
            </button>

            <button id="btn-back-input" class="top-icon-btn" title="Nhập tên khác" aria-label="Nhập tên khác">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 15L3 9m0 0l6-6M3 9h12a6 6 0 010 12h-3" />
                </svg>
            </button>
        </div>

        <!-- CẢNH 1 (0s - 10s): Khởi hành bay xuyên ngân hà cùng những dòng chữ 3D bay bổng -->
        <div id="scene-1" class="cinema-scene">
            <p class="text-amber-200/85 uppercase tracking-[0.4em] text-xs sm:text-sm mb-3 font-medium">
                Khoảnh Khắc Giao Thời 2027
            </p>
            <h2 class="font-luxury text-3xl sm:text-5xl md:text-6xl font-bold text-champagne text-glow-gold leading-snug max-w-3xl">
                Tết Đong Đầy — Xuân Rực Rỡ
            </h2>
            <p class="font-script text-3xl sm:text-5xl text-rose-200 text-glow-script mt-3">
                Dành riêng cho <span class="display-name"></span>
            </p>
        </div>

        <!-- CẢNH 2 (10s - 22s): Hạt 3D hội tụ thành "2027" + Chữ vàng ánh kim -->
        <div id="scene-2" class="cinema-scene justify-between py-14 sm:py-16">
            <div class="space-y-2 mt-4">
                <p class="text-amber-200/90 uppercase tracking-[0.42em] text-xs sm:text-sm font-semibold">
                    ✦ Khai Xuân Đại Cát ✦
                </p>
                <h2 class="font-luxury text-3xl sm:text-5xl md:text-6xl font-extrabold text-champagne text-glow-gold tracking-wide">
                    CHÚC MỪNG NĂM MỚI 2027
                </h2>
            </div>

            <!-- Khoảng trống ở giữa để chiêm ngưỡng khối hạt 3D "2027" xoay rực rỡ -->
            <div class="mb-4">
                <p class="text-rose-100/80 text-xs sm:text-sm uppercase tracking-[0.3em] mb-1">Gửi trọn yêu thương đến</p>
                <div class="font-script text-4xl sm:text-6xl md:text-7xl text-amber-200 text-glow-script display-name"></div>
            </div>
        </div>

        <!-- CẢNH 3 (22s - 36s): Giải mã từng chữ cái trong tên & Lời chúc thơ mộng -->
        <div id="scene-3" class="cinema-scene px-4">
            <div class="max-w-3xl w-full space-y-5">
                <div class="space-y-1">
                    <p class="text-amber-300/85 uppercase tracking-[0.32em] text-[11px] sm:text-xs font-semibold">
                        ✦ Thông Điệp May Mắn Từ Tên Bạn ✦
                    </p>
                    <h3 class="font-luxury text-2xl sm:text-4xl font-bold text-champagne text-glow-gold">
                        Năm 2027 Của <span class="font-script text-3xl sm:text-5xl text-rose-200 ml-1 display-name"></span>
                    </h3>
                </div>

                <!-- Lưới thẻ giải mã chữ cái xuất hiện lần lượt -->
                <div id="acrostic-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-left max-w-2xl mx-auto">
                    <!-- Tạo động bằng JS -->
                </div>

                <!-- Câu chúc thơ mộng thay đổi mượt mà -->
                <p id="poetic-wish-line" class="text-rose-50/95 text-sm sm:text-lg italic font-light max-w-2xl mx-auto pt-2 text-glow-gold transition-opacity duration-700"></p>
            </div>
        </div>

        <!-- CẢNH 4 (36s - 48s): Trái Tim 3D rực sáng giữa cơn mưa cánh hoa đào/mai & chữ bay -->
        <div id="scene-4" class="cinema-scene justify-between py-14 sm:py-16 px-4">
            <div class="space-y-2 mt-4">
                <p class="text-rose-200/90 uppercase tracking-[0.38em] text-xs sm:text-sm font-semibold">
                    ✦ Tết Đong Đầy Yêu Thương ✦
                </p>
                <h2 class="font-luxury text-3xl sm:text-5xl font-bold text-champagne text-glow-gold">
                    Gửi Ngàn Lời Chúc Bình An
                </h2>
            </div>

            <div class="max-w-2xl mx-auto mb-6">
                <p class="text-rose-50/95 text-base sm:text-xl leading-relaxed font-light text-glow-gold">
                    Mong năm 2027 sẽ mang đến cho <span class="font-script text-3xl sm:text-4xl text-amber-200 mx-1 display-name"></span> thật nhiều niềm vui, sức khỏe dồi dào, tình yêu trọn vẹn và nụ cười luôn rạng rỡ trên môi!
                </p>
            </div>
        </div>

        <!-- CẢNH 5 (48s - 60s+): Đại tiệc Pháo Hoa 3D + Tương tác chạm bắn pháo hoa -->
        <div id="scene-5" class="cinema-scene justify-end pb-8 sm:pb-12 px-4">
            <div class="crystal-card p-6 sm:p-8 max-w-lg w-full text-center space-y-4 pointer-events-auto">
                <div class="space-y-1.5">
                    <p class="text-amber-300/90 uppercase tracking-[0.32em] text-[10px] sm:text-xs font-semibold">
                        ✦ Happy New Year 2027 ✦
                    </p>
                    <h2 class="font-script text-4xl sm:text-5xl text-champagne text-glow-script display-name"></h2>
                    <p id="final-wish-summary" class="text-rose-100/90 text-sm sm:text-base leading-relaxed pt-1"></p>
                </div>

                <p class="text-xs text-amber-200/80 animate-pulse">
                    Chạm bất kỳ đâu trên bầu trời để tự tay bắn pháo hoa 2027 ✨
                </p>

                <div class="flex items-center justify-center gap-3 pt-1">
                    <button id="btn-replay-cinema" class="btn-magic px-5 py-2.5 rounded-xl text-white text-xs sm:text-sm font-semibold cursor-pointer">
                        Xem lại từ đầu
                    </button>
                    <button id="btn-other-name" class="px-5 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-amber-200 border border-amber-300/35 text-xs sm:text-sm font-medium transition cursor-pointer">
                        Gửi cho người khác
                    </button>
                </div>
            </div>
        </div>
    </section>

    <script>
        /* =========================================================================
           1. CẤU HÌNH THỜI GIAN MỞ KHÓA & ĐƯỜNG DẪN NHẠC MP3 TÙY CHỌN
           ========================================================================= */
        // Đặt file nhạc bạn vừa gửi cùng thư mục với index.html và đổi tên thành "tet-dong-day-remix.mp3"
        // (hoặc dán link trực tiếp file MP3 trên host vào đây) để web tự động phát đúng bài này:
        const CUSTOM_MUSIC_URL = "tet-dong-day-remix.mp3";

        // Khóa đến đúng 00:00:00 ngày 01/01/2027
        const TARGET_UNLOCK_TIME = new Date(2027, 0, 1, 0, 0, 0).getTime();

        // Trạng thái ứng dụng
        let currentStage = "lock"; // "lock" | "input" | "video"
        let userName = "";
        let soundEnabled = true;
        let isVideoPlaying = false;
        let videoElapsed = 0;
        let activeSceneKey = null;
        let lastFrameTime = performance.now();

        // Tham chiếu DOM
        const stageLock = document.getElementById("stage-lock");
        const stageInput = document.getElementById("stage-input");
        const stageVideo = document.getElementById("stage-video");
        const toastEl = document.getElementById("toast-msg");

        function showToast(text) {
            toastEl.textContent = text;
            toastEl.classList.add("show");
            clearTimeout(showToast._timer);
            showToast._timer = setTimeout(() => {
                toastEl.classList.remove("show");
            }, 2800);
        }

        function switchStage(nextStage) {
            currentStage = nextStage;
            stageLock.classList.toggle("stage-hidden", nextStage !== "lock");
            stageInput.classList.toggle("stage-hidden", nextStage !== "input");
            stageVideo.classList.toggle("stage-hidden", nextStage !== "video");

            if (nextStage === "input") {
                stopMusic();
                setMorphTarget("scatter");
                setTimeout(() => {
                    const inp = document.getElementById("user-name-input");
                    if (inp) inp.focus();
                }, 400);
            }
        }

        /* =========================================================================
           2. ĐẾM NGƯỢC MỞ KHÓA LÚC 00:00:00 NGÀY 01/01/2027
           ========================================================================= */
        const cdDays = document.getElementById("cd-days");
        const cdHours = document.getElementById("cd-hours");
        const cdMinutes = document.getElementById("cd-minutes");
        const cdSeconds = document.getElementById("cd-seconds");

        function pad2(n) {
            return String(Math.max(0, n)).padStart(2, "0");
        }

        function updateLockCountdown() {
            if (currentStage !== "lock") return;
            const now = Date.now();
            const diff = TARGET_UNLOCK_TIME - now;

            if (diff <= 0) {
                switchStage("input");
                return;
            }

            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
            const minutes = Math.floor((diff / (1000 * 60)) % 60);
            const seconds = Math.floor((diff / 1000) % 60);

            cdDays.textContent = pad2(days);
            cdHours.textContent = pad2(hours);
            cdMinutes.textContent = pad2(minutes);
            cdSeconds.textContent = pad2(seconds);
        }

        // Kiểm tra tham số ?preview=1 hoặc đã qua 00:00
        function checkInitialUnlock() {
            const params = new URLSearchParams(window.location.search);
            if (params.get("preview") === "1" || Date.now() >= TARGET_UNLOCK_TIME) {
                switchStage("input");
            } else {
                updateLockCountdown();
                setInterval(updateLockCountdown, 1000);
            }
        }

        document.getElementById("btn-preview-now").addEventListener("click", () => {
            switchStage("input");
        });

        /* =========================================================================
           3. WEB AUDIO API: NHẠC NỀN "TẾT ĐONG ĐẦY REMIX" 128 BPM + HỖ TRỢ FILE MP3
           ========================================================================= */
        let audioCtx = null;
        let remixTimer = null;
        let remixStep = 0;
        let customAudioEl = null;
        let usingCustomAudio = false;

        // Giai điệu Tết Đong Đầy Remix tươi vui, ngũ cung rộn ràng (128 BPM - 16th notes)
        const tetLeadMelody = [
            659.25, 0, 783.99, 880.00,  1046.50, 0, 880.00, 783.99,
            659.25, 783.99, 587.33, 0,  523.25, 0, 587.33, 659.25,
            783.99, 0, 880.00, 1046.50, 1174.66, 0, 1046.50, 880.00,
            783.99, 0, 659.25, 783.99,  1046.50, 0, 0, 0,
            880.00, 0, 1046.50, 880.00, 783.99, 0, 659.25, 587.33,
            523.25, 659.25, 783.99, 0,  880.00, 0, 783.99, 659.25,
            587.33, 0, 659.25, 783.99,  880.00, 0, 783.99, 587.33,
            523.25, 0, 523.25, 659.25,  783.99, 0, 0, 0
        ];

        // Bassline EDM nảy (off-beat bounce) theo vòng hợp âm C - G - Am - F
        const tetBassNotes = [
            130.81, 130.81, 196.00, 196.00,
            220.00, 220.00, 174.61, 174.61
        ];

        function ensureAudio() {
            try {
                if (!audioCtx) {
                    const AC = window.AudioContext || window.webkitAudioContext;
                    if (AC) audioCtx = new AC();
                }
                if (audioCtx && audioCtx.state === "suspended") {
                    audioCtx.resume();
                }
            } catch (e) {}
        }

        function playKick(now) {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = "sine";
            osc.frequency.setValueAtTime(145, now);
            osc.frequency.exponentialRampToValueAtTime(42, now + 0.11);

            gain.gain.setValueAtTime(0.32, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.18);

            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.19);
        }

        function playClap(now) {
            const len = Math.floor(audioCtx.sampleRate * 0.09);
            const buf = audioCtx.createBuffer(1, len, audioCtx.sampleRate);
            const data = buf.getChannelData(0);
            for (let i = 0; i < len; i++) {
                data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (audioCtx.sampleRate * 0.025));
            }
            const src = audioCtx.createBufferSource();
            src.buffer = buf;

            const filter = audioCtx.createBiquadFilter();
            filter.type = "bandpass";
            filter.frequency.value = 1400;

            const gain = audioCtx.createGain();
            gain.gain.setValueAtTime(0.14, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.09);

            src.connect(filter);
            filter.connect(gain);
            gain.connect(audioCtx.destination);
            src.start(now);
        }

        function playHiHat(now, accent = false) {
            const len = Math.floor(audioCtx.sampleRate * 0.04);
            const buf = audioCtx.createBuffer(1, len, audioCtx.sampleRate);
            const data = buf.getChannelData(0);
            for (let i = 0; i < len; i++) {
                data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (audioCtx.sampleRate * 0.01));
            }
            const src = audioCtx.createBufferSource();
            src.buffer = buf;

            const filter = audioCtx.createBiquadFilter();
            filter.type = "highpass";
            filter.frequency.value = 7000;

            const gain = audioCtx.createGain();
            gain.gain.setValueAtTime(accent ? 0.07 : 0.035, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.04);

            src.connect(filter);
            filter.connect(gain);
            gain.connect(audioCtx.destination);
            src.start(now);
        }

        function playBounceBass(now, freq) {
            const osc = audioCtx.createOscillator();
            const filter = audioCtx.createBiquadFilter();
            const gain = audioCtx.createGain();

            osc.type = "sawtooth";
            osc.frequency.setValueAtTime(freq, now);

            filter.type = "lowpass";
            filter.frequency.setValueAtTime(520, now);
            filter.frequency.exponentialRampToValueAtTime(160, now + 0.14);

            gain.gain.setValueAtTime(0.14, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);

            osc.connect(filter);
            filter.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now);
            osc.stop(now + 0.16);
        }

        function playTetLead(now, freq) {
            const osc = audioCtx.createOscillator();
            const bell = audioCtx.createOscillator();
            const gain = audioCtx.createGain();

            osc.type = "triangle";
            osc.frequency.setValueAtTime(freq, now);

            bell.type = "sine";
            bell.frequency.setValueAtTime(freq * 2, now);

            gain.gain.setValueAtTime(0.001, now);
            gain.gain.linearRampToValueAtTime(0.11, now + 0.015);
            gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);

            const bellGain = audioCtx.createGain();
            bellGain.gain.setValueAtTime(0.035, now);
            bellGain.gain.exponentialRampToValueAtTime(0.001, now + 0.16);

            osc.connect(gain);
            bell.connect(bellGain);
            bellGain.connect(gain);
            gain.connect(audioCtx.destination);

            osc.start(now);
            bell.start(now);
            osc.stop(now + 0.3);
            bell.stop(now + 0.18);
        }

        function playFireworkBoom() {
            if (!soundEnabled || !audioCtx) return;
            try {
                const now = audioCtx.currentTime;
                const len = Math.floor(audioCtx.sampleRate * 0.28);
                const buf = audioCtx.createBuffer(1, len, audioCtx.sampleRate);
                const data = buf.getChannelData(0);
                for (let i = 0; i < len; i++) {
                    data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (audioCtx.sampleRate * 0.07));
                }
                const src = audioCtx.createBufferSource();
                src.buffer = buf;

                const filter = audioCtx.createBiquadFilter();
                filter.type = "lowpass";
                filter.frequency.setValueAtTime(480, now);
                filter.frequency.exponentialRampToValueAtTime(75, now + 0.25);

                const gain = audioCtx.createGain();
                gain.gain.setValueAtTime(0.16, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.27);

                src.connect(filter);
                filter.connect(gain);
                gain.connect(audioCtx.destination);
                src.start(now);
            } catch (e) {}
        }

        function tickRemixStep() {
            if (!soundEnabled || !audioCtx || currentStage !== "video" || !isVideoPlaying || usingCustomAudio) return;
            try {
                const now = audioCtx.currentTime;
                const s = remixStep % 64;
                const beat16 = s % 16;

                if (beat16 % 4 === 0) playKick(now);
                if (beat16 === 4 || beat16 === 12) playClap(now);
                if (beat16 % 2 === 0) playHiHat(now, beat16 % 4 === 2);
                if (beat16 % 4 === 2) {
                    const chordIdx = Math.floor(s / 8) % tetBassNotes.length;
                    playBounceBass(now, tetBassNotes[chordIdx]);
                }
                const leadFreq = tetLeadMelody[s];
                if (leadFreq > 0) playTetLead(now, leadFreq);

                remixStep++;
            } catch (e) {}
        }

        function startSynthFallback() {
            if (remixTimer) return;
            remixStep = 0;
            // 136 BPM Vinahouse => 16th note = 60 / 136 / 4 ≈ 110ms
            remixTimer = setInterval(tickRemixStep, 110);
        }

        function loadCustomMusic(srcUrl, isUserSelected = false) {
            if (!customAudioEl) {
                customAudioEl = new Audio();
                customAudioEl.loop = true;
            }
            customAudioEl.onerror = () => {
                // Tự động dùng nhạc Vinahouse dựng sẵn nếu chưa tìm thấy file MP3 (vd: trong chế độ Preview)
                usingCustomAudio = false;
                if (currentStage === "video" && isVideoPlaying) {
                    startSynthFallback();
                }
            };
            customAudioEl.src = srcUrl;
            usingCustomAudio = true;

            if (soundEnabled && currentStage === "video") {
                if (remixTimer) {
                    clearInterval(remixTimer);
                    remixTimer = null;
                }
                customAudioEl.play().catch(() => {
                    if (!isUserSelected) {
                        usingCustomAudio = false;
                        startSynthFallback();
                    }
                });
            }
        }

        function startMusic() {
            stopMusic();
            ensureAudio();

            if (CUSTOM_MUSIC_URL && !usingCustomAudio) {
                loadCustomMusic(CUSTOM_MUSIC_URL, false);
                return;
            }

            if (usingCustomAudio && customAudioEl) {
                if (soundEnabled) customAudioEl.play().catch(() => {});
                return;
            }

            startSynthFallback();
        }

        function stopMusic() {
            if (remixTimer) {
                clearInterval(remixTimer);
                remixTimer = null;
            }
            if (customAudioEl) {
                customAudioEl.pause();
            }
        }

        /* =========================================================================
           4. CÁ NHÂN HÓA LỜI CHÚC THEO TÊN NGƯỜI NHẬN (GIẢI MÃ TỪNG CHỮ CÁI)
           ========================================================================= */
        const LETTER_WISH_DICT = {
            A: ["An Khang Thịnh Vượng — Mọi sự bình an, hanh thông", "Ánh Sáng Rực Rỡ — Tỏa sáng trên mọi chặng đường"],
            B: ["Bình An Vạn Sự — Tâm an, đời vui, hạnh phúc ngập tràn", "Bứt Phá Thành Công — Chạm tay vào những đỉnh cao mới"],
            C: ["Cát Tường Như Ý — May mắn gõ cửa mỗi ngày", "Công Danh Rạng Rỡ — Sự nghiệp thăng hoa vượt bậc"],
            D: ["Dồi Dào Sức Khỏe — Tràn đầy năng lượng tích cực", "Duyên Lành Đong Đầy — Gặp toàn người thương, việc tốt"],
            E: ["Êm Ấm Gia Đình — Trọn vẹn yêu thương bên người thân", "Êm Đềm Hạnh Phúc — Một năm nhẹ nhàng và rực rỡ"],
            G: ["Giàu Sang Phú Quý — Tiền tài sung túc quanh năm", "Gặt Hái Thành Quả — Mọi nỗ lực đều đơm hoa kết trái"],
            H: ["Hạnh Phúc Viên Mãn — Nụ cười luôn nở trên môi", "Hanh Thông Mọi Nẻo — Làm gì cũng thuận buồm xuôi gió"],
            I: ["Ích Lợi Đong Đầy — Vạn điều tốt đẹp tự tìm đến", "In Dấu Thành Công — Ghi lại thật nhiều kỷ niệm đáng nhớ"],
            K: ["Khai Xuân Đại Cát — Mở đầu năm mới tràn ngập lộc", "Kiên Cường Tỏa Sáng — Vượt mọi thử thách thật dễ dàng"],
            L: ["Lộc Tài Đầy Nhà — Tấn tài tấn lộc, vạn sự như ý", "Lung Linh Rạng Ngời — Luôn rạng rỡ và tự tin mỗi ngày"],
            M: ["May Mắn Ngập Tràn — Cơ hội vàng luôn mỉm cười", "Mã Đáo Thành Công — Tiến nhanh tới mọi ước mơ"],
            N: ["Niềm Vui Bất Tận — Mỗi ngày đều là một ngày vui", "Ngập Tràn Yêu Thương — Trái tim luôn ấm áp, đong đầy"],
            O: ["Ổn Định An Yên — Cuộc sống đủ đầy và thư thái", "Ong Mật Ngọt Ngào — Đón nhận thật nhiều điều ngọt ngào"],
            P: ["Phúc Lộc Thọ Toàn — Hưởng trọn phúc lành năm 2027", "Phát Tài Phát Lộc — Tài lộc dồi dào, sung túc cả năm"],
            Q: ["Quý Nhân Phù Trợ — Đi đâu cũng có người tốt đồng hành", "Quả Ngọt Đong Đầy — Thu hoạch xứng đáng mọi cố gắng"],
            R: ["Rực Rỡ Xuân Sang — Năm mới tỏa sáng như pháo hoa", "Rạng Ngời Sức Sống — Trẻ trung, khỏe mạnh, yêu đời"],
            S: ["Sung Túc Đủ Đầy — Cuộc sống thăng hoa, ấm no", "Sáng Tạo Đột Phá — Khám phá thêm nhiều chân trời mới"],
            T: ["Tấn Tài Tấn Lộc — Tiền vào như nước, lộc đầy tay", "Thành Công Rực Rỡ — Mọi dự định đều thành hiện thực"],
            U: ["Ước Mơ Thành Thật — Cầu được ước thấy trong năm 2027", "Uy Tín Vững Bền — Được mọi người yêu mến, trân trọng"],
            V: ["Vạn Sự Như Ý — Trăm điều thuận lợi, ngàn điều vui", "Vững Vàng Tiến Bước — Chinh phục mọi mục tiêu lớn"],
            X: ["Xuân Mới Đắc Lộc — Đón mùa xuân rực rỡ nhất", "Xum Vầy Hạnh Phúc — Trọn vẹn tình thân và niềm vui"],
            Y: ["Yêu Thương Đong Đầy — Trái tim luôn ấm áp bình yên", "Ý Nguyện Viên Mãn — Mọi mong cầu đều sớm thành tựu"]
        };

        function stripVietnameseTones(str) {
            return str
                .normalize("NFD")
                .replace(/[\u0300-\u036f]/g, "")
                .replace(/đ/g, "d")
                .replace(/Đ/g, "D");
        }

        function buildPersonalWishes(name) {
            document.querySelectorAll(".display-name").forEach((el) => {
                el.textContent = name;
            });

            const grid = document.getElementById("acrostic-grid");
            grid.innerHTML = "";

            // Lấy tối đa 6 chữ cái đầu tiên (ưu tiên tên gọi chính nếu dài)
            const parts = name.trim().split(/\s+/);
            const focusPart = parts.length > 1 ? parts[parts.length - 1] : parts[0];
            const cleanChars = stripVietnameseTones(focusPart)
                .toUpperCase()
                .replace(/[^A-Z]/g, "")
                .split("")
                .slice(0, 6);

            const letters = cleanChars.length > 0 ? cleanChars : ["X", "U", "A", "N"];
            const usedCount = {};

            letters.forEach((ch) => {
                const list = LETTER_WISH_DICT[ch] || ["May Mắn Rực Rỡ — Một năm 2027 tuyệt vời"];
                const idx = usedCount[ch] || 0;
                usedCount[ch] = idx + 1;
                const wishText = list[idx % list.length];
                const splitParts = wishText.split(" — ");

                const card = document.createElement("div");
                card.className = "acrostic-card";
                card.innerHTML = `
                    <div class="w-10 h-10 shrink-0 rounded-xl bg-gradient-to-br from-amber-300 via-amber-500 to-rose-600 text-amber-950 font-luxury font-extrabold text-xl flex items-center justify-center shadow-lg">
                        ${ch}
                    </div>
                    <div class="min-w-0">
                        <div class="text-amber-200 font-semibold text-sm sm:text-base leading-tight">${splitParts[0]}</div>
                        <div class="text-rose-100/80 text-xs sm:text-sm leading-snug mt-0.5">${splitParts[1] || ""}</div>
                    </div>
                `;
                grid.appendChild(card);
            });

            document.getElementById("final-wish-summary").textContent =
                `Chúc ${name} bước sang năm 2027 vạn sự hanh thông, sức khỏe dồi dào, tài lộc đong đầy và luôn giữ nụ cười rạng rỡ nhất!`;
        }

        /* =========================================================================
           5. XỬ LÝ SỰ KIỆN FORM & NÚT ĐIỀU KHIỂN
           ========================================================================= */
        const nameForm = document.getElementById("name-form");
        const nameInput = document.getElementById("user-name-input");
        const inputError = document.getElementById("input-error");

        function startCinema() {
            videoElapsed = 0;
            isVideoPlaying = true;
            activeSceneKey = null;
            lastFrameTime = performance.now();
            rebuildFloatingWishes(userName);
            setMorphTarget("scatter");
            startMusic();
        }

        nameForm.addEventListener("submit", (e) => {
            e.preventDefault();
            const val = nameInput.value.trim();
            if (!val) {
                inputError.classList.remove("hidden");
                nameInput.focus();
                return;
            }
            inputError.classList.add("hidden");
            userName = val;
            buildPersonalWishes(userName);
            switchStage("video");
            startCinema();
        });

        nameInput.addEventListener("input", () => {
            if (nameInput.value.trim()) {
                inputError.classList.add("hidden");
            }
        });

        document.getElementById("btn-toggle-sound").addEventListener("click", () => {
            soundEnabled = !soundEnabled;
            document.getElementById("icon-sound-on").classList.toggle("hidden", !soundEnabled);
            document.getElementById("icon-sound-off").classList.toggle("hidden", soundEnabled);
            if (soundEnabled) {
                ensureAudio();
                if (usingCustomAudio && customAudioEl && currentStage === "video") {
                    customAudioEl.play().catch(() => {});
                }
            } else {
                if (customAudioEl) customAudioEl.pause();
            }
        });

        // Cho phép người dùng chọn file MP3 Tết Đong Đầy Remix từ máy
        const musicFileInput = document.getElementById("music-file-input");
        document.getElementById("btn-upload-music").addEventListener("click", () => {
            musicFileInput.click();
        });

        musicFileInput.addEventListener("change", (e) => {
            const file = e.target.files && e.target.files[0];
            if (!file) return;
            const blobUrl = URL.createObjectURL(file);
            loadCustomMusic(blobUrl, true);
            showToast(`Đang phát: ${file.name} 🎵`);
        });

        document.getElementById("btn-back-input").addEventListener("click", () => {
            isVideoPlaying = false;
            switchStage("input");
        });

        document.getElementById("btn-other-name").addEventListener("click", () => {
            isVideoPlaying = false;
            nameInput.value = "";
            switchStage("input");
        });

        document.getElementById("btn-replay-cinema").addEventListener("click", () => {
            startCinema();
        });

        /* =========================================================================
           6. ĐẠO DIỄN 5 CẢNH VIDEO ĐIỆN ẢNH 60 GIÂY (KHÔNG CÓ THANH TIẾN ĐỘ)
           ========================================================================= */
        const sceneEls = {
            "1": document.getElementById("scene-1"),
            "2": document.getElementById("scene-2"),
            "3": document.getElementById("scene-3"),
            "4": document.getElementById("scene-4"),
            "5": document.getElementById("scene-5")
        };

        let poeticLineIndex = -1;
        function updatePoeticLine(elapsed) {
            const lines = [
                `“Chúc ${userName} một năm 2027 rực rỡ như ánh pháo hoa trên bầu trời đêm nay...”`,
                `“Mong mọi ước mơ của ${userName} đều hóa thành hiện thực, mỗi ngày đều tràn đầy bình an...”`,
                `“Tết đong đầy niềm vui — năm mới 2027 sẽ là năm tỏa sáng nhất của ${userName}!”`
            ];
            const idx = Math.min(2, Math.floor((elapsed - 22) / 4.6));
            if (idx !== poeticLineIndex && idx >= 0) {
                poeticLineIndex = idx;
                const el = document.getElementById("poetic-wish-line");
                el.style.opacity = "0";
                setTimeout(() => {
                    el.textContent = lines[idx];
                    el.style.opacity = "1";
                }, 320);
            }
        }

        function setCinemaScene(key) {
            if (activeSceneKey === key) return;
            activeSceneKey = key;

            Object.keys(sceneEls).forEach((k) => {
                const el = sceneEls[k];
                if (k === key) {
                    el.classList.remove("exit");
                    el.classList.add("active");
                } else if (el.classList.contains("active")) {
                    el.classList.remove("active");
                    el.classList.add("exit");
                } else {
                    el.classList.remove("active", "exit");
                }
            });

            if (key === "1") {
                setMorphTarget("scatter");
            } else if (key === "2") {
                setMorphTarget("2027");
                for (let i = 0; i < 5; i++) {
                    setTimeout(() => {
                        spawn3DFirework(
                            (Math.random() - 0.5) * 34,
                            4 + Math.random() * 14,
                            -18 - Math.random() * 16,
                            i % 2 === 0 ? "willow" : "chrysanthemum"
                        );
                    }, i * 260);
                }
            } else if (key === "3") {
                setMorphTarget("scatter");
                poeticLineIndex = -1;
                const cards = document.querySelectorAll("#acrostic-grid .acrostic-card");
                cards.forEach((c, idx) => {
                    c.classList.remove("revealed");
                    setTimeout(() => c.classList.add("revealed"), 350 + idx * 450);
                });
            } else if (key === "4") {
                setMorphTarget("heart");
            } else if (key === "5") {
                setMorphTarget("scatter");
                for (let i = 0; i < 7; i++) {
                    setTimeout(() => {
                        spawn3DFirework(
                            (Math.random() - 0.5) * 38,
                            4 + Math.random() * 15,
                            -16 - Math.random() * 18,
                            i % 2 === 0 ? "chrysanthemum" : "willow"
                        );
                    }, i * 210);
                }
            }
        }

        /* =========================================================================
           7. KHÔNG GIAN 3D WEBGL (THREE.JS):
              - BỤI SAO NGÂN HÀ & VÒNG TRÒN THIÊN VĂN 3D
              - ĐÈN LỒNG TRỜI 3D & CÁNH HOA ĐÀO/MAI
              - 34 DÒNG CHỮ LỜI CHÚC 3D BAY BỔNG XUNG QUANH (THREE.Sprite)
              - HỆ THỐNG HẠT BIẾN HÌNH ("2027" & "TRÁI TIM 3D") & PHÁO HOA 3D
           ========================================================================= */
        let scene, camera, renderer;
        let starField, astroGroup, lanternGroup, petalField, floatingWishGroup;
        let morphPoints, morphPositions, morphTargets, morphColors, morphTargetColors;
        const MORPH_COUNT = 2600;
        let morphTargetsCache = {};
        let currentMorphMode = "scatter";

        let lanterns = [];
        let floatingWishes = [];
        let fireworkBursts = [];
        let mouseX = 0;
        let mouseY = 0;
        let autoFireworkTimer = 0;
        let glowTex = null;

        // Tạo texture ánh sáng tròn mượt
        function createGlowTexture() {
            const c = document.createElement("canvas");
            c.width = 64;
            c.height = 64;
            const ctx = c.getContext("2d");
            const g = ctx.createRadialGradient(32, 32, 0, 32, 32, 32);
            g.addColorStop(0, "rgba(255, 255, 255, 1)");
            g.addColorStop(0.28, "rgba(255, 240, 190, 0.85)");
            g.addColorStop(0.6, "rgba(255, 190, 80, 0.25)");
            g.addColorStop(1, "rgba(0, 0, 0, 0)");
            ctx.fillStyle = g;
            ctx.fillRect(0, 0, 64, 64);
            return new THREE.CanvasTexture(c);
        }

        // Tạo Sprite chữ 3D sắc nét, phát sáng lung linh
        function createFloatingWishSprite(text, colorHex) {
            const c = document.createElement("canvas");
            c.width = 640;
            c.height = 128;
            const ctx = c.getContext("2d");

            ctx.font = "600 40px 'Be Vietnam Pro', sans-serif";
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            ctx.shadowColor = colorHex;
            ctx.shadowBlur = 18;
            ctx.fillStyle = colorHex;
            ctx.fillText(text, c.width / 2, c.height / 2);

            const tex = new THREE.CanvasTexture(c);
            tex.minFilter = THREE.LinearFilter;
            const mat = new THREE.SpriteMaterial({
                map: tex,
                transparent: true,
                opacity: 0.84,
                depthWrite: false
            });
            const sprite = new THREE.Sprite(mat);
            sprite.scale.set(11.5, 2.3, 1);
            return sprite;
        }

        // Tạo 34 dòng chữ bay bổng xung quanh không gian 3D
        function rebuildFloatingWishes(name) {
            if (!floatingWishGroup) return;
            while (floatingWishGroup.children.length > 0) {
                const child = floatingWishGroup.children[0];
                if (child.material && child.material.map) child.material.map.dispose();
                if (child.material) child.material.dispose();
                floatingWishGroup.remove(child);
            }
            floatingWishes = [];

            const displayName = name || "Bạn";
            const phrases = [
                "Tết Đong Đầy", "An Khang Thịnh Vượng", "Vạn Sự Như Ý", "Tấn Tài Tấn Lộc",
                "Sức Khỏe Dồi Dào", "Bình An Hạnh Phúc", "Tiền Vào Như Nước", "Cầu Được Ước Thấy",
                "Xuân 2027 Rực Rỡ", "Hạnh Phúc Ngập Tràn", "Mãi Tươi Cười", "Phúc Lộc Thọ Toàn",
                "Khai Xuân Đại Cát", "Mã Đáo Thành Công", "Gia Đình Ấm Êm", "Vạn Điều May Mắn",
                `Chúc ${displayName} 2027 Rực Rỡ`, `${displayName} Vạn Sự Hanh Thông`,
                `Tết Đong Đầy Cùng ${displayName}`, `${displayName} Mãi Bình An`,
                `Lộc Đầy Tay Nhé ${displayName}`, `Yêu Thương Gửi Tới ${displayName}`,
                `Thành Công Rực Rỡ Nhé ${displayName}`, `${displayName} Luôn Tỏa Sáng`,
                "Xuân Sang Đắc Lộc", "Tình Duyên Phơi Phới", "Công Danh Rạng Rỡ", "Phát Tài Phát Lộc",
                "Năm Mới Bình Yên", "Tràn Đầy Năng Lượng", "Mọi Ước Mơ Thành Thật", "Vui Vẻ Quanh Năm",
                `Hạnh Phúc Ngập Tràn ${displayName}`, "Chúc Mừng Năm Mới 2027"
            ];

            const colors = ["#ffd77a", "#ff9eb5", "#fff3c4", "#7dd3fc", "#fcd34d"];

            phrases.forEach((phrase, i) => {
                const sprite = createFloatingWishSprite(phrase, colors[i % colors.length]);
                const angle = (i / phrases.length) * Math.PI * 2 + Math.random() * 0.4;
                const radius = 15 + Math.random() * 24;

                sprite.position.set(
                    Math.cos(angle) * radius,
                    -22 + Math.random() * 44,
                    -5 - Math.random() * 45
                );

                sprite.userData = {
                    orbitAngle: angle,
                    orbitRadius: radius,
                    orbitSpeed: (0.04 + Math.random() * 0.05) * (i % 2 === 0 ? 1 : -1),
                    speedY: 0.018 + Math.random() * 0.025,
                    bobPhase: Math.random() * Math.PI * 2
                };

                floatingWishGroup.add(sprite);
                floatingWishes.push(sprite);
            });
        }

        // Lấy mẫu tọa độ 3D từ chữ "2027"
        function build2027MorphData() {
            const c = document.createElement("canvas");
            c.width = 520;
            c.height = 200;
            const ctx = c.getContext("2d");
            ctx.fillStyle = "#000";
            ctx.fillRect(0, 0, c.width, c.height);
            ctx.font = "900 155px 'Playfair Display', serif";
            ctx.fillStyle = "#fff";
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            ctx.fillText("2027", c.width / 2, c.height / 2 + 6);

            const img = ctx.getImageData(0, 0, c.width, c.height).data;
            const pts = [];
            for (let y = 0; y < c.height; y += 3) {
                for (let x = 0; x < c.width; x += 3) {
                    if (img[(y * c.width + x) * 4] > 128) {
                        pts.push({
                            x: (x - c.width / 2) * 0.068,
                            y: -(y - c.height / 2) * 0.068
                        });
                    }
                }
            }

            const pos = new Float32Array(MORPH_COUNT * 3);
            const col = new Float32Array(MORPH_COUNT * 3);
            const palette = [
                new THREE.Color("#fff3b0"),
                new THREE.Color("#fbbf24"),
                new THREE.Color("#f59e0b"),
                new THREE.Color("#fb7185")
            ];

            for (let i = 0; i < MORPH_COUNT; i++) {
                const p = pts[i % pts.length] || { x: 0, y: 0 };
                pos[i * 3] = p.x + (Math.random() - 0.5) * 0.25;
                pos[i * 3 + 1] = p.y + (Math.random() - 0.5) * 0.25;
                pos[i * 3 + 2] = (Math.random() - 0.5) * 1.9 - 4;

                const cc = palette[i % palette.length];
                col[i * 3] = cc.r;
                col[i * 3 + 1] = cc.g;
                col[i * 3 + 2] = cc.b;
            }
            return { pos, col };
        }

        // Lấy mẫu tọa độ 3D hình Trái Tim phát sáng
        function buildHeartMorphData() {
            const pos = new Float32Array(MORPH_COUNT * 3);
            const col = new Float32Array(MORPH_COUNT * 3);
            const palette = [
                new THREE.Color("#fb7185"),
                new THREE.Color("#f43f5e"),
                new THREE.Color("#fda4af"),
                new THREE.Color("#fde047")
            ];

            for (let i = 0; i < MORPH_COUNT; i++) {
                const t = Math.random() * Math.PI * 2;
                const r = 0.72 + Math.random() * 0.32;
                const hx = 16 * Math.pow(Math.sin(t), 3);
                const hy = 13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t);

                pos[i * 3] = hx * 0.42 * r;
                pos[i * 3 + 1] = hy * 0.42 * r + 0.5;
                pos[i * 3 + 2] = (Math.random() - 0.5) * 3.2 - 5;

                const cc = palette[i % palette.length];
                col[i * 3] = cc.r;
                col[i * 3 + 1] = cc.g;
                col[i * 3 + 2] = cc.b;
            }
            return { pos, col };
        }

        // Tọa độ phân tán như dải ngân hà
        function buildScatterMorphData() {
            const pos = new Float32Array(MORPH_COUNT * 3);
            const col = new Float32Array(MORPH_COUNT * 3);
            const palette = [
                new THREE.Color("#fde68a"),
                new THREE.Color("#f9a8d4"),
                new THREE.Color("#93c5fd"),
                new THREE.Color("#ffffff")
            ];

            for (let i = 0; i < MORPH_COUNT; i++) {
                const theta = Math.random() * Math.PI * 2;
                const phi = Math.acos(2 * Math.random() - 1);
                const rad = 16 + Math.random() * 28;
                pos[i * 3] = rad * Math.sin(phi) * Math.cos(theta);
                pos[i * 3 + 1] = rad * Math.sin(phi) * Math.sin(theta);
                pos[i * 3 + 2] = rad * Math.cos(phi) - 12;

                const cc = palette[i % palette.length];
                col[i * 3] = cc.r;
                col[i * 3 + 1] = cc.g;
                col[i * 3 + 2] = cc.b;
            }
            return { pos, col };
        }

        function setMorphTarget(mode) {
            currentMorphMode = mode;
            const data = morphTargetsCache[mode] || morphTargetsCache.scatter;
            if (!data || !morphTargets || !morphTargetColors) return;
            morphTargets.set(data.pos);
            morphTargetColors.set(data.col);
        }

        // Tạo 1 quả pháo hoa 3D (hoa cúc hoặc liễu rủ)
        function spawn3DFirework(x, y, z, style = "chrysanthemum") {
            if (!scene) return;
            playFireworkBoom();

            const count = style === "willow" ? 130 : 110;
            const positions = new Float32Array(count * 3);
            const colors = new Float32Array(count * 3);
            const velocities = [];

            const colorChoices = [
                new THREE.Color("#fde047"),
                new THREE.Color("#fb7185"),
                new THREE.Color("#38bdf8"),
                new THREE.Color("#f59e0b"),
                new THREE.Color("#e879f9"),
                new THREE.Color("#fff7ed")
            ];
            const mainCol = colorChoices[Math.floor(Math.random() * colorChoices.length)];
            const subCol = colorChoices[Math.floor(Math.random() * colorChoices.length)];

            for (let i = 0; i < count; i++) {
                positions[i * 3] = x;
                positions[i * 3 + 1] = y;
                positions[i * 3 + 2] = z;

                const theta = Math.random() * Math.PI * 2;
                const phi = Math.acos(2 * Math.random() - 1);
                const speed = (style === "willow" ? 0.14 : 0.22) * (0.45 + Math.random() * 0.85);

                velocities.push({
                    vx: Math.sin(phi) * Math.cos(theta) * speed,
                    vy: Math.sin(phi) * Math.sin(theta) * speed,
                    vz: Math.cos(phi) * speed
                });

                const c = i % 3 === 0 ? subCol : mainCol;
                colors[i * 3] = c.r;
                colors[i * 3 + 1] = c.g;
                colors[i * 3 + 2] = c.b;
            }

            const geo = new THREE.BufferGeometry();
            geo.setAttribute("position", new THREE.BufferAttribute(positions, 3));
            geo.setAttribute("color", new THREE.BufferAttribute(colors, 3));

            const mat = new THREE.PointsMaterial({
                size: style === "willow" ? 1.15 : 1.0,
                map: glowTex,
                vertexColors: true,
                transparent: true,
                opacity: 1,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            });

            const points = new THREE.Points(geo, mat);
            scene.add(points);

            fireworkBursts.push({
                points,
                velocities,
                life: 1.0,
                drag: style === "willow" ? 0.965 : 0.975,
                gravity: style === "willow" ? 0.0045 : 0.0028
            });
        }

        function initThreeScene() {
            const canvas = document.getElementById("bg-canvas");
            scene = new THREE.Scene();

            camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 220);
            camera.position.set(0, 0, 24);

            renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true });
            renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
            renderer.setSize(window.innerWidth, window.innerHeight);

            glowTex = createGlowTexture();

            // 1. Bụi sao ngân hà
            const starCount = 1400;
            const starPos = new Float32Array(starCount * 3);
            const starCol = new Float32Array(starCount * 3);
            const starPalette = [
                new THREE.Color("#ffffff"),
                new THREE.Color("#fef08a"),
                new THREE.Color("#fbcfe8"),
                new THREE.Color("#bae6fd")
            ];
            for (let i = 0; i < starCount; i++) {
                starPos[i * 3] = (Math.random() - 0.5) * 120;
                starPos[i * 3 + 1] = (Math.random() - 0.5) * 90;
                starPos[i * 3 + 2] = -Math.random() * 140;
                const sc = starPalette[i % starPalette.length];
                starCol[i * 3] = sc.r;
                starCol[i * 3 + 1] = sc.g;
                starCol[i * 3 + 2] = sc.b;
            }
            const sGeo = new THREE.BufferGeometry();
            sGeo.setAttribute("position", new THREE.BufferAttribute(starPos, 3));
            sGeo.setAttribute("color", new THREE.BufferAttribute(starCol, 3));
            starField = new THREE.Points(sGeo, new THREE.PointsMaterial({
                size: 0.72,
                map: glowTex,
                vertexColors: true,
                transparent: true,
                opacity: 0.9,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            }));
            scene.add(starField);

            // 2. Vòng tròn thiên văn 3D (hiển thị đẹp nhất ở màn hình khóa & nhập tên)
            astroGroup = new THREE.Group();
            const ringMat1 = new THREE.MeshBasicMaterial({ color: 0xfbbf24, transparent: true, opacity: 0.22, wireframe: true });
            const ringMat2 = new THREE.MeshBasicMaterial({ color: 0xfb7185, transparent: true, opacity: 0.16, wireframe: true });
            const ring1 = new THREE.Mesh(new THREE.TorusGeometry(11.5, 0.08, 8, 64), ringMat1);
            const ring2 = new THREE.Mesh(new THREE.TorusGeometry(14.5, 0.06, 8, 64), ringMat2);
            ring2.rotation.x = Math.PI / 3;
            astroGroup.add(ring1, ring2);
            astroGroup.position.z = -12;
            scene.add(astroGroup);

            // 3. Đèn lồng trời 3D bay lên chậm rãi
            lanternGroup = new THREE.Group();
            const lanternGeo = new THREE.CylinderGeometry(0.45, 0.32, 0.95, 10, 1, true);
            for (let i = 0; i < 26; i++) {
                const mat = new THREE.MeshBasicMaterial({
                    color: i % 2 === 0 ? 0xf59e0b : 0xf43f5e,
                    transparent: true,
                    opacity: 0.55,
                    side: THREE.DoubleSide
                });
                const mesh = new THREE.Mesh(lanternGeo, mat);
                mesh.position.set(
                    (Math.random() - 0.5) * 56,
                    -24 + Math.random() * 48,
                    -8 - Math.random() * 40
                );
                mesh.userData = {
                    speedY: 0.015 + Math.random() * 0.025,
                    swayPhase: Math.random() * Math.PI * 2,
                    swayAmp: 0.01 + Math.random() * 0.015
                };
                lanternGroup.add(mesh);
                lanterns.push(mesh);
            }
            scene.add(lanternGroup);

            // 4. Cánh hoa đào/mai bay theo gió
            const petalCount = 220;
            const pPos = new Float32Array(petalCount * 3);
            const pCol = new Float32Array(petalCount * 3);
            const cPink = new THREE.Color("#fda4af");
            const cYellow = new THREE.Color("#fde047");
            for (let i = 0; i < petalCount; i++) {
                pPos[i * 3] = (Math.random() - 0.5) * 56;
                pPos[i * 3 + 1] = (Math.random() - 0.5) * 40;
                pPos[i * 3 + 2] = -4 - Math.random() * 28;
                const pc = i % 2 === 0 ? cPink : cYellow;
                pCol[i * 3] = pc.r;
                pCol[i * 3 + 1] = pc.g;
                pCol[i * 3 + 2] = pc.b;
            }
            const pGeo = new THREE.BufferGeometry();
            pGeo.setAttribute("position", new THREE.BufferAttribute(pPos, 3));
            pGeo.setAttribute("color", new THREE.BufferAttribute(pCol, 3));
            petalField = new THREE.Points(pGeo, new THREE.PointsMaterial({
                size: 0.95,
                map: glowTex,
                vertexColors: true,
                transparent: true,
                opacity: 0.8,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            }));
            scene.add(petalField);

            // 4b. Nhóm dòng chữ lời chúc 3D bay bổng xung quanh
            floatingWishGroup = new THREE.Group();
            scene.add(floatingWishGroup);

            // 5. Hệ thống hạt 3D Morphing ("2027" & "Trái Tim")
            morphTargetsCache = {
                scatter: buildScatterMorphData(),
                "2027": build2027MorphData(),
                heart: buildHeartMorphData()
            };

            morphPositions = new Float32Array(morphTargetsCache.scatter.pos);
            morphTargets = new Float32Array(morphTargetsCache.scatter.pos);
            morphColors = new Float32Array(morphTargetsCache.scatter.col);
            morphTargetColors = new Float32Array(morphTargetsCache.scatter.col);

            const mGeo = new THREE.BufferGeometry();
            mGeo.setAttribute("position", new THREE.BufferAttribute(morphPositions, 3));
            mGeo.setAttribute("color", new THREE.BufferAttribute(morphColors, 3));

            morphPoints = new THREE.Points(mGeo, new THREE.PointsMaterial({
                size: 0.56,
                map: glowTex,
                vertexColors: true,
                transparent: true,
                opacity: 0.95,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            }));
            scene.add(morphPoints);

            // Tương tác di chuyển chuột / chạm để xoay nhẹ camera và bắn pháo hoa
            window.addEventListener("mousemove", (e) => {
                mouseX = (e.clientX / window.innerWidth - 0.5) * 2;
                mouseY = (e.clientY / window.innerHeight - 0.5) * 2;
            });

            window.addEventListener("pointerdown", (e) => {
                if (currentStage !== "video") return;
                if (e.target && e.target.closest("button, input")) return;
                ensureAudio();
                const nx = (e.clientX / window.innerWidth - 0.5) * 34;
                const ny = -(e.clientY / window.innerHeight - 0.5) * 20;
                spawn3DFirework(nx, ny, -14 - Math.random() * 10, Math.random() > 0.5 ? "chrysanthemum" : "willow");
            });

            window.addEventListener("resize", () => {
                camera.aspect = window.innerWidth / window.innerHeight;
                camera.updateProjectionMatrix();
                renderer.setSize(window.innerWidth, window.innerHeight);
            });
        }

        /* =========================================================================
           8. VÒNG LẶP RENDER 60FPS
           ========================================================================= */
        function animate(now) {
            requestAnimationFrame(animate);
            const dt = Math.min(0.05, (now - lastFrameTime) / 1000 || 0.016);
            lastFrameTime = now;

            // Cập nhật kịch bản 5 cảnh trong 60 giây của Giai đoạn 3
            if (currentStage === "video" && isVideoPlaying) {
                videoElapsed += dt;
                if (videoElapsed < 10) {
                    setCinemaScene("1");
                } else if (videoElapsed < 22) {
                    setCinemaScene("2");
                } else if (videoElapsed < 36) {
                    setCinemaScene("3");
                    updatePoeticLine(videoElapsed);
                } else if (videoElapsed < 48) {
                    setCinemaScene("4");
                } else {
                    setCinemaScene("5");
                }
            }

            // Camera parallax mượt mà
            camera.position.x += (mouseX * 2.4 - camera.position.x) * 0.04;
            camera.position.y += (-mouseY * 1.6 - camera.position.y) * 0.04;
            camera.lookAt(0, 0, -10);

            // Tốc độ bay xuyên ngân hà (tăng tốc ở Cảnh 1)
            const warpSpeed = (currentStage === "video" && videoElapsed < 10) ? 0.65 : 0.14;
            const sAttr = starField.geometry.attributes.position;
            for (let i = 0; i < sAttr.count; i++) {
                let z = sAttr.getZ(i) + warpSpeed;
                if (z > 22) z = -120;
                sAttr.setZ(i, z);
            }
            sAttr.needsUpdate = true;

            // Vòng tròn thiên văn xoay chậm
            if (astroGroup) {
                astroGroup.visible = currentStage !== "video";
                astroGroup.rotation.z += 0.0025;
                astroGroup.rotation.y += 0.0035;
            }

            // Đèn lồng trời bay lên
            lanterns.forEach((l) => {
                const d = l.userData;
                l.position.y += d.speedY;
                l.position.x += Math.sin(now * 0.001 + d.swayPhase) * d.swayAmp;
                l.rotation.y += 0.005;
                if (l.position.y > 24) {
                    l.position.y = -24;
                    l.position.x = (Math.random() - 0.5) * 56;
                }
            });

            // Cánh hoa đào/mai bay theo gió
            const pAttr = petalField.geometry.attributes.position;
            for (let i = 0; i < pAttr.count; i++) {
                let x = pAttr.getX(i) + 0.025 + Math.sin(now * 0.001 + i) * 0.01;
                let y = pAttr.getY(i) - 0.022;
                if (x > 28) x = -28;
                if (y < -20) y = 20;
                pAttr.setXY(i, x, y);
            }
            pAttr.needsUpdate = true;

            // Cập nhật 34 dòng chữ lời chúc 3D bay bổng xung quanh (hiển thị trong Giai đoạn 3)
            if (floatingWishGroup) {
                floatingWishGroup.visible = currentStage === "video";
                if (floatingWishGroup.visible) {
                    floatingWishes.forEach((sp) => {
                        const d = sp.userData;
                        d.orbitAngle += d.orbitSpeed * dt;
                        sp.position.x = Math.cos(d.orbitAngle) * d.orbitRadius;
                        sp.position.z = Math.sin(d.orbitAngle) * d.orbitRadius - 18;
                        sp.position.y += d.speedY + Math.sin(now * 0.0012 + d.bobPhase) * 0.008;
                        if (sp.position.y > 24) sp.position.y = -24;
                    });
                }
            }

            // Cập nhật Morphing hạt 3D mượt mà ("2027" <-> "Trái Tim" <-> "Bầu trời sao")
            const mPosAttr = morphPoints.geometry.attributes.position;
            const mColAttr = morphPoints.geometry.attributes.color;
            const lerpFactor = currentMorphMode === "scatter" ? 0.04 : 0.075;
            for (let i = 0; i < MORPH_COUNT * 3; i++) {
                morphPositions[i] += (morphTargets[i] - morphPositions[i]) * lerpFactor;
                morphColors[i] += (morphTargetColors[i] - morphColors[i]) * 0.06;
            }
            mPosAttr.needsUpdate = true;
            mColAttr.needsUpdate = true;

            if (currentMorphMode === "2027" || currentMorphMode === "heart") {
                morphPoints.rotation.y = Math.sin(now * 0.00085) * 0.28;
            } else {
                morphPoints.rotation.y += 0.0012;
            }

            // Cập nhật pháo hoa 3D
            for (let i = fireworkBursts.length - 1; i >= 0; i--) {
                const fw = fireworkBursts[i];
                const posArr = fw.points.geometry.attributes.position.array;
                for (let j = 0; j < fw.velocities.length; j++) {
                    const v = fw.velocities[j];
                    v.vx *= fw.drag;
                    v.vy = v.vy * fw.drag - fw.gravity;
                    v.vz *= fw.drag;
                    posArr[j * 3] += v.vx;
                    posArr[j * 3 + 1] += v.vy;
                    posArr[j * 3 + 2] += v.vz;
                }
                fw.points.geometry.attributes.position.needsUpdate = true;
                fw.life -= dt * 0.62;
                fw.points.material.opacity = Math.max(0, fw.life);

                if (fw.life <= 0) {
                    scene.remove(fw.points);
                    fw.points.geometry.dispose();
                    fw.points.material.dispose();
                    fireworkBursts.splice(i, 1);
                }
            }

            // Tự động bắn pháo hoa trong Cảnh 2 & Cảnh 5 (Đại tiệc Finale)
            if (currentStage === "video" && isVideoPlaying && (activeSceneKey === "2" || activeSceneKey === "5")) {
                autoFireworkTimer -= dt;
                const cd = activeSceneKey === "5" ? 0.65 : 1.15;
                if (autoFireworkTimer <= 0) {
                    spawn3DFirework(
                        (Math.random() - 0.5) * 36,
                        3 + Math.random() * 14,
                        -16 - Math.random() * 18,
                        Math.random() > 0.45 ? "chrysanthemum" : "willow"
                    );
                    autoFireworkTimer = cd;
                }
            }

            renderer.render(scene, camera);
        }

        // Khởi chạy toàn bộ ứng dụng sau khi trang tải xong
        window.onload = function () {
            initThreeScene();
            checkInitialUnlock();
            lastFrameTime = performance.now();
            requestAnimationFrame(animate);
        };
    </script>
</body>
</html>
