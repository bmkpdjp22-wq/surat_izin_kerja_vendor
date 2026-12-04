<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Input & Monitoring Surat Izin Kerja (SIK) - KPDJP</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Inter', sans-serif; }
  </style>
</head>
<body class="bg-slate-100 text-slate-800 min-h-screen">

  <!-- Header -->
  <header class="bg-blue-900 text-white shadow-md">
    <div class="max-w-6xl mx-auto px-4 py-5 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
      <div>
        <h1 class="text-xl font-bold tracking-tight">SURAT IZIN KERJA (SIK) VENDOR</h1>
        <p class="text-blue-200 text-sm">Building Management • Kantor Pusat Direktorat Jenderal Pajak</p>
      </div>
      <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-medium bg-blue-800 text-blue-100 border border-blue-700 w-fit">
        Sinkronisasi Sheet SIK (Kolom A – M)
      </span>
    </div>
  </header>

  <main class="max-w-6xl mx-auto px-4 py-6 space-y-6">

    <!-- Alert Banner -->
    <div id="alertBox" class="hidden rounded-lg p-4 text-sm font-medium"></div>

    <!-- Form Input Card -->
    <section class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
      <div class="bg-slate-50 px-6 py-4 border-b border-slate-200">
        <h2 class="text-base font-semibold text-slate-800">Formulir Pengisian Data SIK (Kolom A – M)</h2>
        <p class="text-xs text-slate-500 mt-0.5">
          <strong>Kolom A (Kode)</strong> terisi otomatis. <strong>Kolom B (Nomor)</strong> otomatis melanjutkan nomor terakhir dan dapat diubah manual.
        </p>
      </div>

      <form id="sikForm" class="p-6 space-y-5">
        <!-- Baris 1: Kode (A), Nomor (B), Nama (C), Badan (D) -->
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-4">
          <div>
            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">
              Kode (Kolom A) <span class="text-blue-600 normal-case font-normal">(Otomatis)</span>
            </label>
            <input type="text" id="kode" readonly
              class="w-full rounded-lg border border-slate-300 bg-slate-100 text-slate-600 font-semibold px-3 py-2 text-sm cursor-not-allowed outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">
              Nomor SIK (Kolom B) * <span class="text-emerald-600 normal-case font-normal">(Auto / Manual)</span>
            </label>
            <input type="text" id="nomor" required placeholder="Nomor urut SIK"
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm font-semibold text-blue-900 focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Nama Penanggung Jawab (Kolom C) *</label>
            <input type="text" id="nama" required placeholder="Nama lengkap penanggung jawab"
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Badan Usaha / PT (Kolom D) *</label>
            <input type="text" id="badan" required placeholder="Contoh: PT. Galia Citra Utama"
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none" />
          </div>
        </div>

        <!-- Baris 2: KTP (F), No HP (G), Lokasi (M) -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div>
            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Nomor KTP / NIK (Kolom F) *</label>
            <input type="text" id="ktp" required maxlength="16" pattern="[0-9]{16}" placeholder="16 digit NIK KTP"
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">No. HP / WhatsApp (Kolom G) *</label>
            <input type="tel" id="noHp" required placeholder="Contoh: 081234567890"
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Lokasi / Gedung & Lantai (Kolom M) *</label>
            <input type="text" id="lokasi" required placeholder="Contoh: Lantai 15 Gedung Bhakti KPDJP"
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none" />
          </div>
        </div>

        <!-- Baris 3: Alamat (E) -->
        <div>
          <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Alamat Lengkap Penanggung Jawab (Kolom E) *</label>
          <input type="text" id="alamat" required placeholder="Jalan, RT/RW, Kelurahan, Kecamatan, Kota/Kabupaten"
            class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none" />
        </div>

        <!-- Baris 4: Tanggal (H, I) & Waktu (J, K) -->
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-4">
          <div>
            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Tanggal Mulai (Kolom H) *</label>
            <input type="date" id="tanggalMulai" required
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">s.d. Tanggal Selesai (Kolom I)</label>
            <input type="date" id="tanggalSelesai"
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Waktu Mulai (Kolom J) *</label>
            <input type="time" id="waktuMulai" required value="08:00"
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">s.d. Waktu Selesai (Kolom K) *</label>
            <input type="text" id="waktuSelesai" required value="Selesai" placeholder="17:00 atau Selesai"
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none" />
          </div>
        </div>

        <!-- Baris 5: Pekerjaan (L) -->
        <div>
          <label class="block text-xs font-semibold text-slate-700 uppercase mb-1">Uraian Pekerjaan (Kolom L) *</label>
          <textarea id="pekerjaan" rows="2" required placeholder="Jelaskan detail pekerjaan yang akan dilakukan..."
            class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-none"></textarea>
        </div>

        <!-- Tombol Submit -->
        <div class="flex items-center justify-end gap-3 pt-2">
          <button type="button" onclick="resetFormKeepNumbers()"
            class="px-4 py-2.5 rounded-lg border border-slate-300 text-sm font-medium text-slate-700 hover:bg-slate-50 transition">
            Reset Form
          </button>
          <button type="submit" id="submitBtn"
            class="px-6 py-2.5 rounded-lg bg-blue-800 hover:bg-blue-900 text-white text-sm font-semibold shadow-sm transition flex items-center gap-2">
            <span>Simpan ke Google Sheet</span>
          </button>
        </div>
      </form>
    </section>

    <!-- Tabel Data Terbaru -->
    <section class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
      <div class="bg-slate-50 px-6 py-4 border-b border-slate-200 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
        <div>
          <h2 class="text-base font-semibold text-slate-800">Data SIK Terbaru di Spreadsheet</h2>
          <p class="text-xs text-slate-500">Menampilkan 50 entri terakhir dari sheet <strong>SIK</strong> (Kolom A – M)</p>
        </div>
        <div class="flex items-center gap-2">
          <input type="text" id="searchInput" placeholder="Cari kode, nomor, nama, PT, lokasi..."
            class="rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:border-blue-600 outline-none w-full sm:w-64" />
          <button onclick="loadData()"
            class="px-3 py-1.5 rounded-lg bg-white border border-slate-300 hover:bg-slate-50 text-xs font-semibold text-slate-700">
            Refresh
          </button>
        </div>
      </div>

      <div class="overflow-x-auto">
        <table class="w-full text-left border-collapse text-xs">
          <thead>
            <tr class="bg-slate-100 text-slate-600 uppercase border-b border-slate-200">
              <th class="py-3 px-4 font-semibold">Kode</th>
              <th class="py-3 px-4 font-semibold">No. SIK</th>
              <th class="py-3 px-4 font-semibold">Penanggung Jawab</th>
              <th class="py-3 px-4 font-semibold">Badan / PT</th>
              <th class="py-3 px-4 font-semibold">No. HP</th>
              <th class="py-3 px-4 font-semibold">Tanggal</th>
              <th class="py-3 px-4 font-semibold">Waktu</th>
              <th class="py-3 px-4 font-semibold">Pekerjaan</th>
              <th class="py-3 px-4 font-semibold">Lokasi</th>
            </tr>
          </thead>
          <tbody id="tableBody" class="divide-y divide-slate-200">
            <tr>
              <td colspan="9" class="py-8 text-center text-slate-500">Memuat data dari Google Sheets...</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

  </main>

  <script>
    // =========================================================================
    // GANTI URL DI BAWAH INI DENGAN URL WEB APP GOOGLE APPS SCRIPT ANDA
    // =========================================================================
    const GAS_WEB_APP_URL = "https://script.google.com/macros/s/PASTE_DEPLOYMENT_ID_ANDA_DI_SINI/exec";

    let allRecords = [];
    let currentNextKode = "";
    let currentNextNomor = "";

    function formatTanggalIndo(isoDate) {
      if (!isoDate) return "";
      const [year, month, day] = isoDate.split("-");
      return `${day}/${month}/${year}`;
    }

    function formatWaktuIndo(timeStr) {
      if (!timeStr) return "";
      return timeStr.replace(":", ".");
    }

    function showAlert(message, isSuccess = true) {
      const box = document.getElementById("alertBox");
      box.textContent = message;
      box.className = isSuccess
        ? "rounded-lg p-4 text-sm font-medium bg-emerald-50 text-emerald-800 border border-emerald-200"
        : "rounded-lg p-4 text-sm font-medium bg-red-50 text-red-800 border border-red-200";
      box.classList.remove("hidden");
      setTimeout(() => box.classList.add("hidden"), 6000);
    }

    function resetFormKeepNumbers() {
      document.getElementById("sikForm").reset();
      document.getElementById("kode").value = currentNextKode;
      document.getElementById("nomor").value = currentNextNomor;
      document.getElementById("waktuMulai").value = "08:00";
      document.getElementById("waktuSelesai").value = "Selesai";
    }

    // Ambil data dan nomor urut berikutnya dari Google Sheets
    async function loadData() {
      const tbody = document.getElementById("tableBody");
      tbody.innerHTML = `<tr><td colspan="9" class="py-8 text-center text-slate-500">Memuat data terbaru...</td></tr>`;

      try {
        const res = await fetch(GAS_WEB_APP_URL);
        const json = await res.json();

        if (json.status === "success") {
          allRecords = json.data;
          currentNextKode = json.nextKode || "";
          currentNextNomor = json.nextNomor || "";

          // Isi otomatis Kolom A (Kode) & saran Kolom B (Nomor)
          document.getElementById("kode").value = currentNextKode;
          document.getElementById("nomor").value = currentNextNomor;

          renderTable(allRecords);
        } else {
          tbody.innerHTML = `<tr><td colspan="9" class="py-8 text-center text-red-600">Gagal memuat data: ${json.message}</td></tr>`;
        }
      } catch (err) {
        tbody.innerHTML = `<tr><td colspan="9" class="py-8 text-center text-red-600">Koneksi gagal. Pastikan URL Apps Script sudah benar & akses diset ke "Anyone".</td></tr>`;
      }
    }

    function renderTable(data) {
      const tbody = document.getElementById("tableBody");
      if (!data || data.length === 0) {
        tbody.innerHTML = `<tr><td colspan="9" class="py-8 text-center text-slate-500">Belum ada data SIK.</td></tr>`;
        return;
      }

      tbody.innerHTML = data.map(row => `
        <tr class="hover:bg-slate-50 transition">
          <td class="py-3 px-4 font-medium text-slate-500 whitespace-nowrap">${row.kode || "-"}</td>
          <td class="py-3 px-4 font-semibold text-blue-900 whitespace-nowrap">${row.nomor || "-"}</td>
          <td class="py-3 px-4 font-medium text-slate-800">${row.nama || "-"}</td>
          <td class="py-3 px-4 text-slate-700">${row.badan || "-"}</td>
          <td class="py-3 px-4 text-slate-600 whitespace-nowrap">${row.noHp || "-"}</td>
          <td class="py-3 px-4 text-slate-600 whitespace-nowrap">
            ${row.tanggal || "-"}${row.tanggalSd ? " s.d. " + row.tanggalSd : ""}
          </td>
          <td class="py-3 px-4 text-slate-600 whitespace-nowrap">
            ${row.waktu || "-"}${row.waktuSd ? " s.d. " + row.waktuSd : ""}
          </td>
          <td class="py-3 px-4 text-slate-700 max-w-xs">${row.pekerjaan || "-"}</td>
          <td class="py-3 px-4 text-slate-700">${row.lokasi || "-"}</td>
        </tr>
      `).join("");
    }

    // Filter pencarian tabel
    document.getElementById("searchInput").addEventListener("input", (e) => {
      const keyword = e.target.value.toLowerCase();
      const filtered = allRecords.filter(r =>
        String(r.kode || "").toLowerCase().includes(keyword) ||
        String(r.nomor || "").toLowerCase().includes(keyword) ||
        String(r.nama || "").toLowerCase().includes(keyword) ||
        String(r.badan || "").toLowerCase().includes(keyword) ||
        String(r.pekerjaan || "").toLowerCase().includes(keyword) ||
        String(r.lokasi || "").toLowerCase().includes(keyword)
      );
      renderTable(filtered);
    });

    // Kirim form ke Google Sheets
    document.getElementById("sikForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      const btn = document.getElementById("submitBtn");
      btn.disabled = true;
      btn.innerHTML = `<span>Menyimpan...</span>`;

      const payload = {
        kode: document.getElementById("kode").value.trim(),
        nomor: document.getElementById("nomor").value.trim(),
        nama: document.getElementById("nama").value.trim(),
        badan: document.getElementById("badan").value.trim(),
        alamat: document.getElementById("alamat").value.trim(),
        ktp: document.getElementById("ktp").value.trim(),
        noHp: document.getElementById("noHp").value.trim(),
        tanggal: formatTanggalIndo(document.getElementById("tanggalMulai").value),
        tanggalSd: formatTanggalIndo(document.getElementById("tanggalSelesai").value),
        waktu: formatWaktuIndo(document.getElementById("waktuMulai").value),
        waktuSd: document.getElementById("waktuSelesai").value.trim(),
        pekerjaan: document.getElementById("pekerjaan").value.trim(),
        lokasi: document.getElementById("lokasi").value.trim()
      };

      try {
        const response = await fetch(GAS_WEB_APP_URL, {
          method: "POST",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify(payload)
        });

        const result = await response.json();

        if (result.status === "success") {
          showAlert(`Berhasil! Kode ${result.kode} | No. SIK ${result.nomor} tersimpan di baris ke-${result.row}.`, true);
          document.getElementById("sikForm").reset();
          document.getElementById("waktuMulai").value = "08:00";
          document.getElementById("waktuSelesai").value = "Selesai";
          await loadData(); // Muat ulang tabel sekaligus update Kode & Nomor berikutnya
        } else {
          showAlert("Gagal menyimpan: " + result.message, false);
        }
      } catch (error) {
        showAlert("Terjadi kesalahan jaringan saat mengirim data ke Google Sheets.", false);
      } finally {
        btn.disabled = false;
        btn.innerHTML = `<span>Simpan ke Google Sheet</span>`;
      }
    });

    document.addEventListener("DOMContentLoaded", loadData);
  </script>
</body>
</html>
