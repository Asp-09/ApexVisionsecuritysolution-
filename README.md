# ApexVisionsecuritysolution-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>ApexVision Security Solution</title>
  <style>
    :root {
      --primary: #1a3a6c;
      --secondary: #e63946;
      --accent: #f4a261;
      --light: #f8f9fa;
      --dark: #1d3557;
      --success: #2a9d8f;
    }
    
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }
    
    body { background: var(--light); color: #333; line-height: 1.6; }
    
    /* Header with Logo */
    header {
      background: white;
      padding: 1rem;
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      border-bottom: 3px solid var(--secondary);
    }
    
    .header-container {
      max-width: 1200px;
      margin: auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
    }
    
    .logo-section {
      display: flex;
      align-items: center;
      gap: 1rem;
    }
    
    .logo-img {
      width: 80px;
      height: 80px;
      object-fit: contain;    }
    
    .logo-text h1 {
      font-size: 1.8rem;
      line-height: 1.2;
      margin: 0;
    }
    
    .logo-text h1 span:first-child { color: var(--secondary); }
    .logo-text h1 span:last-child { color: var(--primary); }
    
    .logo-text p { 
      font-size: 0.85rem; 
      color: #666;
      letter-spacing: 2px;
      margin-top: 0.2rem;
    }
    
    .contact-btn {
      background: var(--secondary);
      color: white;
      padding: 0.8rem 1.5rem;
      border-radius: 25px;
      text-decoration: none;
      font-weight: bold;
      display: flex;
      align-items: center;
      gap: 0.5rem;
      box-shadow: 0 4px 12px rgba(230, 57, 70, 0.3);
    }
    
    /* Navigation */
    nav {
      background: linear-gradient(135deg, var(--primary), var(--dark));
      padding: 0.8rem;
      position: sticky;
      top: 105px;
      z-index: 999;
    }
    
    .nav-container {
      max-width: 1200px;
      margin: auto;
      display: flex;
      justify-content: center;
      gap: 1rem;
      flex-wrap: wrap;
    }
    
    nav a {      color: white;
      text-decoration: none;
      font-weight: 600;
      padding: 0.5rem 1rem;
      border-radius: 6px;
      transition: all 0.3s;
    }
    
    nav a:hover, nav a.active {
      background: var(--secondary);
    }
    
    .admin-btn {
      background: var(--accent);
      color: var(--dark);
      border: none;
      padding: 0.5rem 1rem;
      border-radius: 6px;
      font-weight: 600;
      cursor: pointer;
    }
    
    /* Hero */
    .hero {
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: white;
      text-align: center;
      padding: 3rem 1rem;
    }
    
    .hero h2 { font-size: 2rem; margin-bottom: 1rem; }
    .hero p { font-size: 1.1rem; max-width: 700px; margin: 0 auto 2rem; }
    
    .btn {
      padding: 0.8rem 2rem;
      border: none;
      border-radius: 25px;
      font-weight: bold;
      cursor: pointer;
      margin: 0.5rem;
      text-decoration: none;
      display: inline-block;
    }
    
    .btn-primary { background: white; color: var(--primary); }
    .btn-outline { background: transparent; border: 2px solid white; color: white; }
    
    /* Sections */
    section { padding: 3rem 1rem; max-width: 1200px; margin: auto; }
        .section-title {
      text-align: center;
      font-size: 2rem;
      color: var(--primary);
      margin-bottom: 2rem;
    }
    
    .section-title::after {
      content: '';
      display: block;
      width: 80px;
      height: 4px;
      background: var(--secondary);
      margin: 0.5rem auto;
    }
    
    /* Filter Buttons */
    .filter-container {
      display: flex;
      justify-content: center;
      gap: 0.5rem;
      flex-wrap: wrap;
      margin-bottom: 2rem;
    }
    
    .filter-btn {
      padding: 0.5rem 1rem;
      border: 2px solid var(--primary);
      background: white;
      color: var(--primary);
      border-radius: 20px;
      cursor: pointer;
      font-weight: 600;
    }
    
    .filter-btn.active, .filter-btn:hover {
      background: var(--primary);
      color: white;
    }
    
    /* Products Grid */
    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 1.5rem;
    }
    
    .product-card {
      background: white;
      border-radius: 10px;      overflow: hidden;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      border: 2px solid #e5e5e5;
      transition: transform 0.3s;
    }
    
    .product-card:hover {
      transform: translateY(-5px);
      border-color: var(--primary);
    }
    
    .product-icon {
      height: 150px;
      background: linear-gradient(135deg, var(--primary), var(--dark));
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 4rem;
      color: white;
    }
    
    .product-info { padding: 1.2rem; }
    
    .product-brand {
      display: inline-block;
      background: var(--accent);
      color: var(--dark);
      padding: 0.2rem 0.6rem;
      border-radius: 12px;
      font-size: 0.8rem;
      font-weight: bold;
      margin-bottom: 0.5rem;
    }
    
    .product-title {
      font-size: 1.1rem;
      color: var(--dark);
      margin-bottom: 0.5rem;
    }
    
    .product-desc {
      color: #666;
      font-size: 0.9rem;
      margin-bottom: 1rem;
    }
    
    .product-specs {
      background: #f5f5f5;
      padding: 0.8rem;
      border-radius: 6px;      margin-bottom: 1rem;
      font-size: 0.85rem;
    }
    
    .product-specs div { margin: 0.3rem 0; }
    
    .price-box {
      background: #fff5f5;
      padding: 1rem;
      border-radius: 8px;
      margin-bottom: 1rem;
      border: 2px solid #ffe0e0;
      text-align: center;
    }
    
    .selling-price {
      font-size: 2rem;
      font-weight: bold;
      color: var(--secondary);
    }
    
    .price-label {
      color: #666;
      font-size: 0.9rem;
      margin-bottom: 0.3rem;
    }
    
    .add-btn {
      width: 100%;
      padding: 0.8rem;
      background: var(--primary);
      color: white;
      border: none;
      border-radius: 6px;
      font-weight: bold;
      cursor: pointer;
      font-size: 1rem;
    }
    
    .add-btn:hover { background: var(--secondary); }
    .add-btn:disabled { background: #999; cursor: not-allowed; }
    
    /* Cable Calculator */
    .cable-calc {
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: white;
      padding: 2rem;
      border-radius: 10px;
      text-align: center;
      margin: 2rem auto;      max-width: 600px;
    }
    
    .cable-calc h3 { margin-bottom: 1rem; }
    
    .cable-input {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 1rem;
      flex-wrap: wrap;
      margin: 1rem 0;
    }
    
    .cable-input input {
      width: 100px;
      padding: 0.6rem;
      border: none;
      border-radius: 6px;
      text-align: center;
      font-size: 1.1rem;
      font-weight: bold;
    }
    
    .cable-result {
      font-size: 1.5rem;
      font-weight: bold;
      margin-top: 1rem;
    }
    
    /* Quotation */
    .quote-container {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2rem;
      background: white;
      padding: 2rem;
      border-radius: 10px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
    
    @media (max-width: 768px) {
      .quote-container { grid-template-columns: 1fr; }
    }
    
    .quote-items {
      max-height: 400px;
      overflow-y: auto;
      border: 2px solid #e5e5e5;
      border-radius: 8px;      padding: 1rem;
    }
    
    .quote-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.8rem;
      border-bottom: 1px solid #eee;
      background: #fafafa;
      margin-bottom: 0.5rem;
      border-radius: 6px;
    }
    
    .qty-control {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      margin: 0.5rem 0;
    }
    
    .qty-control button {
      width: 28px;
      height: 28px;
      border: none;
      background: var(--primary);
      color: white;
      border-radius: 4px;
      cursor: pointer;
      font-weight: bold;
    }
    
    .remove-btn {
      background: var(--secondary);
      color: white;
      border: none;
      width: 25px;
      height: 25px;
      border-radius: 50%;
      cursor: pointer;
      margin-left: 0.5rem;
    }
    
    .quote-summary {
      background: linear-gradient(135deg, #f8f9fa, #e9ecef);
      padding: 1.5rem;
      border-radius: 8px;
      border: 3px solid var(--secondary);
    }
        .summary-row {
      display: flex;
      justify-content: space-between;
      margin: 0.8rem 0;
      font-size: 1.05rem;
    }
    
    .total-row {
      font-size: 1.8rem;
      font-weight: bold;
      color: var(--primary);
      border-top: 3px solid var(--secondary);
      padding-top: 1rem;
      margin-top: 1rem;
    }
    
    .gst-toggle {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      margin: 1rem 0;
      padding: 0.8rem;
      background: white;
      border-radius: 6px;
    }
    
    .generate-btn {
      width: 100%;
      padding: 1rem;
      background: var(--success);
      color: white;
      border: none;
      border-radius: 25px;
      font-size: 1.1rem;
      font-weight: bold;
      cursor: pointer;
      margin-top: 1rem;
    }
    
    .generate-btn:hover { background: #21867a; }
    .generate-btn:disabled { background: #999; cursor: not-allowed; }
    
    /* Contact */
    .contact-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.5rem;
    }
    
    .contact-card {      background: white;
      padding: 1.5rem;
      border-radius: 10px;
      text-align: center;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
    
    .contact-icon { font-size: 2.5rem; margin-bottom: 0.5rem; }
    
    .contact-card h3 {
      color: var(--primary);
      margin: 0.8rem 0;
    }
    
    .contact-link {
      color: var(--secondary);
      text-decoration: none;
      font-weight: bold;
      font-size: 1.1rem;
      display: block;
      margin: 0.5rem 0;
    }
    
    /* Password Modal */
    .modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0,0,0,0.7);
      z-index: 5000;
      justify-content: center;
      align-items: center;
    }
    
    .modal.active { display: flex; }
    
    .modal-box {
      background: white;
      padding: 2rem;
      border-radius: 10px;
      max-width: 400px;
      width: 90%;
      text-align: center;
    }
    
    .modal-box input {
      width: 100%;      padding: 0.8rem;
      border: 2px solid #ddd;
      border-radius: 6px;
      font-size: 1rem;
      margin: 1rem 0;
    }
    
    .modal-buttons {
      display: flex;
      gap: 1rem;
      margin-top: 1rem;
    }
    
    .modal-buttons button {
      flex: 1;
      padding: 0.8rem;
      border: none;
      border-radius: 6px;
      font-weight: bold;
      cursor: pointer;
    }
    
    .btn-confirm { background: var(--primary); color: white; }
    .btn-cancel { background: #999; color: white; }
    
    /* Admin Panel */
    .admin-panel {
      display: none;
      background: #fff3cd;
      border: 3px dashed var(--accent);
      padding: 1.5rem;
      border-radius: 10px;
      margin: 2rem 0;
      text-align: center;
    }
    
    .admin-panel.active { display: block; }
    
    .editable:hover {
      outline: 2px dashed var(--secondary);
      cursor: text;
      padding: 2px;
    }
    
    /* Footer */
    footer {
      background: var(--dark);
      color: white;
      text-align: center;
      padding: 2rem 1rem;      margin-top: 3rem;
    }
    
    .footer-logo {
      font-size: 1.5rem;
      font-weight: bold;
      margin-bottom: 0.5rem;
    }
    
    .footer-logo span:first-child { color: var(--secondary); }
    .footer-logo span:last-child { color: var(--primary); background: white; padding: 0 5px; }
    
    /* Toast */
    .toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: var(--success);
      color: white;
      padding: 1rem 2rem;
      border-radius: 25px;
      display: none;
      z-index: 3000;
      font-weight: bold;
    }
    
    .toast.show { display: block; }
    
    /* Print Styles */
    @media print {
      header, nav, .filter-container, .cable-calc, .admin-panel, footer, .add-btn, .remove-btn, .qty-control button {
        display: none !important;
      }
      body { background: white; }
      .quote-container { 
        box-shadow: none; 
        border: 2px solid #333;
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <!-- Header with Logo -->
  <header>
    <div class="header-container">
      <div class="logo-section">
        <!-- APEX VISION LOGO SVG -->
        <svg class="logo-img" viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">          <!-- Left Wing (Blue) -->
          <path d="M40 100 L70 70 L70 130 Z" fill="#1a3a6c"/>
          <path d="M30 90 L60 65 L60 115 Z" fill="#2a5a8c"/>
          <path d="M50 110 L75 90 L75 140 Z" fill="#1a3a6c"/>
          
          <!-- Right Wing (Red) -->
          <path d="M160 100 L130 70 L130 130 Z" fill="#e63946"/>
          <path d="M170 90 L140 65 L140 115 Z" fill="#ff4757"/>
          <path d="M150 110 L125 90 L125 140 Z" fill="#e63946"/>
          
          <!-- Center Eye -->
          <ellipse cx="100" cy="95" rx="35" ry="25" fill="#f4a261"/>
          <ellipse cx="100" cy="95" rx="22" ry="16" fill="white"/>
          <circle cx="100" cy="95" r="10" fill="#e9c46a"/>
          <circle cx="100" cy="95" r="5" fill="#1a3a6c"/>
          
          <!-- Top Triangle -->
          <path d="M85 60 L100 40 L115 60 Z" fill="#1a3a6c"/>
          
          <!-- Bottom Elements -->
          <path d="M85 130 L95 150 L95 165 L85 155 Z" fill="#1a3a6c"/>
          <path d="M115 130 L105 150 L105 165 L115 155 Z" fill="#e63946"/>
        </svg>
        
        <div class="logo-text">
          <h1><span>APEX</span> <span>VISION</span></h1>
          <p>SECURITY SOLUTION</p>
        </div>
      </div>
      <a href="tel:8488986063" class="contact-btn">📞 84889 86063</a>
    </div>
  </header>

  <!-- Navigation -->
  <nav>
    <div class="nav-container">
      <a href="#home" class="active">Home</a>
      <a href="#products">Products</a>
      <a href="#quotation">Quotation</a>
      <a href="#contact">Contact</a>
      <button class="admin-btn" onclick="openModal()">🔐 Admin</button>
    </div>
  </nav>

  <!-- Hero -->
  <section id="home" class="hero">
    <h2>Professional CCTV Solutions</h2>
    <p>Ahmedabad's trusted security partner. Best quality cameras at competitive prices.</p>
    <div>
      <a href="#quotation" class="btn btn-primary">Build Quotation</a>      <a href="#products" class="btn btn-outline">View Products</a>
    </div>
  </section>

  <!-- Products -->
  <section id="products">
    <h2 class="section-title">Our Products</h2>
    <p style="text-align:center;color:#666;margin-bottom:2rem;">Best prices guaranteed | Cable: ₹60/meter</p>
    
    <div class="filter-container">
      <button class="filter-btn active" onclick="filterProducts('all')">All</button>
      <button class="filter-btn" onclick="filterProducts('camera')">Cameras</button>
      <button class="filter-btn" onclick="filterProducts('dvr')">DVR/NVR</button>
      <button class="filter-btn" onclick="filterProducts('vdp')">Video Door Phone</button>
      <button class="filter-btn" onclick="filterProducts('cable')">Cables</button>
      <button class="filter-btn" onclick="filterProducts('accessory')">Accessories</button>
    </div>
    
    <div class="products-grid" id="productsGrid"></div>
  </section>

  <!-- Cable Calculator -->
  <section>
    <div class="cable-calc">
      <h3>🔌 Cable Calculator</h3>
      <div class="cable-input">
        <input type="number" id="cableMeters" value="100" min="1" onchange="calcCable()">
        <span>meters × ₹60 =</span>
        <span class="cable-result" id="cableTotal">₹6,000</span>
      </div>
      <button class="btn btn-outline" onclick="addCable()">+ Add to Quotation</button>
    </div>
  </section>

  <!-- Quotation -->
  <section id="quotation">
    <h2 class="section-title">Build Quotation</h2>
    
    <div class="quote-container">
      <div>
        <h3 style="margin-bottom:1rem;">Selected Items</h3>
        <div class="quote-items" id="quoteItems">
          <p style="text-align:center;color:#999;padding:2rem;">No items added yet</p>
        </div>
        <button class="generate-btn" id="genBtn" onclick="generateQuote()" disabled>
          📄 Generate Quotation (Print)
        </button>
      </div>
      
      <div class="quote-summary">        <h3 style="margin-bottom:1rem; color:var(--primary);">Total Cost</h3>
        <div class="gst-toggle">
          <input type="checkbox" id="gstCheck" checked onchange="updateTotal()">
          <label for="gstCheck">Include GST (18%)</label>
        </div>
        <div class="summary-row">
          <span>Subtotal:</span>
          <span id="subtotal">₹0</span>
        </div>
        <div class="summary-row" id="gstRow">
          <span>GST (18%):</span>
          <span id="gstAmt">₹0</span>
        </div>
        <div class="summary-row total-row">
          <span>Final Total:</span>
          <span id="totalAmt">₹0</span>
        </div>
        <p style="margin-top:1rem;font-size:0.9rem;color:#666;text-align:center;">
          * Prices inclusive of all taxes (if GST applicable)
        </p>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" style="background:#f5f5f5;">
    <h2 class="section-title">Contact Us</h2>
    <div class="contact-grid">
      <div class="contact-card">
        <div class="contact-icon">📞</div>
        <h3>Call Us</h3>
        <a href="tel:8488986063" class="contact-link">84889 86063</a>
        <p>Mon-Sat: 9AM - 8PM</p>
      </div>
      <div class="contact-card">
        <div class="contact-icon">✉️</div>
        <h3>Email</h3>
        <a href="mailto:Apexvision.ss.9@gmail.com" class="contact-link">Apexvision.ss.9@gmail.com</a>
      </div>
      <div class="contact-card">
        <div class="contact-icon">📍</div>
        <h3>Location</h3>
        <p>Ahmedabad, Gujarat</p>
        <p>Free Site Survey</p>
      </div>
    </div>
  </section>

  <!-- Admin Panel -->
  <div id="adminPanel" class="admin-panel">    <h3>✏️ Edit Mode Active</h3>
    <p>Click on any text to edit. Then click Save.</p>
    <div style="margin-top:1rem;">
      <button class="btn btn-primary" onclick="saveEdits()">💾 Save Changes</button>
      <button class="btn btn-outline" onclick="cancelEdits()" style="margin-left:0.5rem;">❌ Cancel</button>
    </div>
  </div>

  <!-- Password Modal -->
  <div id="passModal" class="modal">
    <div class="modal-box">
      <h3>🔐 Admin Login</h3>
      <p>Enter password to edit</p>
      <input type="password" id="adminPass" placeholder="Password" autofocus>
      <div class="modal-buttons">
        <button class="btn-confirm" onclick="checkPass()">Login</button>
        <button class="btn-cancel" onclick="closeModal()">Cancel</button>
      </div>
      <p style="margin-top:1rem;font-size:0.9rem;color:#666;">Default: apex123</p>
    </div>
  </div>

  <!-- Toast -->
  <div id="toast" class="toast">Item added!</div>

  <!-- Footer -->
  <footer>
    <div class="footer-logo">
      <span>APEX</span> <span>VISION</span>
    </div>
    <p>SECURITY SOLUTION</p>
    <p style="margin-top:1rem;">© 2026 All Rights Reserved</p>
    <p>Ahmedabad, Gujarat | GST Registered</p>
  </footer>

  <script>
    // Products Data (Margin calculation is hidden from display)
    const products = [
      {id:1, cat:'camera', brand:'CP Plus', name:'2MP Dome Camera', desc:'Indoor/Outdoor, IR 30m', box:1450, icon:'📹', specs:['1080p HD','30m Night Vision','IP66']},
      {id:2, cat:'camera', brand:'Hikvision', name:'4MP Bullet Camera', desc:'ColorVu Technology', box:2100, icon:'📹', specs:['4MP','Color Night','Smart AI']},
      {id:3, cat:'camera', brand:'Dahua', name:'5MP Starlight Cam', desc:'Ultra Low Light', box:2850, icon:'📹', specs:['5MP','WDR','IP67']},
      {id:4, cat:'dvr', brand:'CP Plus', name:'4CH DVR (1TB)', desc:'4 Camera Support', box:4200, icon:'📼', specs:['4CH','1TB HDD','Mobile App']},
      {id:5, cat:'dvr', brand:'Hikvision', name:'8CH NVR (2TB)', desc:'IP Camera Support', box:8900, icon:'📼', specs:['8CH','2TB','H.265+']},
      {id:6, cat:'vdp', brand:'CP Plus', name:'7" VDP Kit', desc:'Video Door Phone', box:4500, icon:'🚪', specs:['7" Screen','Two-Way','Night Vision']},
      {id:7, cat:'vdp', brand:'Hikvision', name:'WiFi VDP', desc:'Smart Door Phone', box:8200, icon:'🚪', specs:['WiFi','App Control','Cloud']},
      {id:8, cat:'cable', brand:'Polycab', name:'CCTV Cable', desc:'3+1 Combo (per meter)', box:50, sell:60, icon:'🔌', specs:['Copper','Per meter','Shielded']},
      {id:9, cat:'accessory', brand:'Generic', name:'12V 5A Adapter', desc:'Power Supply', box:420, icon:'🔋', specs:['8 Output','Surge Protection']},
      {id:10, cat:'accessory', brand:'Generic', name:'6U Wall Rack', desc:'Server Rack', box:2800, icon:'🗄️', specs:['6U Size','Lockable','Ventilated']},
      {id:11, cat:'accessory', brand:'Generic', name:'UPS 600VA', desc:'Battery Backup', box:2400, icon:'⚡', specs:['2-4hr Backup','AVR']},
      {id:12, cat:'camera', brand:'CP Plus', name:'5MP PTZ Camera', desc:'Pan-Tilt-Zoom', box:6800, icon:'📹', specs:['4X Zoom','Auto Track']}    ];

    let cart = [];
    let editMode = false;
    const MARGIN = 0.20; // 20% margin (calculated but NOT shown)
    const GST = 0.18;

    // Load Products - MARGIN IS HIDDEN
    function loadProducts(filter='all') {
      const grid = document.getElementById('productsGrid');
      const filtered = filter === 'all' ? products : products.filter(p => p.cat === filter);
      
      grid.innerHTML = filtered.map(p => {
        // Calculate selling price with margin (but don't display margin)
        const sell = p.sell || Math.round(p.box * (1 + MARGIN));
        const inCart = cart.some(i => i.id === p.id);
        
        return `
          <div class="product-card">
            <div class="product-icon">${p.icon}</div>
            <div class="product-info">
              <span class="product-brand">${p.brand}</span>
              <h3 class="product-title">${p.name}</h3>
              <p class="product-desc">${p.desc}</p>
              <div class="product-specs">
                ${p.specs.map(s => `<div>• ${s}</div>`).join('')}
              </div>
              <div class="price-box">
                <div class="price-label">Selling Price</div>
                <div class="selling-price">₹${sell}</div>
              </div>
              <button class="add-btn" ${inCart?'disabled':''} onclick="addToCart(${p.id})">
                ${inCart?'✓ Added':'+ Add to Quote'}
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    function filterProducts(cat) {
      document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
      event.target.classList.add('active');
      loadProducts(cat);
    }

    function addToCart(id) {
      const p = products.find(x => x.id === id);
      if (cart.some(i => i.id === id)) {
        showToast('Already added!', 'warning');        return;
      }
      // Add with calculated selling price (margin included but hidden)
      cart.push({...p, sell: p.sell || Math.round(p.box * (1 + MARGIN)), qty:1});
      updateCart();
      loadProducts();
      showToast('Added to quotation!');
    }

    function updateCart() {
      const container = document.getElementById('quoteItems');
      if (cart.length === 0) {
        container.innerHTML = '<p style="text-align:center;color:#999;padding:2rem;">No items added yet</p>';
        document.getElementById('genBtn').disabled = true;
        return;
      }
      
      document.getElementById('genBtn').disabled = false;
      container.innerHTML = cart.map(item => `
        <div class="quote-item">
          <div>
            <strong>${item.name}</strong><br>
            <small>₹${item.sell} × <span id="qty-${item.id}">${item.qty}</span></small>
            <div class="qty-control">
              <button onclick="changeQty(${item.id},-1)">-</button>
              <button onclick="changeQty(${item.id},1)">+</button>
              <button class="remove-btn" onclick="removeItem(${item.id})">×</button>
            </div>
          </div>
          <div style="font-weight:bold;color:var(--primary)">₹${item.sell * item.qty}</div>
        </div>
      `).join('');
      
      updateTotal();
    }

    function changeQty(id, delta) {
      const item = cart.find(i => i.id === id);
      if (item) {
        item.qty = Math.max(1, item.qty + delta);
        document.getElementById(`qty-${id}`).textContent = item.qty;
        updateCart();
      }
    }

    function removeItem(id) {
      cart = cart.filter(i => i.id !== id);
      updateCart();
      loadProducts();
      showToast('Item removed');    }

    function calcCable() {
      const m = parseInt(document.getElementById('cableMeters').value) || 0;
      document.getElementById('cableTotal').textContent = '₹' + (m * 60).toLocaleString();
    }

    function addCable() {
      const m = parseInt(document.getElementById('cableMeters').value) || 0;
      if (m < 1) { showToast('Enter valid meters', 'warning'); return; }
      
      const existing = cart.find(i => i.id === 8);
      if (existing) {
        existing.qty = m;
        showToast('Cable updated');
      } else {
        cart.push({id:8, name:`Cable (${m}m)`, sell:60, qty:m});
        showToast('Cable added');
      }
      updateCart();
    }

    function updateTotal() {
      const subtotal = cart.reduce((s,i) => s + (i.sell * i.qty), 0);
      const gstAmt = subtotal * GST;
      const withGst = document.getElementById('gstCheck').checked;
      const total = withGst ? subtotal + gstAmt : subtotal;
      
      // ONLY SHOW: Subtotal, GST (optional), and Total
      // NO MARGIN DISPLAY
      document.getElementById('subtotal').textContent = '₹' + Math.round(subtotal).toLocaleString();
      document.getElementById('gstAmt').textContent = '₹' + Math.round(gstAmt).toLocaleString();
      document.getElementById('totalAmt').textContent = '₹' + Math.round(total).toLocaleString();
      document.getElementById('gstRow').style.display = withGst ? 'flex' : 'none';
    }

    function generateQuote() {
      if (cart.length === 0) { showToast('Add items first!', 'warning'); return; }
      window.print();
    }

    // Admin Functions
    function openModal() {
      document.getElementById('passModal').classList.add('active');
      document.getElementById('adminPass').value = '';
      document.getElementById('adminPass').focus();
    }

    function closeModal() {
      document.getElementById('passModal').classList.remove('active');    }

    function checkPass() {
      if (document.getElementById('adminPass').value === 'apex123') {
        closeModal();
        toggleEdit();
      } else {
        showToast('Wrong password!', 'error');
      }
    }

    function toggleEdit() {
      editMode = !editMode;
      document.getElementById('adminPanel').classList.toggle('active', editMode);
      document.querySelectorAll('.editable').forEach(el => {
        el.contentEditable = editMode;
        el.classList.toggle('editing', editMode);
      });
      showToast(editMode ? 'Edit mode ON' : 'Edit mode OFF');
    }

    function saveEdits() {
      localStorage.setItem('apex_edits', 'saved');
      showToast('Changes saved!');
      toggleEdit();
    }

    function cancelEdits() {
      location.reload();
    }

    function showToast(msg, type='success') {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.style.background = type === 'error' ? '#e63946' : type === 'warning' ? '#f4a261' : '#2a9d8f';
      t.classList.add('show');
      setTimeout(() => t.classList.remove('show'), 3000);
    }

    // Init
    window.onload = () => {
      loadProducts();
      document.getElementById('adminPass').addEventListener('keypress', e => {
        if (e.key === 'Enter') checkPass();
      });
    };
  </script>
</body>
</html>
