# DUMAS INFINITY 👑
DUMAS INFINITY 👑 TUP_UP JEUX, PRODUITS ET SERVICES 

<!DOCTYPE html>
<html lang="ht">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DUMAS INFINITY 👑</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#080812;
 color:white;
}
header{
 text-align:center;
 padding:25px 15px;
 background:linear-gradient(135deg,#170b35,#35105d,#090916);
 border-bottom:2px solid #b58aff;
}
header img{
 width:95%;
 max-width:650px;
 border-radius:15px;
}
header h1{
 color:#ffd700;
 font-size:30px;
 margin:12px 0 5px;
}
header p{color:#ddd}
nav{
 display:flex;
 justify-content:center;
 gap:10px;
 flex-wrap:wrap;
 padding:15px;
 background:#11111e;
}
nav button,.buy{
 border:0;
 border-radius:9px;
 padding:12px 18px;
 background:linear-gradient(90deg,#7b25d6,#bd69ff);
 color:white;
 font-weight:bold;
 cursor:pointer;
}
.container{
 max-width:1050px;
 margin:auto;
 padding:20px;
}
h2{
 color:#d5a5ff;
 text-align:center;
}
.balance{
 background:#171326;
 border:1px solid #9c57e8;
 padding:17px;
 border-radius:12px;
 text-align:center;
 margin-bottom:20px;
}
.balance strong{color:#ffd700}
.products{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
 gap:15px;
}
.product{
 background:#151522;
 border:1px solid #38304b;
 border-radius:13px;
 padding:18px;
 text-align:center;
}
.product h3{color:#f0caff}
.price{
 color:#ffd700;
 font-size:21px;
 font-weight:bold;
}
.buy{width:100%;margin-top:10px}
.panel{
 background:#151522;
 border:1px solid #8b50c7;
 border-radius:12px;
 padding:18px;
 margin-top:25px;
}
input,select{
 width:100%;
 padding:13px;
 margin:8px 0;
 border:1px solid #8061a7;
 border-radius:8px;
 background:#090914;
 color:white;
}
.hidden{display:none}
.order{
 background:#211a30;
 padding:12px;
 border-radius:8px;
 margin:10px 0;
}
footer{
 text-align:center;
 color:#aaa;
 padding:25px;
}
</style>
</head>

<body>

<header>
 <img src="dumas-logo.png" alt="DUMAS INFINITY Logo">
 <h1>DUMAS INFINITY 👑</h1>
 <p>Plis ke yon sit, se yon fanmi !</p>
</header>

<nav>
 <button onclick="showGame('all')">TOUT</button>
 <button onclick="showGame('flex')">FLEX CITY</button>
 <button onclick="showGame('freefire')">FREE FIRE</button>
 <button onclick="showOrders()">KÒMAND MWEN</button>
</nav>

<div class="container">

 <div class="balance">
  <strong>👑 DUMAS INFINITY</strong>
  <p>Byenveni nan magazen gaming lan!</p>
  <small>Balans ak peman reyèl poko aktive.</small>
 </div>

 <h2>🔥 PRODUITS DISPONIB</h2>
 <div class="products" id="products"></div>

 <div class="panel hidden" id="checkout">
  <h2>FÈ YON KÒMAND</h2>
  <p id="selectedProduct"></p>

  <input id="playerName" placeholder="Non ou">
  <input id="playerID" placeholder="ID jwè ou">

  <button class="buy" onclick="placeOrder()">
   KONFIME KÒMAND DEMO
  </button>
  <p id="message"></p>
 </div>

 <div class="panel hidden" id="orders">
  <h2>📦 KÒMAND MWEN</h2>
  <div id="orderList"></div>
 </div>

</div>

<footer>
 © 2026 DUMAS INFINITY 👑
 <p>Tout dwa rezève.</p>
</footer>

<script>
const products = [
 {game:"flex",name:"FLEX PASS",price:615},
 {game:"flex",name:"825 Diamonds",price:500},
 {game:"flex",name:"125 Diamonds",price:300},
 {game:"flex",name:"60 Diamonds",price:250},
 {game:"flex",name:"300 Diamonds",price:400},
 {game:"flex",name:"1 Kantenè",price:200},
 {game:"flex",name:"2 Kantenè",price:400},
 {game:"flex",name:"3 Kantenè",price:600},
 {game:"flex",name:"50 Kantenè",price:10000},
 {game:"flex",name:"VIP",price:1000},
 {game:"freefire",name:"Bouyha Pass",price:1000},
 {game:"freefire",name:"110 Diamonds",price:150},
 {game:"freefire",name:"220 Diamonds",price:300},
 {game:"freefire",name:"1000 Diamonds",price:1500}
];

let selected = null;

function showGame(game){
 document.getElementById("checkout").classList.add("hidden");
 document.getElementById("orders").classList.add("hidden");

 const list = document.getElementById("products");
 list.innerHTML = "";

 products.filter(p=>game==="all"||p.game===game)
 .forEach(p=>{
  const card=document.createElement("div");
  card.className="product";
  card.innerHTML=`
   <h3>${p.game==="flex"?"🏙️ FLEX CITY":"🔥 FREE FIRE"}</h3>
   <p>${p.name}</p>
   <div class="price">${p.price} HTG</div>
   <button class="buy">ACHTE KOUNYE A</button>
  `;
  card.querySelector("button").onclick=()=>chooseProduct(p);
  list.appendChild(card);
 });
}

function chooseProduct(p){
 selected=p;
 document.getElementById("selectedProduct").textContent=
 p.name+" — "+p.price+" HTG";
 document.getElementById("checkout").classList.remove("hidden");
 document.getElementById("orders").classList.add("hidden");
 document.getElementById("message").textContent="";
 document.getElementById("checkout").scrollIntoView({behavior:"smooth"});
}

function placeOrder(){
 if(!selected)return;

 const name=document.getElementById("playerName").value.trim();
 const id=document.getElementById("playerID").value.trim();

 if(!name||!id){
  document.getElementById("message").textContent=
  "Tanpri ranpli non ou ak ID jwè ou.";
  return;
 }

 const orders=JSON.parse(localStorage.getItem("dumasOrders")||"[]");
 orders.push({
  name:name,
  playerID:id,
  product:selected.name,
  price:selected.price,
  status:"DEMO — AN ATANT"
 });

 localStorage.setItem("dumasOrders",JSON.stringify(orders));

 document.getElementById("message").textContent=
 "Kòmand demonstrasyon an anrejistre sou aparèy sa a.";

 document.getElementById("playerName").value="";
 document.getElementById("playerID").value="";
}

function showOrders(){
 document.getElementById("checkout").classList.add("hidden");
 document.getElementById("orders").classList.remove("hidden");

 const orders=JSON.parse(localStorage.getItem("dumasOrders")||"[]");
 const list=document.getElementById("orderList");

 list.innerHTML=orders.length?"":"Pa gen kòmand pou kounye a.";

 orders.forEach(o=>{
  const item=document.createElement("div");
  item.className="order";
  item.textContent=
  o.product+" — "+o.price+" HTG | ID: "+o.playerID+
  " | "+o.status;
  list.appendChild(item);
 });
}

showGame("all");
</script>

</body>
</html>
