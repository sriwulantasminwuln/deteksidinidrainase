
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Monitoring IoT Drainase</title>

  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      font-family: system-ui, sans-serif;
      background: #f1f5f9;
      color: #1e293b;
    }

    .card {
      background: white;
      padding: 20px;
      border-radius: 16px;
      border: 1px solid #e2e8f0;
      box-shadow: 0 2px 5px rgba(0,0,0,0.04);
    }

    .value {
      font-size: 30px;
      font-weight: 800;
      margin-top: 8px;
      color: #0f172a;
    }

    .unit {
      font-size: 14px;
      color: #94a3b8;
      font-weight: normal;
    }

    .btn {
      padding: 11px 16px;
      border-radius: 9px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-primary {
      background: #2563eb;
      color: white;
    }

    .btn-secondary {
      background: white;
      border: 1px solid #cbd5e1;
    }

    .led {
      width: 17px;
      height: 17px;
      border-radius: 50%;
      background: #cbd5e1;
      margin: 5px auto;
    }

    .green {
      background: #10b981;
      box-shadow: 0 0 10px #10b981;
    }

    .yellow {
      background: #f59e0b;
      box-shadow: 0 0 10px #f59e0b;
    }

    .red {
      background: #ef4444;
      box-shadow: 0 0 10px #ef4444;
    }

    .progress {
      height: 9px;
      background: #e2e8f0;
      border-radius: 10px;
      overflow: hidden;
      margin-top: 12px;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: #10b981;
      transition: width .3s;
    }
  </style>
</head>

<body class="p-4 md:p-8">

<div class="max-w-6xl mx-auto space-y-5">

  <!-- HEADER -->
  <div class="card">
    <div class="flex items-center gap-4">
      <div class="w-12 h-12 rounded-xl bg-blue-100 flex items-center justify-center text-2xl">
        ≈
      </div>

      <div>
        <p class="text-xs font-bold text-blue-600">
          SISTEM IOT MONITORING REAL-TIME
        </p>

        <h1 class="text-xl md:text-2xl font-bold">
          Deteksi Dini Penyumbatan Drainase Tertutup
        </h1>

        <p class="text-sm text-slate-500">
          Berbasis Internet of Things
        </p>
      </div>
    </div>
  </div>

  <!-- INFORMASI KONEKSI -->
  <div class="flex flex-wrap gap-2">
    <span class="bg-white border rounded-full px-4 py-2 text-xs">
      Waktu: <span id="clock">--:--:--</span>
    </span>

    <span id="hardware-status"
      class="bg-slate-100 text-slate-600 rounded-full px-4 py-2 text-xs">
      Hardware: menunggu
    </span>

    <span id="mode-status"
      class="bg-blue-100 text-blue-700 rounded-full px-4 py-2 text-xs">
      Mode: Demo
    </span>
  </div>

  <!-- KONEKSI BLYNK -->
  <div class="card space-y-3">

    <div class="flex justify-between items-center gap-2">
      <h2 class="font-bold">Koneksi Blynk REST API</h2>

      <span id="blynk-status"
        class="text-xs text-red-600">
        Belum tersambung
      </span>
    </div>

    <p class="text-xs text-slate-500">
      Masukkan Device Auth Token untuk mengambil data dari ESP32 melalui Blynk Cloud.
    </p>

    <input
      id="blynk-token"
      type="password"
      placeholder="Masukkan Device Auth Token Blynk"
      autocomplete="off"
      class="w-full border rounded-lg p-3 text-sm"
    >

    <div class="flex gap-2">
      <button
        id="btn-connect"
        onclick="connectBlynk()"
        class="btn btn-primary flex-1">
        Sambungkan ESP32
      </button>

      <button
        onclick="stopConnection()"
        class="btn btn-secondary">
        Putuskan
      </button>
    </div>

    <p id="connection-message" class="text-xs text-slate-500">
      Belum ada koneksi perangkat.
    </p>

  </div>

  <!-- STATUS SISTEM -->
  <div id="banner"
    class="card bg-emerald-50 border-emerald-200 flex justify-between items-center gap-4">

    <div>
      <p class="text-xs font-bold text-emerald-700">
        STATUS SISTEM SAAT INI
      </p>

      <h2 id="status-title"
        class="text-2xl font-extrabold text-emerald-800 mt-1">
        AMAN
      </h2>

      <p id="status-desc" class="text-sm text-emerald-700">
        Air berada dalam kondisi aman.
      </p>
    </div>

    <div class="flex gap-4 text-center text-xs text-slate-600">

      <div>
        LED Hijau
        <div id="led-g" class="led green"></div>
      </div>

      <div>
        LED Kuning
        <div id="led-y" class="led"></div>
      </div>

      <div>
        LED Merah
        <div id="led-r" class="led"></div>
      </div>

    </div>
  </div>

  <!-- DATA SENSOR -->
  <div class="grid grid-cols-1 md:grid-cols-2 gap-4">

    <div class="card">
      <p class="text-sm text-slate-500">Ketinggian Air 💧</p>
      <div class="value">
        <span id="v-tinggi">12.0</span>
        <span class="unit">cm</span>
      </div>
      <p class="text-xs text-slate-400">
        Ketinggian air dalam saluran
      </p>
    </div>

    <div class="card">
      <p class="text-sm text-slate-500">Jarak Sensor 📏</p>
      <div class="value">
        <span id="v-jarak">38.0</span>
        <span class="unit">cm</span>
      </div>
      <p class="text-xs text-slate-400">
        HC-SR04 ke permukaan air
      </p>
    </div>

    <div class="card">
      <p class="text-sm text-slate-500">Persentase Ketinggian</p>
      <div class="value">
        <span id="v-persen">24.0</span>
        <span class="unit">%</span>
      </div>

      <div class="progress">
        <div id="v-bar" class="progress-fill"></div>
      </div>
    </div>

    <div class="card">
      <p class="text-sm text-slate-500">Debit Aliran Air 💨</p>
      <div class="value">
        <span id="v-debit">16.8</span>
        <span class="unit">L/min</span>
      </div>
      <p class="text-xs text-slate-400">
        Sensor YF-S201
      </p>
    </div>

  </div>

  <!-- GRAFIK -->
  <div class="card">

    <h2 class="font-bold text-lg">
      Grafik Monitoring Real-Time
    </h2>

    <p class="text-xs text-slate-500 mb-4">
      Perubahan ketinggian air dan debit aliran.
    </p>

    <div style="height:300px;">
      <canvas id="sensorChart"></canvas>
    </div>

  </div>

  <!-- DEMO -->
  <div class="card space-y-4">

    <h2 class="font-bold text-lg">
      Panel Simulasi
    </h2>

    <p class="text-xs text-slate-500">
      Gunakan simulasi jika perangkat ESP32 belum tersambung.
    </p>

    <div class="flex gap-2 flex-wrap">
      <button
        onclick="toggleDemo()"
        id="btn-demo"
        class="btn btn-primary">
        Mulai Demo
      </button>

      <button
        onclick="resetChart()"
        class="btn btn-secondary">
        Reset Grafik
      </button>
    </div>

    <label class="text-sm">
      Simulasi ketinggian air:
      <strong><span id="lbl-sim">12</span> cm</strong>
    </label>

    <input
      id="slider"
      type="range"
      min="0"
      max="50"
      value="12"
      step="0.5"
      class="w-full"
      oninput="onSlider(this.value)"
    >

  </div>

  <!-- LOG DATA -->
  <div class="card">

    <h2 class="font-bold text-lg mb-3">
      Log Histori Monitoring
    </h2>

    <div class="overflow-x-auto">
      <table class="w-full text-sm text-left">

        <thead class="text-slate-400 border-b">
          <tr>
            <th class="p-2">Waktu</th>
            <th class="p-2">Tinggi</th>
            <th class="p-2">Persen</th>
            <th class="p-2">Debit</th>
            <th class="p-2">Status</th>
          </tr>
        </thead>

        <tbody id="log-body"></tbody>

      </table>
    </div>
  </div>

</div>

<script>

// =====================================
// VARIABEL UTAMA
// =====================================

let tinggi = 12;
let isDemo = false;
let demoTimer = null;
let blynkTimer = null;
let blynkConnected = false;

let dataTinggi = [];
let dataDebit = [];


// =====================================
// JAM
// =====================================

function updateClock() {
  document.getElementById("clock").innerText =
    new Date().toLocaleTimeString("id-ID");
}

setInterval(updateClock, 1000);
updateClock();


// =====================================
// GRAFIK
// =====================================

const chart = new Chart(
  document.getElementById("sensorChart"),
  {
    type: "line",

    data: {
      labels: [],

      datasets: [
        {
          label: "Ketinggian Air (cm)",
          data: [],
          borderColor: "#2563eb",
          tension: 0.3
        },

        {
          label: "Debit Air (L/min)",
          data: [],
          borderColor: "#0284c7",
          tension: 0.3
        }
      ]
    },

    options: {
      responsive: true,
      maintainAspectRatio: false,

      scales: {
        y: {
          beginAtZero: true
        }
      }
    }
  }
);


// =====================================
// UPDATE GRAFIK
// =====================================

function addChartData(tinggiAir, debit) {

  const waktu = new Date().toLocaleTimeString("id-ID");

  chart.data.labels.push(waktu);
  chart.data.datasets[0].data.push(tinggiAir);
  chart.data.datasets[1].data.push(debit);

  if (chart.data.labels.length > 20) {
    chart.data.labels.shift();
    chart.data.datasets.forEach(ds => ds.data.shift());
  }

  chart.update("none");
}


// =====================================
// STATUS LED DAN BANNER
// =====================================

function updateStatus(status) {

  const banner = document.getElementById("banner");
  const title = document.getElementById("status-title");
  const desc = document.getElementById("status-desc");

  const green = document.getElementById("led-g");
  const yellow = document.getElementById("led-y");
  const red = document.getElementById("led-r");

  green.className = "led";
  yellow.className = "led";
  red.className = "led";

  const s = String(status).trim().toUpperCase();

  if (s.includes("AMAN")) {

    title.innerText = "AMAN";
    desc.innerText = "Air berada dalam kondisi aman.";
    banner.className =
      "card bg-emerald-50 border-emerald-200 flex justify-between items-center gap-4";

    green.className = "led green";

  } else if (s.includes("WASPADA")) {

    title.innerText = "WASPADA";
    desc.innerText = "Ketinggian air mulai meningkat.";

    banner.className =
      "card bg-amber-50 border-amber-200 flex justify-between items-center gap-4";

    yellow.className = "led yellow";

  } else {

    title.innerText = "BAHAYA / TERSUMBAT";
    desc.innerText = "Potensi penyumbatan drainase terdeteksi.";

    banner.className =
      "card bg-rose-50 border-rose-200 flex justify-between items-center gap-4";

    red.className = "led red";
  }
}


// =====================================
// TAMPILKAN DATA
// =====================================

function tampilkanData(jarak, tinggiAir, persen, debit, status) {

  tinggi = Number(tinggiAir);

  document.getElementById("v-jarak").innerText =
    Number(jarak).toFixed(1);

  document.getElementById("v-tinggi").innerText =
    tinggi.toFixed(1);

  document.getElementById("v-persen").innerText =
    Number(persen).toFixed(1);

  document.getElementById("v-debit").innerText =
    Number(debit).toFixed(1);

  document.getElementById("lbl-sim").innerText =
    tinggi.toFixed(1);

  document.getElementById("slider").value =
    Math.min(50, Math.max(0, tinggi));

  document.getElementById("v-bar").style.width =
    Math.min(100, Math.max(0, Number(persen))) + "%";

  updateStatus(status);

  addChartData(Number(tinggiAir), Number(debit));

  tambahLog(tinggiAir, persen, debit, status);
}


// =====================================
// LOG HISTORI
// =====================================

function tambahLog(tinggi, persen, debit, status) {

  const tbody = document.getElementById("log-body");
  const row = tbody.insertRow(0);

  row.innerHTML = `
    <td class="p-2">${new Date().toLocaleTimeString("id-ID")}</td>
    <td class="p-2">${Number(tinggi).toFixed(1)}</td>
    <td class="p-2">${Number(persen).toFixed(1)}%</td>
    <td class="p-2">${Number(debit).toFixed(1)}</td>
    <td class="p-2">${String(status)}</td>
  `;

  while (tbody.rows.length > 10) {
    tbody.deleteRow(10);
  }
}


// =====================================
// MEMBACA VIRTUAL PIN BLYNK
// =====================================

async function readBlynkPin(token, pin) {

  const url =
    `https://blynk.cloud/external/api/get?token=${encodeURIComponent(token)}&${pin}`;

  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(
      `Gagal membaca ${pin}. HTTP ${response.status}`
    );
  }

  const result = await response.text();

  return result.trim().replace(/^"|"$/g, "");
}


