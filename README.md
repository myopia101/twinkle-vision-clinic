# twinkle-vision-clinic
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Twinkle Vision Clinic | Evidence-Based Myopia Management</title>
  <style>
    :root {
      --bg-soft: #f2f7f8;
      --surface: #ffffff;
      --teal: #185c70;
      --teal-mid: #237a91;
      --teal-deep: #0f3d4c;
      --aqua: #2aa198;
      --seafoam-soft: #e2f2f0;
      --peach: #eb7a5e;
      --sun: #f5bc49;
      --sun-soft: #fef6e4;
      --ink: #143642;
      --muted: #4d6b75;
      --radius: 18px;
      --radius-sm: 12px;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: "Segoe UI", system-ui, -apple-system, Arial, sans-serif;
      line-height: 1.5;
      color: var(--ink);
      background: var(--bg-soft);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Calm Deep Teal Header */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 100;
      background: var(--teal-deep);
      color: var(--surface);
      padding: 10px 20px;
      border-bottom: 3px solid var(--aqua);
    }

    .topbar-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      border: 0;
      background: transparent;
      padding: 0;
      cursor: pointer;
      text-align: left;
      color: var(--surface);
    }

    .brand-icon {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      background: var(--aqua);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .brand-text strong { display: block; font-size: 1rem; line-height: 1.15; letter-spacing: 0.2px; }
    .brand-text span { display: block; font-size: 0.72rem; color: var(--sun); }

    nav {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .tab-btn {
      border: 1.5px solid rgba(255, 255, 255, 0.24);
      background: rgba(255, 255, 255, 0.07);
      color: var(--surface);
      font: 700 0.86rem/1.1 inherit;
      padding: 8px 14px;
      border-radius: 10px;
      cursor: pointer;
      transition: all 0.16s ease;
    }

    .tab-btn:hover {
      background: var(--teal-mid);
      border-color: var(--sun);
    }

    .tab-btn.active {
      background: var(--sun);
      color: var(--teal-deep);
      border-color: var(--sun);
    }

    /* Full-width compact main */
    main {
      flex: 1;
      width: 100%;
    }

    .wrap {
      max-width: 1200px;
      margin: 0 auto;
      padding: 18px 20px;
    }

    .panel { display: none; }
    .panel.active { display: block; animation: fadeSlide 0.22s ease; }

    @keyframes fadeSlide {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--teal-deep);
      color: var(--surface);
      padding: 10px 18px;
      border-radius: var(--radius-sm);
      font: 700 0.9rem/1.2 inherit;
      border: 0;
      cursor: pointer;
      transition: transform 0.16s ease, filter 0.16s ease;
    }
    .btn:hover { transform: translateY(-2px); filter: brightness(1.06); }
    .btn-peach { background: var(--peach); color: #fff; }
    .btn-sun { background: var(--sun); color: var(--teal-deep); }
    .btn-white { background: var(--surface); color: var(--teal-deep); }

    /* HOME: Bento Grid */
    .home-band {
      background: var(--teal);
      padding: 18px 0 22px;
    }

    .bento-hero {
      display: grid;
      grid-template-columns: 1.35fr 1fr;
      gap: 14px;
    }

    .hero-main {
      background:
        linear-gradient(125deg, rgba(15, 61, 76, 0.88), rgba(42, 161, 152, 0.76)),
        url("https://grandjunctioneyecare.com/wp-content/uploads/sites/8/2019/01/glasses-and-clear-vision-1536x1021.jpg") center/cover no-repeat;
      border-radius: var(--radius);
      padding: 32px 28px;
      color: var(--surface);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      min-height: 290px;
    }

    .tag-pill {
      display: inline-block;
      align-self: flex-start;
      background: var(--sun);
      color: var(--teal-deep);
      font-size: 0.74rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      padding: 4px 11px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    .hero-main h1 {
      margin: 0 0 10px;
      font-size: 2.2rem;
      line-height: 1.1;
    }

    .hero-main p {
      margin: 0 0 18px;
      color: #eef7f8;
      max-width: 520px;
    }

    .hero-actions { display: flex; flex-wrap: wrap; gap: 10px; }

    .hero-side {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    .stat-block {
      border-radius: var(--radius);
      padding: 18px 16px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      cursor: pointer;
      transition: transform 0.16s ease;
    }
    .stat-block:hover { transform: translateY(-2px); }
    .sb-aqua { background: var(--aqua); color: #fff; }
    .sb-sun { background: var(--sun); color: var(--teal-deep); }
    .sb-white { background: var(--surface); color: var(--teal-deep); }
    .sb-peach { background: var(--peach); color: #fff; }

    .stat-block strong { font-size: 1.65rem; line-height: 1.1; display: block; margin-bottom: 4px; }
    .stat-block span { font-size: 0.82rem; font-weight: 600; opacity: 0.94; }

    /* Home Quick Nav Strip */
    .quick-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      margin-top: 14px;
    }

    .q-card {
      border: 0;
      border-radius: var(--radius);
      padding: 16px;
      text-align: left;
      cursor: pointer;
      background: var(--surface);
      color: var(--ink);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.16s ease, box-shadow 0.16s ease;
      border-top: 5px solid var(--aqua);
    }
    .q-card:nth-child(2) { border-top-color: var(--sun); }
    .q-card:nth-child(3) { border-top-color: var(--peach); }
    .q-card:nth-child(4) { border-top-color: var(--teal-mid); }
    .q-card:hover { transform: translateY(-3px); box-shadow: 0 10px 22px rgba(15, 61, 76, 0.18); }
    .q-card .num { font-size: 0.72rem; font-weight: 800; color: var(--aqua); letter-spacing: 1px; }
    .q-card h3 { margin: 4px 0 4px; font-size: 1.02rem; color: var(--teal-deep); }
    .q-card p { margin: 0 0 8px; font-size: 0.83rem; color: var(--muted); }
    .q-card .go { font-size: 0.8rem; font-weight: 800; color: var(--teal); }

    /* Home Gallery Band */
    .gallery-band {
      background: var(--seafoam-soft);
      padding: 20px 0 24px;
      border-top: 3px solid var(--aqua);
    }
    .gallery-head {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 12px;
    }
    .gallery-head h2 { margin: 0; font-size: 1.45rem; color: var(--teal-deep); }
    .gallery-head span { font-size: 0.82rem; font-weight: 800; color: var(--teal); text-transform: uppercase; letter-spacing: 0.8px; }

    .photo-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
    }
    .photo-tile {
      margin: 0;
      position: relative;
      border-radius: var(--radius);
      overflow: hidden;
      height: 195px;
      box-shadow: 0 8px 20px rgba(15, 61, 76, 0.14);
    }
    .photo-tile img { width: 100%; height: 100%; object-fit: cover; display: block; }
    .photo-tile figcaption {
      position: absolute;
      inset: auto 0 0 0;
      padding: 18px 14px 10px;
      background: linear-gradient(transparent, rgba(15, 61, 76, 0.88));
      color: var(--surface);
      font-size: 0.88rem;
      font-weight: 700;
    }

    /* Section Header Banner for Inner Pages */
    .page-banner {
      background: var(--teal);
      color: var(--surface);
      padding: 20px 0;
      border-bottom: 4px solid var(--aqua);
    }
    .page-banner .tag-pill { margin-bottom: 6px; }
    .page-banner h2 { margin: 0 0 4px; font-size: 1.9rem; color: var(--surface); }
    .page-banner p { margin: 0; color: #e4f2f4; font-size: 0.96rem; max-width: 720px; }

    /* ABOUT MYOPIA: Split Grid */
    .about-split {
      display: grid;
      grid-template-columns: 1fr 1.15fr;
      gap: 14px;
      margin-bottom: 14px;
    }
    .risk-panel {
      background: var(--peach);
      color: #fff;
      border-radius: var(--radius);
      padding: 22px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
    .risk-panel h3 { margin: 0 0 12px; font-size: 1.25rem; letter-spacing: 0.3px; }
    .risk-list { list-style: none; padding: 0; margin: 0; display: grid; gap: 10px; }
    .risk-list li {
      background: rgba(15, 61, 76, 0.22);
      border-left: 4px solid var(--sun);
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 0.94rem;
      font-weight: 600;
    }

    .diagram-panel {
      background: var(--surface);
      border: 2px solid var(--teal);
      border-radius: var(--radius);
      padding: 18px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      text-align: center;
    }
    .diagram-panel svg { max-width: 100%; height: auto; }
    .diagram-panel .cap { margin: 8px 0 0; font-size: 0.84rem; font-weight: 700; color: var(--teal); }

    /* MANAGEMENT: Compact 2x2 Color-Coded Cards */
    .tx-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
    }
    .tx-card {
      border-radius: var(--radius);
      overflow: hidden;
      display: grid;
      grid-template-columns: 190px 1fr;
      background: var(--surface);
      border: 2px solid var(--teal-deep);
      box-shadow: 0 8px 20px rgba(15, 61, 76, 0.08);
    }
    .tx-media {
      background: #fff;
      display: flex;
      flex-direction: column;
      justify-content: center;
      border-right: 2px solid var(--teal-deep);
    }
    .tx-media > img {
      width: 100%;
      height: 100%;
      min-height: 190px;
      object-fit: cover;
      display: block;
    }
    .tx-dual {
      display: grid;
      grid-template-rows: 1fr 1fr;
      height: 100%;
    }
    .tx-dual figure {
      margin: 0;
      padding: 6px;
      text-align: center;
      border-bottom: 1px solid #d9eaec;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }
    .tx-dual figure:last-child { border-bottom: 0; }
    .tx-dual img { width: 100%; height: 76px; object-fit: contain; display: block; }
    .tx-dual figcaption { font-size: 0.7rem; font-weight: 700; color: var(--teal-deep); margin-top: 2px; }

    .tx-body { padding: 16px 18px; display: flex; flex-direction: column; justify-content: center; }
    .tx-card:nth-child(1) .tx-body { background: var(--teal-deep); color: var(--surface); }
    .tx-card:nth-child(2) .tx-body { background: var(--aqua); color: #fff; }
    .tx-card:nth-child(3) .tx-body { background: var(--sun); color: var(--teal-deep); }
    .tx-card:nth-child(4) .tx-body { background: var(--peach); color: #fff; }

    .tx-badge {
      display: inline-block;
      align-self: flex-start;
      font-size: 0.7rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      padding: 3px 9px;
      border-radius: 999px;
      margin-bottom: 6px;
      background: rgba(255, 255, 255, 0.22);
    }
    .tx-card:nth-child(3) .tx-badge { background: rgba(15, 61, 76, 0.14); }
    .tx-body h3 { margin: 0 0 6px; font-size: 1.18rem; line-height: 1.2; }
    .tx-body p { margin: 0 0 8px; font-size: 0.88rem; opacity: 0.95; }
    .tx-body ul { margin: 0; padding-left: 17px; font-size: 0.85rem; font-weight: 600; }
    .tx-body li { margin-bottom: 3px; }

    /* HABITS: Calm & Lively 2x2 Tile Grid */
    .habits-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
    }
    .habit-tile {
      border-radius: var(--radius);
      padding: 20px;
      display: flex;
      gap: 14px;
      align-items: flex-start;
    }
    .ht-teal { background: var(--teal-deep); color: var(--surface); }
    .ht-sun { background: var(--sun); color: var(--teal-deep); }
    .ht-aqua { background: var(--aqua); color: #fff; }
    .ht-white { background: var(--surface); color: var(--teal-deep); border: 2px solid var(--teal); }

    .h-num {
      width: 40px;
      height: 40px;
      border-radius: 12px;
      font-weight: 900;
      font-size: 1.1rem;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      background: rgba(255,255,255,0.22);
    }
    .ht-sun .h-num, .ht-white .h-num { background: var(--teal-deep); color: var(--sun); }
    .habit-tile h3 { margin: 0 0 4px; font-size: 1.12rem; }
    .habit-tile p { margin: 0; font-size: 0.9rem; opacity: 0.95; }

    .resource-bar {
      margin-top: 14px;
      background: var(--sun-soft);
      border: 2px solid var(--sun);
      border-radius: var(--radius-sm);
      padding: 12px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
      font-size: 0.9rem;
      font-weight: 700;
      color: var(--teal-deep);
    }
    .resource-bar a {
      background: var(--teal-deep);
      color: var(--sun);
      text-decoration: none;
      padding: 7px 14px;
      border-radius: 8px;
      font-size: 0.84rem;
    }

    /* CONTACT: 3-Column Color Blocks */
    .contact-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
    }
    .c-tile {
      border-radius: var(--radius);
      padding: 24px 20px;
    }
    .c-tile strong { display: block; font-size: 0.76rem; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 8px; opacity: 0.88; }
    .c-tile p { margin: 0; font-size: 1.05rem; font-weight: 700; }

    /* Compact Page Nav Bar */
    .panel-nav {
      margin-top: 16px;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
    }

    footer {
      text-align: center;
      padding: 14px 20px;
      font-size: 0.82rem;
      color: #e4f2f4;
      background: var(--teal-deep);
      border-top: 3px solid var(--aqua);
    }

    @media (max-width: 900px) {
      .bento-hero, .about-split, .tx-grid, .habits-grid { grid-template-columns: 1fr; }
      .quick-grid { grid-template-columns: repeat(2, 1fr); }
      .photo-grid, .contact-grid { grid-template-columns: 1fr; }
    }
    @media (max-width: 560px) {
      .quick-grid, .hero-side, .tx-card { grid-template-columns: 1fr; }
      .tx-media { border-right: 0; border-bottom: 2px solid var(--teal-deep); }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="topbar-inner">
      <button type="button" class="brand" onclick="switchPage('home')">
        <span class="brand-icon" aria-hidden="true">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none">
            <path d="M2 12C4.5 7 8 4.5 12 4.5C16 4.5 19.5 7 22 12C19.5 17 16 19.5 12 19.5C8 19.5 4.5 17 2 12Z" stroke="#ffffff" stroke-width="2.2"/>
            <circle cx="12" cy="12" r="3.2" fill="#f5bc49"/>
          </svg>
        </span>
        <span class="brand-text">
          <strong>Twinkle Vision Clinic</strong>
          <span>Evidence-Based Optometry Care</span>
        </span>
      </button>

      <nav id="main-nav" aria-label="Main navigation">
        <button type="button" class="tab-btn active" data-page="home" onclick="switchPage('home')">Home</button>
        <button type="button" class="tab-btn" data-page="about" onclick="switchPage('about')">About Myopia</button>
        <button type="button" class="tab-btn" data-page="treatments" onclick="switchPage('treatments')">Management</button>
        <button type="button" class="tab-btn" data-page="habits" onclick="switchPage('habits')">Healthy Habits</button>
        <button type="button" class="tab-btn" data-page="contact" onclick="switchPage('contact')">Contact</button>
      </nav>
    </div>
  </header>

  <main>
    <!-- HOME PAGE -->
    <section id="page-home" class="panel active">
      <div class="home-band">
        <div class="wrap" style="padding-top:0; padding-bottom:0;">
          <div class="bento-hero">
            <div class="hero-main">
              <div>
                <h1>Protecting your child&rsquo;s vision for tomorrow.</h1>
                <p>Specialised myopia screening, axial length monitoring, and tailored management plans designed to slow nearsightedness progression safely.</p>
              </div>
              <div class="hero-actions">
                <button type="button" class="btn btn-sun" onclick="switchPage('treatments')">Explore Treatments &rarr;</button>
                <button type="button" class="btn btn-white" onclick="switchPage('contact')">Clinic Details</button>
              </div>
            </div>

            <div class="hero-side">
              <div class="stat-block sb-aqua" onclick="switchPage('habits')">
                <strong>2+ hrs</strong>
                <span>Daily outdoor light</span>
              </div>
              <div class="stat-block sb-sun" onclick="switchPage('habits')">
                <strong>20-20-20</strong>
                <span>Near-work break rule</span>
              </div>
              <div class="stat-block sb-white" onclick="switchPage('treatments')">
                <strong>4 Options</strong>
                <span>Control therapies</span>
              </div>
              <div class="stat-block sb-peach" onclick="switchPage('contact')">
                <strong>Yearly</strong>
                <span>Eye examinations</span>
              </div>
            </div>
          </div>

          <div class="quick-grid">
            <button type="button" class="q-card" onclick="switchPage('about')">
              <div>
                <span class="num">01</span>
                <h3>About Myopia</h3>
                <p>Axial elongation, risk factors &amp; optical focus diagram.</p>
              </div>
              <span class="go">Open page &rarr;</span>
            </button>
            <button type="button" class="q-card" onclick="switchPage('treatments')">
              <div>
                <span class="num">02</span>
                <h3>Management</h3>
                <p>Atropine 0.05%, Ortho-K, spectacles &amp; soft lenses.</p>
              </div>
              <span class="go">Open page &rarr;</span>
            </button>
            <button type="button" class="q-card" onclick="switchPage('habits')">
              <div>
                <span class="num">03</span>
                <h3>Healthy Habits</h3>
                <p>Daily lifestyle routines to slow progression.</p>
              </div>
              <span class="go">Open page &rarr;</span>
            </button>
            <button type="button" class="q-card" onclick="switchPage('contact')">
              <div>
                <span class="num">04</span>
                <h3>Visit &amp; Contact</h3>
                <p>Location, opening hours &amp; sample clinic info.</p>
              </div>
              <span class="go">Open page &rarr;</span>
            </button>
          </div>
        </div>
      </div>

      <div class="gallery-band">
        <div class="wrap" style="padding-top:0; padding-bottom:0;">
          <div class="gallery-head">
            <h2>Healthy eyes in action</h2>
            <span>Everyday Moments</span>
          </div>
          <div class="photo-grid">
            <figure class="photo-tile">
              <img src="https://www.babydash.com.my/media/mageplaza/blog/post/o/u/outdoor.jpeg" alt="Children playing outdoors in natural daylight">
              <figcaption>Outdoor play for natural light exposure</figcaption>
            </figure>
            <figure class="photo-tile">
              <img src="https://image5.cdnsbg.com/cms.smartbuyglasses.co.uk/wp-content/uploads/sites/3/2024/09/best-kids-glasses-1.png?w=600" alt="Smiling child wearing modern eyeglasses">
              <figcaption>Comfortable glasses &amp; lens fittings</figcaption>
            </figure>
            <figure class="photo-tile">
              <img src="https://growwithuslearning.com/wp-content/uploads/2022/09/What-Are-the-Benefits-of-Reading-to-Children.jpg" alt="Child reading a book at a comfortable distance">
              <figcaption>Balanced reading breaks &amp; posture</figcaption>
            </figure>
          </div>
        </div>
      </div>
    </section>

    <!-- ABOUT MYOPIA PAGE -->
    <section id="page-about" class="panel">
      <div class="page-banner">
        <div class="wrap" style="padding-top:0; padding-bottom:0;">
          <span class="tag-pill">Understanding the Condition</span>
          <h2>What is myopia?</h2>
          <p><strong>Myopia</strong> (nearsightedness) happens when the eyeball grows slightly too long from front to back, so light focuses in front of the retina rather than directly on it.</p>
        </div>
      </div>

      <div class="wrap">
        <div class="about-split">
          <div class="risk-panel">
            <div>
              <span class="tag-pill" style="background:#0f3d4c; color:#f5bc49;">Watch Out For</span>
              <h3>RISK FACTORS OF MYOPIA ONSET</h3>
              <ul class="risk-list">
                <li>Age below 13 years old</li>
                <li>Family history of myopia: at least one myopic parent</li>
                <li>Time spent outdoors &lt; than 2.5 hours per day</li>
                <li>Time spent on near work &gt; 2.5 hours per day. Working distance closer than 20cm.</li>
              </ul>
            </div>
          </div>

          <div class="diagram-panel">
            <svg viewBox="0 0 640 190" role="img" aria-label="Diagram comparing light focusing on the retina in a normal eye versus in front of the retina in a myopic eye">
              <text x="155" y="26" text-anchor="middle" font-family="Segoe UI, Arial, sans-serif" font-size="15" font-weight="800" fill="#0f3d4c">Normal Eye</text>
              <ellipse cx="155" cy="98" rx="70" ry="48" fill="#ffffff" stroke="#185c70" stroke-width="4.5"/>
              <line x1="25" y1="78" x2="88" y2="78" stroke="#f5bc49" stroke-width="3.5"/>
              <line x1="25" y1="118" x2="88" y2="118" stroke="#f5bc49" stroke-width="3.5"/>
              <line x1="88" y1="78" x2="225" y2="98" stroke="#f5bc49" stroke-width="3.5"/>
              <line x1="88" y1="118" x2="225" y2="98" stroke="#f5bc49" stroke-width="3.5"/>
              <circle cx="225" cy="98" r="6" fill="#eb7a5e"/>
              <text x="155" y="172" text-anchor="middle" font-family="Segoe UI, Arial, sans-serif" font-size="12.5" font-weight="700" fill="#4d6b75">Focuses on the retina</text>

              <text x="480" y="26" text-anchor="middle" font-family="Segoe UI, Arial, sans-serif" font-size="15" font-weight="800" fill="#0f3d4c">Myopic Eye</text>
              <ellipse cx="480" cy="98" rx="84" ry="48" fill="#ffffff" stroke="#185c70" stroke-width="4.5"/>
              <line x1="340" y1="78" x2="399" y2="78" stroke="#f5bc49" stroke-width="3.5"/>
              <line x1="340" y1="118" x2="399" y2="118" stroke="#f5bc49" stroke-width="3.5"/>
              <line x1="399" y1="78" x2="532" y2="98" stroke="#f5bc49" stroke-width="3.5"/>
              <line x1="399" y1="118" x2="532" y2="98" stroke="#f5bc49" stroke-width="3.5"/>
              <circle cx="532" cy="98" r="6" fill="#eb7a5e"/>
              <text x="480" y="172" text-anchor="middle" font-family="Segoe UI, Arial, sans-serif" font-size="12.5" font-weight="700" fill="#4d6b75">Focuses in front of the retina</text>
            </svg>
            <p class="cap">Figure 1: Normal vs. myopic optical focus.</p>
          </div>
        </div>

        <div class="panel-nav">
          <button type="button" class="btn" onclick="switchPage('home')">&larr; Back to Home</button>
          <button type="button" class="btn btn-peach" onclick="switchPage('treatments')">Next: Management &rarr;</button>
        </div>
      </div>
    </section>

    <!-- MANAGEMENT PAGE -->
    <section id="page-treatments" class="panel">
      <div class="page-banner">
        <div class="wrap" style="padding-top:0; padding-bottom:0;">
          <span class="tag-pill">Clinical Solutions</span>
          <h2>Myopia management options</h2>
          <p>Plans are tailored by age, refractive error, lifestyle, and axial length monitoring.</p>
        </div>
      </div>

      <div class="wrap">
        <div class="tx-grid">
          <article class="tx-card">
            <div class="tx-media">
              <img src="https://www.mykidsvision.org/api/KnowledgeArticle/6b22c778-f958-4575-0263-08da738509d3/download/HeroImage/58379edb-1402-489a-8ec9-08da78e6ce96" alt="Low dose atropine 0.05 percent eye drops">
            </div>
            <div class="tx-body">
              <span class="tx-badge">Pharmaceutical</span>
              <h3>Low dose atropine (0.05%)</h3>
              <p>Nightly medicated drops prescribed to slow axial elongation.</p>
              <ul>
                <li>60% of axial length reduction</li>
                <li>Key consideration: rebound effect after stopping, best for rapid progressors</li>
              </ul>
            </div>
          </article>

          <article class="tx-card">
            <div class="tx-media">
              <img src="https://www.optimax2u.com/i/orthok-on-eye.jpg" alt="Orthokeratology contact lens on eye">
            </div>
            <div class="tx-body">
              <span class="tx-badge">Overnight Lens</span>
              <h3>Orthokeratology</h3>
              <p>Custom overnight rigid lenses that reshape the cornea during sleep.</p>
              <ul>
                <li>55% of axial length reduction</li>
                <li>Key consideration: ideal for kids with active lifestyles</li>
              </ul>
            </div>
          </article>

          <article class="tx-card">
            <div class="tx-media">
              <div class="tx-dual">
                <figure>
                  <img src="https://www.eye-deology.com/images/eyewear/hoya-miyosmart-myopia-control-lenses.webp" alt="MiYOSMART HOYA lenses">
                  <figcaption>Miyosmart (HOYA)</figcaption>
                </figure>
                <figure>
                  <img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjkPgELmeRZ1GPS8cMMv3F_bIL4IN3R5gNrEILWpmwRh_bS98raAoLYP0Gi1O8ZRy0adcJQwxWVb7InnF25iGZ6AG8oPlHMsznglC4wTaniB67DSIxzk186Dz2Gvn7k7FUyGDXRrlFO0EnSLIXxApUnSXcQ-GKSjkdkAd8glA_jwQUnyZq5IOhk70FWLRfh/w400-h400/Essilor%20Stellest%20design.png" alt="Essilor Stellest lenses">
                  <figcaption>Stellest (Essilor)</figcaption>
                </figure>
              </div>
            </div>
            <div class="tx-body">
              <span class="tx-badge">Spectacles</span>
              <h3>Myopia control spectacles</h3>
              <p>Peripheral defocus spectacle lenses worn during waking hours.</p>
              <ul>
                <li>45% of axial length reduction</li>
                <li>Key consideration: easy compliance</li>
              </ul>
            </div>
          </article>

          <article class="tx-card">
            <div class="tx-media">
              <div class="tx-dual">
                <figure>
                  <img src="https://coopervision.com.my/sites/coopervision.com.my/files/styles/large/public/product-box-images/misight-1day-30pk-990.webp?itok=rEaMXmRi" alt="MiSight 1 day CooperVision">
                  <figcaption>MiSight 1 day (CooperVision)</figcaption>
                </figure>
                <figure>
                  <img src="https://www.seed.co.jp/en/products/contact/soft/img/1dayedof_ph01.jpg" alt="SEED EDOF soft contact lens">
                  <figcaption>EDOF (SEED)</figcaption>
                </figure>
              </div>
            </div>
            <div class="tx-body">
              <span class="tx-badge">Contact Lenses</span>
              <h3>Soft multifocal contact lenses</h3>
              <p>Daily disposable lenses designed to correct vision and slow progression.</p>
              <ul>
                <li>40% of axial length reduction</li>
                <li>Key consideration: good for sports</li>
              </ul>
            </div>
          </article>
        </div>

        <div class="panel-nav">
          <button type="button" class="btn" onclick="switchPage('about')">&larr; About Myopia</button>
          <button type="button" class="btn btn-sun" onclick="switchPage('habits')">Next: Healthy Habits &rarr;</button>
        </div>
      </div>
    </section>

    <!-- HEALTHY HABITS PAGE -->
    <section id="page-habits" class="panel">
      <div class="page-banner">
        <div class="wrap" style="padding-top:0; padding-bottom:0;">
          <span class="tag-pill">Visual Hygiene</span>
          <h2>Lifestyle habits to slow down myopia progression</h2>
          <p>Clinical therapy works best when supported by consistent daily habits at home and school.</p>
        </div>
      </div>

      <div class="wrap">
        <div class="habits-grid">
          <div class="habit-tile ht-teal">
            <div class="h-num">1</div>
            <div>
              <h3>Increase Outdoor Time</h3>
              <p>Encourage your child to spend at least 90 minutes to 2 hours outside each day. Natural light and long-distance focusing help reduce the risk of myopia progression.</p>
            </div>
          </div>

          <div class="habit-tile ht-sun">
            <div class="h-num">2</div>
            <div>
              <h3>Limit Screen Time and Near Work</h3>
              <p>Practice the 20-20-20 rule: every 20 minutes, take a 20-second break to look at something 6 meters away. This gives eyes a chance to relax and reset.</p>
            </div>
          </div>

          <div class="habit-tile ht-aqua">
            <div class="h-num">3</div>
            <div>
              <h3>Create a Myopia-Friendly Study Environment</h3>
              <p>Ensure adequate lighting when your child is reading or studying. Maintain proper posture and keep books or screens at least 33-40 cm away from the eyes.</p>
            </div>
          </div>

          <div class="habit-tile ht-white">
            <div class="h-num">4</div>
            <div>
              <h3>Regular Eye Exams</h3>
              <p>Annual comprehensive eye exams allow your optometrist to monitor changes in vision and recommend early interventions if necessary.</p>
            </div>
          </div>
        </div>

        <div class="resource-bar">
          <span>Want further reading on nearsightedness?</span>
          <a href="https://www.nei.nih.gov/learn-about-eye-health/eye-conditions-and-diseases/nearsightedness-myopia" target="_blank" rel="noopener noreferrer">National Eye Institute Guide &rarr;</a>
        </div>

        <div class="panel-nav">
          <button type="button" class="btn" onclick="switchPage('treatments')">&larr; Management</button>
          <button type="button" class="btn btn-peach" onclick="switchPage('contact')">Next: Contact &rarr;</button>
        </div>
      </div>
    </section>

    <!-- CONTACT PAGE -->
    <section id="page-contact" class="panel">
      <div class="page-banner">
        <div class="wrap" style="padding-top:0; padding-bottom:0;">
          <span class="tag-pill">Get in Touch</span>
          <h2>Visit or contact our clinic</h2>
          <p>Sample clinic information for the AHVS 4226 Optometry Informatics student demonstration.</p>
        </div>
      </div>

      <div class="wrap">
        <div class="contact-grid">
          <div class="c-tile ht-teal">
            <strong>Address</strong>
            <p>Sample Optometry Clinic, Kuantan, Pahang (fictional demo)</p>
          </div>
          <div class="c-tile ht-sun">
            <strong>Hours</strong>
            <p>Mon&ndash;Sat, 9:00 AM &ndash; 6:00 PM</p>
          </div>
          <div class="c-tile ht-aqua">
            <strong>Contact</strong>
            <p>+60 9-000 0000<br>hello@twinklevision-demo.example</p>
          </div>
        </div>

        <div class="panel-nav">
          <button type="button" class="btn" onclick="switchPage('habits')">&larr; Healthy Habits</button>
          <button type="button" class="btn btn-sun" onclick="switchPage('home')">Back to Home</button>
        </div>
      </div>
    </section>
  </main>

  <footer>Twinkle Vision Clinic &bull; Student demonstration for AHVS 4226 Optometry Informatics.</footer>

  <script>
    function switchPage(pageName) {
      var panels = document.querySelectorAll("main > section.panel");
      var navBtns = document.querySelectorAll("#main-nav .tab-btn");
      var targetId = "page-" + pageName;

      for (var i = 0; i < panels.length; i++) {
        panels[i].classList.toggle("active", panels[i].id === targetId);
      }

      for (var j = 0; j < navBtns.length; j++) {
        navBtns[j].classList.toggle("active", navBtns[j].getAttribute("data-page") === pageName);
      }

      window.scrollTo(0, 0);
    }
  </script>
</body>
</html>