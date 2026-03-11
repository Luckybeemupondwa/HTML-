<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lucky Bee POS V9 Ultimate</title>
<style>
body{
  font-family: Arial, sans-serif;
  background:#0f172a;
  color:white;
  margin:0;
}
header{
  background:#facc15;
  color:black;
  padding:15px;
  display:flex;
  justify-content:space-between;
}
.container{
  max-width:1000px;
  margin:auto;
  padding:20px;
}
.card{
  background:#1e293b;
  padding:20px;
  border-radius:10px;
  margin-bottom:20px;
}
input{
  padding:8px;
  margin:5px;
  border:none;
  border-radius:6px;
}
button{
  padding:8px 15px;
  margin:5px;
  background:#22c55e;
  color:white;
  border:none;
  border-radius:6px;
  cursor:pointer;
}
footer{
  text-align:center;
  padding:15px;
  background:#020617;
  margin-top:20px;
}
.login-card{
  max-width:400px;
  margin:50px auto;
  text-align:center;
}
#inventory div, #cart div{
  margin-bottom:8px;
  border-bottom:1px solid #334155;
  padding-bottom:5px;
}
</style>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body>

<!-- LOGIN PAGE -->
<div id="loginPage">
  <div class="card login-card">
    <h2>🐝 Lucky Bee POS V9 Ultimate</h2>
    <input id="user" placeholder="Username">
    <input id="pass" type="password" placeholder="Password">
    <button onclick="login()">Login</button>
    <p>Admin: admin/1234 | Cashier: cashier/1111</p>
  </div>
</div>

<!-- MAIN APP -->
<div id="app" style="display:none">
<header>
  <b>Lucky Bee POS V9 Ultimate</b>
  <button onclick="logout()">Logout</button>
</header>

<div class="container">

<!-- DASHBOARD -->
<div class="card">
  <h3>Dashboard</h3>
  <p>Total Money (K): <span id="money">-</span></p>
  <p>Items Sold: <span id="sales">-</span></p>
  <p>Total Products: <span id="products">-</span></p>
  <canvas id="moneyChart" height="100"></canvas>
</div>

<!-- ADMIN ONLY: ADD PRODUCT -->
<div class="card" id="adminPanel" style="display:none">
  <h3>Admin Panel - Add Product</h3>
  <input id="pname" placeholder="Product name">
  <input id="pprice" placeholder="Price (K)">
  <input id="pstock" placeholder="Stock">
  <label><input type="checkbox" id="notForSale"> Not for sale</label>
  <button onclick="addProduct()">Add Product</button>
</div>

<!-- SEARCH INVENTORY -->
<div class="card">
  <input id="search" placeholder="Search inventory..." onkeyup="render()">
</div>

<!-- INVENTORY -->
<div class="card">
  <h3>Inventory</h3>
  <div id="inventory"></div>
</div>

<!-- CART -->
<div class="card" id="cartPanel">
  <h3>Cart</h3>
  <div id="cart">Cart empty</div>
  <button onclick="checkout()">Checkout</button>
</div>

<!-- RECEIPT -->
<div class="card">
  <h3>Receipt</h3>
  <div id="receipt">No receipt yet</div>
  <button onclick="printReceipt()">Print</button>
</div>

</div>

<footer>
© 2026 Lucky Bee POS — All Rights Reserved
</footer>

<script>
let products = JSON.parse(localStorage.getItem("products")) || [];
let cart = [];
let sales = JSON.parse(localStorage.getItem("sales")) || [];
let currentUser = null;

function login(){
  let u = document.getElementById("user").value.trim().toLowerCase();
  let p = document.getElementById("pass").value.trim();

  if(u==="admin" && p==="1234"){
    currentUser = "admin";
  } else if(u==="cashier" && p==="1111"){
    currentUser = "cashier";
  } else {
    alert("Wrong login");
    return;
  }

  document.getElementById("loginPage").style.display="none";
  document.getElementById("app").style.display="block";

  if(currentUser==="admin"){
    document.getElementById("adminPanel").style.display="block";
    document.getElementById("cartPanel").style.display="none";
  } else {
    document.getElementById("adminPanel").style.display="none";
    document.getElementById("cartPanel").style.display="block";
  }

  render();
  updateDashboard();
}

