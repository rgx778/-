<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>现代化仓库出租 | 交通便利 | 设施完善</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@300;400;500;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Noto Sans SC', sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #e4edf5 100%);
            color: #333;
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        header {
            background: linear-gradient(to right, #2c3e50, #1a2a3a);
            color: white;
            padding: 20px 0;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            display: flex;
            align-items: center;
        }
        
        .logo i {
            margin-right: 10px;
            color: #4CAF50;
        }
        
        .contact-info {
            text-align: right;
        }
        
        .contact-info p {
            margin: 3px 0;
            font-size: 0.9rem;
        }
        
        .contact-info .phone {
            font-size: 1.3rem;
            font-weight: 700;
            color: #4CAF50;
        }
        
       .hero {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.7)), url("D:\屏幕截图_4-8-2025_162544_www.es-group.cn.jpeg");
            background-size: cover;
            background-position: center;
            height: 80vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            margin-bottom: 40px;
        }
        
        .hero-content {
            max-width: 800px;
            padding: 20px;
        }
        
        .hero h1 {
            font-size: 3rem;
            margin-bottom: 20px;
            text-shadow: 0 2px 4px rgba(0,0,0,0.5);
        }
        
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            text-shadow: 0 1px 3px rgba(0,0,0,0.5);
        }
        
        .btn {
            display: inline-block;
            background: #4CAF50;
            color: white;
            padding: 14px 30px;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1.1rem;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }
        
        .btn:hover {
            background: #3e8e41;
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.25);
        }
        
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            margin: 40px 0;
        }
        
        .feature-card {
            background: white;
            border-radius: 15px;
            padding: 30px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
            transition: transform 0.3s ease;
        }
        
        .feature-card:hover {
            transform: translateY(-10px);
        }
        
        .feature-card i {
            font-size: 3rem;
            color: #4CAF50;
            margin-bottom: 20px;
        }
        
        .feature-card h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: #2c3e50;
        }
        
        .feature-card p {
            color: #666;
        }
        
        .section-title {
            text-align: center;
            margin: 60px 0 30px;
            color: #2c3e50;
            font-size: 2.2rem;
            position: relative;
        }
        
        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: #4CAF50;
            margin: 15px auto;
            border-radius: 2px;
        }
        
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin: 40px 0;
        }
        
        .gallery-item {
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 8px 25px rgba(0,0,0,0.1);
            height: 250px;
        }
        
        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }
        
        .gallery-item:hover img {
            transform: scale(1.05);
        }
        
        .details {
            background: white;
            border-radius: 15px;
            padding: 40px;
            margin: 40px 0;
            box-shadow: 0 10px 40px rgba(0,0,0,0.08);
        }
        
        .detail-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .detail-item {
            margin-bottom: 20px;
        }
        
        .detail-item h3 {
            color: #2c3e50;
            margin-bottom: 10px;
            font-size: 1.3rem;
            display: flex;
            align-items: center;
        }
        
        .detail-item h3 i {
            margin-right: 10px;
            color: #4CAF50;
        }
        
        .map-container {
            height: 400px;
            border-radius: 15px;
            overflow: hidden;
            margin: 40px 0;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            background: #e9f5e9;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-direction: column;
        }
        
        .map-container i {
            font-size: 4rem;
            color: #4CAF50;
            margin-bottom: 20px;
        }
        
        .map-container p {
            font-size: 1.2rem;
            color: #2c3e50;
            max-width: 600px;
            text-align: center;
            padding: 0 20px;
        }
        
        .contact-form {
            background: white;
            border-radius: 15px;
            padding: 40px;
            margin: 40px 0;
            box-shadow: 0 10px 40px rgba(0,0,0,0.08);
        }
        
        .form-group {
            margin-bottom: 25px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: #2c3e50;
        }
        
        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 14px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
            font-family: 'Noto Sans SC', sans-serif;
            transition: border 0.3s ease;
        }
        
        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            border-color: #4CAF50;
            outline: none;
        }
        
        .form-row {
            display: flex;
            gap: 20px;
        }
        
        .form-row .form-group {
            flex: 1;
        }
        
        footer {
            background: #2c3e50;
            color: white;
            padding: 40px 0 20px;
            margin-top: 60px;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 30px;
        }
        
        .footer-section h3 {
            font-size: 1.4rem;
            margin-bottom: 20px;
            position: relative;
            padding-bottom: 10px;
        }
        
        .footer-section h3::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 50px;
            height: 3px;
            background: #4CAF50;
        }
        
        .footer-section p {
            margin: 10px 0;
            color: #ccc;
        }
        
        .social-links a {
            display: inline-block;
            margin-right: 15px;
            color: white;
            font-size: 1.3rem;
            transition: color 0.3s ease;
        }
        
        .social-links a:hover {
            color: #4CAF50;
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #444;
            color: #aaa;
            font-size: 0.9rem;
        }
        
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            .contact-info {
                margin-top: 15px;
                text-align: center;
            }
            
            .hero h1 {
                font-size: 2.2rem;
            }
            
            .form-row {
                flex-direction: column;
                gap: 0;
            }
        }
    </style>
