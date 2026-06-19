# Website
Website vansell
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>VansellStore Sultan</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
  margin:0;
  font-family: Arial;
  background:#0d0d0d;
  color:white;
}

header {
  text-align:center;
  padding:18px;
  font-size:22px;
  font-weight:bold;
  background:linear-gradient(90deg,#ff0000,#8b0000);
  box-shadow:0 0 15px red;
}

.container { padding:15px; }

.card {
  background:#141414;
  padding:15px;
  border-radius:12px;
  margin-bottom:15px;
  box-shadow:0 0 10px rgba(255,0,0,0.4);
}

h2 { color:#ff3c3c; }

input, select {
  width:100%;
  padding:10px;
  margin-top:8px;
  border:none;
  border-radius:6px;
  background:#1f1f1f;
  color:white;
}

button {
  width:100%;
  padding:12px;
  margin-top:10px;
  border:none;
  border-radius:8px;
  background:#ff0000;
  color:white;
  font-weight:bold;
  cursor:pointer;
  box-shadow:0 0 8px red;
}

button:hover {
  background:#cc0000;
}

.invoice {
  background:#000;
  padding:15px;
  margin-top:15px;
  border-radius:10px;
  box-shadow:0 0 10px red;
}

.admin {
  margin-top:20px;
}
</style>
</head>

<body>

<header>🔥 VANSELLSTORE 🔥</header>

<div class="container">

<div class="card">
<h2>📝 Order</h2>

<input id="nama" placeholder="Nama kamu">

<select id="layanan">
<option value="5000">Atur Uang - 5K</option>
<option value="8000">Atur Koin - 8K</option>
<option value="5000">ID Kostum - 5K</option>
<option value="4000">Unlock V16 - 4K</option>
<option value="3000">Semua Velg - 3K</option>
<option value="3000">Efek Asap - 3K</option>
<option value="4000">Ganti Password - 4K</option>
</select>

<select id="payment">
<option>DANA</option>
<option>GOPAY</option>
<option>OVO</option>
<option>BRI</option>
<option>QRIS</option>
</select>

<button onclick="buatInvoice()">Buat Invoice</button>

<div id="hasil"></div>
</div>

<div class="card admin">
<h2>📦 Admin Panel</h2>
<button onclick="lihatData()">Lihat Semua Order</button>
<div id="data"></div>
</div>

</div>

<script>
function buatInvoice(){
  let nama = document.getElementById("nama").value;
  if(!nama) return alert("Isi nama dulu!");

  let layananSelect = document.getElementById("layanan");
  let layanan = layananSelect.options[layananSelect.selectedIndex].text;
  let harga = layananSelect.value;

  let payment = document.getElementById("payment").value;

  let id = "INV" + Date.now();

  let html = `
  <div class="invoice">
  <b>🧾 INVOICE</b><br><br>
  ID: ${id}<br>
  Nama: ${nama}<br>
  Layanan: ${layanan}<br>
  Total: Rp ${harga}<br>
  Payment: ${payment}<br>
  Status: <span id="status-${id}">Menunggu Pembayaran</span><br><br>

  ${payment === "QRIS" ? '<img src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=VANSELLSTORE" />' : ''}

  <button onclick="konfirmasi('${id}')">Saya Sudah Bayar</button>
  <button onclick="kirimWA('${nama}','${layanan}')">Kirim ke WA</button>
  </div>
  `;

  document.getElementById("hasil").innerHTML = html;

  let data = JSON.parse(localStorage.getItem("orders") || "[]");
  data.push({id,nama,layanan,harga,payment,status:"Pending"});
  localStorage.setItem("orders", JSON.stringify(data));
}

function konfirmasi(id){
  let data = JSON.parse(localStorage.getItem("orders") || "[]");

  data = data.map(o=>{
    if(o.id===id){ o.status="Sudah Bayar"; }
    return o;
  });

  localStorage.setItem("orders", JSON.stringify(data));

  let statusEl = document.getElementById("status-"+id);
  if(statusEl) statusEl.innerText = "Sudah Bayar";

  alert("Pembayaran berhasil dikonfirmasi!");
}

function lihatData(){
  let data = JSON.parse(localStorage.getItem("orders") || "[]");

  let html="";
  data.forEach(o=>{
    html += `
    <div class="invoice">
    <b>${o.id}</b><br>
    ${o.nama}<br>
    ${o.layanan}<br>
    Rp ${o.harga}<br>
    ${o.payment}<br>
    Status: ${o.status}
    </div>
    `;
  });

  document.getElementById("data").innerHTML = html;
}

function kirimWA(nama, layanan){
  let text = `Halo VansellStore%0ASaya sudah order:%0A${nama}%0A${layanan}`;
  window.open("https://wa.me/6283147542349?text="+text);
}
</script>

</body>
</html>