function logout(){
  localStorage.setItem("products", JSON.stringify(products));
  localStorage.setItem("sales", JSON.stringify(sales));
  location.reload();
}

function addProduct(){
  if(currentUser!=="admin") return;
  let name = document.getElementById("pname").value;
  let price = Number(document.getElementById("pprice").value);
  let stock = Number(document.getElementById("pstock").value);
  let notForSale = document.getElementById("notForSale").checked;
  if(!name || price<=0 || stock<0){
    alert("Enter valid product data");
    return;
  }
  products.push({id: Date.now(), name, price, stock, notForSale});
  localStorage.setItem("products", JSON.stringify(products));
  render();
  document.getElementById("pname").value="";
  document.getElementById("pprice").value="";
  document.getElementById("pstock").value="";
  document.getElementById("notForSale").checked=false;
}

function addCart(id){
  if(currentUser!=="cashier") return;
  let p = products.find(x => x.id==id);
  if(p.stock<=0 || p.notForSale){
    alert("Cannot add this item");
    return;
  }
  let item = cart.find(c => c.id==id);
  if(item){item.qty++;}else{cart.push({id:p.id,name:p.name,price:p.price,qty:1});}
  render();
}

function removeCart(id){cart = cart.filter(c=>c.id!=id); render();}

function checkout(){
  if(currentUser!=="cashier"){alert("Only cashiers checkout"); return;}
  if(cart.length==0){alert("Cart empty"); return;}
  let receipt="Lucky Bee POS V9 Ultimate<br>";
  let total=0;
  cart.forEach(c=>{
    let p = products.find(x=>x.id==c.id);
    p.stock -= c.qty;
    let cost = c.qty*p.price;
    total += cost;
    sales.push({...c,time:new Date().toLocaleString(),cashier:currentUser});
    receipt += `${c.name} x${c.qty} - K${cost}<br>`;
  });
  receipt += `<br>Total: K${total}`;
  document.getElementById("receipt").innerHTML=receipt;
  cart = [];
  localStorage.setItem("products", JSON.stringify(products));
  localStorage.setItem("sales", JSON.stringify(sales));
  render();
  updateDashboard();
}

function render(){
  let search = document.getElementById("search").value.toLowerCase();
  let inv="";
  products.filter(p=>p.name.toLowerCase().includes(search)).forEach(p=>{
    let warn = p.stock<=5?"⚠ Low Stock":"";
    let saleTag = p.notForSale?"❌ Not for sale":"";
    let addBtn = currentUser==="cashier" && !p.notForSale && p.stock>0
      ?`<button onclick="addCart(${p.id})">Add</button>`:"";
    inv += `<div>${p.name} (K${p.price}) Stock:${p.stock} ${warn} ${saleTag} ${addBtn}</div>`;
  });
  document.getElementById("inventory").innerHTML=inv;
  document.getElementById("cart").innerHTML = cart.length==0
    ?"Cart empty"
    :cart.map(c=>`${c.name} x${c.qty} <button onclick="removeCart(${c.id})">Remove</button>`).join("");
  updateDashboard();
}

function updateDashboard(){
  let money=0, items=0;
  sales.filter(s=>currentUser==="admin" || s.cashier===currentUser).forEach(s=>{
    money+=s.price*s.qty; items+=s.qty;
  });
  document.getElementById("money").innerText = money||"-";
  document.getElementById("sales").innerText = items||"-";
  document.getElementById("products").innerText = products.length||"-";
  drawMoneyChart();
}

function drawMoneyChart(){
  let ctx = document.getElementById('moneyChart').getContext('2d');
  let filteredSales = sales.filter(s=>currentUser==="admin" || s.cashier===currentUser);
  let chartData = filteredSales.map(s=>s.price*s.qty);
  let labels = filteredSales.map(s=>s.time);
  if(window.moneyChartInstance) window.moneyChartInstance.destroy();
  window.moneyChartInstance = new Chart(ctx, {
    type:'line',
    data:{labels,datasets:[{label:'Sale (K)',data:chartData,borderColor:'yellow',fill:false}]},
    options:{responsive:true,scales:{y:{beginAtZero:true}}}
  });
}

function printReceipt(){
  let r = document.getElementById("receipt").innerHTML;
  let w = window.open();
  w.document.write(r);
  w.print();
}
</script>

</body>
</html># HTML-
