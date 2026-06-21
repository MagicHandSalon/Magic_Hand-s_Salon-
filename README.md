<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MAGIC HAND'S SALON - Vidisha | Sourabh Sen</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 50%, #0f0f0f 100%);
            color: #fff;
            min-height: 100vh;
        }

        .container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }

        /* Header */
        header {
            background: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(10px);
            padding: 15px 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            border-bottom: 2px solid #d4af37;
        }

        nav { display: flex; justify-content: space-between; align-items: center; }

        .logo {
            font-size: 1.6rem;
            font-weight: bold;
            color: #d4af37;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .nav-links {
            display: flex;
            gap: 25px;
            list-style: none;
            align-items: center;
        }

        .nav-links a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            font-size: 0.9rem;
        }

        .nav-links a:hover { color: #d4af37; }

        .call-btn {
            background: linear-gradient(45deg, #d4af37, #f0c040);
            color: #000;
            padding: 8px 18px;
            border-radius: 25px;
            text-decoration: none;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.9rem;
        }

        .admin-btn {
            background: transparent;
            border: 2px solid #d4af37;
            color: #d4af37;
            padding: 8px 18px;
            border-radius: 25px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s;
        }

        .admin-btn:hover {
            background: #d4af37;
            color: #000;
        }

        /* Hero Section */
        .hero {
            margin-top: 70px;
            padding: 80px 0 60px;
            text-align: center;
            background: radial-gradient(circle at center, rgba(212, 175, 55, 0.15) 0%, transparent 70%);
        }

        .hero h1 {
            font-size: 3.5rem;
            background: linear-gradient(45deg, #d4af37, #f0c040, #d4af37);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            letter-spacing: 2px;
        }

        .subtitle { font-size: 1.8rem; color: #d4af37; margin-bottom: 15px; letter-spacing: 5px; }

        .tagline { font-size: 1.2rem; color: #ccc; font-style: italic; margin-bottom: 10px; }

        .tagline-2 { font-size: 1rem; color: #d4af37; letter-spacing: 3px; text-transform: uppercase; margin-bottom: 30px; }

        .owner-badge {
            display: inline-flex;
            align-items: center;
            gap: 15px;
            background: rgba(212, 175, 55, 0.1);
            border: 2px solid #d4af37;
            padding: 15px 30px;
            border-radius: 50px;
            margin: 20px 0;
        }

        .owner-info h3 { color: #d4af37; font-size: 1.3rem; }
        .owner-info p { color: #aaa; font-size: 0.9rem; }

        .location-badge {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: rgba(212, 175, 55, 0.1);
            padding: 12px 25px;
            border-radius: 50px;
            margin-top: 20px;
            border: 1px solid rgba(212, 175, 55, 0.3);
            color: #ccc;
        }

        .contact-hero {
            display: flex;
            gap: 20px;
            justify-content: center;
            margin-top: 25px;
            flex-wrap: wrap;
        }

        .contact-hero a {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 12px 25px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            transition: transform 0.3s;
        }

        .contact-hero a:hover { transform: scale(1.05); }

        .call-hero { background: linear-gradient(45deg, #d4af37, #f0c040); color: #000; }
        .whatsapp-hero { background: linear-gradient(45deg, #25d366, #128c7e); color: #fff; }

        /* Info Cards */
        .info-section { padding: 60px 0; }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }

        .info-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(212, 175, 55, 0.2);
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            transition: all 0.3s;
        }

        .info-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(212, 175, 55, 0.15);
            border-color: #d4af37;
        }

        .info-card i { font-size: 2.5rem; color: #d4af37; margin-bottom: 15px; }
        .info-card h3 { margin-bottom: 10px; color: #d4af37; }
        .info-card p { color: #aaa; line-height: 1.6; }

        .status-open { color: #4ade80; font-weight: bold; }
        .status-closed { color: #ef4444; font-weight: bold; }
        .phone-big { font-size: 1.5rem; color: #d4af37; font-weight: bold; letter-spacing: 2px; }

        /* Services */
        .services-section { padding: 80px 0; background: rgba(0, 0, 0, 0.3); }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 15px;
            color: #d4af37;
            width: 100%;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 100px;
            height: 3px;
            background: linear-gradient(90deg, transparent, #d4af37, transparent);
            margin: 15px auto 0;
        }

        .section-subtitle { text-align: center; color: #888; margin-bottom: 50px; font-style: italic; }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }

        .service-item {
            background: rgba(255, 255, 255, 0.03);
            padding: 35px 25px;
            border-radius: 15px;
            text-align: center;
            border: 1px solid rgba(212, 175, 55, 0.2);
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }

        .service-item:hover {
            background: rgba(212, 175, 55, 0.05);
            border-color: #d4af37;
            transform: scale(1.05);
        }

        .service-item i { font-size: 2.5rem; color: #d4af37; margin-bottom: 15px; }
        .service-item h3 { color: #fff; margin-bottom: 8px; }
        .service-item p { color: #888; font-size: 0.9rem; }

        /* Booking Section */
        .booking-section { padding: 80px 0; }

        .booking-form {
            max-width: 600px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.03);
            padding: 40px;
            border-radius: 20px;
            border: 1px solid rgba(212, 175, 55, 0.2);
        }

        .form-group { margin-bottom: 25px; }
        .form-group label { display: block; margin-bottom: 8px; color: #d4af37; font-weight: 500; }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 15px;
            border: 1px solid rgba(212, 175, 55, 0.3);
            background: rgba(0, 0, 0, 0.5);
            color: #fff;
            border-radius: 10px;
            font-size: 1rem;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #d4af37;
        }

        .form-group input::placeholder { color: #666; }

        .btn {
            width: 100%;
            padding: 15px;
            background: linear-gradient(45deg, #d4af37, #f0c040);
            color: #000;
            border: none;
            border-radius: 10px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(212, 175, 55, 0.4);
        }

        /* Alert */
        .alert {
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 20px;
            display: none;
        }

        .alert-success { background: rgba(74, 222, 128, 0.2); border: 1px solid #4ade80; color: #4ade80; }
        .alert-error { background: rgba(239, 68, 68, 0.2); border: 1px solid #ef4444; color: #ef4444; }

        .tuesday-warning {
            background: rgba(239, 68, 68, 0.1);
            border: 1px solid rgba(239, 68, 68, 0.3);
            color: #fca5a5;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 25px;
            text-align: center;
            font-weight: 500;
        }

        /* Contact Bar */
        .contact-bar {
            background: linear-gradient(90deg, rgba(212, 175, 55, 0.1), rgba(212, 175, 55, 0.2), rgba(212, 175, 55, 0.1));
            padding: 40px 0;
            text-align: center;
            border-top: 1px solid rgba(212, 175, 55, 0.3);
            border-bottom: 1px solid rgba(212, 175, 55, 0.3);
        }

        .contact-bar h2 { color: #d4af37; margin-bottom: 20px; font-size: 2rem; }

        .contact-options {
            display: flex;
            justify-content: center;
            gap: 30px;
            flex-wrap: wrap;
            margin-top: 20px;
        }

        .contact-option {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 15px 30px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.2rem;
            transition: transform 0.3s;
        }

        .contact-option:hover { transform: scale(1.05); }
        .contact-option.call { background: linear-gradient(45deg, #d4af37, #f0c040); color: #000; }
        .contact-option.whatsapp { background: linear-gradient(45deg, #25d366, #128c7e); color: #fff; }

        /* Map Section */
        .map-section { padding: 80px 0; background: rgba(0, 0, 0, 0.3); }

        .map-container {
            width: 100%;
            height: 400px;
            border-radius: 20px;
            overflow: hidden;
            border: 2px solid rgba(212, 175, 55, 0.3);
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
        }

        .map-container iframe { width: 100%; height: 100%; border: none; }

        /* Footer */
        footer {
            background: rgba(0, 0, 0, 0.8);
            padding: 50px 0 30px;
            border-top: 2px solid #d4af37;
        }

        .footer-content {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-section { flex: 1; min-width: 250px; }

        .footer-section h4 {
            color: #d4af37;
            margin-bottom: 20px;
            font-size: 1.2rem;
            border-bottom: 2px solid rgba(212, 175, 55, 0.3);
            padding-bottom: 10px;
        }

        .footer-section p, .footer-section a {
            color: #aaa;
            text-decoration: none;
            line-height: 2;
            display: block;
        }

        .footer-section a:hover { color: #d4af37; }
        .footer-section .phone { font-size: 1.3rem; color: #d4af37; font-weight: bold; }

        .copyright {
            color: #666;
            padding-top: 30px;
            border-top: 1px solid rgba(212, 175, 55, 0.2);
            text-align: center;
        }

        .tagline-footer { color: #d4af37; font-style: italic; margin-top: 10px; }

        /* ADMIN PANEL STYLES */
        .admin-panel {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.95);
            z-index: 10000;
            overflow-y: auto;
            padding: 20px;
        }

        .admin-panel.active { display: block; }

        .admin-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px;
            background: rgba(212, 175, 55, 0.1);
            border-bottom: 2px solid #d4af37;
            margin-bottom: 30px;
            border-radius: 15px;
        }

        .admin-header h2 { color: #d4af37; font-size: 1.8rem; }

        .close-admin {
            background: #ef4444;
            color: #fff;
            border: none;
            padding: 10px 20px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: bold;
            font-size: 1rem;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .stat-card {
            background: rgba(212, 175, 55, 0.1);
            border: 1px solid rgba(212, 175, 55, 0.3);
            border-radius: 15px;
            padding: 25px;
            text-align: center;
        }

        .stat-card h3 { color: #d4af37; font-size: 2rem; margin-bottom: 5px; }
        .stat-card p { color: #aaa; }

        .appointments-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            background: rgba(255, 255, 255, 0.03);
            border-radius: 15px;
            overflow: hidden;
        }

        .appointments-table th {
            background: rgba(212, 175, 55, 0.2);
            color: #d4af37;
            padding: 15px;
            text-align: left;
            font-weight: 600;
        }

        .appointments-table td {
            padding: 15px;
            border-bottom: 1px solid rgba(212, 175, 55, 0.1);
            color: #ccc;
        }

        .appointments-table tr:hover { background: rgba(212, 175, 55, 0.05); }

        .status-badge {
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: bold;
        }

        .status-pending { background: rgba(234, 179, 8, 0.2); color: #eab308; border: 1px solid #eab308; }
        .status-confirmed { background: rgba(74, 222, 128, 0.2); color: #4ade80; border: 1px solid #4ade80; }
        .status-completed { background: rgba(59, 130, 246, 0.2); color: #3b82f6; border: 1px solid #3b82f6; }
        .status-cancelled { background: rgba(239, 68, 68, 0.2); color: #ef4444; border: 1px solid #ef4444; }

        .action-btn {
            padding: 6px 12px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 0.8rem;
            margin-right: 5px;
            transition: all 0.3s;
        }

        .confirm-btn { background: #22c55e; color: #fff; }
        .complete-btn { background: #3b82f6; color: #fff; }
        .cancel-btn { background: #ef4444; color: #fff; }
        .delete-btn { background: #6b7280; color: #fff; }

        .action-btn:hover { opacity: 0.8; transform: scale(1.05); }

        .empty-state {
            text-align: center;
            padding: 60px 20px;
            color: #666;
        }

        .empty-state i { font-size: 4rem; color: #d4af37; margin-bottom: 20px; }

        .search-box {
            width: 100%;
            max-width: 400px;
            padding: 12px 20px;
            border: 1px solid rgba(212, 175, 55, 0.3);
            background: rgba(0, 0, 0, 0.5);
            color: #fff;
            border-radius: 10px;
            margin-bottom: 20px;
            font-size: 1rem;
        }

        .search-box:focus { outline: none; border-color: #d4af37; }

        .filter-buttons {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 8px 16px;
            border: 1px solid rgba(212, 175, 55, 0.3);
            background: transparent;
            color: #d4af37;
            border-radius: 20px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .filter-btn.active, .filter-btn:hover {
            background: #d4af37;
            color: #000;
        }

        .export-btn {
            background: linear-gradient(45deg, #d4af37, #f0c040);
            color: #000;
            border: none;
            padding: 12px 25px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: bold;
            margin-bottom: 20px;
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }

        .export-btn:hover { transform: translateY(-2px); box-shadow: 0 5px 20px rgba(212, 175, 55, 0.3); }

        /* Mobile Menu */
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: #d4af37;
            font-size: 1.5rem;
            cursor: pointer;
        }

        @media (max-width: 768px) {
            .nav-links { display: none; position: absolute; top: 70px; left: 0; right: 0; background: rgba(0,0,0,0.95); flex-direction: column; padding: 20px; border-bottom: 2px solid #d4af37; }
            .nav-links.active { display: flex; }
            .mobile-menu-btn { display: block; }
            .hero h1 { font-size: 2.2rem; }
            .hero .subtitle { font-size: 1.2rem; }
            .info-grid { grid-template-columns: 1fr; }
            .booking-form { padding: 25px; }
            .contact-options { flex-direction: column; align-items: center; }
            .appointments-table { font-size: 0.85rem; }
            .appointments-table th, .appointments-table td { padding: 10px 8px; }
            .action-btn { padding: 4px 8px; font-size: 0.75rem; margin-right: 2px; }
            .stats-grid { grid-template-columns: repeat(2, 1fr); }
        }

        ::-webkit-scrollbar { width: 10px; }
        ::-webkit-scrollbar-track { background: #0a0a0a; }
        ::-webkit-scrollbar-thumb { background: #d4af37; border-radius: 5px; }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <div class="container">
            <nav>
                <div class="logo">
                    <i class="fas fa-magic"></i> MAGIC HAND'S SALON
                </div>
                <ul class="nav-links" id="navLinks">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#services">Services</a></li>
                    <li><a href="#booking">Book Now</a></li>
                    <li><a href="#location">Location</a></li>
                    <li><a href="#contact">Contact</a></li>
                    <li><a href="tel:+917509883834" class="call-btn"><i class="fas fa-phone"></i> Call</a></li>
                    <li><button class="admin-btn" onclick="openAdmin()"><i class="fas fa-calendar-check"></i> Appointments</button></li>
                </ul>
                <button class="mobile-menu-btn" onclick="toggleMenu()">
                    <i class="fas fa-bars"></i>
                </button>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <h1>MAGIC HAND'S SALON</h1>
                <div class="subtitle">SALON</div>
                <p class="tagline">"Style That Speaks, Confidence That Stays"</p>
                <p class="tagline-2">Look Good, Feel Great</p>
                
                <div class="owner-badge">
                    <div class="owner-info">
                        <h3>Sourabh Sen</h3>
                        <p>Professional Stylist</p>
                    </div>
                </div>

                <div class="location-badge">
                    <i class="fas fa-map-marker-alt" style="color: #d4af37;"></i>
                    <span>In front of Godavari Green, Puranpura Link Road 5, Vidisha, MP</span>
                </div>

                <div class="contact-hero">
                    <a href="tel:+917509883834" class="call-hero">
                        <i class="fas fa-phone"></i> 75098 83834
                    </a>
                    <a href="https://wa.me/917509883834" class="whatsapp-hero" target="_blank">
                        <i class="fab fa-whatsapp"></i> WhatsApp
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Info Section -->
    <section class="info-section">
        <div class="container">
            <div class="info-grid">
                <div class="info-card">
                    <i class="fas fa-clock"></i>
                    <h3>Opening Hours</h3>
                    <p>Opens: 10:00 AM</p>
                    <p>Closes: 6:30 PM</p>
                    <p id="status-text" class="status-open">Checking status...</p>
                </div>
                
                <div class="info-card">
                    <i class="fas fa-calendar-week"></i>
                    <h3>Working Days</h3>
                    <p>Open: All Days Except Tuesday</p>
                    <p style="color: #ef4444; font-weight: bold;">Closed: Tuesday</p>
                    <p id="today-status">Checking...</p>
                </div>
                
                <div class="info-card">
                    <i class="fas fa-phone-alt"></i>
                    <h3>Contact Us</h3>
                    <p class="phone-big">75098 83834</p>
                    <p>Sourabh Sen</p>
                    <p>Call or WhatsApp</p>
                </div>
                
                <div class="info-card">
                    <i class="fas fa-map-marked-alt"></i>
                    <h3>Location</h3>
                    <p>Vidisha, Madhya Pradesh</p>
                    <p>India</p>
                    <p>Easy to Find</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services-section" id="services">
        <div class="container">
            <h2 class="section-title">Our Services</h2>
            <p class="section-subtitle">Professional grooming by Sourabh Sen</p>
            <div class="services-grid">
                <div class="service-item">
                    <i class="fas fa-cut"></i>
                    <h3>Hair Cut</h3>
                    <p>Classic & Modern Styles</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-user-tie"></i>
                    <h3>Beard Styling</h3>
                    <p>Beard Shaping & Grooming</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-spa"></i>
                    <h3>Facial</h3>
                    <p>Skin Care Treatment</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-air-freshener"></i>
                    <h3>Hair Spa</h3>
                    <p>Deep Conditioning</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-hand-sparkles"></i>
                    <h3>Waxing</h3>
                    <p>Smooth & Clean</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-spray-can"></i>
                    <h3>Hair Colour</h3>
                    <p>Coloring & Highlights</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-wind"></i>
                    <h3>Hair Styling</h3>
                    <p>Professional Styling</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Booking Section -->
    <section class="booking-section" id="booking">
        <div class="container">
            <h2 class="section-title">Book Your Appointment</h2>
            <p class="section-subtitle">Call 75098 83834 or book online</p>
            
            <div class="booking-form">
                <div id="alert-box" class="alert"></div>
                
                <div class="tuesday-warning">
                    <i class="fas fa-exclamation-triangle"></i>
                    We are closed every Tuesday. Please select another day.
                </div>

                <form id="bookingForm">
                    <div class="form-group">
                        <label for="name">Full Name *</label>
                        <input type="text" id="name" name="name" placeholder="Enter your full name" required>
                    </div>

                    <div class="form-group">
                        <label for="phone">Phone Number *</label>
                        <input type="tel" id="phone" name="phone" placeholder="Enter your phone number" required>
                    </div>

                    <div class="form-group">
                        <label for="service">Select Service *</label>
                        <select id="service" name="service" required>
                            <option value="">Choose a service...</option>
                            <option value="haircut">Hair Cut</option>
                            <option value="beard">Beard Styling</option>
                            <option value="facial">Facial</option>
                            <option value="hairspa">Hair Spa</option>
                            <option value="waxing">Waxing</option>
                            <option value="colour">Hair Colour</option>
                            <option value="styling">Hair Styling</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label for="date">Preferred Date *</label>
                        <input type="date" id="date" name="date" required>
                    </div>

                    <div class="form-group">
                        <label for="time">Preferred Time *</label>
                        <select id="time" name="time" required>
                            <option value="">Select time...</option>
                            <option value="10:00">10:00 AM</option>
                            <option value="10:30">10:30 AM</option>
                            <option value="11:00">11:00 AM</option>
                            <option value="11:30">11:30 AM</option>
                            <option value="12:00">12:00 PM</option>
                            <option value="12:30">12:30 PM</option>
                            <option value="13:00">01:00 PM</option>
                            <option value="13:30">01:30 PM</option>
                            <option value="14:00">02:00 PM</option>
                            <option value="14:30">02:30 PM</option>
                            <option value="15:00">03:00 PM</option>
                            <option value="15:30">03:30 PM</option>
                            <option value="16:00">04:00 PM</option>
                            <option value="16:30">04:30 PM</option>
                            <option value="17:00">05:00 PM</option>
                            <option value="17:30">05:30 PM</option>
                            <option value="18:00">06:00 PM</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label for="notes">Special Requests (Optional)</label>
                        <textarea id="notes" name="notes" rows="3" placeholder="Any specific requirements..."></textarea>
                    </div>

                    <button type="submit" class="btn">
                        <i class="fas fa-calendar-check"></i> Book Appointment
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- Contact Bar -->
    <section class="contact-bar" id="contact">
        <div class="container">
            <h2><i class="fas fa-headset"></i> Contact Sourabh Sen</h2>
            <p style="color: #aaa; margin-bottom: 10px;">Magic Hand's Salon, Vidisha</p>
            <div class="contact-options">
                <a href="tel:+917509883834" class="contact-option call">
                    <i class="fas fa-phone-alt"></i> 75098 83834
                </a>
                <a href="https://wa.me/917509883834" class="contact-option whatsapp" target="_blank">
                    <i class="fab fa-whatsapp"></i> WhatsApp Chat
                </a>
            </div>
        </div>
    </section>

    <!-- Map Section -->
    <section class="map-section" id="location">
        <div class="container">
            <h2 class="section-title">Find Us Here</h2>
            <p class="section-subtitle">In front of Godavari Green, Puranpura Link Road 5</p>
            <div class="map-container">
                <iframe 
                    src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3666.2923456789!2d78.3800!3d23.5236!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMjPCsDMxJzI0LjkiTiA3OMKwMjInNDguMCJF!5e0!3m2!1sen!2sin!4v1234567890"
                    allowfullscreen="" 
                    loading="lazy" 
                    referrerpolicy="no-referrer-when-downgrade">
                </iframe>
            </div>
            <p style="text-align: center; margin-top: 20px; color: #aaa;">
                <i class="fas fa-map-pin" style="color: #d4af37;"></i> 
                In front of Godavari Green, Puranpura Link Road 5, Vidisha, Madhya Pradesh, India
            </p>
            <p style="text-align: center; margin-top: 10px; color: #d4af37; font-weight: bold;">
                <i class="fas fa-phone"></i> Call for directions: 75098 83834
            </p>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h4>MAGIC HAND'S SALON</h4>
                    <p>Your trusted salon in Vidisha</p>
                    <p>Quality grooming by Sourabh Sen</p>
                    <p style="margin-top: 15px; font-style: italic; color: #d4af37;">"Style That Speaks, Confidence That Stays"</p>
                </div>
                <div class="footer-section">
                    <h4>Quick Links</h4>
                    <a href="#home">Home</a>
                    <a href="#services">Services</a>
                    <a href="#booking">Book Now</a>
                    <a href="#location">Location</a>
                </div>
                <div class="footer-section">
                    <h4>Contact Info</h4>
                    <a href="tel:+917509883834" class="phone"><i class="fas fa-phone"></i> 75098 83834</a>
                    <a href="https://wa.me/917509883834"><i class="fab fa-whatsapp"></i> WhatsApp</a>
                    <p style="margin-top: 10px;"><i class="fas fa-user"></i> Sourabh Sen - Professional Stylist</p>
                </div>
                <div class="footer-section">
                    <h4>Business Hours</h4>
                    <p>Mon, Wed-Sun: 10:00 AM - 6:30 PM</p>
                    <p style="color: #ef4444;"><i class="fas fa-times-circle"></i> Tuesday: CLOSED</p>
                    <p style="margin-top: 10px; color: #d4af37;"><i class="fas fa-map-marker-alt"></i> Vidisha, MP, India</p>
                </div>
            </div>
            <div class="copyright">
                <p> MAGIC HAND'S SALON. All rights reserved.</p>
                <p>Vidisha, Madhya Pradesh, India</p>
                <p class="tagline-footer">"Look Good, Feel Great"</p>
            </div>
        </div>
    </footer>

    <!-- ADMIN PANEL -->
    <div class="admin-panel" id="adminPanel">
        <div class="container">
            <div class="admin-header">
                <div>
                    <h2><i class="fas fa-calendar-alt"></i> Appointment Dashboard</h2>
                    <p style="color: #aaa; margin-top: 5px;">Magic Hand's Salon - Sourabh Sen</p>
                </div>
                <button class="close-admin" onclick="closeAdmin()">
                    <i class="fas fa-times"></i> Close
                </button>
            </div>

            <div class="stats-grid">
                <div class="stat-card">
                    <h3 id="totalCount">0</h3>
                    <p>Total Appointments</p>
                </div>
                <div class="stat-card">
                    <h3 id="pendingCount" style="color: #eab308;">0</h3>
                    <p>Pending</p>
                </div>
                <div class="stat-card">
                    <h3 id="confirmedCount" style="color: #4ade80;">0</h3>
                    <p>Confirmed</p>
                </div>
                <div class="stat-card">
                    <h3 id="todayCount" style="color: #d4af37;">0</h3>
                    <p>Today</p>
                </div>
            </div>

            <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 15px;">
                <div>
                    <input type="text" class="search-box" id="searchBox" placeholder="Search by name or phone..." onkeyup="filterAppointments()">
                    <div class="filter-buttons">
                        <button class="filter-btn active" onclick="filterByStatus('all')">All</button>
                        <button class="filter-btn" onclick="filterByStatus('pending')">Pending</button>
                        <button class="filter-btn" onclick="filterByStatus('confirmed')">Confirmed</button>
                        <button class="filter-btn" onclick="filterByStatus('completed')">Completed</button>
                        <button class="filter-btn" onclick="filterByStatus('cancelled')">Cancelled</button>
                    </div>
                </div>
                <button class="export-btn" onclick="exportData()">
                    <i class="fas fa-download"></i> Export Data
                </button>
            </div>

            <div id="appointmentsContainer">
                <div class="empty-state">
                    <i class="fas fa-calendar-times"></i>
                    <h3>No Appointments Yet</h3>
                    <p>Bookings will appear here when customers register.</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Initialize appointments storage
        let appointments = JSON.parse(localStorage.getItem('magicHandsAppointments')) || [];
        let currentFilter = 'all';

        // Set minimum date to today
        const dateInput = document.getElementById('date');
        const today = new Date().toISOString().split('T')[0];
        dateInput.setAttribute('min', today);

        // Check if Tuesday is selected
        dateInput.addEventListener('change', function() {
            const selectedDate = new Date(this.value);
            const dayOfWeek = selectedDate.getDay();
            
            if (dayOfWeek === 2) {
                showAlert('We are closed on Tuesdays! Please select another day.', 'error');
                this.value = '';
            }
        });

        // Form submission
        document.getElementById('bookingForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const formData = new FormData(this);
            const data = Object.fromEntries(formData);
            
            // Validate time
            const selectedTime = data.time;
            const [hours, minutes] = selectedTime.split(':').map(Number);
            const timeInMinutes = hours * 60 + minutes;
            const openTime = 10 * 60;
            const closeTime = 18 * 60 + 30;
            
            if (timeInMinutes < openTime || timeInMinutes > closeTime) {
                showAlert('Please select a time between 10:00 AM and 6:30 PM', 'error');
                return;
            }
            
            // Create appointment object
            const appointment = {
                id: Date.now(),
                name: data.name,
                phone: data.phone,
                service: data.service,
                date: data.date,
                time: data.time,
                notes: data.notes || '',
                status: 'pending',
                createdAt: new Date().toISOString()
            };

            // Save to localStorage
            appointments.push(appointment);
            localStorage.setItem('magicHandsAppointments', JSON.stringify(appointments));
            
            showAlert('Booking confirmed! Appointment ID: #' + appointment.id + '. Sourabh will contact you shortly.', 'success');
            this.reset();
            
            // Update dashboard if open
            if (document.getElementById('adminPanel').classList.contains('active')) {
                renderAppointments();
            }
        });

        function showAlert(message, type) {
            const alertBox = document.getElementById('alert-box');
            alertBox.className = `alert alert-${type}`;
            alertBox.textContent = message;
            alertBox.style.display = 'block';
            
            setTimeout(() => {
                alertBox.style.display = 'none';
            }, 6000);
        }

        // Real-time status checker
        function updateStatus() {
            const now = new Date();
            const dayOfWeek = now.getDay();
            const hours = now.getHours();
            const minutes = now.getMinutes();
            const currentTime = hours * 60 + minutes;
            
            const openTime = 10 * 60;
            const closeTime = 18 * 60 + 30;
            
            const statusText = document.getElementById('status-text');
            const todayStatus = document.getElementById('today-status');
            
            if (dayOfWeek === 2) {
                statusText.textContent = 'CLOSED TODAY (Tuesday)';
                statusText.className = 'status-closed';
                todayStatus.textContent = 'Today is Tuesday - We are Closed';
                todayStatus.style.color = '#ef4444';
            } else if (currentTime >= openTime && currentTime < closeTime) {
                statusText.textContent = 'OPEN NOW';
                statusText.className = 'status-open';
                todayStatus.textContent = 'We are Open Today!';
                todayStatus.style.color = '#4ade80';
            } else {
                statusText.textContent = 'CLOSED NOW';
                statusText.className = 'status-closed';
                todayStatus.textContent = 'Currently Closed - Opens at 10:00 AM';
                todayStatus.style.color = '#fca5a5';
            }
        }

        updateStatus();
        setInterval(updateStatus, 60000);

        // Mobile menu
        function toggleMenu() {
            const navLinks = document.getElementById('navLinks');
            navLinks.classList.toggle('active');
        }

        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                    document.getElementById('navLinks').classList.remove('active');
                }
            });
        });

        // ADMIN PANEL FUNCTIONS
        function openAdmin() {
            document.getElementById('adminPanel').classList.add('active');
            document.body.style.overflow = 'hidden';
            renderAppointments();
            updateStats();
        }

        function closeAdmin() {
            document.getElementById('adminPanel').classList.remove('active');
            document.body.style.overflow = 'auto';
        }

        function updateStats() {
            const today = new Date().toISOString().split('T')[0];
            
            document.getElementById('totalCount').textContent = appointments.length;
            document.getElementById('pendingCount').textContent = appointments.filter(a => a.status === 'pending').length;
            document.getElementById('confirmedCount').textContent = appointments.filter(a => a.status === 'confirmed').length;
            document.getElementById('todayCount').textContent = appointments.filter(a => a.date === today).length;
        }

        function renderAppointments() {
            const container = document.getElementById('appointmentsContainer');
            const searchTerm = document.getElementById('searchBox').value.toLowerCase();
            
            let filtered = appointments;
            
            // Filter by status
            if (currentFilter !== 'all') {
                filtered = filtered.filter(a => a.status === currentFilter);
            }
            
            // Filter by search
            if (searchTerm) {
                filtered = filtered.filter(a => 
                    a.name.toLowerCase().includes(searchTerm) || 
                    a.phone.includes(searchTerm)
                );
            }
            
            // Sort by date (newest first)
            filtered.sort((a, b) => new Date(b.date + 'T' + b.time) - new Date(a.date + 'T' + a.time));
            
            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="empty-state">
                        <i class="fas fa-calendar-times"></i>
                        <h3>No Appointments Found</h3>
                        <p>${appointments.length === 0 ? 'Bookings will appear here when customers register.' : 'No appointments match your filter.'}</p>
                    </div>
                `;
                return;
            }

            const serviceNames = {
                'haircut': 'Hair Cut',
                'beard': 'Beard Styling',
                'facial': 'Facial',
                'hairspa': 'Hair Spa',
                'waxing': 'Waxing',
                'colour': 'Hair Colour',
                'styling': 'Hair Styling'
            };

            let html = `
                <table class="appointments-table">
                    <thead>
                        <tr>
                            <th>ID</th>
                            <th>Name</th>
                            <th>Phone</th>
                            <th>Service</th>
                            <th>Date</th>
                            <th>Time</th>
                            <th>Status</th>
                            <th>Actions</th>
                        </tr>
                    </thead>
                    <tbody>
            `;

            filtered.forEach(app => {
                const statusClass = `status-${app.status}`;
                const statusText = app.status.charAt(0).toUpperCase() + app.status.slice(1);
                
                html += `
                    <tr>
                        <td>#${app.id.toString().slice(-4)}</td>
                        <td><strong>${app.name}</strong></td>
                        <td><a href="tel:+91${app.phone}" style="color: #d4af37; text-decoration: none;">${app.phone}</a></td>
                        <td>${serviceNames[app.service] || app.service}</td>
                        <td>${app.date}</td>
                        <td>${app.time}</td>
                        <td><span class="status-badge ${statusClass}">${statusText}</span></td>
                        <td>
                            ${app.status === 'pending' ? `<button class="action-btn confirm-btn" onclick="updateStatus(${app.id}, 'confirmed')"><i class="fas fa-check"></i></button>` : ''}
                            ${app.status === 'confirmed' ? `<button class="action-btn complete-btn" onclick="updateStatus(${app.id}, 'completed')"><i class="fas fa-cut"></i></button>` : ''}
                            ${app.status !== 'cancelled' ? `<button class="action-btn cancel-btn" onclick="updateStatus(${app.id}, 'cancelled')"><i class="fas fa-times"></i></button>` : ''}
                            <button class="action-btn delete-btn" onclick="deleteAppointment(${app.id})"><i class="fas fa-trash"></i></button>
                        </td>
                    </tr>
                `;
            });

            html += '</tbody></table>';
            container.innerHTML = html;
            updateStats();
        }

        function updateStatus(id, status) {
            const app = appointments.find(a => a.id === id);
            if (app) {
                app.status = status;
                localStorage.setItem('magicHandsAppointments', JSON.stringify(appointments));
                renderAppointments();
            }
        }

        function deleteAppointment(id) {
            if (confirm('Are you sure you want to delete this appointment?')) {
                appointments = appointments.filter(a => a.id !== id);
                localStorage.setItem('magicHandsAppointments', JSON.stringify(appointments));
                renderAppointments();
            }
        }

        function filterByStatus(status) {
            currentFilter = status;
            document.querySelectorAll('.filter-btn').forEach(btn => btn.classList.remove('active'));
            event.target.classList.add('active');
            renderAppointments();
        }

        function filterAppointments() {
            renderAppointments();
        }

        function exportData() {
            const csvContent = [
                ['ID', 'Name', 'Phone', 'Service', 'Date', 'Time', 'Status', 'Notes', 'Created At'],
                ...appointments.map(a => [
                    a.id, a.name, a.phone, a.service, a.date, a.time, a.status, a.notes, a.createdAt
                ])
            ].map(row => row.join(',')).join('\n');

            const blob = new Blob([csvContent], { type: 'text/csv' });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `magic-hands-appointments-${new Date().toISOString().split('T')[0]}.csv`;
            a.click();
            window.URL.revokeObjectURL(url);
        }

        // Close admin on Escape key
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape') closeAdmin();
        });
    </script>
</body>
</html>
