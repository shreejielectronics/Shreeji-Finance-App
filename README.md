
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shreeji Finance</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial;background:#f1f4f9;color:#182235}
header{background:#123d75;color:white;padding:20px;text-align:center}
nav{display:flex;overflow:auto;background:white;padding:10px;gap:6px;position:sticky;top:0}
button{border:0;padding:11px;border-radius:8px;background:#123d75;color:white;cursor:pointer}
nav button{background:#e5edf7;color:#123d75;white-space:nowrap}
main{max-width:850px;margin:auto;padding:15px}
.panel{display:none}
.panel.active{display:block}
.card{background:white;padding:16px;border-radius:12px;margin:12px 0;box-shadow:0 2px 8px #0001}
h2{color:#123d75}
label{display:block;margin:12px 0 5px;font-weight:bold}
input,select,textarea{width:100%;padding:12px;border:1px solid #ccd5e2;border-radius:8px;font-size:16px}
.btn{margin-top:12px}
.secondary{background:#e5edf7;color:#123d75}
.danger{background:#b42318}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.stat{background:#eaf2ff;padding:15px;border-radius:10px}
.stat strong{display:block;font-size:23px;margin-top:6px}
.item{border:1px solid #ddd;padding:12px;border-radius:9px;margin:10px 0}
.badge{background:#fff1c2;color:#815b00;padding:5px;border-radius:15px}
.ok{background:#d9fbe5;color:#176b3a}
footer{text-align:center;padding:20px;color:#65748b}
@media(max-width:480px){.row{display:block}}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
</style>
</head>
<body>

<header>
<h1>Shreeji Finance</h1>
<p>Customer & EMI Management System</p>
</header>

<nav>
<button onclick="tab('home',this)">Dashboard</button>
<button onclick="tab('add',this)">नया ग्राहक</button>
<button onclick="tab('customers',this)">ग्राहक</button>
<button onclick="tab('payment',this)">EMI भुगतान</button>
<button onclick="tab('records',this)">रिकॉर्ड</button>
</nav>

<main>

<section id="home" class="panel active">
<div class="card">
<h2>Finance Dashboard</h2>
<div class="stats">
<div class="stat">कुल ग्राहक<strong id="total">0</strong></div>
<div class="stat">चलते लोन<strong id="active">0</strong></div>
<div class="stat">कुल EMI<strong id="emiTotal">₹0</strong></div>
<div class="stat">भुगतान रिकॉर्ड<strong id="payTotal">0</strong></div>
</div>
</div>
<div class="card">
<h2>Shreeji Finance</h2>
ग्राहक जोड़ें, EMI की तारीख रखें और भुगतान का रिकॉर्ड देखें।
</div>
</section>

<section id="add" class="panel">
<div class="card">
<h2>नया ग्राहक जोड़ें</h2>
<form id="form">

<label>ग्राहक का नाम</label>
<input id="cname" required>

<label>मोबाइल नंबर</label>
<input id="phone" type="tel" pattern="[0-9]{10}" required>

<label>पता</label>
<textarea id="address"></textarea>

<label>उत्पाद का नाम</label>
<input id="product" placeholder="Amplifier आदि">

<label>लोन रकम</label>
<input id="loan" type="number" min="1" required>

<label>मासिक EMI</label>
<input id="emi" type="number" min="1" required>

<label>कुल किस्तें</label>
<input id="months" type="number" min="1" required>

<label>पहली EMI तारीख</label>
<input id="start" type="date" required>

<label>भुगतान तरीका</label>
<select id="method">
<option>Cash</option>
<option>UPI</option>
<option>Bank Transfer</option>
<option>AutoPay Mandate (सेटअप जरूरी)</option>
</select>

<button class="btn" type="submit">ग्राहक सेव करें</button>
</form>
</div>
</section>

<section id="customers" class="panel">
<div class="card">
<h2>ग्राहक सूची</h2>
<input id="search" placeholder="नाम या मोबाइल खोजें" oninput="render()">
<div id="list"></div>
</div>
</section>

<section id="payment" class="panel">
<div class="card">
<h2>EMI भुगतान दर्ज करें</h2>

<label>ग्राहक</label>
<select id="payCustomer"></select>

<label>भुगतान रकम</label>
<input id="payAmount" type="number" min="1">

<label>भुगतान तारीख</label>
<input id="payDate" type="date">

<label>भुगतान तरीका</label>
<select id="payMethod">
<option>Cash</option>
<option>UPI</option>
<option>Bank Transfer</option>
</select>

<label>Transaction ID</label>
<input id="txn">

<button onclick="addPayment()">भुगतान सेव करें</button>
</div>
</section>

<section id="records" class="panel">
<div class="card">
<h2>भुगतान रिकॉर्ड</h2>
<div id="recordsList"></div>
<button onclick="downloadCSV()">रिकॉर्ड डाउनलोड करें</button>
</div>
</section>

</main>

<footer>Shreeji Finance</footer>

<script>
let db=JSON.parse(localStorage.getItem("shreeji")||'{"customers":[],"payments":[]}');

function save(){
localStorage.setItem("shreeji",JSON.stringify(db));
refresh();
}

function tab(id,btn){
document.querySelectorAll(".panel").forEach(x=>x.classList.remove("active"));
document.getElementById(id).classList.add("active");
document.querySelectorAll("nav button").forEach(x=>x.style.background="#e5edf7");
btn.style.background="#c5d8f3";
refresh();
}

function money(n){
return "₹"+Number(n||0).toLocaleString("en-IN");
}

function esc(s){
return String(s||"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}

document.getElementById("form").addEventListener("submit",function(e){
e.preventDefault();

db.customers.push({
id:Date.now(),
name:cname.value,
phone:phone.value,
address:address.value,
product:product.value,
loan:+loan.value,
emi:+emi.value,
months:+months.value,
start:start.value,
method:method.value,
closed:false
});

save();
this.reset();
alert("ग्राहक सेव हो गया");
tab("customers",document.querySelectorAll("nav button")[2]);
});

function paid(id){
return db.payments.filter(p=>p.customerId===id).reduce((s,p)=>s+p.amount,0);
}

function render(){
let q=(document.getElementById("search").value||"").toLowerCase();

document.getElementById("list").innerHTML=db.customers
.filter(c=>(c.name+c.phone).toLowerCase().includes(q))
.map(c=>`
<div class="item">
<h3>${esc(c.name)}</h3>
मोबाइल: ${esc(c.phone)}<br>
उत्पाद: ${esc(c.product)}<br>
लोन: ${money(c.loan)}<br>
EMI: ${money(c.emi)} × ${c.months}<br>
शुरू: ${esc(c.start)}<br>
कुल भुगतान: ${money(paid(c.id))}<br>
बाकी: ${money(Math.max(0,c.emi*c.months-paid(c.id)))}<br>
${c.closed?"Loan बंद":"Active"}<br>
<button onclick="detail(${c.id})">विवरण</button>
<button onclick="choose(${c.id})">EMI दर्ज करें</button>
<button onclick="closeLoan(${c.id})">Loan बंद करें</button>
</div>`).join("")||"कोई ग्राहक नहीं";
}

function detail(id){
let c=db.customers.find(c=>c.id===id);
alert("नाम: "+c.name+"\nमोबाइल: "+c.phone+"\nलोन: "+money(c.loan)+"\nEMI: "+money(c.emi)+"\nभुगतान: "+money(paid(id))+"\nबाकी: "+money(Math.max(0,c.emi*c.months-paid(id))));
}

function choose(id){
document.getElementById("payCustomer").value=id;
tab("payment",document.querySelectorAll("nav button")[3]);
}

function closeLoan(id){
if(confirm("क्या लोन बंद करना है? बकाया रकम की पुष्टि करें।")){
db.customers.find(c=>c.id===id).closed=true;
save();
}
}

function addPayment(){
let id=+payCustomer.value;
let amount=+payAmount.value;
let date=payDate.value;

if(!id||amount<=0||!date){
alert("सभी जानकारी भरें");
return;
}

db.payments.push({
id:Date.now(),
customerId:id,
amount:amount,
date:date,
method:payMethod.value,
txn:txn.value
});

save();
payAmount.value="";
txn.value="";
alert("भुगतान रिकॉर्ड सेव हो गया");
}

function refresh(){
total.textContent=db.customers.length;
active.textContent=db.customers.filter(c=>!c.closed).length;
emiTotal.textContent=money(db.customers.reduce((s,c)=>s+c.emi*c.months,0));
payTotal.textContent=db.payments.length;

payCustomer.innerHTML=db.customers.map(c=>
`<option value="${c.id}">${esc(c.name)}</option>`
).join("");

render();

recordsList.innerHTML=db.payments.slice().reverse().map(p=>{
let c=db.customers.find(c=>c.id===p.customerId);
return `<div class="item">${esc(c?.name)}<br>
रकम: ${money(p.amount)}<br>
तारीख: ${esc(p.date)}<br>
तरीका: ${esc(p.method)}<br>
Txn: ${esc(p.txn)}</div>`;
}).join("")||"अभी रिकॉर्ड नहीं";
}

function downloadCSV(){
let rows=[["Name","Phone","Loan","EMI","Months","Start"],
...db.customers.map(c=>[c.name,c.phone,c.loan,c.emi,c.months,c.start])];
let csv=rows.map(r=>r.join(",")).join("\n");
let a=document.createElement("a");
a.href=URL.createObjectURL(new Blob([csv],{type:"text/csv"}));
a.download="Shreeji-Finance.csv";
a.click();
}

refresh();
</script>
</body>
</html>
