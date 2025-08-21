<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Smart Feeder Futuristic</title>
  <style>
    body {
      margin: 0;
      font-family: 'Orbitron', sans-serif;
      background: radial-gradient(circle at top, #0f2027, #203a43, #2c5364);
      color: #fff;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      overflow: hidden;
    }

    h1 {
      font-size: 2rem;
      margin-bottom: 20px;
      text-shadow: 0 0 10px cyan, 0 0 20px cyan;
    }

    .card {
      background: rgba(0, 0, 0, 0.6);
      border: 1px solid rgba(0, 255, 255, 0.3);
      border-radius: 20px;
      padding: 30px;
      width: 320px;
      box-shadow: 0 0 20px rgba(0, 255, 255, 0.4);
      text-align: center;
      backdrop-filter: blur(10px);
      animation: float 4s ease-in-out infinite;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }

    button {
      background: linear-gradient(90deg, #00f260, #0575e6);
      border: none;
      padding: 12px 20px;
      margin: 10px 0;
      border-radius: 12px;
      color: white;
      font-size: 1rem;
      cursor: pointer;
      width: 100%;
      transition: all 0.3s ease;
      text-transform: uppercase;
      font-weight: bold;
      box-shadow: 0 0 15px rgba(0, 255, 255, 0.5);
    }

    button:hover {
      transform: scale(1.05);
      box-shadow: 0 0 25px rgba(0, 255, 255, 0.9);
    }

    input[type="time"] {
      background: rgba(255, 255, 255, 0.1);
      border: 1px solid cyan;
      border-radius: 10px;
      padding: 10px;
      margin: 10px 0;
      color: cyan;
      font-size: 1rem;
      width: 100%;
      text-align: center;
    }

    .status {
      margin-top: 20px;
      font-size: 0.9rem;
      color: #0ff;
    }
  </style>
</head>
<body>
  <h1>⚡ Smart Feeder Control ⚡</h1>
  <div class="card">
    <button onclick="connectBluetooth()">🔗 Hubungkan ESP32</button>
    <button onclick="feedNow()">🍽️ Beri Makan Sekarang</button>

    <h3>⏰ Jadwal Otomatis</h3>
    <input type="time" id="feedTime">
    <button onclick="setSchedule()">✅ Atur Jadwal</button>

    <div class="status" id="status">Status: Belum terhubung</div>
  </div>
<!-- Tambahkan setelah div.card -->
    <div class="card" style="margin-top:20px; animation:none;">
      <h3>📖 Panduan Penggunaan</h3>
      <ol style="text-align:left; font-size:0.9rem; line-height:1.6; color:#0ff;">
        <li>Tekan <b>🔗 Hubungkan ESP32</b> untuk menyambungkan feeder via Bluetooth.</li>
        <li>Jika berhasil, status akan berubah menjadi <b>Terhubung ✅</b>.</li>
        <li>Untuk memberi makan manual, tekan <b>🍽️ Beri Makan Sekarang</b>.</li>
        <li>Untuk mode otomatis, pilih jam di bagian <b>⏰ Jadwal Otomatis</b> lalu tekan <b>✅ Atur Jadwal</b>.</li>
        <li>Pastikan Bluetooth di HP/Laptop aktif sebelum menggunakan.</li>
        <li>ESP32 akan menyimpan jadwal dan memberi makan otomatis sesuai waktu yang diatur.</li>
      </ol>
      <p style="margin-top:10px; font-size:0.8rem; color:cyan; opacity:0.8;">
        Tips: Sambungkan hanya sekali, lalu ESP32 akan otomatis tersinkronisasi dengan waktu perangkat Anda.
      </p>
    </div>
  <script>
    let device, server, writer;

    async function connectBluetooth() {
      try {
        device = await navigator.bluetooth.requestDevice({
          filters: [{ namePrefix: "ESP32" }],
          optionalServices: [0xFFE0]
        });
        server = await device.gatt.connect();
        const service = await server.getPrimaryService(0xFFE0);
        const characteristic = await service.getCharacteristic(0xFFE1);
        writer = characteristic;
        document.getElementById("status").innerText = "Status: Terhubung ✅";
        // sinkronisasi waktu dari HP ke ESP32
        let now = new Date();
        let waktu = now.getHours() + ":" + now.getMinutes();
        let enc = new TextEncoder().encode("TIME:" + waktu);
        await writer.writeValue(enc);
      } catch (error) {
        console.log(error);
        document.getElementById("status").innerText = "❌ Gagal terhubung";
      }
    }

    async function feedNow() {
      if (!writer) return alert("Hubungkan ESP32 dulu!");
      let enc = new TextEncoder().encode("FEED_NOW");
      await writer.writeValue(enc);
      document.getElementById("status").innerText = "🍽️ Makanan dikeluarkan!";
    }

    async function setSchedule() {
      if (!writer) return alert("Hubungkan ESP32 dulu!");
      let time = document.getElementById("feedTime").value;
      if (!time) return alert("Pilih jam dulu!");
      let enc = new TextEncoder().encode("SCHEDULE:" + time);
      await writer.writeValue(enc);
      document.getElementById("status").innerText = "⏰ Jadwal tersimpan: " + time;
    }
  </script>
</body>
</html>