</head>
<body>
    <!-- 头部区域 -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-warehouse"></i>
                    <span>先飞数智物流</span>
                </div>
                <div class="contact-info">
                    <p>专业仓储解决方案</p>
                    <p class="phone"><i class="fas fa-phone"></i> 195-8896-5390</p>
                    <p>周一至周日 8:30-18:00</p>
                </div>
            </div>
        </div>
    </header>

    <!-- 主图区域 -->
    <section class="hero">
        <div class="hero-content">
            <h1>现代化仓储空间出租</h1>
            <p>位于城市物流核心区，交通便利，设施完善，满足您的各类仓储需求</p>
        </div>
    </section>

    <!-- 主要特点 -->
    <div class="container">
        <h2 class="section-title">核心优势</h2>
        <div class="features">
            <div class="feature-card">
                <i class="fas fa-truck-loading"></i>
                <h3>便捷交通</h3>
                <p>通过董家立交连接青银、济高、济广、京沪等多条高速</p>
            </div>
            <div class="feature-card">
                <i class="fas fa-shield-alt"></i>
                <h3>安全保障</h3>
                <p>24小时监控系统，专业安保团队，消防设施完善</p>
            </div>
            <div class="feature-card">
                <i class="fas fa-expand-arrows-alt"></i>
                <h3>灵活空间</h3>
                <p>500-7000平米灵活分割，满足不同规模企业需求</p>
            </div>
            <div class="feature-card">
                <i class="fas fa-tools"></i>
                <h3>完善设施</h3>
                <p>8米层高，3吨承重，9米雨棚，独立配电系统</p>
            </div>
        </div>

        <!-- 仓库图片展示 -->
        <h2 class="section-title">仓库实景</h2>
        <div class="gallery">
            <div class="gallery-item">
                <img src="C:\Users\wangm\Desktop\先飞物流园室内图片.png" alt="仓库内部空间">
            </div>
            <div class="gallery-item">
                <img src="E:\WXWork\1688855736636376\Cache\File\2025-05\宇培+先飞资料\宇培+先飞资料\先飞\物流园 (16).png" alt="仓库装卸区">
            </div>
            <div class="gallery-item">
                <img src="E:\WXWork\1688855736636376\Cache\File\2025-05\宇培+先飞资料\宇培+先飞资料\先飞\物流园 (5).png" alt="仓库外部全景">
          </div>
        </div>

        <!-- 详细参数 -->
        <h2 class="section-title">仓库参数</h2>
        <div class="details">
            <div class="detail-grid">
                <div>
                    <div class="detail-item">
                        <h3><i class="fas fa-ruler-combined"></i> 基本参数</h3>
                        <p>总面积:30000平方米</p>
                        <p>可分割单元: 500-7000平方米</p>
                        <p>层高: 8米</p>
                        <p>地面承重: 3吨/平方米</p>
                    </div>
                    
                    <div class="detail-item">
                        <h3><i class="fas fa-building"></i> 建筑结构</h3>
                        <p>结构: 钢筋混凝土框架</p>
                        <p>地面: 金刚砂耐磨地坪</p>
                        <p>屋顶: 钢结构彩钢板</p>
                        <p>消防: 自动喷淋系统</p>
                    </div>
                </div>
                
                <div>
                    <div class="detail-item">
                        <h3><i class="fas fa-plug"></i> 设施配备</h3>
                        <p>雨棚: 9米</p>
                        <p>配电: 独立变压器(800KVA)</p>
                        <p>照明: LED节能照明系统</p>
                    </div>
                    
                    <div class="detail-item">
                        <h3><i class="fas fa-map-marker-alt"></i> 位置信息</h3>
                        <p>地址: 山东省济南市高新区孙村镇大正路1800号</p>
                        <p>距离: 距市中心22公里，机场25公里</p>
                        <p>高速: 济潍高速出口8公里</p>
                        <p>高铁站: 距济南东站17公里</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- 位置地图 -->
        <h2 class="section-title">地理位置</h2>
        <div class="map-container">
            <i class="fas fa-map-marked-alt"></i>
            <p>位于济南历城区，毗邻S0101济南绕城二环高速，周边物流资源丰富，园区配套设施充足，是济南市区配送和山东省内货物流转的理想位置</p>
        </div>

    <!-- 页脚 -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>关于我们</h3>
                    <p>专业仓储服务提供商，拥有超过10年行业经验，管理仓储面积超过50万平方米，为数百家企业提供优质仓储解决方案。</p>
                </div>
                
                <div class="footer-section">
                    <h3>联系方式</h3>
                    <p><i class="fas fa-map-marker-alt"></i> 山东先飞物流园</p>
                    <p><i class="fas fa-phone"></i> 195-8896-5390</p>
                    <p><i class="fas fa-envelope"></i> renguoxin@es-group.cn</p>
                </div>
                
                <div class="footer-section">
                    <h3>关注我们</h3>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-weixin"></i></a>
                        <a href="#"><i class="fab fa-weibo"></i></a>
                        <a href="#"><i class="fab fa-linkedin"></i></a>
                        <a href="#"><i class="fab fa-tiktok"></i></a>
                    </div>
                    <p>扫描二维码添加微信咨询</p>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 先飞数智物流 | 诚信、务实、果敢、担当</p>
            </div>
        </div>
    </footer>

    </script>
</body>
</html>
