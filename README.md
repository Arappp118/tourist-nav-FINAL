# Peta Spasial Perkotaan — Navigasi Dijkstra

**Mata Kuliah:** Perancangan & Analisis Algoritma (PAA) × Grafika Komputer  
**Dosen:** Tekad Matulatan  
**Universitas Maritim Raja Ali Haji — 2026**

---

## Tim & Peran

| Nama | Peran | File |
|------|-------|------|
| Muhamad Agus Farhan Talib | Data Architect | `graph.js`, `mapData.js` |
| Ridho Ramadhani | Algorithm Developer | `dijkstra.js` |
| Monalisa Dwi Cantika | Weight & Distance Logic | `renderer.js` |
| Salma Nursafira | Input & State Manager | `camera.js`, `mapGen.js` |
| Sarah Fauziah | Route Reconstruction | `pathTracker.js`, `animator.js` |

---

## Struktur Folder

```
perkotaan-nav/
├── index.html              ← Entry point
├── css/
│   └── style.css           ← UI dark theme
├── js/
│   ├── main.js             ← Orkestrator + game loop + keyboard
│   ├── mapData.js          ← Data node & coord perkotaan (2000x1800)
│   ├── graph.js            ← Adjacency list + Euclidean weight
│   ├── dijkstra.js         ← Dijkstra + MinHeap Priority Queue
│   ├── pathTracker.js      ← Backtracking rekonstruksi rute
│   ├── camera.js           ← Zoom & pan viewport untuk peta skala besar
│   ├── renderer.js         ← Canvas 2D + Bézier + ikon bangunan kota
│   ├── animator.js         ← Animasi kendaraan
│   └── mapGen.js           ← Prosedural map (Prim MST + urban labels)
└── assets/                 ← Gambar penunjang
```

---

## Cara Menjalankan di Linux

File menggunakan ES Modules — **wajib pakai local server**, tidak bisa dibuka via `file://`.

```bash
# Masuk ke folder project
cd ANOMALI_5QUAD/tourist-nav-FINAL

# Opsi 1: Python (sudah ada di semua Linux)
python3 -m http.server 8080
# Buka: http://localhost:8080

# Opsi 2: Node.js
npx serve .

# Opsi 3: VS Code → klik kanan index.html → Open with Live Server
```

---

## Kontrol

| Kontrol | Aksi |
|---------|------|
| `Scroll Mouse` | Zoom In / Out |
| `Klik + Drag` | Geser peta (pan) |
| `Klik Node` | Pilih titik (mode Set Asal / Tujuan aktif) |
| `Spasi` | Jalankan / Pause animasi kendaraan |
| `R` | Acak peta baru (connected graph) |
| Tombol `Set Asal` → klik node | Set titik asal |
| Tombol `Set Tujuan` → klik node | Set titik tujuan |
| Tombol `Acak Posisi` | Acak titik asal & tujuan tanpa acak peta |

---

## Algoritma

- **Dijkstra + MinHeap**: O(E log V) — `dijkstra.js`
- **Bobot edge**: Jarak Euclidean √((x₂-x₁)² + (y₂-y₁)²) — `graph.js`
- **Prim's MST**: jaminan connected graph saat acak peta — `mapGen.js`
- **Kurva Bézier Kuadratik**: render jalan & animasi kendaraan — `renderer.js`, `animator.js`
- **World Space → Screen Space**: zoom & pan tanpa pecah (vektor) — `camera.js`
