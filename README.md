# web-trang-s-c
code để chạy web
[trang_suc_elegant_jewels.html](https://github.com/user-attachments/files/29913214/trang_suc_elegant_jewels.html)
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Elegant Jewels - Trang Sức Sang Trọng</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #d4af37;
            --dark: #1a1a1a;
            --light: #f5f5f5;
            --text: #333;
            --silver: #c0c0c0;
        }

        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.6;
            color: var(--text);
            background: var(--light);
        }

        /* Header */
        header {
            background: white;
            padding: 15px 0;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 28px;
            font-weight: bold;
            color: var(--primary);
            letter-spacing: 2px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo i {
            font-size: 32px;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 30px;
        }

        nav a {
            text-decoration: none;
            color: var(--text);
            font-weight: 500;
            transition: color 0.3s;
            position: relative;
        }

        nav a:hover {
            color: var(--primary);
        }

        nav a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s;
        }

        nav a:hover::after {
            width: 100%;
        }

        .header-icons {
            display: flex;
            gap: 20px;
            font-size: 20px;
        }

        .header-icons a {
            color: var(--text);
            text-decoration: none;
            transition: color 0.3s;
            cursor: pointer;
        }

        .header-icons a:hover {
            color: var(--primary);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--dark) 0%, #2d2d2d 100%);
            color: white;
            padding: 100px 20px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: radial-gradient(circle at 20% 50%, rgba(212, 175, 55, 0.1) 0%, transparent 50%),
                        radial-gradient(circle at 80% 80%, rgba(192, 192, 192, 0.05) 0%, transparent 50%);
            z-index: 0;
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
            margin: 0 auto;
            animation: fadeInUp 1s ease-out;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero h1 {
            font-size: 56px;
            margin-bottom: 20px;
            font-weight: 700;
            letter-spacing: 1px;
        }

        .hero p {
            font-size: 20px;
            margin-bottom: 30px;
            color: #ddd;
        }

        .btn {
            display: inline-block;
            padding: 15px 40px;
            background: var(--primary);
            color: var(--dark);
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            transition: all 0.3s;
            border: 2px solid var(--primary);
            cursor: pointer;
            font-size: 16px;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 25px rgba(212, 175, 55, 0.3);
        }

        .btn-outline {
            background: transparent;
            color: white;
        }

        .btn-outline:hover {
            background: var(--primary);
            color: var(--dark);
        }

        /* Products Section */
        .section {
            max-width: 1200px;
            margin: 80px auto;
            padding: 0 20px;
        }

        .section-title {
            text-align: center;
            font-size: 42px;
            margin-bottom: 60px;
            color: var(--dark);
            position: relative;
            font-weight: 700;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background: var(--primary);
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .product-card {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
            transition: all 0.3s;
            animation: slideUp 0.6s ease-out;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.15);
        }

        .product-image {
            width: 100%;
            height: 250px;
            background: linear-gradient(135deg, #f0f0f0 0%, #e8e8e8 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 80px;
            color: var(--primary);
            position: relative;
            overflow: hidden;
        }

        .product-image::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, rgba(212,175,55,0.1) 0%, transparent 70%);
            animation: shine 3s infinite;
        }

        @keyframes shine {
            0%, 100% {
                transform: translate(0, 0);
            }
            50% {
                transform: translate(20px, 20px);
            }
        }

        .product-info {
            padding: 25px;
        }

        .product-name {
            font-size: 22px;
            font-weight: 600;
            margin-bottom: 10px;
            color: var(--dark);
        }

        .product-description {
            font-size: 14px;
            color: #666;
            margin-bottom: 15px;
        }

        .product-price {
            font-size: 28px;
            color: var(--primary);
            font-weight: 700;
            margin-bottom: 15px;
        }

        .rating {
            color: var(--primary);
            margin-bottom: 15px;
            font-size: 14px;
        }

        .product-card .btn {
            width: 100%;
            text-align: center;
        }

        /* Categories */
        .categories {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 60px;
        }

        .category {
            background: white;
            padding: 20px;
            text-align: center;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
            border: 2px solid transparent;
        }

        .category:hover {
            border-color: var(--primary);
            transform: scale(1.05);
        }

        .category-icon {
            font-size: 40px;
            margin-bottom: 10px;
        }

        /* About Section */
        .about {
            background: white;
            padding: 60px;
            border-radius: 15px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .about-text h2 {
            font-size: 36px;
            margin-bottom: 20px;
            color: var(--dark);
        }

        .about-text p {
            font-size: 16px;
            color: #666;
            margin-bottom: 15px;
            line-height: 1.8;
        }

        .about-features {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-top: 30px;
        }

        .feature {
            display: flex;
            gap: 15px;
            align-items: flex-start;
        }

        .feature-icon {
            color: var(--primary);
            font-size: 24px;
            margin-top: 5px;
        }

        .about-image {
            background: linear-gradient(135deg, #f0f0f0 0%, #e8e8e8 100%);
            height: 400px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 120px;
            color: var(--primary);
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            padding: 50px 20px;
            margin-top: 80px;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
        }

        .footer-section h3 {
            color: var(--primary);
            margin-bottom: 20px;
            font-size: 18px;
        }

        .footer-section ul {
            list-style: none;
        }

        .footer-section ul li {
            margin-bottom: 12px;
        }

        .footer-section a {
            color: #ccc;
            text-decoration: none;
            transition: color 0.3s;
            font-size: 14px;
        }

        .footer-section a:hover {
            color: var(--primary);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(212,175,55,0.3);
            margin-top: 30px;
            color: #999;
        }

        /* Responsive */
        @media (max-width: 768px) {
            nav ul {
                gap: 15px;
                font-size: 14px;
            }

            .hero h1 {
                font-size: 36px;
            }

            .about {
                grid-template-columns: 1fr;
                padding: 40px 20px;
            }

            .about-image {
                height: 300px;
                font-size: 80px;
            }

            .section-title {
                font-size: 32px;
            }

            .header-container {
                flex-wrap: wrap;
                gap: 10px;
            }

            nav {
                order: 3;
                width: 100%;
                margin-top: 15px;
            }

            nav ul {
                flex-wrap: wrap;
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="header-container">
            <div class="logo">
                <i class="fas fa-gem"></i>
                ELEGANT JEWELS
            </div>
            <nav>
                <ul>
                    <li><a href="#home">Trang chủ</a></li>
                    <li><a href="#products">Sản phẩm</a></li>
                    <li><a href="#about">Về chúng tôi</a></li>
                    <li><a href="#contact">Liên hệ</a></li>
                </ul>
            </nav>
            <div class="header-icons">
                <a href="#" title="Tìm kiếm"><i class="fas fa-search"></i></a>
                <a href="#" title="Yêu thích"><i class="fas fa-heart"></i></a>
                <a href="#" title="Giỏ hàng"><i class="fas fa-shopping-bag"></i></a>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>✨ Vẻ Đẹp Vĩnh Cửu</h1>
            <p>Khám phá bộ sưu tập trang sức cao cấp, được chế tác tỉ mỉ từ vàng và kim cương</p>
            <a href="#products" class="btn">Khám Phá Ngay</a>
        </div>
    </section>

    <!-- Categories -->
    <section class="section">
        <h2 class="section-title">Danh Mục Sản Phẩm</h2>
        <div class="categories">
            <div class="category">
                <div class="category-icon">💍</div>
                <h3>Nhẫn</h3>
            </div>
            <div class="category">
                <div class="category-icon">👑</div>
                <h3>Vương Miện</h3>
            </div>
            <div class="category">
                <div class="category-icon">⛓️</div>
                <h3>Dây Chuyền</h3>
            </div>
            <div class="category">
                <div class="category-icon">💎</div>
                <h3>Bông Tai</h3>
            </div>
        </div>
    </section>

    <!-- Products -->
    <section class="section" id="products">
        <h2 class="section-title">Bộ Sưu Tập Nổi Bật</h2>
        <div class="products-grid">
            <div class="product-card">
                <div class="product-image">💍</div>
                <div class="product-info">
                    <div class="product-name">Nhẫn Đính Hôn Vàng 18K</div>
                    <div class="product-description">Kim cương 0.5ct, thiết kế cổ điển tinh tế</div>
                    <div class="rating">⭐⭐⭐⭐⭐ (128 đánh giá)</div>
                    <div class="product-price">25,000,000₫</div>
                    <button class="btn">Thêm Vào Giỏ</button>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">👑</div>
                <div class="product-info">
                    <div class="product-name">Dây Chuyền Ruby Sang Trọng</div>
                    <div class="product-description">Vàng trắng 24K, ruby thiên nhiên</div>
                    <div class="rating">⭐⭐⭐⭐⭐ (95 đánh giá)</div>
                    <div class="product-price">18,500,000₫</div>
                    <button class="btn">Thêm Vào Giỏ</button>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">⛓️</div>
                <div class="product-info">
                    <div class="product-name">Dây Chuyền Vàng Ý 14K</div>
                    <div class="product-description">Thiết kế hiện đại, khối lượng 8g</div>
                    <div class="rating">⭐⭐⭐⭐ (76 đánh giá)</div>
                    <div class="product-price">12,000,000₫</div>
                    <button class="btn">Thêm Vào Giỏ</button>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">💎</div>
                <div class="product-info">
                    <div class="product-name">Bông Tai Kim Cương Sparkle</div>
                    <div class="product-description">Kim cương 0.3ct mỗi bên, vàng 18K</div>
                    <div class="rating">⭐⭐⭐⭐⭐ (142 đánh giá)</div>
                    <div class="product-price">15,800,000₫</div>
                    <button class="btn">Thêm Vào Giỏ</button>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">👑</div>
                <div class="product-info">
                    <div class="product-name">Lắc Tay Vàng Sapphire</div>
                    <div class="product-description">Sapphire xanh tự nhiên, vàng 22K</div>
                    <div class="rating">⭐⭐⭐⭐⭐ (108 đánh giá)</div>
                    <div class="product-price">21,500,000₫</div>
                    <button class="btn">Thêm Vào Giỏ</button>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">💎</div>
                <div class="product-info">
                    <div class="product-name">Nhẫn Đôi Vàng Trắng</div>
                    <div class="product-description">Thiết kế cặp sang trọng, giá mỗi chiếc</div>
                    <div class="rating">⭐⭐⭐⭐⭐ (156 đánh giá)</div>
                    <div class="product-price">16,900,000₫</div>
                    <button class="btn">Thêm Vào Giỏ</button>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="section" id="about">
        <div class="about">
            <div class="about-text">
                <h2>Vì Sao Chọn Elegant Jewels?</h2>
                <p>Chúng tôi là nhà bán lẻ trang sức hàng đầu với 20 năm kinh nghiệm trong ngành. Mỗi sản phẩm được chọn lọc kỹ càng để đảm bảo chất lượng cao nhất.</p>
                <p>Cam kết của chúng tôi là cung cấp những sản phẩm trang sức đẹp, bền vững và có giá trị đầu tư lâu dài.</p>
                
                <div class="about-features">
                    <div class="feature">
                        <div class="feature-icon">✓</div>
                        <div>
                            <strong>Chứng Chỉ Xác Thực</strong> - Mỗi sản phẩm đi kèm giấy chứng nhận quốc tế
                        </div>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">✓</div>
                        <div>
                            <strong>Bảo Hành Trọn Đời</strong> - Bảo trì miễn phí và bảo hành vô thời hạn
                        </div>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">✓</div>
                        <div>
                            <strong>Tư Vấn Miễn Phí</strong> - Đội chuyên gia sẵn sàng giúp bạn lựa chọn
                        </div>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">✓</div>
                        <div>
                            <strong>Giao Hàng An Toàn</strong> - Vận chuyển bảo hiểm 100% giá trị
                        </div>
                    </div>
                </div>
            </div>
            <div class="about-image">
                ✨
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="footer-content">
            <div class="footer-section">
                <h3>Về Elegant Jewels</h3>
                <p style="font-size: 14px; color: #ccc; margin-bottom: 20px;">Trang sức cao cấp, thiết kế sang trọng, chất lượng vàng, giá trị đầu tư</p>
                <div style="display: flex; gap: 15px; font-size: 20px;">
                    <a href="#" style="color: var(--primary);"><i class="fab fa-facebook"></i></a>
                    <a href="#" style="color: var(--primary);"><i class="fab fa-instagram"></i></a>
                    <a href="#" style="color: var(--primary);"><i class="fab fa-youtube"></i></a>
                </div>
            </div>

            <div class="footer-section">
                <h3>Dịch Vụ Khách Hàng</h3>
                <ul>
                    <li><a href="#">Hướng Dẫn Mua Hàng</a></li>
                    <li><a href="#">Chính Sách Hoàn Trả</a></li>
                    <li><a href="#">Vận Chuyển Miễn Phí</a></li>
                    <li><a href="#">Hỏi Đáp Thường Gặp</a></li>
                </ul>
            </div>

            <div class="footer-section">
                <h3>Thông Tin Liên Hệ</h3>
                <ul>
                    <li>📍 chung cư gia phú quận bình tân</li>
                    <li>📞 0379524654</li>
                    <li>✉️ info@elegantjewels.vn</li>
                    <li>🕒 8:00 - 21:00 Hàng Ngày</li>
                </ul>
            </div>

            <div class="footer-section">
                <h3>Đăng Ký Nhận Tin</h3>
                <p style="font-size: 14px; color: #ccc; margin-bottom: 15px;">Nhận ưu đãi độc quyền</p>
                <input type="email" placeholder="Email của bạn" style="width: 100%; padding: 10px; border: none; border-radius: 5px; margin-bottom: 10px; font-size: 14px;">
                <button class="btn" style="width: 100%;">Đăng Ký</button>
            </div>
        </div>

        <div class="footer-bottom">
            <p>&copy; 2024 Elegant Jewels. Bản quyền được bảo vệ. Tất cả các quyền được bảo lưu.</p>
        </div>
    </footer>

    <script>
        // Smooth scroll for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Add to cart button animation
        document.querySelectorAll('.btn').forEach(button => {
            button.addEventListener('click', function() {
                if (this.textContent.includes('Thêm Vào Giỏ')) {
                    const originalText = this.textContent;
                    this.textContent = '✓ Đã Thêm!';
                    this.style.background = '#4CAF50';
                    setTimeout(() => {
                        this.textContent = originalText;
                        this.style.background = 'var(--primary)';
                    }, 2000);
                }
            });
        });
    </script>
</body>
</html>
