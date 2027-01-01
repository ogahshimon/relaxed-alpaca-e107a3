<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ogah Events & Business Uganda | Events, Concerts & Brand Promotion</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    /* ----- RESET & GLOBAL ----- */
    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      background-color: #ffffff;
      color: #111827;
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    a { text-decoration: none; color: inherit; }
    ul { list-style: none; }
    img { max-width: 100%; display: block; }

    .container { max-width: 1280px; margin: 0 auto; padding: 0 24px; }
    .hidden { display: none !important; }

    /* ----- TYPOGRAPHY & BUTTONS ----- */
    h1, h2, h3, h4 { font-weight: 700; line-height: 1.2; letter-spacing: -0.02em; }
    h1 { font-size: 3.5rem; }
    h2 { font-size: 2.5rem; }
    h3 { font-size: 1.5rem; }

    .btn {
      display: inline-block;
      padding: 14px 32px;
      border-radius: 40px;
      font-weight: 600;
      font-size: 1rem;
      transition: all 0.2s ease;
      cursor: pointer;
      border: none;
      font-family: inherit;
      text-align: center;
    }

    .btn-sm { padding: 10px 20px; font-size: 0.85rem; }
    .btn-full { width: 100%; display: block; }

    .btn-primary {
      background: #FF6B35;
      color: #ffffff;
      box-shadow: 0 8px 20px rgba(255, 107, 53, 0.25);
    }
    .btn-primary:hover {
      background: #e55a2b;
      transform: translateY(-2px);
      box-shadow: 0 12px 24px rgba(255, 107, 53, 0.35);
    }

    .btn-outline {
      background: transparent;
      color: #ffffff;
      border: 1.5px solid rgba(255, 255, 255, 0.6);
    }
    .btn-outline:hover { background: rgba(255, 255, 255, 0.1); border-color: #ffffff; }

    .section-title { text-align: center; margin-bottom: 48px; }
    .section-title h2 { margin-bottom: 12px; }
    .section-title p { color: #6b7280; max-width: 620px; margin: 0 auto; font-size: 1.125rem; }

    /* ----- NAVBAR ----- */
    .navbar {
      position: fixed; top: 0; left: 0; width: 100%; z-index: 1000;
      padding: 16px 0;
      transition: background 0.3s ease, box-shadow 0.3s ease;
      background: transparent;
    }
    .navbar.scrolled { background: #ffffff; box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05); }
    .navbar .container { display: flex; align-items: center; justify-content: space-between; gap: 16px; }

    .logo {
      font-size: 1.75rem; font-weight: 800; letter-spacing: -0.03em;
      color: #ffffff; transition: color 0.3s;
    }
    .navbar.scrolled .logo { color: #111827; }
    .logo span { color: #FF6B35; }

    .nav-links { display: flex; gap: 28px; align-items: center; }
    .nav-links a {
      color: #ffffff; font-weight: 500; font-size: 1rem;
      transition: color 0.2s; position: relative;
    }
    .navbar.scrolled .nav-links a { color: #111827; }
    .nav-links a:hover { color: #FF6B35; }
    .nav-links a::after {
      content: ''; position: absolute; bottom: -6px; left: 0;
      width: 0; height: 2px; background: #FF6B35; transition: width 0.2s;
    }
    .nav-links a:hover::after { width: 100%; }

    .nav-right { display: flex; align-items: center; gap: 12px; }
    .nav-auth { display: flex; align-items: center; gap: 12px; }

    .user-chip { display: flex; align-items: center; gap: 10px; color: #ffffff; }
    .navbar.scrolled .user-chip { color: #111827; }
    .user-avatar {
      width: 36px; height: 36px; border-radius: 50%;
      background: #FF6B35; color: #ffffff;
      display: flex; align-items: center; justify-content: center;
      font-weight: 700; font-size: 0.95rem; flex-shrink: 0;
    }
    .user-name {
      font-weight: 600; font-size: 0.9rem; color: inherit;
      max-width: 120px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
    }
    .logout-btn {
      background: none; border: none; color: inherit; font-size: 0.8rem;
      cursor: pointer; text-decoration: underline; padding: 0;
      font-family: inherit; opacity: 0.75;
    }
    .logout-btn:hover { opacity: 1; color: #FF6B35; }

    .menu-toggle {
      display: none; background: none; border: none;
      color: #ffffff; font-size: 1.6rem; cursor: pointer;
    }
    .navbar.scrolled .menu-toggle { color: #111827; }

    /* ----- HERO ----- */
    .hero {
      position: relative; min-height: 100vh;
      display: flex; align-items: center; justify-content: center;
      text-align: center; color: #ffffff;
      background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
      overflow: hidden;
    }
    .hero::before {
      content: ''; position: absolute; inset: 0;
      background: url('https://images.unsplash.com/photo-1492684223066-81342ee5ff30?q=80&w=2070&auto=format&fit=crop') center/cover no-repeat;
      opacity: 0.35; z-index: 0;
    }
    .hero .container { position: relative; z-index: 1; max-width: 900px; }
    .hero h1 { font-size: 4rem; margin-bottom: 24px; line-height: 1.1; }
    .hero h1 span { color: #FF6B35; }
    .hero p {
      font-size: 1.25rem; color: rgba(255, 255, 255, 0.8);
      margin-bottom: 40px; max-width: 700px; margin-left: auto; margin-right: auto;
    }
    .hero-buttons { display: flex; gap: 16px; justify-content: center; flex-wrap: wrap; }

    /* ----- TRUST BAR ----- */
    .trust-bar { background: #f9fafb; padding: 32px 0; border-bottom: 1px solid #e5e7eb; }
    .trust-bar .container {
      display: flex; justify-content: space-around; align-items: center;
      flex-wrap: wrap; gap: 24px;
    }
    .trust-item { display: flex; align-items: center; gap: 12px; color: #4b5563; font-weight: 500; }
    .trust-item i { color: #FF6B35; font-size: 1.5rem; }

    /* ----- SERVICES ----- */
    .services { padding: 96px 0; background: #ffffff; }
    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 24px;
    }
    .service-card {
      background: #ffffff; border: 1px solid #e5e7eb; border-radius: 24px;
      padding: 32px 24px; transition: all 0.3s ease; text-align: center;
    }
    .service-card:hover {
      border-color: #FF6B35;
      box-shadow: 0 20px 40px rgba(255, 107, 53, 0.08);
      transform: translateY(-4px);
    }
    .service-icon {
      width: 60px; height: 60px; background: #fff7ed; border-radius: 16px;
      display: flex; align-items: center; justify-content: center;
      margin: 0 auto 20px; font-size: 1.6rem; color: #FF6B35;
    }
    .service-card h3 { margin-bottom: 10px; font-size: 1.2rem; }
    .service-card p { color: #6b7280; font-size: 0.92rem; }

    /* ----- EVENTS ----- */
    .events { padding: 96px 0; background: #f9fafb; }
    .events-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 28px;
    }
    .event-card {
      background: #ffffff; border-radius: 24px; overflow: hidden;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04); transition: all 0.3s ease;
    }
    .event-card:hover { transform: translateY(-6px); box-shadow: 0 20px 30px rgba(0, 0, 0, 0.08); }
    .event-image { position: relative; height: 200px; overflow: hidden; background: #1e293b; }
    .event-image img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.4s; }
    .event-card:hover .event-image img { transform: scale(1.05); }
    .event-tag {
      position: absolute; top: 16px; left: 16px; background: #FF6B35;
      color: #ffffff; padding: 6px 14px; border-radius: 40px;
      font-size: 0.8rem; font-weight: 600;
    }
    .event-info { padding: 24px; }
    .event-info h3 { font-size: 1.25rem; margin-bottom: 8px; }
    .event-meta {
      display: flex; gap: 16px; color: #6b7280;
      font-size: 0.875rem; margin-bottom: 16px;
    }
    .event-meta i { margin-right: 6px; color: #FF6B35; }
    .event-price { font-weight: 700; color: #111827; font-size: 1.05rem; }

    /* ----- TIKTOK ----- */
    .tiktok {
      padding: 72px 0;
      background: linear-gradient(120deg, #0f172a 0%, #1e293b 60%, #111827 100%);
      color: #ffffff;
    }
    .tiktok-inner {
      display: flex; align-items: center; justify-content: space-between;
      gap: 32px; flex-wrap: wrap;
    }
    .tiktok-text { display: flex; align-items: center; gap: 24px; flex: 1; min-width: 280px; }
    .tiktok-icon {
      width: 72px; height: 72px; border-radius: 20px; flex-shrink: 0;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.15);
      display: flex; align-items: center; justify-content: center;
      font-size: 2rem; color: #25F4EE;
      text-shadow: 3px 3px 0 rgba(254, 44, 85, 0.6);
    }
    .tiktok-text h2 { font-size: 2rem; margin-bottom: 8px; }
    .tiktok-text p { color: rgba(255, 255, 255, 0.7); font-size: 1.05rem; }
    .tiktok-handle { color: #25F4EE; font-weight: 700; }

    /* ----- PAYMENTS ----- */
    .payments { padding: 96px 0; background: #ffffff; }
    .payments-wrapper {
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 48px; align-items: center;
    }
    .payments-content h2 { margin-bottom: 16px; }
    .payments-content p { color: #6b7280; margin-bottom: 32px; font-size: 1.125rem; }

    .payment-methods {
      display: grid; grid-template-columns: repeat(2, 1fr);
      gap: 20px; margin-bottom: 32px;
    }
    .payment-badge {
      background: #f9fafb; border: 2px solid #e5e7eb; border-radius: 20px;
      padding: 22px 20px; display: flex; align-items: center; gap: 14px;
      transition: all 0.2s; cursor: pointer; text-align: left;
      font-family: inherit; width: 100%;
    }
    .payment-badge:hover {
      border-color: #FF6B35; background: #fff7ed;
      transform: translateY(-3px);
      box-shadow: 0 12px 24px rgba(255, 107, 53, 0.12);
    }
    .payment-badge i { font-size: 1.7rem; color: #FF6B35; flex-shrink: 0; }
    .payment-badge span { font-weight: 700; font-size: 1rem; line-height: 1.3; display: block; color: #111827; }
    .payment-badge small { display: block; font-weight: 400; font-size: 0.75rem; color: #6b7280; margin-top: 2px; }
    .payment-badge .tap-hint {
      display: inline-block; margin-top: 6px; font-size: 0.7rem;
      font-weight: 700; color: #FF6B35; letter-spacing: 0.04em; text-transform: uppercase;
    }

    .payment-note {
      background: #fef3c7; border-radius: 16px; padding: 20px 24px;
      border-left: 4px solid #f59e0b; font-size: 0.95rem; color: #78350f;
    }
    .payment-note i { margin-right: 8px; color: #f59e0b; }
    .payment-note strong { color: #78350f; }

    /* ----- CONTACT ----- */
    .contact { padding: 96px 0; background: #0f172a; color: #ffffff; }
    .contact .section-title h2 { color: #ffffff; }
    .contact .section-title p { color: rgba(255, 255, 255, 0.7); }

    .contact-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 32px; max-width: 1000px; margin: 0 auto 64px;
    }
    .contact-card {
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 24px; padding: 40px 32px; text-align: center;
      transition: all 0.3s;
    }
    .contact-card:hover { background: rgba(255, 255, 255, 0.08); border-color: #FF6B35; }
    .contact-card i { font-size: 2rem; color: #FF6B35; margin-bottom: 20px; }
    .contact-card h4 { font-size: 1.125rem; margin-bottom: 8px; color: rgba(255, 255, 255, 0.9); }
    .contact-card a, .contact-card p {
      color: #ffffff; font-weight: 500; font-size: 1.125rem; word-break: break-word;
    }
    .contact-card a:hover { color: #FF6B35; }

    /* ----- BOOKING FORM ----- */
    .booking-wrap {
      max-width: 820px; margin: 0 auto;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 28px; padding: 40px 32px;
    }
    .booking-head { text-align: center; margin-bottom: 28px; }
    .booking-head h3 { color: #ffffff; margin-bottom: 8px; }
    .booking-head p { color: rgba(255, 255, 255, 0.65); font-size: 0.95rem; }
    .booking-head p strong { color: #FF6B35; }

    .booking-form .form-row {
      display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 16px;
    }
    .booking-form .field {
      width: 100%; padding: 14px 16px; border-radius: 14px;
      background: rgba(255, 255, 255, 0.06);
      border: 1.5px solid rgba(255, 255, 255, 0.15);
      color: #ffffff; font-size: 1rem; font-family: inherit;
      transition: border 0.2s, box-shadow 0.2s;
    }
    .booking-form .field::placeholder { color: rgba(255, 255, 255, 0.4); }
    .booking-form .field:focus {
      outline: none; border-color: #FF6B35;
      box-shadow: 0 0 0 4px rgba(255, 107, 53, 0.15);
    }
    .booking-form select.field option { color: #111827; background: #ffffff; }
    .booking-form textarea.field { resize: vertical; min-height: 120px; margin-bottom: 16px; }
    .booking-form .btn { width: 100%; }
    .booking-success { color: #34d399; font-size: 0.95rem; margin-top: 16px; text-align: center; }
    .booking-error { color: #f87171; font-size: 0.9rem; margin-bottom: 12px; text-align: center; }

    /* ----- FOOTER ----- */
    .footer {
      background: #0a0f1a; color: rgba(255, 255, 255, 0.6);
      padding: 48px 0 32px; text-align: center;
    }
    .footer .logo { color: #ffffff; margin-bottom: 16px; display: inline-block; }
    .footer p { font-size: 0.9rem; margin-bottom: 16px; }
    .footer-links {
      display: flex; justify-content: center; gap: 32px;
      margin-bottom: 32px; flex-wrap: wrap;
    }
    .footer-links a { color: rgba(255, 255, 255, 0.6); font-size: 0.9rem; }
    .footer-links a:hover { color: #FF6B35; }
    .footer-bottom {
      border-top: 1px solid rgba(255, 255, 255, 0.1);
      padding-top: 24px; font-size: 0.85rem;
    }

    /* ----- MODALS ----- */
    .modal {
      position: fixed; inset: 0; z-index: 2000;
      background: rgba(15, 23, 42, 0.78);
      backdrop-filter: blur(4px);
      display: none; align-items: center; justify-content: center;
      padding: 20px; overflow-y: auto;
    }
    .modal.active { display: flex; }
    .modal-card {
      background: #ffffff; border-radius: 24px;
      padding: 40px 32px; max-width: 440px; width: 100%;
      position: relative; max-height: 90vh; overflow-y: auto;
      animation: pop 0.25s ease;
    }
    @keyframes pop {
      from { opacity: 0; transform: translateY(14px) scale(0.98); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }
    .modal-close {
      position: absolute; top: 14px; right: 20px;
      background: none; border: none; font-size: 1.8rem; line-height: 1;
      cursor: pointer; color: #9ca3af;
    }
    .modal-close:hover { color: #111827; }

    /* Auth modal */
    .auth-tabs {
      display: flex; gap: 8px; background: #f3f4f6;
      padding: 6px; border-radius: 40px; margin-bottom: 28px;
    }
    .auth-tab {
      flex: 1; padding: 10px 16px; border: none; border-radius: 40px;
      background: transparent; font-weight: 600; font-size: 0.9rem;
      color: #6b7280; cursor: pointer; font-family: inherit;
      transition: all 0.2s;
    }
    .auth-tab.active { background: #ffffff; color: #111827; box-shadow: 0 2px 8px rgba(0,0,0,0.08); }

    .auth-form .field {
      width: 100%; padding: 14px 16px; border-radius: 14px;
      border: 1.5px solid #e5e7eb; font-size: 1rem; font-family: inherit;
      margin-bottom: 14px; transition: border 0.2s, box-shadow 0.2s;
      color: #111827; background: #ffffff;
    }
    .auth-form .field:focus {
      outline: none; border-color: #FF6B35;
      box-shadow: 0 0 0 4px rgba(255, 107, 53, 0.12);
    }
    .form-error { color: #dc2626; font-size: 0.85rem; margin-bottom: 12px; text-align: center; }
    .auth-note {
      font-size: 0.8rem; color: #9ca3af; text-align: center;
      margin-top: 20px; line-height: 1.5;
    }

    /* Payment modal */
    .pay-head { text-align: center; margin-bottom: 24px; }
    .pay-head .pay-icon {
      width: 72px; height: 72px; margin: 0 auto 16px; border-radius: 20px;
      background: #fff7ed; color: #FF6B35;
      display: flex; align-items: center; justify-content: center;
      font-size: 2rem;
    }
    .pay-head h3 { margin-bottom: 6px; }
    .pay-head p { color: #6b7280; font-size: 0.95rem; }
    .pay-number {
      background: #f9fafb; border: 1.5px dashed #d1d5db;
      border-radius: 16px; padding: 16px; text-align: center;
      font-size: 1.35rem; font-weight: 800; letter-spacing: 0.02em;
      color: #111827; margin-bottom: 16px;
    }
    .pay-label {
      font-size: 0.85rem; font-weight: 600; color: #4b5563;
      margin-bottom: 8px; display: block;
    }
    .pay-amount {
      width: 100%; padding: 14px 16px; border-radius: 14px;
      border: 1.5px solid #e5e7eb; font-size: 1rem; font-family: inherit;
      margin-bottom: 18px; color: #111827;
    }
    .pay-amount:focus {
      outline: none; border-color: #FF6B35;
      box-shadow: 0 0 0 4px rgba(255, 107, 53, 0.12);
    }
    .pay-actions { display: flex; flex-direction: column; gap: 12px; margin-bottom: 22px; }
    .copy-btn {
      background: #ffffff; border: 1.5px solid #e5e7eb; border-radius: 40px;
      padding: 12px 20px; font-weight: 600; font-size: 0.9rem;
      cursor: pointer; font-family: inherit; color: #374151;
      transition: all 0.2s;
    }
    .copy-btn:hover { border-color: #FF6B35; color: #FF6B35; }
    .pay-steps { background: #f9fafb; border-radius: 16px; padding: 20px 20px 20px 40px; }
    .pay-steps li {
      color: #4b5563; font-size: 0.9rem; margin-bottom: 10px;
      list-style: decimal; line-height: 1.5;
    }
    .pay-steps li:last-child { margin-bottom: 0; }
    .pay-note-small {
      font-size: 0.78rem; color: #9ca3af; text-align: center; margin-top: 16px;
    }

    /* Toast */
    .toast {
      position: fixed; bottom: 28px; left: 50%; transform: translateX(-50%) translateY(120%);
      background: #111827; color: #ffffff; padding: 14px 28px;
      border-radius: 40px; font-size: 0.9rem; font-weight: 500;
      z-index: 3000; transition: transform 0.35s ease;
      box-shadow: 0 12px 32px rgba(0,0,0,0.25);
      max-width: 90vw; text-align: center;
    }
    .toast.show { transform: translateX(-50%) translateY(0); }

    /* ----- RESPONSIVE ----- */
    @media (max-width: 1024px) {
      h1 { font-size: 3rem; }
      h2 { font-size: 2.25rem; }
      .hero h1 { font-size: 3.25rem; }
      .payments-wrapper { grid-template-columns: 1fr; gap: 32px; }
      .payments-visual { display: none; }
    }

    @media (max-width: 768px) {
      .menu-toggle { display: block; }

      .nav-links {
        position: fixed; top: 0; right: -100%;
        width: 80%; max-width: 320px; height: 100vh;
        background: #ffffff; flex-direction: column;
        padding: 100px 32px 32px; gap: 24px;
        box-shadow: -10px 0 30px rgba(0, 0, 0, 0.1);
        transition: right 0.3s ease; z-index: 999;
      }
      .nav-links.active { right: 0; }
      .nav-links a { color: #111827; font-size: 1.125rem; }

      .hero h1 { font-size: 2.5rem; }
      .hero p { font-size: 1.05rem; }
      h2 { font-size: 2rem; }

      .trust-bar .container { justify-content: flex-start; gap: 16px; }
      .trust-item { font-size: 0.9rem; }

      .payment-methods { grid-template-columns: 1fr; }

      .tiktok-inner { flex-direction: column; text-align: center; }
      .tiktok-text { flex-direction: column; text-align: center; }
      .tiktok-text h2 { font-size: 1.6rem; }

      .booking-form .form-row { grid-template-columns: 1fr; }
      .booking-wrap { padding: 32px 20px; }
    }

    @media (max-width: 520px) {
      .user-name { display: none; }
    }

    @media (max-width: 480px) {
      .container { padding: 0 16px; }
      .hero h1 { font-size: 2rem; }
      .hero-buttons { flex-direction: column; align-items: center; }
      .hero-buttons .btn { width: 100%; text-align: center; }
      .services-grid, .events-grid, .contact-grid { grid-template-columns: 1fr; }
      .footer-links { flex-direction: column; gap: 12px; }
      .payment-badge { padding: 18px 16px; }
      .modal-card { padding: 32px 22px; }
    }
  </style>
</head>
<body>

  <!-- ===== NAVBAR ===== -->
  <nav class="navbar" id="navbar">
    <div class="container">
      <a href="#" class="logo">OGAH<span>.</span></a>

      <div class="nav-links" id="navLinks">
        <a href="#services">What We Do</a>
        <a href="#events">Events</a>
        <a href="#follow">Follow Us</a>
        <a href="#payments">Payments</a>
        <a href="#contact">Contact</a>
      </div>

      <div class="nav-right">
        <div class="nav-auth" id="navAuth">
          <button class="btn btn-primary btn-sm" id="openAuthBtn">Sign In</button>
        </div>
        <button class="menu-toggle" id="menuToggle" aria-label="Menu">
          <i class="fas fa-bars"></i>
        </button>
      </div>
    </div>
  </nav>

  <!-- ===== HERO ===== -->
  <section class="hero">
    <div class="container">
      <h1>We Make Your <span>Brand</span> & Events Unforgettable</h1>
      <p>Ogah Events and Business Uganda markets, advertises, collaborates, brands, and promotes businesses, events, and concerts across Kampala and beyond.</p>
      <div class="hero-buttons">
        <a href="#contact" class="btn btn-primary" id="heroBookBtn">Book a Consultation</a>
        <a href="#services" class="btn btn-outline">Explore Services</a>
      </div>
    </div>
  </section>

  <!-- ===== TRUST BAR ===== -->
  <section class="trust-bar">
    <div class="container">
      <div class="trust-item"><i class="fas fa-calendar-check"></i><span>Event Promotion</span></div>
      <div class="trust-item"><i class="fas fa-bullhorn"></i><span>Brand Marketing</span></div>
      <div class="trust-item"><i class="fas fa-handshake"></i><span>Business Collaborations</span></div>
      <div class="trust-item"><i class="fas fa-mobile-alt"></i><span>Tap-to-Pay Mobile Money</span></div>
    </div>
  </section>

  <!-- ===== WHAT WE DO ===== -->
  <section class="services" id="services">
    <div class="container">
      <div class="section-title">
        <h2>What We Do</h2>
        <p>From event promotion to travel and hospitality bookings, we connect your business and your audience with everything they need.</p>
      </div>

      <div class="services-grid">
        <div class="service-card">
          <div class="service-icon"><i class="fas fa-chart-line"></i></div>
          <h3>Marketing & Advertising</h3>
          <p>Targeted campaigns that put your business in front of the right customers across Kampala and Uganda.</p>
        </div>

        <div class="service-card">
          <div class="service-icon"><i class="fas fa-handshake"></i></div>
          <h3>Business Collaborations</h3>
          <p>We connect brands, businesses and event organizers for mutually beneficial partnerships and joint promotions.</p>
        </div>

        <div class="service-card">
          <div class="service-icon"><i class="fas fa-paint-brush"></i></div>
          <h3>Branding</h3>
          <p>Build a recognizable identity with cohesive branding strategies that resonate with your audience.</p>
        </div>

        <div class="service-card">
          <div class="service-icon"><i class="fas fa-bullhorn"></i></div>
          <h3>Event & Concert Promotion</h3>
          <p>Fill your venue and elevate your event with our promotional network and audience reach.</p>
        </div>

        <div class="service-card">
          <div class="service-icon"><i class="fas fa-ticket-alt"></i></div>
          <h3>Book Concert Tickets</h3>
          <p>Get your hands on tickets for concerts, shows and live music events happening around Uganda.</p>
        </div>

        <div class="service-card">
          <div class="service-icon"><i class="fas fa-plane"></i></div>
          <h3>Book Flights</h3>
          <p>We help you find and book domestic and international flights at competitive fares.</p>
        </div>

        <div class="service-card">
          <div class="service-icon"><i class="fas fa-futbol"></i></div>
          <h3>Football</h3>
          <p>Match tickets, football events, fan experiences and sports promotion for teams and sponsors.</p>
        </div>

        <div class="service-card">
          <div class="service-icon"><i class="fas fa-hotel"></i></div>
          <h3>Hotel Bookings</h3>
          <p>Comfortable stays for business trips, holidays and event guests — booked and confirmed for you.</p>
        </div>

        <div class="service-card">
          <div class="service-icon"><i class="fas fa-utensils"></i></div>
          <h3>Restaurants</h3>
          <p>Reservations, promotions and recommendations for the best dining spots in and around Kampala.</p>
        </div>

        <div class="service-card">
          <div class="service-icon"><i class="fas fa-hiking"></i></div>
          <h3>Activities & Adventures</h3>
          <p>Game drives, boat cruises, hikes, tours and unforgettable experiences across Uganda.</p>
        </div>

        <div class="service-card">
          <div class="service-icon"><i class="fas fa-store"></i></div>
          <h3>Resell</h3>
          <p>We resell and distribute products, tickets and services for partners and businesses.</p>
        </div>

        <div class="service-card">
          <div class="service-icon"><i class="fas fa-user-tie"></i></div>
          <h3>Business Partners</h3>
          <p>Become a partner and grow with us — we offer collaboration, distribution and promotion support.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== EVENTS SHOWCASE ===== -->
  <section class="events" id="events">
    <div class="container">
      <div class="section-title">
        <h2>Events & Concerts We Promote</h2>
        <p>From intimate live sessions to large-scale concerts, we help events reach the audiences that matter.</p>
      </div>

      <div class="events-grid">
        <div class="event-card">
          <div class="event-image">
            <img src="https://images.unsplash.com/photo-1501281668745-f7f57925c3b4?q=80&w=2070&auto=format&fit=crop" alt="Concert crowd">
            <span class="event-tag">Concert</span>
          </div>
          <div class="event-info">
            <h3>Kampala Live Music Night</h3>
            <div class="event-meta">
              <span><i class="fas fa-map-marker-alt"></i>Kampala</span>
              <span><i class="fas fa-calendar"></i>Monthly</span>
            </div>
            <p class="event-price">Promotion & Ticketing Support</p>
          </div>
        </div>

        <div class="event-card">
          <div class="event-image">
            <img src="https://images.unsplash.com/photo-1540575467063-178a50c2df87?q=80&w=2070&auto=format&fit=crop" alt="Business event">
            <span class="event-tag">Corporate</span>
          </div>
          <div class="event-info">
            <h3>Business Networking Expo</h3>
            <div class="event-meta">
              <span><i class="fas fa-map-marker-alt"></i>Kampala</span>
              <span><i class="fas fa-calendar"></i>Quarterly</span>
            </div>
            <p class="event-price">Branding & Promotion</p>
          </div>
        </div>

        <div class="event-card">
          <div class="event-image">
            <img src="https://images.unsplash.com/photo-1493225457124-a3eb161ffa5f?q=80&w=2070&auto=format&fit=crop" alt="Festival">
            <span class="event-tag">Festival</span>
          </div>
          <div class="event-info">
            <h3>Uganda Cultural Festival</h3>
            <div class="event-meta">
              <span><i class="fas fa-map-marker-alt"></i>Uganda</span>
              <span><i class="fas fa-calendar"></i>Annual</span>
            </div>
            <p class="event-price">Full Event Marketing</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== FOLLOW US ON TIKTOK ===== -->
  <section class="tiktok" id="follow">
    <div class="container tiktok-inner">
      <div class="tiktok-text">
        <div class="tiktok-icon"><i class="fab fa-tiktok"></i></div>
        <div>
          <h2>Follow Us on TikTok</h2>
          <p>Behind-the-scenes, event highlights, business tips and more — join us at <span class="tiktok-handle">@shimonogah56</span></p>
        </div>
      </div>
      <a href="https://tiktok.com/@shimonogah56" target="_blank" rel="noopener" class="btn btn-primary">
        <i class="fab fa-tiktok"></i> Follow @shimonogah56
      </a>
    </div>
  </section>

  <!-- ===== PAYMENTS ===== -->
  <section class="payments" id="payments">
    <div class="container">
      <div class="payments-wrapper">
        <div class="payments-content">
          <h2>Flexible Payment Options</h2>
          <p>Tap a payment method to pay. Mobile money options dial directly to our number so you can send money in seconds.</p>

          <div class="payment-methods">
            <button class="payment-badge" data-pay="mtn">
              <i class="fas fa-sim-card"></i>
              <div>
                <span>MTN Mobile Money</span>
                <small>Send to +256 730 399 356</small>
                <span class="tap-hint"><i class="fas fa-bolt"></i> Tap to pay</span>
              </div>
            </button>

            <button class="payment-badge" data-pay="airtel">
              <i class="fas fa-sim-card"></i>
              <div>
                <span>Airtel Money</span>
                <small>Send to +256 730 399 356</small>
                <span class="tap-hint"><i class="fas fa-bolt"></i> Tap to pay</span>
              </div>
            </button>

            <button class="payment-badge" data-pay="card">
              <i class="fas fa-credit-card"></i>
              <div>
                <span>Card Payments</span>
                <small>Visa, Mastercard &amp; more</small>
                <span class="tap-hint">Tap for details</span>
              </div>
            </button>

            <button class="payment-badge" data-pay="bank">
              <i class="fas fa-university"></i>
              <div>
                <span>Bank Transfers</span>
                <small>Direct to our bank account</small>
                <span class="tap-hint">Tap for details</span>
              </div>
            </button>
          </div>

          <div class="payment-note">
            <i class="fas fa-info-circle"></i>
            Mobile money payments go straight to <strong>+256 730 399 356</strong>. For card payments and bank transfers, contact us at <strong>helloogahevents@gmail.com</strong> or <strong>+256 730 399 356</strong> to confirm your booking reference and receive payment details.
          </div>
        </div>

        <div class="payments-visual" style="text-align: center;">
          <i class="fas fa-wallet" style="font-size: 8rem; color: #FF6B35; opacity: 0.15;"></i>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== CONTACT ===== -->
  <section class="contact" id="contact">
    <div class="container">
      <div class="section-title">
        <h2>Get In Touch</h2>
        <p>Ready to promote your business, event or concert? Reach out to us today.</p>
      </div>

      <div class="contact-grid">
        <div class="contact-card">
          <i class="fas fa-phone-alt"></i>
          <h4>Call or WhatsApp</h4>
          <a href="tel:+256730399356">+256 730 399 356</a>
        </div>

        <div class="contact-card">
          <i class="fas fa-envelope"></i>
          <h4>Email Us</h4>
          <a href="mailto:helloogahevents@gmail.com">helloogahevents@gmail.com</a>
        </div>

        <div class="contact-card">
          <i class="fas fa-map-marker-alt"></i>
          <h4>Location</h4>
          <p>Kampala, Uganda</p>
        </div>
      </div>

      <!-- Booking form: details saved so returning visitors are remembered -->
      <div class="booking-wrap">
        <div class="booking-head">
          <h3>Book a Consultation</h3>
          <p id="bookingHint">Sign in to save your details — we'll remember you next time you visit.</p>
        </div>

        <form id="bookingForm" class="booking-form">
          <p class="booking-error hidden" id="bookingError"></p>

          <div class="form-row">
            <input type="text" class="field" id="bookName" placeholder="Full name" required>
            <input type="email" class="field" id="bookEmail" placeholder="Email address" required>
          </div>

          <div class="form-row">
            <input type="tel" class="field" id="bookPhone" placeholder="Phone number" required>
            <select class="field" id="bookService" required>
              <option value="">Select a service…</option>
              <option>Marketing & Advertising</option>
              <option>Business Collaborations</option>
              <option>Branding</option>
              <option>Event & Concert Promotion</option>
              <option>Book Concert Tickets</option>
              <option>Book Flights</option>
              <option>Football</option>
              <option>Hotel Bookings</option>
              <option>Restaurants</option>
              <option>Activities & Adventures</option>
              <option>Resell</option>
              <option>Business Partners</option>
              <option>Mobile Money / Card / Bank Payment</option>
              <option>Other</option>
            </select>
          </div>

          <textarea class="field" id="bookMessage" placeholder="Tell us about your event, business or booking…"></textarea>

          <button type="submit" class="btn btn-primary">Send Request</button>
          <p class="booking-success hidden" id="bookingSuccess"></p>
        </form>
      </div>
    </div>
  </section>

  <!-- ===== FOOTER ===== -->
  <footer class="footer">
    <div class="container">
      <a href="#" class="logo">OGAH<span style="color: #FF6B35;">.</span></a>
      <p>Ogah Events and Business Uganda — Marketing, Advertising, Collaborations, Branding & Promotion.</p>

      <div class="footer-links">
        <a href="#services">What We Do</a>
        <a href="#events">Events</a>
        <a href="#follow">TikTok</a>
        <a href="#payments">Payments</a>
        <a href="#contact">Contact</a>
      </div>

      <div class="footer-bottom">
        <p>&copy; 2025 Ogah Events and Business Uganda. All rights reserved.</p>
      </div>
    </div>
  </footer>

  <!-- ===== AUTH MODAL ===== -->
  <div class="modal" id="authModal">
    <div class="modal-card">
      <button class="modal-close" data-close>&times;</button>

      <div class="auth-tabs">
        <button class="auth-tab active" data-tab="signin">Sign In</button>
        <button class="auth-tab" data-tab="signup">Create Account</button>
      </div>

      <!-- Sign in -->
      <form id="signinForm" class="auth-form">
        <input type="email" class="field" id="signinEmail" placeholder="Email address" required autocomplete="email">
        <input type="password" class="field" id="signinPassword" placeholder="Password" required autocomplete="current-password">
        <p class="form-error hidden" id="signinError"></p>
        <button type="submit" class="btn btn-primary btn-full">Sign In</button>
      </form>

      <!-- Sign up -->
      <form id="signupForm" class="auth-form hidden">
        <input type="text" class="field" id="signupName" placeholder="Full name" required autocomplete="name">
        <input type="email" class="field" id="signupEmail" placeholder="Email address" required autocomplete="email">
        <input type="tel" class="field" id="signupPhone" placeholder="Phone number (e.g. +256 7XX XXX XXX)" required autocomplete="tel">
        <input type="password" class="field" id="signupPassword" placeholder="Password (min 6 characters)" required minlength="6" autocomplete="new-password">
        <p class="form-error hidden" id="signupError"></p>
        <button type="submit" class="btn btn-primary btn-full">Create Account</button>
      </form>

      <p class="auth-note">
        Your details are stored securely on this device so we can remember you when you come back.
        Signing in lets us pre-fill your booking details automatically.
      </p>
    </div>
  </div>

  <!-- ===== PAYMENT MODAL ===== -->
  <div class="modal" id="payModal">
    <div class="modal-card">
      <button class="modal-close" data-close>&times;</button>
      <div id="payModalBody"></div>
    </div>
  </div>

  <!-- ===== TOAST ===== -->
  <div class="toast" id="toast"></div>

  <!-- ===== JAVASCRIPT ===== -->
  <script>
    /* =========================================================
       0. HELPERS
       ========================================================= */
    const $ = (sel) => document.querySelector(sel);

    function escapeHtml(str) {
      return String(str).replace(/[&<>"']/g, (c) => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[c]));
    }

    let toastTimer;
    function showToast(msg) {
      const t = $('#toast');
      t.textContent = msg;
      t.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => t.classList.remove('show'), 3200);
    }

    /* Simple non-cryptographic hash so raw passwords are never stored in
       localStorage. NOTE: this is a front-end demo; for production, use a
       real backend with proper password hashing (bcrypt/argon2) and HTTPS. */
    function hashPassword(str) {
      let h = 0;
      for (let i = 0; i < str.length; i++) {
        h = ((h << 5) - h) + str.charCodeAt(i);
        h |= 0;
      }
      return 'h' + Math.abs(h).toString(36);
    }

    /* =========================================================
       1. NAVBAR SCROLL
       ========================================================= */
    const navbar = $('#navbar');
    window.addEventListener('scroll', () => {
      navbar.classList.toggle('scrolled', window.scrollY > 50);
    });

    /* =========================================================
       2. MOBILE MENU
       ========================================================= */
    const menuToggle = $('#menuToggle');
    const navLinks = $('#navLinks');

    menuToggle.addEventListener('click', () => {
      navLinks.classList.toggle('active');
      const icon = menuToggle.querySelector('i');
      icon.classList.toggle('fa-bars');
      icon.classList.toggle('fa-times');
    });

    document.querySelectorAll('.nav-links a').forEach((link) => {
      link.addEventListener('click', () => {
        navLinks.classList.remove('active');
        const icon = menuToggle.querySelector('i');
        icon.classList.add('fa-bars');
        icon.classList.remove('fa-times');
      });
    });

    /* =========================================================
       3. SMOOTH SCROLL
       ========================================================= */
    document.querySelectorAll('a[href^="#"]').forEach((anchor) => {
      anchor.addEventListener('click', function (e) {
        const id = this.getAttribute('href');
        if (id === '#') return;
        const target = document.querySelector(id);
        if (target) {
          e.preventDefault();
          target.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
      });
    });

    /* =========================================================
       4. AUTH SYSTEM (localStorage-backed)
       ========================================================= */
    const USERS_KEY   = 'ogah_users';
    const SESSION_KEY = 'ogah_session';
    const BOOKING_PREFIX = 'ogah_booking_';

    function getUsers() {
      try { return JSON.parse(localStorage.getItem(USERS_KEY) || '[]'); }
      catch { return []; }
    }
    function saveUsers(users) {
      localStorage.setItem(USERS_KEY, JSON.stringify(users));
    }
    function getCurrentUser() {
      const email = localStorage.getItem(SESSION_KEY);
      if (!email) return null;
      return getUsers().find((u) => u.email === email) || null;
    }
    function setSession(email) { localStorage.setItem(SESSION_KEY, email); }
    function clearSession()    { localStorage.removeItem(SESSION_KEY); }

    /* --- Modal helpers --- */
    const authModal = $('#authModal');
    const payModal  = $('#payModal');

    function openModal(el) {
      el.classList.add('active');
      document.body.style.overflow = 'hidden';
    }
    function closeModal(el) {
      el.classList.remove('active');
      document.body.style.overflow = '';
    }
    document.querySelectorAll('[data-close]').forEach((btn) => {
      btn.addEventListener('click', () => {
        closeModal(authModal);
        closeModal(payModal);
      });
    });
    [authModal, payModal].forEach((modal) => {
      modal.addEventListener('click', (e) => {
        if (e.target === modal) closeModal(modal);
      });
    });
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        closeModal(authModal);
        closeModal(payModal);
      }
    });

    /* --- Auth tabs --- */
    document.querySelectorAll('.auth-tab').forEach((tab) => {
      tab.addEventListener('click', () => {
        const target = tab.dataset.tab;
        document.querySelectorAll('.auth-tab').forEach((t) => t.classList.toggle('active', t === tab));
        $('#signinForm').classList.toggle('hidden', target !== 'signin');
        $('#signupForm').classList.toggle('hidden', target !== 'signup');
        $('#signinError').classList.add('hidden');
        $('#signupError').classList.add('hidden');
      });
    });

    let pendingAction = null; // e.g. 'booking' — run after successful login

    function openAuth(tab = 'signin', action = null) {
      pendingAction = action;
      document.querySelectorAll('.auth-tab').forEach((t) => {
        t.classList.toggle('active', t.dataset.tab === tab);
      });
      $('#signinForm').classList.toggle('hidden', tab !== 'signin');
      $('#signupForm').classList.toggle('hidden', tab !== 'signup');
      $('#signinError').classList.add('hidden');
      $('#signupError').classList.add('hidden');
      openModal(authModal);
    }

    /* --- Render nav auth area --- */
    function renderAuthUI() {
      const user = getCurrentUser();
      const el = $('#navAuth');

      if (user) {
        const initial = (user.name || user.email).trim().charAt(0).toUpperCase();
        el.innerHTML = `
          <div class="user-chip" title="${escapeHtml(user.email)}">
            <div class="user-avatar">${escapeHtml(initial)}</div>
            <span class="user-name">${escapeHtml(user.name || user.email)}</span>
            <button class="logout-btn" id="logoutBtn">Log out</button>
          </div>
        `;
        $('#logoutBtn').addEventListener('click', logout);
      } else {
        el.innerHTML = `<button class="btn btn-primary btn-sm" id="openAuthBtn">Sign In</button>`;
        $('#openAuthBtn').addEventListener('click', () => openAuth('signin'));
      }

      updateBookingHint();
      prefillBooking(user);
    }

    /* --- Sign up --- */
    $('#signupForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const name  = $('#signupName').value.trim();
      const email = $('#signupEmail').value.trim().toLowerCase();
      const phone = $('#signupPhone').value.trim();
      const pass  = $('#signupPassword').value;
      const errEl = $('#signupError');

      const fail = (msg) => {
        errEl.textContent = msg;
        errEl.classList.remove('hidden');
      };

      if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) return fail('Please enter a valid email address.');
      if (pass.length < 6) return fail('Password must be at least 6 characters.');
      if (getUsers().some((u) => u.email === email)) return fail('An account with this email already exists. Try signing in.');

      const users = getUsers();
      users.push({ name, email, phone, pass: hashPassword(pass), joined: new Date().toISOString() });
      saveUsers(users);
      setSession(email);

      errEl.classList.add('hidden');
      $('#signupForm').reset();
      closeModal(authModal);
      renderAuthUI();
      showToast('Account created — welcome, ' + (name || email) + '!');

      if (pendingAction === 'booking') {
        pendingAction = null;
        document.querySelector('#contact').scrollIntoView({ behavior: 'smooth' });
      }
    });

    /* --- Sign in --- */
    $('#signinForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const email = $('#signinEmail').value.trim().toLowerCase();
      const pass  = $('#signinPassword').value;
      const errEl = $('#signinError');

      const user = getUsers().find((u) => u.email === email);
      if (!user || user.pass !== hashPassword(pass)) {
        errEl.textContent = 'Incorrect email or password. Please try again.';
        errEl.classList.remove('hidden');
        return;
      }

      errEl.classList.add('hidden');
      setSession(email);
      $('#signinForm').reset();
      closeModal(authModal);
      renderAuthUI();
      showToast('Welcome back, ' + (user.name || user.email) + '!');

      if (pendingAction === 'booking') {
        pendingAction = null;
        document.querySelector('#contact').scrollIntoView({ behavior: 'smooth' });
      }
    });

    /* --- Log out --- */
    function logout() {
      clearSession();
      renderAuthUI();
      showToast('You have been signed out.');
    }

    /* --- Hero "Book a Consultation" requires sign-in --- */
    $('#heroBookBtn').addEventListener('click', (e) => {
      if (!getCurrentUser()) {
        e.preventDefault();
        openAuth('signin', 'booking');
      }
    });

    /* =========================================================
       5. BOOKING FORM — remembered details
       ========================================================= */
    const bookingHint    = $('#bookingHint');
    const bookingForm    = $('#bookingForm');
    const bookingError   = $('#bookingError');
    const bookingSuccess = $('#bookingSuccess');

    function updateBookingHint() {
      const user = getCurrentUser();
      if (user) {
        bookingHint.innerHTML = `Signed in as <strong>${escapeHtml(user.email)}</strong> — your details are pre-filled below.`;
      } else {
        bookingHint.innerHTML = 'Sign in to save your details — we\'ll remember you next time you visit.';
      }
    }

    function prefillBooking(user) {
      const nameEl  = $('#bookName');
      const emailEl = $('#bookEmail');
      const phoneEl = $('#bookPhone');
      const svcEl   = $('#bookService');
      const msgEl   = $('#bookMessage');

      if (!user) return;

      nameEl.value  = user.name  || '';
      emailEl.value = user.email || '';
      phoneEl.value = user.phone || '';

      // Restore the last saved booking request for this user
      try {
        const saved = JSON.parse(localStorage.getItem(BOOKING_PREFIX + user.email) || 'null');
        if (saved) {
          if (saved.service) svcEl.value = saved.service;
          if (saved.message) msgEl.value = saved.message;
        }
      } catch { /* ignore */ }
    }

    bookingForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const user = getCurrentUser();

      if (!user) {
        bookingError.textContent = 'Please sign in or create an account to send your request — this lets us remember your details.';
        bookingError.classList.remove('hidden');
        openAuth('signin', 'booking');
        return;
      }

      const data = {
        name:    $('#bookName').value.trim(),
        email:   $('#bookEmail').value.trim(),
        phone:   $('#bookPhone').value.trim(),
        service: $('#bookService').value,
        message: $('#bookMessage').value.trim(),
        sentAt:  new Date().toISOString()
      };

      localStorage.setItem(BOOKING_PREFIX + user.email, JSON.stringify(data));

      bookingError.classList.add('hidden');
      bookingSuccess.textContent = `Thanks ${data.name || user.name}! Your request has been saved. We'll reach out at ${data.phone || user.phone} shortly.`;
      bookingSuccess.classList.remove('hidden');
      showToast('Request saved — we\'ll be in touch soon!');
    });

    /* =========================================================
       6. PAYMENTS — MTN / AIRTEL tap-to-pay + card & bank info
       ========================================================= */
    const MERCHANT_NUMBER = '+256 730 399 356';
    const MERCHANT_DIAL   = '256730399356';

    const PAYMENT_CONFIG = {
      mtn: {
        title: 'MTN Mobile Money',
        icon: 'fa-sim-card',
        subtitle: 'Pay directly to ' + MERCHANT_NUMBER,
        ussdBase: '*165#',
        ussdWithAmount: (amount) => `*165*1*1*${MERCHANT_DIAL}*${amount}#`,
        steps: [
          'Tap the "Dial" button below — your phone opens the MTN MoMo menu.',
          'Choose <strong>Send Money</strong>.',
          `Enter the number <strong>${MERCHANT_NUMBER}</strong>.`,
          'Enter the amount and confirm with your MoMo PIN.'
        ]
      },
      airtel: {
        title: 'Airtel Money',
        icon: 'fa-sim-card',
        subtitle: 'Pay directly to ' + MERCHANT_NUMBER,
        ussdBase: '*185#',
        ussdWithAmount: (amount) => `*185*1*1*${MERCHANT_DIAL}*${amount}#`,
        steps: [
          'Tap the "Dial" button below — your phone opens the Airtel Money menu.',
          'Choose <strong>Send Money</strong>.',
          `Enter the number <strong>${MERCHANT_NUMBER}</strong>.`,
          'Enter the amount and confirm with your Airtel Money PIN.'
        ]
      }
    };

    function openPayment(type) {
      const body = $('#payModalBody');

      if (type === 'card') {
        body.innerHTML = `
          <div class="pay-head">
            <div class="pay-icon"><i class="fas fa-credit-card"></i></div>
            <h3>Card Payments</h3>
            <p>We accept Visa, Mastercard and other major cards.</p>
          </div>
          <div class="pay-number">Secure payment link</div>
          <p style="color:#4b5563;font-size:.92rem;margin-bottom:18px;text-align:center;">
            Card payments are processed via a secure payment link. Contact us to confirm your
            booking reference and we will send your payment link right away.
          </p>
          <div class="pay-actions">
            <a class="btn btn-primary btn-full" href="mailto:helloogahevents@gmail.com?subject=Card%20Payment%20Request">Email Us for a Payment Link</a>
            <a class="btn btn-primary btn-full" href="tel:+256730399356">Call +256 730 399 356</a>
          </div>
          <p class="pay-note-small">Never share your card PIN or OTP with anyone.</p>
        `;
        openModal(payModal);
        return;
      }

      if (type === 'bank') {
        body.innerHTML = `
          <div class="pay-head">
            <div class="pay-icon"><i class="fas fa-university"></i></div>
            <h3>Bank Transfers</h3>
            <p>Pay directly into our business bank account.</p>
          </div>
          <div class="pay-number">Account details on request</div>
          <p style="color:#4b5563;font-size:.92rem;margin-bottom:18px;text-align:center;">
            For security, our full bank account details are shared after your booking is confirmed.
            Contact us with your booking reference and we will send them to you.
          </p>
          <div class="pay-actions">
            <a class="btn btn-primary btn-full" href="mailto:helloogahevents@gmail.com?subject=Bank%20Transfer%20Request">Email Us for Bank Details</a>
            <a class="btn btn-primary btn-full" href="tel:+256730399356">Call +256 730 399 356</a>
          </div>
          <p class="pay-note-small">Once you transfer, send us the receipt so we can confirm your booking.</p>
        `;
        openModal(payModal);
        return;
      }

      const cfg = PAYMENT_CONFIG[type];
      if (!cfg) return;

      body.innerHTML = `
        <div class="pay-head">
          <div class="pay-icon"><i class="fas ${cfg.icon}"></i></div>
          <h3>${cfg.title}</h3>
          <p>${cfg.subtitle}</p>
        </div>

        <div class="pay-number">${MERCHANT_NUMBER}</div>

        <label class="pay-label" for="payAmount">Amount you want to send (UGX) — optional</label>
        <input type="number" class="pay-amount" id="payAmount" placeholder="e.g. 50000" min="1" inputmode="numeric">

        <div class="pay-actions">
          <a class="btn btn-primary btn-full" id="dialBtn" href="tel:${encodeURIComponent(cfg.ussdBase).replace(/%2A/g, '*')}">
            <i class="fas fa-phone"></i> Dial ${cfg.ussdBase} to pay
          </a>
          <button class="copy-btn" id="copyNumBtn" type="button">
            <i class="fas fa-copy"></i> Copy number ${MERCHANT_NUMBER}
          </button>
        </div>

        <ol class="pay-steps">
          ${cfg.steps.map((s) => `<li>${s}</li>`).join('')}
        </ol>
        <p class="pay-note-small">Standard mobile money charges apply. You will see the recipient name before confirming.</p>
      `;

      const dialBtn  = body.querySelector('#dialBtn');
      const amountEl = body.querySelector('#payAmount');

      function updateDialLink() {
        const amount = amountEl.value.replace(/[^0-9]/g, '');
        if (amount) {
          const ussd = cfg.ussdWithAmount(amount);
          dialBtn.href = 'tel:' + encodeURIComponent(ussd).replace(/%2A/g, '*');
          dialBtn.innerHTML = `<i class="fas fa-phone"></i> Dial to send UGX ${Number(amount).toLocaleString()}`;
        } else {
          dialBtn.href = 'tel:' + encodeURIComponent(cfg.ussdBase).replace(/%2A/g, '*');
          dialBtn.innerHTML = `<i class="fas fa-phone"></i> Dial ${cfg.ussdBase} to pay`;
        }
      }

      amountEl.addEventListener('input', updateDialLink);
      updateDialLink();

      body.querySelector('#copyNumBtn').addEventListener('click', async () => {
        try {
          await navigator.clipboard.writeText(MERCHANT_DIAL);
          showToast('Number copied: ' + MERCHANT_NUMBER);
        } catch {
          showToast('Copy failed — please note the number: ' + MERCHANT_NUMBER);
        }
      });

      openModal(payModal);
    }

    document.querySelectorAll('[data-pay]').forEach((btn) => {
      btn.addEventListener('click', () => openPayment(btn.dataset.pay));
    });

    /* =========================================================
       7. INIT
       ========================================================= */
    renderAuthUI();
  </script>

</body>
</html>