// =====================================
// AMBIL DATA DARI BLYNK
// =====================================

async function ambilDataBlynk() {

  const token =
    document.getElementById("blynk-token").value.trim();

  const [jarak, tinggiAir, persen, debit, status] =
    await Promise.all([

      readBlynkPin(token, "V0"),
      readBlynkPin(token, "V1"),
      readBlynkPin(token, "V2"),
      readBlynkPin(token, "V3"),
      readBlynkPin(token, "V4")

    ]);

  tampilkanData(
    jarak,
    tinggiAir,
    persen,
    debit,
    status
  );
}


// =====================================
// KONEKSI BLYNK
// =====================================

async function connectBlynk() {

  const token =
    document.getElementById("blynk-token").value.trim();

  const status =
    document.getElementById("blynk-status");

  const message =
    document.getElementById("connection-message");

  const button =
    document.getElementById("btn-connect");

  if (!token) {
    alert("Masukkan Device Auth Token Blynk!");
    return;
  }

  button.disabled = true;
  button.innerText = "Menghubungkan...";

  status.innerText = "Menghubungkan...";
  status.className = "text-xs text-amber-600";

  try {

    await ambilDataBlynk();

    blynkConnected = true;
    isDemo = false;

    if (demoTimer) {
      clearInterval(demoTimer);
      demoTimer = null;
    }

    if (blynkTimer) {
      clearInterval(blynkTimer);
    }

    blynkTimer = setInterval(async () => {

      try {
        await ambilDataBlynk();

      } catch (error) {
        console.error(error);

        blynkConnected = false;
        clearInterval(blynkTimer);
        blynkTimer = null;

        status.innerText = "Koneksi terputus";
        status.className = "text-xs text-red-600";

        document.getElementById("hardware-status").innerText =
          "Hardware: tidak terhubung";
      }

    }, 2000);

    status.innerText = "Terhubung ke Blynk";
    status.className = "text-xs text-emerald-600";

    message.innerText = "Data ESP32 berhasil diterima.";

    document.getElementById("hardware-status").innerText =
      "Hardware: terhubung";

    document.getElementById("mode-status").innerText =
      "Mode: Real-Time";

    button.innerText = "Terhubung";

  } catch (error) {

    console.error("Blynk Error:", error);

    status.innerText = "Gagal terhubung";
    status.className = "text-xs text-red-600";

    message.innerText = error.message +
      ". Periksa token, datastream, atau koneksi API.";

    document.getElementById("hardware-status").innerText =
      "Hardware: menunggu";

    button.innerText = "Coba Lagi";

  } finally {

    button.disabled = false;
  }
}


