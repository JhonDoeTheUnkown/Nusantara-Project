# 🚀 Nusantara Project

![Unity](https://img.shields.io/badge/Unity-2D%20Universal-000000?style=for-the-badge&logo=unity&logoColor=white)
![Language](https://img.shields.io/badge/C%23-Input%20System%20%26%20Pool-239120?style=for-the-badge&logo=csharp&logoColor=white)
![Aspect Ratio](https://img.shields.io/badge/Aspect%20Ratio-9%3A16%20(1080x1920)-blue?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-SRP%20%26%20Observer-orange?style=for-the-badge)

**Nusantara Project** adalah proyek game *2D Vertical Arcade Shooter* yang dibangun di atas Unity (Universal 2D). Proyek ini dirancang dengan fokus utama pada **Clean Architecture**, performa optimal, dan kode yang mudah dikembangkan (*scalable*) dengan menerapkan prinsip-prinsip pemrograman modern.

---

## 🧠 Prinsip Utama & Arsitektur

Untuk menjaga kualitas kode tetap rapi dan bebas dari *spaghetti code*, **Nusantara Project** menerapkan 5 pilar utama:

| Prinsip / Pola | Implementasi dalam Proyek |
| :--- | :--- |
| **Single Responsibility Principle (SRP)** | Logika pemain tidak disatukan dalam satu skrip. Input (`PlayerInput.cs`), pergerakan (`PlayerMovement.cs`), dan senjata (`PlayerWeapon.cs`) dipisah sesuai tugasnya masing-masing. |
| **Observer Pattern (C# Events)** | Menghindari *tight coupling* antar skrip. Contoh: `PlayerHealth` cukup memicu event `Action OnHealthChanged`, lalu UI dan Audio mendengarkan tanpa saling bergantung. |
| **Interfaces (`IDamageable`)** | Menghindari pengecekan `if (obj == Musuh)` yang kaku. Peluru cukup memanggil fungsi `TakeDamage()` pada objek apa pun yang mengimplementasikan kontrak `IDamageable`. |
| **ScriptableObjects** | Memisahkan data dari logika. Statistik senjata (*damage*, *fire rate*, kecepatan peluru) dan data musuh disimpan sebagai aset, bukan di-*hardcode*. |
| **Object Pooling** | Menggunakan `UnityEngine.Pool` bawaan Unity untuk mendaur ulang objek peluru alih-alih menggunakan `Instantiate()` dan `Destroy()` terus-menerus demi stabilitas FPS. |

---

## 🛠️ Konfigurasi Proyek & Lingkungan

* **Template:** Unity Universal 2D
* **Orientasi Layar:** Vertikal (*Arcade Style*) — Rasio `9:16` atau resolusi tetap $1080 \times 1920$
* **Struktur Folder Utama:**
  ```text
  Assets/
  ├── Prefabs/          # Menyimpan Prefab seperti Bullet
  ├── Scripts/          # Seluruh logika C# (SRP Architecture)
  │   ├── PlayerInput.cs
  │   ├── PlayerMovement.cs
  │   ├── PlayerWeapon.cs
  │   └── Bullet.cs
  └── PlayerControls.inputactions
  ```

---

## 🎮 Sistem Kontrol (New Input System)

Proyek ini menggunakan **Unity Input System** dengan aset kustom bernama `PlayerControls` (di-generate menjadi C# Class agar aman dari *typo*).

* **Action Map:** `Gameplay`
* **Actions:**
  * `Move` (`Value` / `Vector2`): Menggunakan tombol **W, A, S, D** atau **Arrow Keys**.
  * `Fire` (`Button`): Menggunakan tombol **Space** atau **Left Mouse Button**.

---

## ⚙️ Breakdown Komponen & Skrip

### 1. Player Setup (Placeholder)
* Objek `Player` menggunakan sprite **Triangle** di posisi Transform `(0, -3, 0)`.
* **Rigidbody 2D:** `Gravity Scale = 0`, dan centang `Freeze Rotation Z`.
* **Collider:** `Polygon Collider 2D` / `Box Collider 2D` dengan opsi `Is Trigger` aktif.
* **FirePoint:** *Empty GameObject* sebagai *child* dari `Player` di posisi `Y = 0.6` (moncong pesawat).

### 2. Pergerakan & Pembatasan Layar (`PlayerMovement.cs`)
* Memanfaatkan `[RequireComponent(typeof(Rigidbody2D), typeof(PlayerInput))]` untuk memastikan dependensi selalu terpenuhi.
* Pergerakan dihitung di dalam `FixedUpdate()` menggunakan `rb.MovePosition()`.
* Menggunakan `Camera.main.ViewportToWorldPoint` dan `Mathf.Clamp` untuk menjaga pesawat tetap berada di dalam batas layar dengan *padding* aman.

### 3. Sistem Tembakan & Daur Ulang Peluru (`PlayerWeapon.cs` & `Bullet.cs`)
* **`Bullet.cs`:** Mengatur kecepatan peluru dan *lifetime*. Dilengkapi flag `_isReleased` untuk mencegah error *double-release* saat dikembalikan ke dalam pool.
* **`PlayerWeapon.cs`:** Menginisialisasi `ObjectPool<Bullet>` dengan:
  * `defaultCapacity: 20`
  * `maxSize: 50`
  * `collectionCheck: true`
* Saat tombol tembak ditahan, peluru diambil menggunakan `_bulletPool.Get()`, diposisikan di `FirePoint`, lalu otomatis dinonaktifkan (kembali ke pool) setelah waktu hidupnya habis atau mengenai target.

---

## 🚀 Cara Menjalankan Proyek

1. **Clone** atau unduh repositori ini.
2. Buka **Unity Hub** dan tambahkan folder proyek ini.
3. Pastikan tab **Game** diatur ke rasio **9:16** (atau $1080 \times 1920$).
4. Buka Scene utama dan tekan tombol **Play** ▶️.
5. Gunakan **WASD / Panah** untuk bermanuver dan tahan **Space / Klik Kiri** untuk menembak.
   > **Tips Pengujian:** Perhatikan jendela *Hierarchy* saat menembak—jumlah `Bullet(Clone)` hanya akan bertambah hingga kapasitas tertentu, lalu aktif/nonaktif secara berulang tanpa memenuhi memori.
