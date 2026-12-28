# Flowchart v1

```mermaid
flowchart TD
    A([Buka app]) --> B[Pilih topik]
    B --> C[Tampilkan satu kata]
    C --> D[Jawab]
    D --> E{Jawaban benar?}
    E -->|Ya| F[Skor +1 kalau percobaan pertama]
    F --> G{Masih ada kata?}

    E -->|Tidak| M[Tampilkan Jawaban Benar]
    M --> N[Masukkan ke Daftar Ulang]
    N --> G

    G -->|Ya| C
    G -->|Tidak| H{Ada kata di daftar ulang?}
    H -->|Ya| I[Pakai daftar ulang sebagai daftar kata, lalu kosongkan]
    I --> C
    H -->|Tidak| J[Tampilkan dan simpan skor]
    J --> K{Latihan lagi?}
    K -->|Ya| B
    K -->|Tidak| L([Selesai])
```

## Aturan

- **Flashcard:** balik kartu, lalu pilih sendiri "Tahu" (benar) atau "Belum" (salah).
- **Kuis artikel:** pilih der, die, atau das, lalu app yang mengecek.
- **Skor:** hanya jawaban benar di percobaan pertama yang dihitung.