// =====================================
// PUTUSKAN KONEKSI
// =====================================

function stopConnection() {

  if (blynkTimer) {
    clearInterval(blynkTimer);
    blynkTimer = null;
  }

  blynkConnected = false;

  document.getElementById("blynk-status").innerText =
    "Belum tersambung";

  document.getElementById("hardware-status").innerText =
    "Hardware: menunggu";

  document.getElementById("mode-status").innerText =
    "Mode: Demo";

  document.getElementById("btn-connect").innerText =
    "Sambungkan ESP32";
}


// =====================================
// SIMULASI
// =====================================

function updateDemo(nilai) {

  if (blynkConnected) return;

  const tinggiAir = Number(nilai);
  const jarak = 50 - tinggiAir;
  const persen = tinggiAir / 50 * 100;

  const debit = Math.max(
    0.5,
    20 - (tinggiAir / 50) * 18
  );

  let status = "AMAN";

  if (persen > 70) {
    status = "TERSUMBAT";
  } else if (persen > 40) {
    status = "WASPADA";
  }

  tampilkanData(
    jarak,
    tinggiAir,
    persen,
    debit,
    status
  );
}


function toggleDemo() {

  if (blynkConnected) {
    alert("Putuskan koneksi Blynk terlebih dahulu.");
    return;
  }

  isDemo = !isDemo;

  const button = document.getElementById("btn-demo");

  if (isDemo) {

    button.innerText = "Hentikan Demo";

    demoTimer = setInterval(() => {

      let nilai = tinggi + (Math.random() * 4 - 2);

      if (nilai > 48) nilai = 10;
      if (nilai < 5) nilai = 12;

      updateDemo(nilai);

    }, 1200);

  } else {

    button.innerText = "Mulai Demo";

    if (demoTimer) {
      clearInterval(demoTimer);
      demoTimer = null;
    }
  }

  document.getElementById("mode-status").innerText =
    isDemo ? "Mode: Demo" : "Mode: Manual";
}


function onSlider(nilai) {

  if (blynkConnected) return;

  isDemo = false;

  if (demoTimer) {
    clearInterval(demoTimer);
    demoTimer = null;
  }

  document.getElementById("btn-demo").innerText =
    "Mulai Demo";

  updateDemo(nilai);
}


// =====================================
// RESET GRAFIK
// =====================================

function resetChart() {

  chart.data.labels = [];

  chart.data.datasets.forEach(dataset => {
    dataset.data = [];
  });

  chart.update();
}


// =====================================
// DATA AWAL
// =====================================

tampilkanData(38, 12, 24, 16.8, "AMAN");

</script>

</body>
</html>
