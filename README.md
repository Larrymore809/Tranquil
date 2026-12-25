# Tranquil
Finding and buying items within campuses
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Campus Market - Buy & Sell</title>
<style>
  body { font-family: Arial, sans-serif; margin: 0; background: #f4f6f8; }
  header { background: #0a7a42; color: white; padding: 20px; text-align: center; }
  .container { max-width: 1000px; margin: auto; padding: 15px; }
  input, select, button { width: 100%; padding: 12px; margin: 6px 0; border-radius: 8px; border: 1px solid #ccc; box-sizing: border-box; }
  button { background: #0a7a42; color: white; border: none; font-weight: bold; cursor: pointer; }
  .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 15px; margin-top: 15px; }
  .card { background: white; padding: 15px; border-radius: 12px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
  .price { color: #0a7a42; font-weight: bold; font-size: 18px; }
  .tag { background: #e6f4ec; padding: 4px 8px; border-radius: 20px; font-size: 12px; }
  .whatsapp { background: #25D366; }
  .box { background: white; padding: 15px; border-radius: 12px; margin-bottom: 15px; }
</style>
</head>
<body>

<header>
  <h1>🎓 Campus Market</h1>
  <p>Buy and sell basic things on campus</p>
</header>

<div class="container">

  <div class="box">
    <h3>🔍 Find something</h3>
    <input id="search" placeholder="Search textbook, phone, bed, clothes..." oninput="showItems()">
    <select id="category" onchange="showItems()">
      <option value="">All Categories</option>
      <option>Textbooks</option>
      <option>Phones & Gadgets</option>
      <option>Hostel Items</option>
      <option>Clothes & Shoes</option>
      <option>Food & Provisions</option>
      <option>Other</option>
    </select>
  </div>

  <div class="box">
    <h3>➕ Sell something</h3>
    <input id="name" placeholder="Item name e.g. Chemistry Textbook">
    <input id="price" type="number" placeholder="Price in Naira e.g. 5000">
    <select id="itemCategory">
      <option>Textbooks</option>
      <option>Phones & Gadgets</option>
      <option>Hostel Items</option>
      <option>Clothes & Shoes</option>
      <option>Food & Provisions</option>
      <option>Other</option>
    </select>
    <input id="location" placeholder="Location e.g. Malete Hostel">
    <input id="phone" placeholder="Your WhatsApp number e.g. 08012345678">
    <button onclick="addItem()">Post Item for Sale</button>
  </div>

  <h3>🛍️ Items for Sale</h3>
  <div class="grid" id="items"></div>

</div>

<script>
let items = [
  {name:"Engineering Mathematics Textbook", price:6000, category:"Textbooks", location:"Malete", phone:"08012345678"},
  {name:"Fairly Used Mattress", price:25000, category:"Hostel Items", location:"School Hostel", phone:"08012345678"},
  {name:"iPhone Charger", price:3500, category:"Phones & Gadgets", location:"Campus Gate", phone:"08012345678"}
];

function showItems() {
  let search = document.getElementById("search").value.toLowerCase();
  let category = document.getElementById("category").value;
  let html = "";

  items.forEach(item => {
    if (item.name.toLowerCase().includes(search) && (category === "" || item.category === category)) {
      let whatsappNumber = "234" + item.phone.slice(1);
      html += `
        <div class="card">
          <span class="tag">${item.category}</span>
          <h3>${item.name}</h3>
          <p class="price">₦${Number(item.price).toLocaleString()}</p>
          <p>📍 ${item.location}</p>
          <a href="https://wa.me/${whatsappNumber}?text=Hi, I want to buy your ${item.name}" target="_blank">
            <button class="whatsapp">Chat Seller on WhatsApp</button>
          </a>
        </div>`;
    }
  });

  document.getElementById("items").innerHTML = html || "<p>No item found.</p>";
}

function addItem() {
  let name = document.getElementById("name").value;
  let price = document.getElementById("price").value;
  let category = document.getElementById("itemCategory").value;
  let location = document.getElementById("location").value;
  let phone = document.getElementById("phone").value;

  if (!name || !price || !phone) {
    alert("Please fill item name, price and WhatsApp number");
    return;
  }

  items.unshift({name, price, category, location, phone});
  showItems();
  alert("Item posted successfully!");
}

showItems();
</script>

</body>
</html>
