# Ex.05 Restaurant Website
# Date:16/11/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Coromandel Restaurant — Chennai</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { background: #f6f2eb; color: #1b2432; font-family: Georgia, serif; line-height: 1.55; padding: 24px 16px 40px; }
    .container { max-width: 1080px; margin: 0 auto; }

    /* Royal Header & Nav */
    header { display: flex; justify-content: center; padding: 10px 0 22px; }
    .brand { display: flex; align-items: center; gap: 16px; cursor: pointer; }
    .brand-icon { width: 72px; height: 72px; flex-shrink: 0; }
    .brand span { font-size: 2.3rem; font-weight: 800; letter-spacing: .22em; color: #0f1e36; text-transform: uppercase; }

    nav { background: #0f1e36; border: 1.5px solid #c5a059; border-radius: 16px; padding: 12px 48px; margin-bottom: 26px; display: flex; justify-content: space-between; flex-wrap: wrap; gap: 12px; box-shadow: 0 4px 14px rgba(15,30,54,.15); }
    nav button { background: none; border: none; color: #f9f4ed; font: 700 1.2rem "Courier New", monospace; cursor: pointer; padding: 5px 14px; border-radius: 8px; transition: .2s; }
    nav button:hover, nav button.active { background: #c5a059; color: #0f1e36; }

    /* Views */
    .view { display: none; }
    .view.active { display: block; }

    /* Home Banner & 3 Cards */
    .banner { position: relative; border-radius: 16px; overflow: hidden; min-height: 220px; margin-bottom: 24px; display: flex; align-items: center; background: #0f1e36; border: 1.5px solid #c5a059; }
    .banner img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
    .banner-text { position: relative; z-index: 1; width: 100%; padding: 30px 28px; background: linear-gradient(90deg, rgba(15,30,54,.88), rgba(15,30,54,.45)); color: #fff; }
    .banner-text h1 { font-size: 2.2rem; color: #e8c77b; margin-bottom: 10px; }
    .banner-text p { max-width: 780px; font-size: .95rem; color: #f6f2eb; }

    .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; margin-bottom: 28px; }
    .card { background: #fbf8f3; border: 1px solid #dfd3be; border-top: 4px solid #c5a059; border-radius: 14px; padding: 22px 20px; display: flex; flex-direction: column; box-shadow: 0 3px 10px rgba(15,30,54,.06); }
    .card h2 { font-size: 1.5rem; color: #0f1e36; margin-bottom: 14px; }
    .card img { width: 100%; height: 175px; object-fit: cover; border-radius: 8px; margin-bottom: 14px; background: #e6dccb; }
    .card p { font-size: .9rem; color: #2d3748; margin-bottom: 14px; }
    .card ul { list-style: none; margin-left: 14px; padding-left: 12px; border-left: 2px solid #c5a059; font-size: .88rem; line-height: 1.7; color: #0f1e36; font-weight: 600; }
    .link-btn { background: none; border: none; color: #8c6218; font-weight: 700; text-decoration: underline; font-size: .92rem; font-family: Georgia, serif; cursor: pointer; text-align: left; margin-top: auto; }
    .link-btn:hover { color: #0f1e36; }

    /* Panels, Menu, Forms & Admin */
    .panel { background: #fbf8f3; border: 1px solid #dfd3be; border-radius: 16px; padding: 26px; margin-bottom: 28px; box-shadow: 0 3px 12px rgba(15,30,54,.06); }
    .panel-head { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; margin-bottom: 20px; padding-bottom: 12px; border-bottom: 1.5px solid #dfd3be; }
    .panel-head h2 { font-size: 1.75rem; color: #0f1e36; }

    .filters { display: flex; gap: 8px; flex-wrap: wrap; }
    .filters button { background: #fff; border: 1px solid #0f1e36; color: #0f1e36; padding: 6px 14px; border-radius: 20px; font: .85rem Georgia, serif; cursor: pointer; }
    .filters button.active, .filters button:hover { background: #0f1e36; color: #e8c77b; border-color: #0f1e36; }

    .dish { background: #fff; border: 1px solid #e6dccb; border-radius: 12px; overflow: hidden; box-shadow: 0 2px 8px rgba(15,30,54,.06); }
    .dish img { width: 100%; height: 165px; object-fit: cover; background: #e6dccb; }
    .dish-info { padding: 14px 16px; }
    .dish-top { display: flex; justify-content: space-between; font-weight: 700; color: #0f1e36; margin-bottom: 4px; }
    .dish-top span:last-child { color: #9c7224; }
    .tag { display: inline-block; font-size: .75rem; background: #0f1e36; color: #e8c77b; padding: 2px 9px; border-radius: 4px; margin-bottom: 8px; }
    .dish p { font-size: .85rem; color: #444; }

    /* Contact Layout */
    .contact-wrap { display: grid; grid-template-columns: 1fr 1.3fr; gap: 24px; }
    .info-box { background: #0f1e36; color: #f6f2eb; border-radius: 12px; padding: 22px; border: 1.5px solid #c5a059; display: flex; flex-direction: column; gap: 14px; }
    .info-box h3 { color: #e8c77b; font-size: 1.3rem; border-bottom: 1px solid rgba(197,160,89,.4); padding-bottom: 8px; }
    .info-item strong { display: block; color: #e8c77b; font-size: .85rem; text-transform: uppercase; letter-spacing: .06em; }
    .info-item p { font-size: .92rem; color: #f6f2eb; }

    .form-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
    .field { display: flex; flex-direction: column; gap: 6px; }
    .field.full { grid-column: 1 / -1; }
    .field label { font-weight: 700; font-size: .9rem; color: #0f1e36; }
    .field input, .field select, .field textarea { padding: 10px 12px; border: 1px solid #cbbba0; border-radius: 8px; font: .95rem Georgia, serif; background: #fff; }
    .btn { background: #0f1e36; color: #e8c77b; border: 1px solid #c5a059; padding: 11px 22px; border-radius: 10px; font: 700 1rem "Courier New", monospace; cursor: pointer; width: fit-content; }
    .btn:hover { background: #c5a059; color: #0f1e36; }
    .msg { margin-top: 12px; padding: 10px 14px; border-radius: 8px; background: #e3efe8; color: #16422c; font-size: .9rem; display: none; }

    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; background: #fff; border-radius: 10px; overflow: hidden; font-size: .9rem; }
    th, td { padding: 11px 14px; text-align: left; border-bottom: 1px solid #e6dccb; }
    th { background: #0f1e36; color: #e8c77b; font-family: "Courier New", monospace; }
    .del-btn { background: #9b2226; color: #fff; border: none; padding: 5px 10px; border-radius: 6px; cursor: pointer; font-size: .8rem; }

    /* Footer */
    .footer-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 24px; margin-bottom: 24px; }
    .footer-box { border: 2px solid #c5a059; background: #0f1e36; padding: 8px 12px; margin-left: 16px; border-radius: 8px; }
    .footer-box svg { width: 52px; height: 52px; display: block; }
    .footer-line { flex: 1; max-width: 520px; padding-top: 24px; }
    .footer-line hr { border: none; border-top: 1.5px solid #c5a059; }
    .credit { text-align: center; font-size: .9rem; color: #0f1e36; font-weight: 600; }
    .credit span { color: #9c7224; font-weight: 700; }

    @media (max-width: 850px) { .grid-3, .contact-wrap { grid-template-columns: 1fr; } nav { padding: 12px 20px; } }
    @media (max-width: 580px) { .form-grid { grid-template-columns: 1fr; } .brand span { font-size: 1.6rem; letter-spacing: .14em; } .footer-top { flex-direction: column; align-items: center; } .footer-line { width: 100%; } }
  </style>
</head>
<body>
<div class="container">
  <header>
    <div class="brand" onclick="showView('home')">
      <!-- ROYAL COROMANDEL CREST LOGO -->
      <svg class="brand-icon" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" aria-label="Coromandel Crest">
        <circle cx="50" cy="50" r="46" fill="#0f1e36" stroke="#c5a059" stroke-width="4"/>
        <circle cx="50" cy="50" r="39" fill="none" stroke="#c5a059" stroke-width="1.2" stroke-dasharray="3 2"/>
        <path d="M32 34 L41 24 L50 32 L59 24 L68 34 L65 40 L35 40 Z" fill="#c5a059"/>
        <text x="50" y="65" text-anchor="middle" fill="#e8c77b" font-family="Georgia, serif" font-size="28" font-weight="bold">C</text>
        <path d="M30 74 Q50 82 70 74" fill="none" stroke="#c5a059" stroke-width="2" stroke-linecap="round"/>
      </svg>
      <span>COROMANDEL</span>
    </div>
  </header>

  <nav>
    <button class="nav-btn active" data-v="home" onclick="showView('home')">Home</button>
    <button class="nav-btn" data-v="menu" onclick="showView('menu')">Menu</button>
    <button class="nav-btn" data-v="admin" onclick="showView('admin')">Administration</button>
    <button class="nav-btn" data-v="contact" onclick="showView('contact')">Contact Us</button>
  </nav>

  <!-- HOME VIEW -->
  <main id="v-home" class="view active">
    <section class="banner">
      <!-- IMG 1: BANNER BACKGROUND (Replace src with your image path in VS Code) -->
      <img src="banner.jpeg" alt="Weekend Royal Feast" onerror="this.src='https://placehold.co/1080x260/0f1e36/e8c77b?text=Coromandel+Weekend+Feast'" />
      <div class="banner-text">
        <h1>30% Off This Weekend</h1>
        <p>Celebrate the flavors of the Coromandel coast with an exclusive 30% privilege on all royal platters, wood-fired seafood, and slow-cooked heritage delicacies this Friday through Sunday in Chennai.</p>
      </div>
    </section>

    <section class="grid-3">
      <article class="card">
        <h2>Our New Menu</h2>
        <!-- IMG 2: CARD 1 (Replace src with your dish image path) -->
        <img src="menu.jpeg" alt="Signature Dishes" onerror="this.src='https://placehold.co/400x220/0f1e36/e8c77b?text=Signature+Menu'" />
        <p>Explore 12 handcrafted coastal and royal specialties prepared with freshly roasted spices, catch-of-the-day seafood, and heirloom South Indian recipes.</p>
        <button class="link-btn" onclick="showView('menu')">See our new menu</button>
      </article>

      <article class="card">
        <h2>Book a table</h2>
        <!-- IMG 3: CARD 2 (Replace src with your dining table image path) -->
        <img src="booking.jpeg" alt="Royal Dining" onerror="this.src='https://placehold.co/400x220/0f1e36/e8c77b?text=Reserve+A+Table'" />
        <p>Plan an intimate family dinner, celebratory feast, or business luncheon in our warm, candle-lit dining hall on Cathedral Road.</p>
        <button class="link-btn" onclick="showView('book')">Book your table now</button>
      </article>

      <article class="card">
        <h2>Opening Hours</h2>
        <!-- IMG 4: CARD 3 (Replace src with your chef/kitchen image path) -->
        <img src="timing.jpeg" alt="Chef and Kitchen" onerror="this.src='https://placehold.co/400x220/0f1e36/e8c77b?text=Opening+Hours'" />
        <p>Our kitchen welcomes guests every afternoon and evening with freshly prepared coastal delicacies and warm hospitality.</p>
        <ul>
          <li>Mon - Fri: 2:00 PM - 10:00 PM</li>
          <li>Sat: 2:00 PM - 11:00 PM</li>
          <li>Sun: 2:00 PM - 9:00 PM</li>
        </ul>
      </article>
    </section>
  </main>

  <!-- MENU VIEW (12 DISHES) -->
  <section id="v-menu" class="view panel">
    <div class="panel-head">
      <h2>Coromandel Royal Menu</h2>
      <div class="filters">
        <button class="active" onclick="renderMenu('All', this)">All (12)</button>
        <button onclick="renderMenu('Starters', this)">Starters</button>
        <button onclick="renderMenu('Mains', this)">Mains</button>
        <button onclick="renderMenu('Seafood', this)">Seafood</button>
        <button onclick="renderMenu('Desserts', this)">Desserts</button>
      </div>
    </div>
    <div id="menu-list" class="grid-3"></div>
  </section>

  <!-- BOOK A TABLE VIEW -->
  <section id="v-book" class="view panel">
    <div class="panel-head"><h2>Book Your Table</h2></div>
    <form class="form-grid" onsubmit="addBooking(event)">
      <div class="field"><label>Full Name</label><input id="b-name" required placeholder="Your name" /></div>
      <div class="field"><label>Phone</label><input id="b-phone" type="tel" required placeholder="+91 98765 43210" /></div>
      <div class="field"><label>Date</label><input id="b-date" type="date" required /></div>
      <div class="field"><label>Time</label>
        <select id="b-time"><option>2:30 PM</option><option>5:00 PM</option><option selected>7:30 PM</option><option>9:00 PM</option></select>
      </div>
      <div class="field"><label>Guests</label>
        <select id="b-guests"><option>2 Guests</option><option>4 Guests</option><option>6 Guests</option><option>8+ Guests</option></select>
      </div>
      <div class="field"><label>Notes</label><input id="b-notes" placeholder="Window seat, birthday, etc." /></div>
      <div class="field full">
        <button class="btn" type="submit">Confirm Reservation</button>
        <div id="b-msg" class="msg"></div>
      </div>
    </form>
  </section>

  <!-- ADMINISTRATION VIEW -->
  <section id="v-admin" class="view panel">
    <div class="panel-head">
      <h2>Administration — Reservations</h2>
      <button class="btn" onclick="showView('book')">+ New Booking</button>
    </div>
    <div class="table-wrap">
      <table>
        <thead><tr><th>Name</th><th>Phone</th><th>Date</th><th>Time</th><th>Guests</th><th>Notes</th><th>Action</th></tr></thead>
        <tbody id="admin-rows"></tbody>
      </table>
    </div>
  </section>

  <!-- CONTACT VIEW (WITH CHENNAI ADDRESS, PHONE, EMAIL & SHOP TIMINGS) -->
  <section id="v-contact" class="view panel">
    <div class="panel-head"><h2>Contact Coromandel</h2></div>
    <div class="contact-wrap">
      <div class="info-box">
        <h3>Restaurant Details</h3>
        <div class="info-item">
          <strong>Address</strong>
          <p>Coromandel Restaurant, No. 42, Cathedral Road, Gopalapuram, Chennai, Tamil Nadu 600086</p>
        </div>
        <div class="info-item">
          <strong>Phone Number</strong>
          <p>+91 44 2811 0042 / +91 98401 23456</p>
        </div>
        <div class="info-item">
          <strong>Email</strong>
          <p>dining@coromandelchennai.com</p>
        </div>
        <div class="info-item">
          <strong>Shop Timing</strong>
          <p>Mon - Fri: 2:00 PM - 10:00 PM<br/>Saturday: 2:00 PM - 11:00 PM<br/>Sunday: 2:00 PM - 9:00 PM</p>
        </div>
      </div>

      <form class="form-grid" onsubmit="sendContact(event)">
        <div class="field"><label>Your Name</label><input id="c-name" required placeholder="Full name" /></div>
        <div class="field"><label>Email</label><input type="email" required placeholder="you@example.com" /></div>
        <div class="field full"><label>Message</label><textarea rows="4" required placeholder="Ask about private dining, catering, or feedback..."></textarea></div>
        <div class="field full">
          <button class="btn" type="submit">Send Message</button>
          <div id="c-msg" class="msg"></div>
        </div>
      </form>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="footer-top">
      <div class="footer-box" title="Coromandel Crest">
        <!-- FOOTER CREST ICON (Replaces placeholder ICON) -->
        <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" aria-label="Coromandel Emblem">
          <circle cx="50" cy="50" r="46" fill="#0f1e36" stroke="#c5a059" stroke-width="4"/>
          <path d="M32 34 L41 24 L50 32 L59 24 L68 34 L65 40 L35 40 Z" fill="#c5a059"/>
          <text x="50" y="65" text-anchor="middle" fill="#e8c77b" font-family="Georgia, serif" font-size="28" font-weight="bold">C</text>
          <path d="M30 74 Q50 82 70 74" fill="none" stroke="#c5a059" stroke-width="2" stroke-linecap="round"/>
        </svg>
      </div>
      <div class="footer-line"><hr /></div>
    </div>
    <p class="credit">Designed and Developed by <span>Rosun.B</span></p>
  </footer>
</div>

<script>
  // 12 DISHES — Edit names, prices, descriptions & image paths here in VS Code
  const dishes = [
    { name: "Coromandel Spiced Skewers", cat: "Starters", price: "₹320", img: "dish1.jpeg", desc: "Chargrilled vegetable and paneer skewers marinated in coastal herbs." },
    { name: "Crispy Pepper Calamari", cat: "Starters", price: "₹380", img: "dish2.jpeg", desc: "Lightly battered squid rings tossed with crushed pepper and curry leaves." },
    { name: "Roasted Garlic Bruschetta", cat: "Starters", price: "₹260", img: "dish3.jpeg", desc: "Toasted sourdough topped with vine tomatoes, basil, and olive oil." },
    { name: "Smoked Penne Arrabbiata", cat: "Mains", price: "₹420", img: "dish4.jpeg", desc: "Al dente penne pasta simmered in roasted tomato and chili garlic sauce." },
    { name: "Coastal Herb Grilled Chicken", cat: "Mains", price: "₹490", img: "dish5.jpeg", desc: "Flame-grilled chicken breast served with herb mash and charred greens." },
    { name: "Coromandel Royal Biryani", cat: "Mains", price: "₹460", img: "dish6.jpeg", desc: "Fragrant basmati rice slow-cooked with saffron and aromatic spices." },
    { name: "Truffle Mushroom Risotto", cat: "Mains", price: "₹450", img: "dish7.jpeg", desc: "Creamy Arborio rice folded with wild mushrooms and aged parmesan." },
    { name: "Pan-Seared Lemon Salmon", cat: "Seafood", price: "₹640", img: "dish8.jpeg", desc: "Fresh salmon fillet glazed with citrus butter over warm herb bean salad." },
    { name: "Malabar Prawn Masala", cat: "Seafood", price: "₹580", img: "dish9.jpeg", desc: "Jumbo prawns simmered in roasted coconut, tamarind, and spice gravy." },
    { name: "Grilled Sea Bass Fillet", cat: "Seafood", price: "₹610", img: "dish10.jpeg", desc: "Crisp-skinned sea bass served with saffron rice and lemon caper drizzle." },
    { name: "Lemon Basil Panna Cotta", cat: "Desserts", price: "₹240", img: "dish11.jpeg", desc: "Silky vanilla cream infused with fresh lemon zest and berry compote." },
    { name: "Dark Chocolate Lava Tart", cat: "Desserts", price: "₹280", img: "dish12.jpeg", desc: "Warm molten dark chocolate tart served alongside Madagascar vanilla gelato." }
  ];

  const bookings = [
    { name: "Arjun Kumar", phone: "+91 98401 11223", date: "2026-12-12", time: "7:30 PM", guests: "4 Guests", notes: "Window table" },
    { name: "Meera Nair", phone: "+91 98409 44556", date: "2026-12-13", time: "9:00 PM", guests: "2 Guests", notes: "Anniversary" }
  ];

  function showView(id) {
    document.querySelectorAll(".view").forEach(v => v.classList.toggle("active", v.id === "v-" + id));
    document.querySelectorAll(".nav-btn").forEach(b => b.classList.toggle("active", b.dataset.v === id));
    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  function renderMenu(cat = "All", btn) {
    if (btn) {
      document.querySelectorAll(".filters button").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
    }
    const list = cat === "All" ? dishes : dishes.filter(d => d.cat === cat);
    document.getElementById("menu-list").innerHTML = list.map((d, i) => `
      <article class="dish">
        <img src="${d.img}" alt="${d.name}" onerror="this.src='https://placehold.co/400x240/0f1e36/e8c77b?text=Dish+${i+1}'" />
        <div class="dish-info">
          <div class="dish-top"><span>${d.name}</span><span>${d.price}</span></div>
          <span class="tag">${d.cat}</span>
          <p>${d.desc}</p>
        </div>
      </article>`).join("");
  }

  function renderAdmin() {
    document.getElementById("admin-rows").innerHTML = bookings.length
      ? bookings.map((b, i) => `<tr><td>${b.name}</td><td>${b.phone}</td><td>${b.date}</td><td>${b.time}</td><td>${b.guests}</td><td>${b.notes || "-"}</td><td><button class="del-btn" onclick="bookings.splice(${i},1);renderAdmin()">Remove</button></td></tr>`).join("")
      : `<tr><td colspan="7">No reservations yet.</td></tr>`;
  }

  function addBooking(e) {
    e.preventDefault();
    const b = {
      name: document.getElementById("b-name").value,
      phone: document.getElementById("b-phone").value,
      date: document.getElementById("b-date").value,
      time: document.getElementById("b-time").value,
      guests: document.getElementById("b-guests").value,
      notes: document.getElementById("b-notes").value
    };
    bookings.push(b);
    renderAdmin();
    const msg = document.getElementById("b-msg");
    msg.style.display = "block";
    msg.textContent = `Reserved for ${b.name} (${b.guests}) on ${b.date} at ${b.time}.`;
    e.target.reset();
  }

  function sendContact(e) {
    e.preventDefault();
    const msg = document.getElementById("c-msg");
    msg.style.display = "block";
    msg.textContent = `Thank you, ${document.getElementById("c-name").value}! Our Chennai desk will reply shortly.`;
    e.target.reset();
  }

  renderMenu();
  renderAdmin();
</script>
</body>
</html>
# OUTPUT:
 <img width="1900" height="906" alt="restaurent screenshot" src="https://github.com/user-attachments/assets/c42da9c4-9add-468b-82d3-9b2a592dcc34" />


# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
