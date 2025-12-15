<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IsuruPay | Next-Generation Payment Ecosystem</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">
    <style>
        :root {
            --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --secondary-gradient: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            --accent-gradient: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            --success-gradient: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            --dark-bg: #0f172a;
            --darker-bg: #0a0f1f;
            --card-bg: rgba(30, 41, 59, 0.8);
            --card-bg-solid: #1e293b;
            --glass-bg: rgba(255, 255, 255, 0.05);
            --glass-border: rgba(255, 255, 255, 0.1);
            --light-text: #f1f5f9;
            --gray-text: #94a3b8;
            --highlight: #60a5fa;
            --border-color: #334155;
            --shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
            --glow: 0 0 20px rgba(96, 165, 250, 0.3);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        }
        
        body {
            background-color: var(--dark-bg);
            color: var(--light-text);
            line-height: 1.6;
            overflow-x: hidden;
            background-image: 
                radial-gradient(circle at 20% 30%, rgba(102, 126, 234, 0.15) 0%, transparent 20%),
                radial-gradient(circle at 80% 70%, rgba(118, 75, 162, 0.1) 0%, transparent 20%);
        }
        
        .container {
            width: 100%;
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 30px;
        }
        
        /* Header & Navigation */
        header {
            background: var(--card-bg);
            backdrop-filter: blur(20px);
            padding: 22px 0;
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            border-bottom: 1px solid var(--glass-border);
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo-container {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .logo-icon {
            width: 50px;
            height: 50px;
            background: var(--accent-gradient);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            color: white;
            font-weight: bold;
        }
        
        .logo-text {
            display: flex;
            flex-direction: column;
        }
        
        .sinhala-logo {
            font-family: 'Noto Sans Sinhala', 'Iskoola Pota', sans-serif;
            font-size: 2.2rem;
            background: var(--primary-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 800;
            line-height: 1;
        }
        
        .english-logo {
            font-size: 1.3rem;
            font-weight: 600;
            color: var(--gray-text);
            letter-spacing: 1px;
        }
        
        nav {
            display: flex;
            align-items: center;
            gap: 40px;
        }
        
        .nav-links {
            display: flex;
            list-style: none;
            gap: 35px;
        }
        
        .nav-links a {
            color: var(--light-text);
            text-decoration: none;
            font-weight: 500;
            font-size: 1.05rem;
            position: relative;
            padding: 5px 0;
            transition: color 0.3s;
        }
        
        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--accent-gradient);
            transition: width 0.3s;
        }
        
        .nav-links a:hover {
            color: var(--highlight);
        }
        
        .nav-links a:hover::after {
            width: 100%;
        }
        
        .auth-buttons {
            display: flex;
            gap: 15px;
        }
        
        .btn {
            padding: 12px 28px;
            border-radius: 10px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            border: none;
            font-size: 1rem;
            letter-spacing: 0.5px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        
        .btn-primary {
            background: var(--primary-gradient);
            color: white;
            box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
        }
        
        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.6);
        }
        
        .btn-outline {
            background: transparent;
            color: var(--light-text);
            border: 2px solid var(--border-color);
        }
        
        .btn-outline:hover {
            border-color: var(--highlight);
            color: var(--highlight);
            box-shadow: 0 4px 15px rgba(96, 165, 250, 0.2);
        }
        
        .btn-accent {
            background: var(--accent-gradient);
            color: var(--dark-bg);
            font-weight: 700;
            box-shadow: 0 4px 15px rgba(79, 172, 254, 0.4);
        }
        
        .btn-accent:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(79, 172, 254, 0.6);
        }
        
        .btn-success {
            background: var(--success-gradient);
            color: var(--dark-bg);
            font-weight: 700;
        }
        
        .btn-success:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(67, 233, 123, 0.6);
        }
        
        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        /* Hero Section */
        .hero {
            padding: 160px 0 100px;
            position: relative;
            overflow: hidden;
        }
        
        .hero-content {
            max-width: 800px;
            position: relative;
            z-index: 2;
        }
        
        .hero-badge {
            display: inline-block;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            padding: 8px 20px;
            border-radius: 50px;
            font-size: 0.9rem;
            font-weight: 600;
            margin-bottom: 30px;
            color: var(--highlight);
        }
        
        .hero h1 {
            font-size: 3.8rem;
            margin-bottom: 25px;
            line-height: 1.1;
            background: linear-gradient(to right, #f1f5f9, #94a3b8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .hero h1 span {
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .hero p {
            font-size: 1.3rem;
            color: var(--gray-text);
            margin-bottom: 45px;
            max-width: 700px;
            line-height: 1.7;
        }
        
        .hero-buttons {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
            margin-bottom: 60px;
        }
        
        .hero-stats {
            display: flex;
            gap: 50px;
            flex-wrap: wrap;
        }
        
        .stat-item {
            display: flex;
            flex-direction: column;
        }
        
        .stat-number {
            font-size: 2.5rem;
            font-weight: 800;
            background: var(--primary-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            line-height: 1;
        }
        
        .stat-label {
            font-size: 0.9rem;
            color: var(--gray-text);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 8px;
        }
        
        .hero-visual {
            position: absolute;
            right: 0;
            top: 50%;
            transform: translateY(-50%);
            width: 500px;
            height: 500px;
            background: radial-gradient(circle, rgba(79, 172, 254, 0.2) 0%, transparent 70%);
            border-radius: 50%;
            filter: blur(40px);
            z-index: 1;
        }
        
        /* Payment Portal Section */
        .payment-portal {
            padding: 100px 0;
        }
        
        .section-header {
            text-align: center;
            margin-bottom: 70px;
        }
        
        .section-badge {
            display: inline-block;
            background: var(--accent-gradient);
            color: var(--dark-bg);
            padding: 6px 18px;
            border-radius: 50px;
            font-size: 0.9rem;
            font-weight: 700;
            margin-bottom: 20px;
        }
        
        .section-title {
            font-size: 3rem;
            margin-bottom: 20px;
            background: linear-gradient(to right, #f1f5f9, #cbd5e1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .section-subtitle {
            font-size: 1.2rem;
            color: var(--gray-text);
            max-width: 700px;
            margin: 0 auto;
            line-height: 1.7;
        }
        
        .portal-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 40px;
            margin-top: 50px;
        }
        
        .portal-card {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 50px 40px;
            border: 1px solid var(--glass-border);
            transition: all 0.4s;
            position: relative;
            overflow: hidden;
            z-index: 1;
        }
        
        .portal-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: var(--primary-gradient);
            z-index: 2;
        }
        
        .portal-card:nth-child(2)::before {
            background: var(--secondary-gradient);
        }
        
        .portal-card:nth-child(3)::before {
            background: var(--accent-gradient);
        }
        
        .portal-card:hover {
            transform: translateY(-15px);
            box-shadow: var(--shadow), var(--glow);
            border-color: var(--highlight);
        }
        
        .portal-icon {
            width: 80px;
            height: 80px;
            background: var(--glass-bg);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            margin-bottom: 30px;
            color: var(--highlight);
        }
        
        .portal-card h3 {
            font-size: 1.8rem;
            margin-bottom: 20px;
            color: var(--light-text);
        }
        
        .portal-card p {
            color: var(--gray-text);
            margin-bottom: 30px;
            line-height: 1.7;
        }
        
        .portal-features {
            list-style: none;
            margin-bottom: 35px;
        }
        
        .portal-features li {
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 10px;
            color: var(--gray-text);
        }
        
        .portal-features li i {
            color: var(--highlight);
        }
        
        /* Features Section */
        .features {
            padding: 100px 0;
            background: var(--darker-bg);
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 40px;
            margin-top: 50px;
        }
        
        .feature-card {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 40px;
            border: 1px solid var(--glass-border);
            transition: all 0.4s;
        }
        
        .feature-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow);
            border-color: var(--highlight);
        }
        
        .feature-icon {
            width: 70px;
            height: 70px;
            background: var(--glass-bg);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            margin-bottom: 25px;
            color: var(--highlight);
        }
        
        .feature-card h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: var(--light-text);
        }
        
        .feature-card p {
            color: var(--gray-text);
            line-height: 1.7;
        }
        
        /* Payment Places */
        .payment-places {
            padding: 100px 0;
        }
        
        .places-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 40px;
            margin-top: 50px;
        }
        
        .place-card {
            background: var(--card-bg);
            border-radius: 20px;
            overflow: hidden;
            border: 1px solid var(--glass-border);
            transition: all 0.4s;
        }
        
        .place-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow);
        }
        
        .place-image {
            width: 100%;
            height: 250px;
            object-fit: cover;
        }
        
        .place-content {
            padding: 35px;
        }
        
        .place-badge {
            display: inline-block;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            padding: 5px 15px;
            border-radius: 50px;
            font-size: 0.8rem;
            font-weight: 600;
            margin-bottom: 15px;
            color: var(--highlight);
        }
        
        .place-name {
            font-family: 'Noto Sans Sinhala', 'Iskoola Pota', sans-serif;
            font-size: 2rem;
            margin-bottom: 15px;
            background: var(--primary-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 700;
        }
        
        .place-desc {
            color: var(--gray-text);
            line-height: 1.7;
            margin-bottom: 25px;
        }
        
        .place-features {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 20px;
        }
        
        .place-feature {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            padding: 5px 12px;
            border-radius: 50px;
            font-size: 0.85rem;
            color: var(--gray-text);
        }
        
        /* Vision & Research */
        .vision-research {
            padding: 100px 0;
            background: var(--darker-bg);
        }
        
        .vision-content, .research-content {
            background: var(--card-bg);
            border-radius: 25px;
            padding: 70px;
            margin-bottom: 60px;
            border: 1px solid var(--glass-border);
            position: relative;
            overflow: hidden;
        }
        
        .vision-content::before, .research-content::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: var(--primary-gradient);
        }
        
        .research-content::before {
            background: var(--secondary-gradient);
        }
        
        .vision-content h2, .research-content h2 {
            font-size: 2.5rem;
            margin-bottom: 30px;
            background: linear-gradient(to right, #f1f5f9, #cbd5e1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .vision-content p, .research-content p {
            color: var(--gray-text);
            line-height: 1.8;
            margin-bottom: 25px;
            font-size: 1.1rem;
        }
        
        .research-highlights {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        
        .research-item {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: 15px;
            padding: 30px;
        }
        
        .research-item h4 {
            font-size: 1.3rem;
            margin-bottom: 15px;
            color: var(--light-text);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .research-item h4 i {
            color: var(--highlight);
        }
        
        .research-item p {
            color: var(--gray-text);
            font-size: 1rem;
            margin-bottom: 0;
        }
        
        /* Reviews Section */
        .reviews {
            padding: 100px 0;
        }
        
        .reviews-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 40px;
            margin-top: 50px;
        }
        
        .review-card {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 40px;
            border: 1px solid var(--glass-border);
            transition: all 0.4s;
        }
        
        .review-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow);
            border-color: var(--highlight);
        }
        
        .review-header {
            display: flex;
            align-items: center;
            margin-bottom: 25px;
        }
        
        .review-avatar {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            object-fit: cover;
            margin-right: 20px;
            border: 3px solid var(--glass-border);
        }
        
        .review-info {
            flex: 1;
        }
        
        .review-name {
            font-weight: 700;
            font-size: 1.1rem;
            color: var(--light-text);
        }
        
        .review-location {
            color: var(--gray-text);
            font-size: 0.9rem;
            margin-top: 5px;
        }
        
        .review-rating {
            color: #fbbf24;
            margin-top: 5px;
            font-size: 0.9rem;
        }
        
        .review-text {
            color: var(--light-text);
            line-height: 1.8;
            font-style: italic;
            margin-bottom: 25px;
            position: relative;
            padding-left: 20px;
            border-left: 3px solid var(--glass-border);
        }
        
        .review-date {
            color: var(--gray-text);
            font-size: 0.85rem;
        }
        
        /* Card Details & Recharge */
        .card-details-recharge {
            padding: 100px 0;
            background: var(--darker-bg);
        }
        
        .forms-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(450px, 1fr));
            gap: 60px;
            margin-top: 50px;
        }
        
        .form-card {
            background: var(--card-bg);
            border-radius: 25px;
            padding: 50px;
            border: 1px solid var(--glass-border);
        }
        
        .form-card h3 {
            font-size: 2rem;
            margin-bottom: 40px;
            background: linear-gradient(to right, #f1f5f9, #cbd5e1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .form-card h3 i {
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .form-group {
            margin-bottom: 30px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 12px;
            font-weight: 600;
            color: var(--light-text);
        }
        
        .form-control {
            width: 100%;
            padding: 18px 25px;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: 12px;
            color: var(--light-text);
            font-size: 1rem;
            transition: all 0.3s;
        }
        
        .form-control:focus {
            outline: none;
            border-color: var(--highlight);
            box-shadow: 0 0 0 3px rgba(96, 165, 250, 0.1);
        }
        
        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
        }
        
        .form-footer {
            margin-top: 40px;
            padding-top: 30px;
            border-top: 1px solid var(--glass-border);
        }
        
        .conversion-box {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: 15px;
            padding: 25px;
            margin-top: 20px;
        }
        
        .conversion-rate {
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
            color: var(--gray-text);
        }
        
        .conversion-total {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--light-text);
            padding-top: 15px;
            border-top: 1px solid var(--glass-border);
        }
        
        /* Footer */
        footer {
            background: var(--card-bg-solid);
            padding: 100px 0 50px;
            border-top: 1px solid var(--glass-border);
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 60px;
            margin-bottom: 70px;
        }
        
        .footer-brand {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        .footer-logo {
            font-size: 2.2rem;
            font-weight: 800;
            background: var(--primary-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .footer-tagline {
            color: var(--gray-text);
            line-height: 1.7;
            font-size: 1.1rem;
        }
        
        .footer-social {
            display: flex;
            gap: 20px;
            margin-top: 30px;
        }
        
        .social-icon {
            width: 50px;
            height: 50px;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3rem;
            color: var(--gray-text);
            transition: all 0.3s;
        }
        
        .social-icon:hover {
            color: var(--highlight);
            border-color: var(--highlight);
            transform: translateY(-5px);
        }
        
        .footer-links h4, .footer-contact h4 {
            font-size: 1.3rem;
            margin-bottom: 30px;
            color: var(--light-text);
        }
        
        .footer-links ul {
            list-style: none;
        }
        
        .footer-links li {
            margin-bottom: 18px;
        }
        
        .footer-links a {
            color: var(--gray-text);
            text-decoration: none;
            transition: color 0.3s;
            font-size: 1.05rem;
        }
        
        .footer-links a:hover {
            color: var(--highlight);
        }
        
        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 15px;
            margin-bottom: 25px;
            color: var(--gray-text);
        }
        
        .contact-item i {
            color: var(--highlight);
            font-size: 1.2rem;
            margin-top: 3px;
        }
        
        .copyright {
            text-align: center;
            padding-top: 50px;
            border-top: 1px solid var(--glass-border);
            color: var(--gray-text);
            font-size: 0.9rem;
        }
        
        /* Responsive Design */
        @media (max-width: 1200px) {
            .hero h1 {
                font-size: 3.2rem;
            }
            
            .section-title {
                font-size: 2.5rem;
            }
            
            .hero-visual {
                width: 400px;
                height: 400px;
            }
        }
        
        @media (max-width: 992px) {
            .nav-links {
                display: none;
            }
            
            .mobile-menu {
                display: block;
            }
            
            .hero h1 {
                font-size: 2.8rem;
            }
            
            .forms-container {
                grid-template-columns: 1fr;
            }
            
            .vision-content, .research-content {
                padding: 50px 30px;
            }
        }
        
        @media (max-width: 768px) {
            .container {
                padding: 0 20px;
            }
            
            .hero {
                padding: 140px 0 80px;
            }
            
            .hero h1 {
                font-size: 2.4rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
            
            .hero-buttons {
                flex-direction: column;
            }
            
            .btn {
                width: 100%;
            }
            
            .portal-grid, .features-grid, .places-grid, .reviews-container {
                grid-template-columns: 1fr;
            }
            
            .section-title {
                font-size: 2.2rem;
            }
            
            .form-row {
                grid-template-columns: 1fr;
            }
            
            .hero-visual {
                display: none;
            }
        }
        
        @media (max-width: 576px) {
            .hero h1 {
                font-size: 2rem;
            }
            
            .section-title {
                font-size: 1.8rem;
            }
            
            .portal-card, .feature-card, .place-content, .review-card, .form-card {
                padding: 30px;
            }
            
            .footer-content {
                grid-template-columns: 1fr;
                gap: 40px;
            }
        }
        
        /* Animations */
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }
        
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .animate-on-scroll {
            opacity: 0;
            transform: translateY(40px);
            transition: opacity 0.8s, transform 0.8s;
        }
        
        .animate-on-scroll.visible {
            opacity: 1;
            transform: translateY(0);
        }
        
        .floating {
            animation: float 6s ease-in-out infinite;
        }
        
        /* Security Badges */
        .security-badges {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin-top: 40px;
        }
        
        .security-badge {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            padding: 10px 20px;
            border-radius: 50px;
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 0.9rem;
            color: var(--gray-text);
        }
        
        .security-badge i {
            color: var(--highlight);
        }
        
        /* Highlight */
        .highlight {
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 700;
        }
        
        /* Loading Animation */
        .loading-spinner {
            display: none;
            width: 40px;
            height: 40px;
            border: 4px solid var(--glass-bg);
            border-top: 4px solid var(--highlight);
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin: 0 auto;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <!-- Header & Navigation -->
    <header>
        <div class="container header-container">
            <div class="logo-container">
                <div class="logo-icon">IP</div>
                <div class="logo-text">
                    <div class="sinhala-logo">ඊසුරු පේ</div>
                    <div class="english-logo">ISURUPAY</div>
                </div>
            </div>
            
            <nav>
                <ul class="nav-links">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#portal">Portal</a></li>
                    <li><a href="#features">Features</a></li>
                    <li><a href="#places">Partners</a></li>
                    <li><a href="#vision">Vision</a></li>
                    <li><a href="#reviews">Reviews</a></li>
                </ul>
                
                <div class="auth-buttons">
                    <button class="btn btn-outline"><i class="fas fa-sign-in-alt"></i> Sign In</button>
                    <button class="btn btn-primary"><i class="fas fa-user-plus"></i> Get Started</button>
                </div>
                
                <div class="mobile-menu">
                    <i class="fas fa-bars"></i>
                </div>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content animate-on-scroll">
                <div class="hero-badge"><i class="fas fa-bolt"></i> NEXT-GEN PAYMENTS</div>
                <h1>Universal Payment System <span>Powered by USDT</span></h1>
                <p>IsuruPay seamlessly integrates Visa, Mastercard, Amex, and cryptocurrency payments through USDT—creating a unified, borderless financial ecosystem with unprecedented security and minimal fees.</p>
                
                <div class="hero-buttons">
                    <button class="btn btn-accent"><i class="fas fa-rocket"></i> Launch Dashboard</button>
                    <button class="btn btn-outline"><i class="fas fa-play-circle"></i> Watch Demo</button>
                </div>
                
                <div class="hero-stats">
                    <div class="stat-item">
                        <div class="stat-number">99.9%</div>
                        <div class="stat-label">Uptime</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">0.5%</div>
                        <div class="stat-label">Avg. Fee</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">2.5M+</div>
                        <div class="stat-label">Users</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">140+</div>
                        <div class="stat-label">Countries</div>
                    </div>
                </div>
                
                <div class="security-badges">
                    <div class="security-badge"><i class="fas fa-shield-alt"></i> PCI DSS Level 1</div>
                    <div class="security-badge"><i class="fas fa-lock"></i> AES-256 Encryption</div>
                    <div class="security-badge"><i class="fas fa-fingerprint"></i> Biometric Auth</div>
                </div>
            </div>
            
            <div class="hero-visual floating"></div>
        </div>
    </section>

    <!-- Payment Portal Section -->
    <section class="payment-portal" id="portal">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-badge">UNIVERSAL PAYMENT GATEWAY</div>
                <h2 class="section-title">All Payments Converge on USDT</h2>
                <p class="section-subtitle">Convert any payment method—crypto, Visa, Mastercard, or Amex—into USDT for seamless, stable transactions across our global network.</p>
            </div>
            
            <div class="portal-grid">
                <div class="portal-card animate-on-scroll">
                    <div class="portal-icon"><i class="fab fa-bitcoin"></i></div>
                    <h3>Crypto to USDT Portal</h3>
                    <p>Convert 50+ cryptocurrencies to USDT instantly with industry-leading rates. Our smart routing algorithm finds the best exchange rates across multiple liquidity pools.</p>
                    
                    <ul class="portal-features">
                        <li><i class="fas fa-check"></i> Support for BTC, ETH, SOL, ADA, DOGE</li>
                        <li><i class="fas fa-check"></i> 0.1% conversion fee (first time free)</li>
                        <li><i class="fas fa-check"></i> Instant settlement (< 2 minutes)</li>
                        <li><i class="fas fa-check"></i> Multi-signature security</li>
                    </ul>
                    
                    <button class="btn btn-primary"><i class="fas fa-exchange-alt"></i> Convert Crypto</button>
                </div>
                
                <div class="portal-card animate-on-scroll" style="animation-delay: 0.2s;">
                    <div class="portal-icon"><i class="fas fa-credit-card"></i></div>
                    <h3>Card to USDT Gateway</h3>
                    <p>Use your Visa, Mastercard, or American Express to purchase USDT directly. Our system automatically converts fiat to stablecoin with complete regulatory compliance.</p>
                    
                    <ul class="portal-features">
                        <li><i class="fas fa-check"></i> All major cards accepted</li>
                        <li><i class="fas fa-check"></i> 1.5% processing fee (lower than competitors)</li>
                        <li><i class="fas fa-check"></i> 3D Secure authentication</li>
                        <li><i class="fas fa-check"></i> Instant card verification</li>
                    </ul>
                    
                    <button class="btn btn-primary"><i class="fas fa-plus-circle"></i> Add Payment Method</button>
                </div>
                
                <div class="portal-card animate-on-scroll" style="animation-delay: 0.4s;">
                    <div class="portal-icon"><i class="fas fa-wallet"></i></div>
                    <h3>Smart Wallet Recharge</h3>
                    <p>Top up your IsuruPay wallet from any source—crypto exchange, bank transfer, or debit card. Enjoy one-click recharge with predictive balance management.</p>
                    
                    <ul class="portal-features">
                        <li><i class="fas fa-check"></i> Auto-recharge at threshold</li>
                        <li><i class="fas fa-check"></i> Batch transaction optimization</li>
                        <li><i class="fas fa-check"></i> 24/7 customer support</li>
                        <li><i class="fas fa-check"></i> Tax reporting tools included</li>
                    </ul>
                    
                    <button class="btn btn-primary"><i class="fas fa-battery-three-quarters"></i> Recharge Now</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-badge">WHY ISURUPAY?</div>
                <h2 class="section-title">Engineered for 2025 and Beyond</h2>
                <p class="section-subtitle">Designed by PhD-level UI/UX specialists with scientifically optimized color psychology, cognitive load reduction, and accessibility-first principles.</p>
            </div>
            
            <div class="features-grid">
                <div class="feature-card animate-on-scroll">
                    <div class="feature-icon"><i class="fas fa-user-shield"></i></div>
                    <h3>Quantum-Resistant Security</h3>
                    <p>Post-quantum cryptography algorithms protect your transactions against future threats. Multi-party computation ensures no single point of failure.</p>
                </div>
                
                <div class="feature-card animate-on-scroll" style="animation-delay: 0.1s;">
                    <div class="feature-icon"><i class="fas fa-chart-line"></i></div>
                    <h3>Predictive Fee Optimization</h3>
                    <p>AI-powered fee prediction engine saves you up to 40% on transaction costs by timing conversions during optimal market conditions.</p>
                </div>
                
                <div class="feature-card animate-on-scroll" style="animation-delay: 0.2s;">
                    <div class="feature-icon"><i class="fas fa-bolt"></i></div>
                    <h3>Sub-Second Settlement</h3>
                    <p>Leveraging Layer-2 solutions and optimized blockchain routing for near-instant settlement, even during network congestion.</p>
                </div>
                
                <div class="feature-card animate-on-scroll" style="animation-delay: 0.3s;">
                    <div class="feature-icon"><i class="fas fa-globe-americas"></i></div>
                    <h3>Global Compliance Framework</h3>
                    <p>Automated regulatory compliance across 140+ jurisdictions. Real-time KYC/AML screening with privacy-preserving technology.</p>
                </div>
                
                <div class="feature-card animate-on-scroll" style="animation-delay: 0.4s;">
                    <div class="feature-icon"><i class="fas fa-robot"></i></div>
                    <h3>AI-Powered Fraud Detection</h3>
                    <p>Neural network-based anomaly detection identifies suspicious patterns with 99.97% accuracy, reducing false positives by 80%.</p>
                </div>
                
                <div class="feature-card animate-on-scroll" style="animation-delay: 0.5s;">
                    <div class="feature-icon"><i class="fas fa-infinity"></i></div>
                    <h3>Zero-Downtime Architecture</h3>
                    <p>Multi-region active-active deployment ensures 99.99% uptime. Seamless failover with no interruption to user transactions.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Payment Places -->
    <section class="payment-places" id="places">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-badge">SRI LANKAN PARTNERS</div>
                <h2 class="section-title">Experience IsuruPay Locally</h2>
                <p class="section-subtitle">From supermarkets to traditional shops, experience the convenience of USDT payments at these trusted local partners.</p>
            </div>
            
            <div class="places-grid">
                <div class="place-card animate-on-scroll">
                    <img src="https://img.freepik.com/free-photo/happy-female-cashier-scanning-grocery-items_171337-2418.jpg?semt=ais_hybrid&w=740&q=80" alt="Supermarket" class="place-image">
                    <div class="place-content">
                        <div class="place-badge">5% CASHBACK</div>
                        <div class="place-name">සුපිරිමාර්කට් අක්කා</div>
                        <p class="place-desc">Sri Lanka's fastest-growing supermarket chain now accepts USDT payments through IsuruPay. Experience contactless checkout and exclusive member benefits.</p>
                        
                        <div class="place-features">
                            <div class="place-feature">QR Code Payments</div>
                            <div class="place-feature">Instant Settlement</div>
                            <div class="place-feature">Loyalty Integration</div>
                        </div>
                    </div>
                </div>
                
                <div class="place-card animate-on-scroll" style="animation-delay: 0.2s;">
                    <img src="https://i.ytimg.com/vi/Wq-JwHf4NWA/hq720.jpg?sqp=-oaymwEhCK4FEIIDSFryq4qpAxMIARUAAAAAGAElAADIQj0AgKJD&rs=AOn4CLBgjeYFHNygvF2ou5CqXsGQKqjhqg" alt="Kottu Shop" class="place-image">
                    <div class="place-content">
                        <div class="place-badge">FREE DRINK</div>
                        <div class="place-name">කොත්තු කඩ අයියා</div>
                        <p class="place-desc">Authentic Sri Lankan street food experience with modern payment convenience. Pay with USDT and enjoy traditional flavors with a digital twist.</p>
                        
                        <div class="place-features">
                            <div class="place-feature">Order Ahead</div>
                            <div class="place-feature">Table Payments</div>
                            <div class="place-feature">Digital Receipts</div>
                        </div>
                    </div>
                </div>
                
                <div class="place-card animate-on-scroll" style="animation-delay: 0.4s;">
                    <img src="https://cdn.shopify.com/s/files/1/0683/1800/3511/files/kalamkari_karagiri_480x480.jpg?v=1689048794" alt="Saree Shop" class="place-image">
                    <div class="place-content">
                        <div class="place-badge">10% DISCOUNT</div>
                        <div class="place-name">මකල් සාරි කඩ</div>
                        <p class="place-desc">Traditional saree shop embracing digital payments. Pay with USDT for exquisite handloom sarees and receive exclusive digital-only discounts.</p>
                        
                        <div class="place-features">
                            <div class="place-feature">Virtual Try-On</div>
                            <div class="place-feature">Digital Catalog</div>
                            <div class="place-feature">Layaway Plans</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Vision & Research -->
    <section class="vision-research" id="vision">
        <div class="container">
            <div class="vision-content animate-on-scroll">
                <h2>Our Vision: Financial Singularity</h2>
                <p>IsuruPay is pioneering the convergence of traditional finance, cryptocurrency, and quantum computing to create the world's first truly universal payment system. We envision a future where financial borders cease to exist, where value transfer is instantaneous regardless of geography, currency, or even dimension.</p>
                
                <p>By establishing USDT as the universal settlement layer, we're building the infrastructure for a new financial paradigm—one where micropayments enable new business models, where cross-border transactions cost less than sending an email, and where financial inclusion becomes a reality for the 1.7 billion unbanked individuals worldwide.</p>
                
                <p>Our 2030 roadmap includes the integration of Central Bank Digital Currencies (CBDCs), decentralized identity protocols, and programmable money that can autonomously execute complex financial agreements based on real-world conditions.</p>
            </div>
            
            <div class="research-content animate-on-scroll" style="animation-delay: 0.2s;">
                <h2><i class="fas fa-atom"></i> Quantum & Interdimensional Research</h2>
                <p>IsuruPay's Quantum Computing Division is breaking new ground in financial technology that could redefine commerce across parallel universes and extraterrestrial civilizations.</p>
                
                <div class="research-highlights">
                    <div class="research-item">
                        <h4><i class="fas fa-project-diagram"></i> Quantum Entanglement Payments</h4>
                        <p>Developing transaction verification using quantum entanglement—enabling theoretically instantaneous settlement across any distance with perfect security.</p>
                    </div>
                    
                    <div class="research-item">
                        <h4><i class="fas fa-universal-access"></i> Multiverse Exchange Protocols</h4>
                        <p>Creating algorithms to calculate exchange rates between parallel universes based on differential physics constants and temporal displacement factors.</p>
                    </div>
                    
                    <div class="research-item">
                        <h4><i class="fas fa-user-alien"></i> Non-Terrestrial Payment Systems</h4>
                        <p>Designing payment protocols compatible with non-human consciousness patterns and alternative biochemistries for future interspecies commerce.</p>
                    </div>
                    
                    <div class="research-item">
                        <h4><i class="fas fa-hourglass-half"></i> Temporal Arbitrage Detection</h4>
                        <p>Building systems to identify and prevent financial manipulation across parallel timelines, ensuring temporal financial stability.</p>
                    </div>
                </div>
                
                <p style="margin-top: 40px;">While these applications may seem speculative today, our research in quantum-resistant cryptography and non-local computation is already delivering tangible security benefits for current IsuruPay users, future-proofing our platform against threats that don't yet exist.</p>
            </div>
        </div>
    </section>

    <!-- Card Details & Recharge -->
    <section class="card-details-recharge">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-badge">ACCOUNT MANAGEMENT</div>
                <h2 class="section-title">Secure Financial Control Panel</h2>
                <p class="section-subtitle">Manage your payment methods, recharge your wallet, and configure automated financial rules from our secure dashboard.</p>
            </div>
            
            <div class="forms-container">
                <div class="form-card animate-on-scroll">
                    <h3><i class="fas fa-credit-card"></i> Add Payment Method</h3>
                    <form id="card-form">
                        <div class="form-group">
                            <label for="card-number">Card Number</label>
                            <input type="text" id="card-number" class="form-control" placeholder="1234 5678 9012 3456" maxlength="19">
                        </div>
                        
                        <div class="form-row">
                            <div class="form-group">
                                <label for="expiry">Expiry Date</label>
                                <input type="text" id="expiry" class="form-control" placeholder="MM/YY">
                            </div>
                            
                            <div class="form-group">
                                <label for="cvv">CVV Security Code</label>
                                <input type="password" id="cvv" class="form-control" placeholder="•••" maxlength="4">
                            </div>
                        </div>
                        
                        <div class="form-group">
                            <label for="cardholder">Cardholder Name</label>
                            <input type="text" id="cardholder" class="form-control" placeholder="As shown on card">
                        </div>
                        
                        <div class="form-group">
                            <label for="card-type">Card Network</label>
                            <select id="card-type" class="form-control">
                                <option value="visa">Visa</option>
                                <option value="mastercard">Mastercard</option>
                                <option value="amex">American Express</option>
                                <option value="discover">Discover</option>
                                <option value="unionpay">UnionPay</option>
                            </select>
                        </div>
                        
                        <div class="form-footer">
                            <button type="submit" class="btn btn-primary" style="width: 100%;">
                                <i class="fas fa-shield-alt"></i> Securely Save Card
                            </button>
                            <p style="text-align: center; margin-top: 15px; color: var(--gray-text); font-size: 0.9rem;">
                                <i class="fas fa-lock"></i> Your data is encrypted with AES-256 and never stored on our servers
                            </p>
                        </div>
                    </form>
                </div>
                
                <div class="form-card animate-on-scroll" style="animation-delay: 0.2s;">
                    <h3><i class="fab fa-bitcoin"></i> Crypto Recharge Portal</h3>
                    <form id="crypto-form">
                        <div class="form-group">
                            <label for="crypto-type">Select Cryptocurrency</label>
                            <select id="crypto-type" class="form-control">
                                <option value="btc">Bitcoin (BTC)</option>
                                <option value="eth">Ethereum (ETH)</option>
                                <option value="usdt">Tether (USDT)</option>
                                <option value="usdc">USD Coin (USDC)</option>
                                <option value="sol">Solana (SOL)</option>
                                <option value="ada">Cardano (ADA)</option>
                                <option value="xrp">Ripple (XRP)</option>
                                <option value="doge">Dogecoin (DOGE)</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="crypto-amount">Amount to Convert</label>
                            <div style="display: flex; gap: 10px;">
                                <input type="number" id="crypto-amount" class="form-control" placeholder="0.00" step="0.0001" min="0">
                                <select id="crypto-unit" class="form-control" style="width: 100px;">
                                    <option value="crypto">Crypto</option>
                                    <option value="usd">USD</option>
                                    <option value="lkr">LKR</option>
                                    <option value="eur">EUR</option>
                                </select>
                            </div>
                        </div>
                        
                        <div class="form-group">
                            <label for="wallet-address">Your Wallet Address</label>
                            <input type="text" id="wallet-address" class="form-control" placeholder="0x71C7656EC7ab88b098defB751B7401B5f6d8976F">
                            <p style="margin-top: 8px; color: var(--gray-text); font-size: 0.85rem;">
                                <i class="fas fa-exclamation-triangle"></i> Ensure this address supports the selected cryptocurrency
                            </p>
                        </div>
                        
                        <div class="conversion-box">
                            <div class="conversion-rate">
                                <span>Current Rate</span>
                                <span id="rate-display">1 BTC = 62,450.30 USDT</span>
                            </div>
                            <div class="conversion-rate">
                                <span>Network Fee</span>
                                <span id="fee-display">0.0005 BTC</span>
                            </div>
                            <div class="conversion-total">
                                <span>You Will Receive</span>
                                <span id="usdt-amount" style="background: var(--accent-gradient); -webkit-background-clip: text; -webkit-text-fill-color: transparent;">0.00 USDT</span>
                            </div>
                        </div>
                        
                        <div class="form-footer">
                            <button type="submit" class="btn btn-accent" style="width: 100%;">
                                <i class="fas fa-paper-plane"></i> Initiate Crypto Transfer
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Reviews Section -->
    <section class="reviews" id="reviews">
        <div class="container">
            <div class="section-header animate-on-scroll">
                <div class="section-badge">USER TESTIMONIALS</div>
                <h2 class="section-title">Trusted by Millions Worldwide</h2>
                <p class="section-subtitle">See what our global community of users, merchants, and financial institutions have to say about the IsuruPay experience.</p>
            </div>
            
            <div class="reviews-container">
                <!-- Review 1 -->
                <div class="review-card animate-on-scroll">
                    <div class="review-header">
                        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRNdG0SMw81PpZm9sKK3_YzQw_giUtggtNRSQ&s" alt="User" class="review-avatar">
                        <div class="review-info">
                            <div class="review-name">User 9999554666645</div>
                            <div class="review-location">San Francisco, USA</div>
                            <div class="review-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <div class="review-text">
                        "As a crypto investor since 2016, I've tried every payment gateway. IsuruPay is the first that genuinely bridges traditional finance with digital assets seamlessly. The ability to pay with USDT at physical stores through their partner network is revolutionary. Customer support is phenomenal—24/7 live chat with actual experts who understand both crypto and traditional finance."
                    </div>
                    <div class="review-date">Verified Transaction • March 15, 2025</div>
                </div>
                
                <!-- Review 2 -->
                <div class="review-card animate-on-scroll" style="animation-delay: 0.1s;">
                    <div class="review-header">
                        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTTm5lorUw-Ldxzj59jtDFqxbA9lCyxw6Syjw&s" alt="User" class="review-avatar">
                        <div class="review-info">
                            <div class="review-name">User 78451236987</div>
                            <div class="review-location">Singapore</div>
                            <div class="review-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                            </div>
                        </div>
                    </div>
                    <div class="review-text">
                        "Our e-commerce business processes $50K+ monthly across borders. IsuruPay reduced our payment processing fees from 3.5% to 0.9% average. The dashboard analytics are enterprise-grade—real-time settlement tracking, automated tax reporting, and predictive cash flow analysis. The API documentation is exceptional; our developers integrated it in two days. This is what fintech should be."
                    </div>
                    <div class="review-date">Business Account • February 28, 2025</div>
                </div>
                
                <!-- Review 3 -->
                <div class="review-card animate-on-scroll" style="animation-delay: 0.2s;">
                    <div class="review-header">
                        <img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBxITEhUTExMVFhUXGBgaGBgYFxcYFxcXFxgYFxoXHRcYHSggGB4lGxUYITEhJSkrLi4uFx8zODMtNygtLisBCgoKDg0OGhAQGy0lHyYtLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLf/AABEIAPsAyQMBIgACEQEDEQH/xAAcAAACAwEBAQEAAAAAAAAAAAAEBQIDBgEABwj/xAA/EAABAwIDBQYEBAQGAQUAAAABAAIRAyEEEjEFQVFhcQYTIoGRoTKxwfAUUtHhFSNCggczYqLC8ZJDU3Ky4v/EABoBAAIDAQEAAAAAAAAAAAAAAAIDAAEEBQb/xAAqEQACAgEEAQQCAgIDAAAAAAAAAQIRAwSSITFBEyJRYQUycYGR4RQjQv/aAAwDAQACEQMRAD8A12zWgGU5dWEWSSiwx8kRTJWqSsRB0i95J3qltdzTqrxWEwgnvJcVVFthza03KHrvM2Qhq+KB7IhvFSgd1njXKvouOpUWtC9PkoWEhoMoPFM3cVfJA5pbWr3HQ24XFvvmqQTAsHXzON/hJa4bweaMqZpMcj9PoPVJdrVDQqjED/LdDaomwGgfzG49BzTilVs1zTmaYIIIn/8AQhRMppeC3C4NxMkn73r1SoAcpNxwv68Fc3aFNtMukAgfDoSd1tT0QdPHU2tbJ1gzIILje35jroELnyEsfBx7j9+Sx3bPbeSq1oPwtJ8ytPj9r04GoMm0GwEgmF8r7S1w/EubpdrekkT6GUE5qXCGY4OLtn0LYrXNotmczm36kyfmtDQfLgEnw1L+TSMz/lz/AHQNOpTfD4cjxRonKkhMrbHFOrGiZ4MyQYSPF16Yu+qyeBc35SnlLHUw3NmbHEG3qlyY2KYYaQ4LzWAaLF7U7f0WOLKeao6QAGXv1vJ5CU97O7XNdpLmuY78jmuaQNx8Wvkl2FTG9IQLqjE12yGm5RFR4AkpesUnOiRRXUoh7gi/wLeCpwrocje8CttkVGRwmJa5pjch246TAWfoY1wJRWDry77gLY8dHMjqVKkOKmIXcPXnggc95K8cUNyHaM9QKIIdIRVKrn5QldfFDio0ahgluouOfL0VOPBayK6Gz6w0U21QkbsbcawUZUxgbE6H16jj9+YuNIOE9zoYmreEFiGeIToTI+RHXeqa+1aLYzVGt6mPn8kDtTtNhmtnvGuPIkpcpJD4xb8Bu1QxjTnGcQZAEyDbpG7zHELGbMxpo1DSa5xpXLWi5YInKTynXpN7obHdpXVGmnSDoJu9wE8YF4jhr5JN/Fu5aWtcJcIcLE+br/ZKTLI2PjjSNLtPtEILXRlJjT8u+/OEvwW3CKje7FycrY1y7zw3eqx2IxZLjmsRbSI5XXqGLqNMsJB0tr05IUXaPqGCw0szugC2YkzAaM8TxIBP/j+ZfNdoB3fOqEEAvJPLMcw9kbQ2y6IJPG5mSddd/VQxuKNRmdp+Ew4ECDMgG3mP7lCM+gM2zGFpim3M4920EzGcRDRvdfyC0WDwwAb3x7x+8G7ZOsM0F9LL5jsfaLgGui1MOhpkjMdIE9fVcz/aR77TAO5tpn3v5/qW75Jt+D6vtLtVQw7Cxga53AXaJ3Q20zu5hYnan3S/WcXMZJyg7m9fvlS74kwxt4pzB8Nz1RPUa/5g2T/dCe2HF7S0WdoWjZ4/wDff2+h9NGM8kYy4JCS2uX0XMf2qe25lZMCDJG/l1AM+4Kzge3WITutpOBeGg5ntkkSQAQN5AB00jqky17TQYtOq0n1THlST56FzH9psTdEOeR0DQCPgiX9v8W4AZ8hG8Bsv6zOvZIUEW9GucP9x+oQtyq1nxuA9/wCCH4WH+guUvZ9Bw/7R2G0DY/8AuGQSd5IE66mYWiwHiJjyRmt0I/Oy+Q4LEtc5hIEAw6Y0P4aJ8+0W2/Km7Hq2Zt7pHyFK9Jz0+juV66LjC4fFYjQHUHpzBBSPHYgstmud4vI3ahZ/B+JCwCXO1klp+YJ/ELQ8C8W0k7SP1CrqI44x3Rf8AwP4qyTypSi65/wCDF9Jv1rK8mD2vbNjX+dlH8R75/wDccf8AM1SX96adR8NfqEDmUOWUiv8An3N3K+P0/wBj3C2LeLcumwjtUZ4UuWqIPFv8oNgccieqNw9vU9VMXyDtHqXxGfsfsj14NSlNL2A0KzqwJeec8lO7hg4SVBwyDZtQAbGUDXwxmOX9EXxC0yeiV4/Ex81PI0/IjzFWn3delIbuM9JOnVE8K8q2zv3OcT0EAAD6+8JbxLEBt89UHs1GZv8AFUHF5e3+0OQA05zqahjVbE8s5J1Hg2LsaRcHTrFCOxfaq5h64eTMwDO6PcPX6JRjONiAG6DpS/3KVk3j0mmrOjqPl5Uo4Yt7eLf/AEH0VfiP/wBFwZ61f0bdF3SOzjjzOp6mT+pP7lXuJSUlYrW4Y4srhHpA+HyPKJyP/9k=" alt="User" class="review-avatar">
                        <div class="review-info">
                            <div class="review-name">User 24587123654</div>
                            <div class="review-location">Colombo, Sri Lanka</div>
                            <div class="review-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <div class="review-text">
                        "සුපිරිමාර්කට් අක්කා වල ඊසුරු පේ භාවිතා කරන්න පුළුවන් කියලා දැනගත්තම මට ගොඩක් සතුටක්. අපේ රටේ digital payments වැඩි දියුණු කරගන්න ඕනි. IsuruPay සමග මගේ small business එකට ගොඩක් ප්‍රයෝජන තියෙනවා. ගනුදෙනු කියන්නේ seconds කින් වෙනවා, bank charges නෑ, තව 5% cashback එකත් තියෙනවා."
                    </div>
                    <div class="review-date">Local Merchant • January 12, 2025</div>
                </div>
                
                <!-- Review 4 -->
                <div class="review-card animate-on-scroll" style="animation-delay: 0.3s;">
                    <div class="review-header">
                        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTuFjHF3FArlfYyFQwkruuzgDWczLa-Sjxzjg&s" alt="User" class="review-avatar">
                        <div class="review-info">
                            <div class="review-name">User 36789124503</div>
                            <div class="review-location">London, UK</div>
                            <div class="review-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <div class="review-text">
                        "The security features alone are worth the switch. After experiencing credit card fraud twice last year, IsuruPay's biometric authentication and transaction whitelisting give me peace of mind. The USDT stability is perfect for my freelance work with international clients—no more worrying about currency fluctuations eating into my earnings. The mobile app is beautifully designed and actually intuitive."
                    </div>
                    <div class="review-date">Freelancer • April 3, 2025</div>
                </div>
                
                <!-- Review 5 -->
                <div class="review-card animate-on-scroll" style="animation-delay: 0.4s;">
                    <div class="review-header">
                        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSa69CaCRHWXwosWOP6Ag_0PGAD88dE5MUzSQ&s" alt="User" class="review-avatar">
                        <div class="review-info">
                            <div class="review-name">User 51234678901</div>
                            <div class="review-location">Tokyo, Japan</div>
                            <div class="review-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                            </div>
                        </div>
                    </div>
                    <div class="review-text">
                        "As someone who frequently travels between Japan, Singapore, and the US for business, IsuruPay has simplified my financial life dramatically. One wallet, multiple currencies, instant conversion at better rates than banks. The travel features are exceptional—automatic currency detection, emergency fund locking, and SIM card integration. The only improvement I'd suggest is more Asian language support in the app interface."
                    </div>
                    <div class="review-date">Frequent Traveler • March 22, 2025</div>
                </div>
                
                <!-- Review 6 -->
                <div class="review-card animate-on-scroll" style="animation-delay: 0.5s;">
                    <div class="review-header">
                        <img src="https://randomuser.me/api/portraits/women/65.jpg" alt="User" class="review-avatar">
                        <div class="review-info">
                            <div class="review-name">Maria Rodriguez</div>
                            <div class="review-location">Barcelona, Spain</div>
                            <div class="review-rating">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <div class="review-text">
                        "Our family restaurant switched to IsuruPay six months ago, and it transformed our operations. International tourists love paying with crypto, locals appreciate the low fees, and we save hours on reconciliation. The inventory integration automatically tracks which menu items correlate with payment methods—incredible business intelligence. Revenue is up 18% since switching, partly from tourists who specifically seek crypto-friendly establishments."
                    </div>
                    <div class="review-date">Business Owner • February 8, 2025</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-brand">
                    <div class="footer-logo">IsuruPay</div>
                    <p class="footer-tagline">The universal payment layer bridging traditional finance with the digital economy through USDT stability and cutting-edge technology.</p>
                    
                    <div class="footer-social">
                        <a href="#" class="social-icon"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-linkedin"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-telegram"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-github"></i></a>
                    </div>
                </div>
                
                <div class="footer-links">
                    <h4>Platform</h4>
                    <ul>
                        <li><a href="#home">Home</a></li>
                        <li><a href="#portal">Payment Portal</a></li>
                        <li><a href="#features">Technology</a></li>
                        <li><a href="#places">Local Partners</a></li>
                        <li><a href="#vision">Research</a></li>
                        <li><a href="#reviews">Testimonials</a></li>
                    </ul>
                </div>
                
                <div class="footer-links">
                    <h4>Resources</h4>
                    <ul>
                        <li><a href="#">API Documentation</a></li>
                        <li><a href="#">Developer Portal</a></li>
                        <li><a href="#">Security Whitepaper</a></li>
                        <li><a href="#">Compliance Center</a></li>
                        <li><a href="#">Merchant Toolkit</a></li>
                        <li><a href="#">Help Center</a></li>
                    </ul>
                </div>
                
                <div class="footer-contact">
                    <h4>Contact Us</h4>
                    <div class="contact-item">
                        <i class="fas fa-envelope"></i>
                        <div>
                            <div style="font-weight: 600;">Support</div>
                            <div>support@isurupay.com</div>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <i class="fas fa-phone"></i>
                        <div>
                            <div style="font-weight: 600;">Global Support</div>
                            <div>+94 11 234 5678</div>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <i class="fas fa-map-marker-alt"></i>
                        <div>
                            <div style="font-weight: 600;">Headquarters</div>
                            <div>IsuruPay Tower, Colombo 03<br>Sri Lanka</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2025 IsuruPay Technologies. All rights reserved. | USDT is a stablecoin pegged to the US Dollar issued by Tether Limited.</p>
                <p style="margin-top: 15px; font-size: 0.85rem;">IsuruPay is regulated by the Central Bank of Sri Lanka (License No. FSP-2025-001) and complies with international financial regulations including FATF recommendations.</p>
            </div>
        </div>
    </footer>

    <script>
        // Intersection Observer for scroll animations
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, {
            threshold: 0.1,
            rootMargin: '0px 0px -100px 0px'
        });

        // Observe all animate-on-scroll elements
        document.querySelectorAll('.animate-on-scroll').forEach(el => {
            observer.observe(el);
        });

        // Mobile menu toggle
        document.querySelector('.mobile-menu').addEventListener('click', function() {
            const navLinks = document.querySelector('.nav-links');
            navLinks.style.display = navLinks.style.display === 'flex' ? 'none' : 'flex';
            if (navLinks.style.display === 'flex') {
                navLinks.style.flexDirection = 'column';
                navLinks.style.position = 'absolute';
                navLinks.style.top = '100%';
                navLinks.style.left = '0';
                navLinks.style.width = '100%';
                navLinks.style.backgroundColor = 'var(--card-bg)';
                navLinks.style.padding = '30px';
                navLinks.style.borderTop = '1px solid var(--glass-border)';
                navLinks.style.boxShadow = '0 20px 40px rgba(0, 0, 0, 0.3)';
            }
        });

        // Crypto conversion calculator
        const cryptoAmountInput = document.getElementById('crypto-amount');
        const cryptoTypeSelect = document.getElementById('crypto-type');
        const cryptoUnitSelect = document.getElementById('crypto-unit');
        const usdtAmountSpan = document.getElementById('usdt-amount');
        const rateDisplay = document.getElementById('rate-display');
        const feeDisplay = document.getElementById('fee-display');

        // Crypto exchange rates (example)
        const exchangeRates = {
            btc: 62450.30,
            eth: 3280.50,
            usdt: 1.00,
            usdc: 1.00,
            sol: 102.75,
            ada: 0.52,
            xrp: 0.62,
            doge: 0.15
        };

        // Network fees (example)
        const networkFees = {
            btc: 0.0005,
            eth: 0.005,
            usdt: 10,
            usdc: 10,
            sol: 0.01,
            ada: 2,
            xrp: 0.2,
            doge: 5
        };

        function updateConversion() {
            const cryptoType = cryptoTypeSelect.value;
            const amount = parseFloat(cryptoAmountInput.value) || 0;
            const unit = cryptoUnitSelect.value;
            
            let cryptoAmount = amount;
            
            // Convert to crypto if input is in fiat
            if (unit !== 'crypto') {
                // Simplified conversion rates for fiat
                const fiatRates = {
                    usd: 1,
                    lkr: 300,
                    eur: 0.92
                };
                const fiatRate = fiatRates[unit] || 1;
                cryptoAmount = amount / exchangeRates[cryptoType] * fiatRate;
            }
            
            const rate = exchangeRates[cryptoType];
            const usdtAmount = cryptoAmount * rate;
            
            // Apply network fee
            const fee = networkFees[cryptoType];
            const usdtAfterFee = usdtAmount - (fee * rate);
            
            // Update displays
            rateDisplay.textContent = `1 ${cryptoType.toUpperCase()} = ${rate.toFixed(2)} USDT`;
            feeDisplay.textContent = `${fee} ${cryptoType.toUpperCase()}`;
            usdtAmountSpan.textContent = `${usdtAfterFee.toFixed(2)} USDT`;
        }

        // Event listeners for conversion calculator
        cryptoAmountInput.addEventListener('input', updateConversion);
        cryptoTypeSelect.addEventListener('change', updateConversion);
        cryptoUnitSelect.addEventListener('change', updateConversion);

        // Initialize conversion display
        updateConversion();

        // Form submission handlers
        document.getElementById('card-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Show loading state
            const submitBtn = this.querySelector('button[type="submit"]');
            const originalText = submitBtn.innerHTML;
            submitBtn.innerHTML = '<div class="loading-spinner"></div>';
            submitBtn.disabled = true;
            
            // Simulate API call
            setTimeout(() => {
                alert('Card successfully added! Your payment method is now available for use.');
                this.reset();
                submitBtn.innerHTML = originalText;
                submitBtn.disabled = false;
            }, 1500);
        });

        document.getElementById('crypto-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Show loading state
            const submitBtn = this.querySelector('button[type="submit"]');
            const originalText = submitBtn.innerHTML;
            submitBtn.innerHTML = '<div class="loading-spinner"></div>';
            submitBtn.disabled = true;
            
            // Simulate API call
            setTimeout(() => {
                alert('Crypto transfer initiated! You will receive a confirmation email with transaction details. Estimated completion: 2-5 minutes.');
                this.reset();
                updateConversion();
                submitBtn.innerHTML = originalText;
                submitBtn.disabled = false;
            }, 1500);
        });

        // Smooth scrolling for navigation
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if (targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if (targetElement) {
                    // Close mobile menu if open
                    const navLinks = document.querySelector('.nav-links');
                    if (window.innerWidth <= 992 && navLinks.style.display === 'flex') {
                        navLinks.style.display = 'none';
                    }
                    
                    window.scrollTo({
                        top: targetElement.offsetTop - 100,
                        behavior: 'smooth'
                    });
                }
            });
        });

        // Initialize animations on page load
        window.addEventListener('DOMContentLoaded', () => {
            // Add floating animation to elements
            const floatingElements = document.querySelectorAll('.portal-card, .feature-card');
            floatingElements.forEach((el, index) => {
                el.style.animationDelay = `${index * 0.1}s`;
            });
        });
    </script>
</body>
</html>
