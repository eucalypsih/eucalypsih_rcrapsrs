


Berikut adalah konversi kode game tebak arti Bahasa Jepang dari Java ke dalam bahasa pemrograman **Rust**.

Kode ini menggunakan pustaka bawaan Rust dan pustaka **rand** untuk mengacak (shuffle) pilihan jawaban secara aman.

**📦 Persiapan Proyek (Cargo)**
Sebelum menjalankan kode, pastikan Anda menambahkan *dependency* `rand` di file `Cargo.toml` proyek Rust Anda:
```
[dependencies]
rand = "0.8"

```

**🦀 Kode Program (`src/main.rs`)**
```
use std::io::{self, Write};
use rand::seq::SliceRandom; // Diperlukan untuk fitur mengacak (shuffle)

// Struktur data untuk menampung Soal
struct Soal {
    frasa_jepang: String,
    arti_benar: String,
    pilihan_salah: Vec<String>,
}

impl Soal {
    // Fungsi konstruktor untuk mempermudah pembuatan objek Soal
    fn new(frasa: &str, benar: &str, salah: Vec<&str>) -> Self {
        Soal {
            frasa_jepang: frasa.to_string(),
            arti_benar: benar.to_string(),
            pilihan_salah: salah.iter().map(|&s| s.to_string()).collect(),
        }
    }
}

// Fungsi tambahan ekivalen dengan getGreeting() di Java
pub fn get_greeting() -> String {
    String::from("Hello World!")
}

fn main() {
    // Inisialisasi daftar soal menggunakan Vector (Vec)
    let daftar_soal = vec![
        Soal::new(
            "ご飯を食べる",
            "eat rice",
            vec!["drink water", "sleep", "walk"],
        ),
        Soal::new(
            "朝ご飯を食べる",
            "eat breakfast",
            vec!["skip breakfast", "cook", "shop"],
        ),
    ];

    let mut skor = 0;
    let mut rng = rand::thread_rng(); // Pembuat angka acak

    println!("=== GAME TEBAK ARTI BAHASA JEPANG ===");
    println!("Pilihlah jawaban yang paling tepat (1-4)!\n");

    // Loop menggunakan perulangan berindeks lewat enumerate
    for (i, soal) in daftar_soal.iter().enumerate() {
        println!("Pertanyaan {}: Apa arti dari \"{}\"?", i + 1, soal.frasa_jepang);

        // Gabungkan jawaban benar dan salah ke dalam satu Vector baru
        let mut semua_pilihan = vec![soal.arti_benar.clone()];
        semua_pilihan.extend(soal.pilihan_salah.clone());

        // Mengacak urutan pilihan jawaban
        semua_pilihan.shuffle(&mut rng);

        // Tampilkan pilihan jawaban ke layar
        for (j, pilihan) in semua_pilihan.iter().enumerate() {
            println!("{}. {}", j + 1, pilihan);
        }

        let mut pilihan_pemain: usize = 0;

        // Loop validasi input pemain
        loop {
            print!("Jawaban Anda (1-4): ");
            io::stdout().flush().unwrap(); // Memastikan teks print segera muncul

            let mut input = String::new();
            io::stdin()
                .read_line(&mut input)
                .expect("Gagal membaca baris input");

            // Parsing teks string menjadi angka integer (usize)
            match input.trim().parse::<usize>() {
                Ok(num) if num >= 1 && num <= 4 => {
                    pilihan_pemain = num;
                    break;
                }
                _ => {
                    println!("Input tidak valid! Harap masukkan angka 1 sampai 4.");
                }
            }
        }

        // Cek apakah jawaban yang dipilih sama dengan jawaban benar
        let jawaban_terpilih = &semua_pilihan[pilihan_pemain - 1];
        if jawaban_terpilih == &soal.arti_benar {
            println!("✨ Benar sekali!\n");
            skor += 50;
        } else {
            println!("❌ Salah! Jawaban yang benar adalah: {}\n", soal.arti_benar);
        }
    }

    println!("=== GAME SELESAI ===");
    println!("Total Skor Anda: {} / 100", skor);
}

// Kode program game Anda yang sebelumnya tetap berada di atas...

// === BLOK UNIT TEST ===
#[cfg(test)]
mod tests {
    // Mengimpor fungsi get_greeting dari scope utama di atas
    use super::get_greeting;

    #[test]
    fn test_get_greeting() {
        // Memastikan hasil fungsi sama dengan "Hello World!"
        assert_eq!(get_greeting(), "Hello World!");
    }
}

```

💡 Poin Perbedaan Utama Java vs Rust di Kode Ini:
- **Manajemen Memori** (`String` vs `&str`): Di Rust, literal teks seperti `"eat rice"` adalah bertipe `&str`. Kita harus mengubahnya menjadi String menggunakan `.to_string()` atau `.clone()` agar data teks tersebut bisa dimiliki secara penuh oleh struktur Soal.

- **Input handling** (**io::stdin()**): Java menggunakan `Scanner` yang otomatis memotong spasi/newline. Rust membaca seluruh baris teks beserta karakter enter (`\n`), sehingga kita wajib menggunakan metode `.trim()` sebelum teks tersebut diubah (parse) menjadi angka.

- **Pencocokan Pola** (`match`): Logika `while (true)` untuk validasi input diganti dengan konstruksi `loop` dan `match` yang jauh lebih aman terhadap error aplikasi di Rust.

```
cargo test
```
```
cargo build --release
```

- Makro `assert_eq!`: Berfungsi untuk membandingkan dua nilai (Nilai Aktual vs Nilai Ekspektasi). Jika kedua nilai tidak sama, pengujian akan otomatis gagal (fail).


```
// === BLOK UNIT TEST ===
#[cfg(test)]
mod tests {
    use super::*; // Mengimpor semua fungsi dan modul dari atas

    #[test]
    fn test_get_greeting() {
        assert_eq!(get_greeting(), "Hello World!");
    }

    #[test]
    fn test_skor_bertambah_jika_jawaban_benar() {
        let mut skor = 0;
        let jawaban_user = "kucing";
        let jawaban_benar = "kucing";

        // Logika: Jika benar, skor bertambah 10
        if jawaban_user.trim().to_lowercase() == jawaban_benar.to_lowercase() {
            skor += 10;
        }

        assert_eq!(skor, 10); // Memastikan skor menjadi 10
    }

    #[test]
    fn test_skor_tetap_jika_jawaban_salah() {
        let mut skor = 0;
        let jawaban_user = "anjing";
        let jawaban_benar = "kucing";

        // Logika: Jika salah, skor tidak berubah
        if jawaban_user.trim().to_lowercase() == jawaban_benar.to_lowercase() {
            skor += 10;
        }

        assert_eq!(skor, 0); // Memastikan skor tetap 0
    }
}

```

- Membuat fitur multi-player sederhana memakai input bergantian.

- Menambahkan sistem nyawa (Health/Heart) yang berkurang jika salah menebak.

- Mengintegrasikan baca data kata-kata dari file teks luar (.txt) agar pilihan tebakan lebih banyak.
