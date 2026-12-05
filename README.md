<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Burger House</title>
  <link rel="stylesheet" href="./style.css" />
</head>
<body>

  <header>
    <div class="nav-container">
      <a href="#" class="brand">
        <span class="brand-logo">🍔</span>
        <span>Burger house</span>
      </a>
      <nav>
        <a href="#menu">MENU</a>
        <a href="#order">ĐẶT MÓN</a>
        <a href="#contact">LIÊN HỆ</a>
      </nav>
    </div>
  </header>

  <section class="hero-section">
    <div class="carousel" id="carousel">
      <div class="slide active">
        <img src="./ảnh món ăn/slide1.jpg" alt="Mua 1 tặng 1" />
      </div>

      <div class="slide">
        <img src="./ảnh món ăn/slide2.jpg" alt="Ưu đãi giới hạn" />
      </div>

      <div class="slide">
        <img src="./ảnh món ăn/slide3.jpg" alt="Sắp ra mắt chi nhánh mới" />
      </div>

      <button class="carousel-btn prev" aria-label="Slide trước" onclick="changeSlide(-1)">‹</button>
      <button class="carousel-btn next" aria-label="Slide tiếp" onclick="changeSlide(1)">›</button>

      <div class="carousel-dots" id="dots"></div>
    </div>
  </section>

  <section class="section">
    <h2 class="section-heading">Món ăn nổi bật</h2>
    <div class="featured-grid">
      <div class="featured-card" onclick="addToOrder('cheese-sticks', 1)">
        <img src="./ảnh món ăn/Cheese sticks.jpg" alt="Món nổi bật 1" style="width: 100%; height: 180px; border-radius: 8px; object-fit: cover; display: block;" />
      </div>

      <div class="featured-card" onclick="addToOrder('burger-1', 1)">
        <img src="./ảnh món ăn/banner1.jpg" alt="Món nổi bật 2" style="width: 100%; height: 180px; border-radius: 8px; object-fit: cover; display: block;" />
      </div>

      <div class="featured-card" onclick="addToOrder('french-fries', 1)">
        <img src="./ảnh món ăn/French fries.jpg" alt="Món nổi bật 3" style="width: 100%; height: 180px; border-radius: 8px; object-fit: cover; display: block;" />
      </div>
    </div>
  </section>

  <section class="section" id="menu">
    <h2 class="section-heading">Menu món ăn</h2>
    <div class="menu-layout">
      <div class="category-list" id="categoryList">
        <button class="cat-btn active" data-cat="all">Tất cả</button>
        <button class="cat-btn" data-cat="combo">Combo</button>
        <button class="cat-btn" data-cat="burger">Burger</button>
        <button class="cat-btn" data-cat="snack">Ăn vặt</button>
        <button class="cat-btn" data-cat="drink">Đồ uống</button>
      </div>

      <div class="products-grid" id="productsGrid"></div>
    </div>
  </section>

  <section class="section" id="order">
    <div class="order-box">
      <h2 class="order-title">Đặt Món</h2>
      <div class="order-grid">
        <div>
          <div class="order-items" id="orderItems"></div>
          <div class="total-bar">
            <span>Tổng cộng</span>
            <span id="totalPrice">0 đ</span>
          </div>
          <button class="submit-order-btn" onclick="submitOrder()">Đặt hàng</button>
          <div class="order-message" id="orderMessage"></div>
        </div>

        <div class="checkout-panel">
          <h3>Thông tin giao hàng</h3>
          <div class="form-group">
            <input type="text" id="customerName" placeholder="Họ và tên" />
          </div>
          <div class="form-group">
            <input type="tel" id="customerPhone" placeholder="Số điện thoại" />
          </div>
          <div class="form-group">
            <input type="text" id="customerAddress" placeholder="Địa chỉ nhận hàng" />
          </div>

          <div class="payment-options">
            <label>
              <input type="radio" name="payment" value="Chuyển khoản ngân hàng" checked />
              Chuyển khoản ngân hàng
            </label>
            <label>
              <input type="radio" name="payment" value="Thanh toán khi nhận hàng" />
              Thanh toán khi nhận hàng
            </label>
          </div>
        </div>
      </div>
    </div>
  </section>

  <footer id="contact">
    <div class="footer-inner">
      <h2 class="footer-title">THÔNG TIN LIÊN HỆ</h2>
      <div class="footer-info">
        <p><strong>Địa chỉ:</strong> 123 Nguyễn Văn Cừ, Nghệ An, Việt Nam</p>
        <p><strong>Điện thoại:</strong> 0987 654 321</p>
        <p><strong>Email:</strong> burgerhouse@gmail.com</p>
      </div>
      <div class="socials">
        <a href="https://facebook.com" target="_blank" rel="noopener">
          <span class="social-icon icon-fb">f</span>
          <span>Facebook</span>
        </a>
        <a href="https://instagram.com" target="_blank" rel="noopener">
          <span class="social-icon icon-ig">◎</span>
          <span>Instagram</span>
        </a>
        <a href="https://tiktok.com" target="_blank" rel="noopener">
          <span class="social-icon icon-tt">♪</span>
          <span>TikTok</span>
        </a>
        <a href="https://zalo.me" target="_blank" rel="noopener">
          <span class="zalo-text">Zalo</span>
        </a>
      </div>
    </div>
  </footer>

  <script>
    const menuData = [
      { id: "burger-1", name: "Burger Gà Giòn", price: 35000, category: "burger", image: "./ảnh món ăn/banner1.jpg" },
      { id: "burger-2", name: "Burger Cá Giòn", price: 38000, category: "burger", image: "./ảnh món ăn/banner2.jpg" },
      { id: "burger-3", name: "Burger Bò Phô Mai", price: 45000, category: "burger", image: "./ảnh món ăn/banner3.jpg" },
      { id: "hotdog", name: "Hotdog Đặc Biệt", price: 30000, category: "combo", image: "./ảnh món ăn/hot dog.jpg" },
      { id: "cheese-sticks", name: "Phô Mai Que", price: 25000, category: "snack", image: "./ảnh món ăn/Cheese sticks.jpg" },
      { id: "french-fries", name: "Khoai Tây Chiên", price: 25000, category: "snack", image: "./ảnh món ăn/French fries.jpg" },
      { id: "fried-onions", name: "Hành Tây Chiên Giòn", price: 25000, category: "snack", image: "./ảnh món ăn/Frisd onions.jpg" },
      { id: "nuggets", name: "Gà Viên Chiên (Nuggets)", price: 30000, category: "snack", image: "./ảnh món ăn/Nuggets.jpg" },
      { id: "pepsi-zero", name: "Pepsi Không Calo", price: 15000, category: "drink", image: "./ảnh món ăn/pepsi 0.jpg" },
      { id: "pepsi", name: "Pepsi", price: 15000, category: "drink", image: "./ảnh món ăn/pepsi.jpg" },
      { id: "sprite", name: "Sprite", price: 15000, category: "drink", image: "./ảnh món ăn/Sprite.jpg" },
      { id: "water", name: "Nước Suối Aquafina", price: 10000, category: "drink", image: "./ảnh món ăn/Water.jpg" }
    ];

    const cart = {
      "burger-1": 1,
      "french-fries": 1,
      "pepsi": 1
    };

    // Carousel
    let currentSlide = 0;
    const slides = document.querySelectorAll(".slide");
    const dotsContainer = document.getElementById("dots");

    slides.forEach((_, idx) => {
      const btn = document.createElement("button");
      btn.className = "dot" + (idx === 0 ? " active" : "");
      btn.addEventListener("click", () => goToSlide(idx));
      dotsContainer.appendChild(btn);
    });

    function goToSlide(index) {
      if (slides.length === 0) return;
      slides[currentSlide].classList.remove("active");
      dotsContainer.children[currentSlide].classList.remove("active");
      currentSlide = (index + slides.length) % slides.length;
      slides[currentSlide].classList.add("active");
      dotsContainer.children[currentSlide].classList.add("active");
    }

    function changeSlide(step) {
      goToSlide(currentSlide + step);
    }

    setInterval(() => changeSlide(1), 5000);

    // Render Menu
    const productsGrid = document.getElementById("productsGrid");
    const categoryButtons = document.querySelectorAll(".cat-btn");

    function formatVND(amount) {
      return amount.toLocaleString("vi-VN") + " đ";
    }

    function renderProducts(category = "all") {
      const filtered = category === "all"
        ? menuData
        : menuData.filter(item => item.category === category);

      productsGrid.innerHTML = filtered.map(item => `
        <div class="product-card">
          <div class="product-img">
            <img src="${item.image}" alt="${item.name}" style="width: 100%; height: 120px; object-fit: cover; border-radius: 6px;" />
          </div>
          <div class="product-name">${item.name}</div>
          <button class="price-pill" onclick="addToOrder('${item.id}', 1)">
            ${formatVND(item.price)} +
          </button>
        </div>
      `).join("");
    }

    categoryButtons.forEach(btn => {
      btn.addEventListener("click", () => {
        categoryButtons.forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        renderProducts(btn.dataset.cat);
      });
    });

    // Order / Cart
    function addToOrder(id, delta) {
      const nextQty = (cart[id] || 0) + delta;
      if (nextQty <= 0) {
        delete cart[id];
      } else {
        cart[id] = nextQty;
      }
      renderOrder();
    }

    function renderOrder() {
      const orderItemsEl = document.getElementById("orderItems");
      const totalPriceEl = document.getElementById("totalPrice");
      const entries = Object.entries(cart);

      if (entries.length === 0) {
        orderItemsEl.innerHTML = `<p>Chưa có món nào trong đơn. Nhấn vào giá món ở menu để thêm.</p>`;
        totalPriceEl.textContent = "0 đ";
        return;
      }

      let total = 0;
      orderItemsEl.innerHTML = entries.map(([id, qty]) => {
        const item = menuData.find(m => m.id === id);
        if (!item) return "";
        const subtotal = item.price * qty;
        total += subtotal;
        return `
          <div class="order-row">
            <div>
              <strong>${item.name}</strong><br />
              <small>${formatVND(item.price)}</small>
            </div>
            <div class="qty-controls">
              <button class="qty-btn" onclick="addToOrder('${id}', -1)">-</button>
              <span>${qty}</span>
              <button class="qty-btn" onclick="addToOrder('${id}', 1)">+</button>
            </div>
          </div>
        `;
      }).join("");

      totalPriceEl.textContent = formatVND(total);
    }

    function submitOrder() {
      const name = document.getElementById("customerName").value.trim();
      const phone = document.getElementById("customerPhone").value.trim();
      const address = document.getElementById("customerAddress").value.trim();
      const checkedPayment = document.querySelector('input[name="payment"]:checked');
      const payment = checkedPayment ? checkedPayment.value : "";
      const msgEl = document.getElementById("orderMessage");

      if (Object.keys(cart).length === 0) {
        alert("Vui lòng chọn ít nhất một món!");
        return;
      }
      if (!name || !phone || !address || !payment) {
        alert("Vui lòng nhập đầy đủ họ tên, số điện thoại, địa chỉ giao hàng và phương thức thanh toán!");
        return;
      }

      msgEl.style.display = "block";
      msgEl.textContent = `Đặt hàng thành công cho ${name} (${phone}) · Thanh toán: ${payment}.`;
    }

    renderProducts();
    renderOrder();
  </script>
</body>
</html>
