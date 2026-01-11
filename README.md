<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MOREX STORE</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #001122 0%, #003366 50%, #001122 100%); /* خلفية زرقاء داكنة مع تدرج */
            color: #fff;
            overflow-x: hidden;
        }
        
        /* خطوط ذهبية للتطور والتكنولوجيا */
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: repeating-linear-gradient(
                45deg,
                transparent,
                transparent 10px,
                rgba(255, 215, 0, 0.1) 10px,
                rgba(255, 215, 0, 0.1) 20px
            );
            pointer-events: none;
            z-index: -1;
        }
        
        header {
            text-align: center;
            padding: 50px 20px;
            background: rgba(0, 0, 0, 0.5); /* خلفية شفافة للعنوان */
            border-bottom: 2px solid gold;
        }
        
        h1 {
            font-size: 3em;
            color: gold;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.7);
            margin: 0;
        }
        
        .products {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            padding: 50px 20px;
            gap: 20px;
        }
        
        .product {
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid gold;
            border-radius: 10px;
            padding: 20px;
            text-align: center;
            width: 300px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.5);
            transition: transform 0.3s;
        }
        
        .product:hover {
            transform: scale(1.05);
        }
        
        .product img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 5px;
        }
        
        .product h2 {
            color: gold;
            margin: 10px 0;
        }
        
        .product p {
            font-size: 1.1em;
        }
        
        footer {
            text-align: center;
            padding: 20px;
            background: rgba(0, 0, 0, 0.5);
            border-top: 2px solid gold;
            margin-top: 50px;
        }
    </style>
</head>
<body>
    <header>
        <h1>MOREX STORE</h1>
        <p>متجرك المفضل للهواتف والحواسيب - تطور وتكنولوجيا</p>
    </header>
    
    <section class="products">
        <div class="product">
            <img src="https://via.placeholder.com/300x200?text=iPhone+15" alt="هاتف آيفون">
            <h2>هاتف آيفون 15</h2>
            <p>أحدث تقنيات التطور في الهواتف الذكية. سعر: 5000 ريال.</p>
        </div>
        <div class="product">
            <img src="https://via.placeholder.com/300x200?text=iPhone+14" alt="هاتف آيفون">
            <h2>هاتف آيفون 14</h2>
            <p>أداء عالي وكاميرا متطورة. سعر: 4500 ريال.</p>
        </div>
        <div class="product">
            <img src="https://via.placeholder.com/300x200?text=MacBook+Pro" alt="حاسوب ماك بوك">
            <h2>حاسوب ماك بوك برو</h2>
            <p>حاسوب محمول للمهنيين مع معالج M3. سعر: 12000 ريال.</p>
        </div>
        <div class="product">
            <img src="https://via.placeholder.com/300x200?text=iMac" alt="حاسوب آي ماك">
            <h2>حاسوب آي ماك</h2>
            <p>شاشة ريتينا وأداء قوي للتصميم. سعر: 15000 ريال.</p>
        </div>
    </section>
    
    <footer>
        <p>&copy; 2023 MOREX STORE. جميع الحقوق محفوظة.</p>
    </footer>
</body>
</html>
