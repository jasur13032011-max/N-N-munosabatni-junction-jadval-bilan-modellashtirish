# N-N-munosabatni-junction-jadval-bilan-modellashtirish
`talabalar` va `kurslar` o'rtasidagi **N:N (ko'p-ko'p)** munosabatni faqat ikkita jadval bilan to'g'ri ifodalab bo'lmaydi: agar `talabalar` ichiga `kurs_id` qo'shilsa, bir talabaning bir nechta kursi uchun qatorlar yoki vergul bilan ajratilgan ro'yxatlar (1NF buzilishi) paydo bo'ladi; teskarisi qilinsa, bitta kursdagi ko'p talabalar uchun `kurslar` takrorlanadi. Shu sababli `yozilishlar` nomli **junction jadval** ishlatiladi.

---

### 1. `talabalar`, `kurslar` va `yozilishlar` (junction) jadvallari

```sql
-- 1) Talabalar jadvali (surrogate birlamchi kalit: id)
CREATE TABLE talabalar (
    id         INT PRIMARY KEY,
    ism_familiya VARCHAR(120) NOT NULL,
    email      VARCHAR(120) NOT NULL UNIQUE
);

-- 2) Kurslar jadvali (surrogate birlamchi kalit: id)
CREATE TABLE kurslar (
    id        INT PRIMARY KEY,
    nomi      VARCHAR(120) NOT NULL UNIQUE,
    kreditlar INT NOT NULL
);

-- 3) Junction jadval: yozilishlar
-- Kompozit PRIMARY KEY (talaba_id, kurs_id) bir xil talabaning bir xil kursga
-- ikki marta yozilishini bazaning o'zida taqiqlaydi.
CREATE TABLE yozilishlar (
    talaba_id      INT NOT NULL,
    kurs_id        INT NOT NULL,
    yozilgan_sana DATE NOT NULL,
    baho           DECIMAL(4, 2),
    holat          VARCHAR(20) NOT NULL DEFAULT 'faol',

    PRIMARY KEY (talaba_id, kurs_id),

    -- ON DELETE CASCADE: talaba o'chirilsa, uning kurslarga yozilish yozuvlari
    -- ham o'chiriladi (mavjud bo'lmagan talabaning yozilishi qolmaydi).
    FOREIGN KEY (talaba_id) REFERENCES talabalar(id) ON DELETE CASCADE,

    -- ON DELETE RESTRICT: kursga yozilgan talabalar bor ekan, kursni
    -- tasodifan o'chirish taqiqlanadi (o'quv tarixi va baholar himoyalanadi).
    FOREIGN KEY (kurs_id) REFERENCES kurslar(id) ON DELETE RESTRICT
);

-- Namuna ma'lumotlar
INSERT INTO talabalar (id, ism_familiya, email) VALUES
(1, 'Aziza Karimova', 'aziza@uni.uz'),
(2, 'Bekzod Rustamov', 'bekzod@uni.uz'),
(3, 'Madina Tosheva', 'madina@uni.uz');

INSERT INTO kurslar (id, nomi, kreditlar) VALUES
(10, 'Ma''lumotlar bazasi', 5),
(20, 'Algoritmlar', 6),
(30, 'Veb dasturlash', 4);

INSERT INTO yozilishlar (talaba_id, kurs_id, yozilgan_sana, baho, holat) VALUES
(1, 10, '2026-09-02', 92.50, 'yakunlangan'),
(1, 20, '2026-09-03', NULL, 'faol'),
(2, 10, '2026-09-02', 85.00, 'yakunlangan'),
(2, 30, '2026-09-05', NULL, 'faol'),
(3, 10, '2026-09-04', 96.00, 'yakunlangan');

```

---

### 2. JOIN va agregat so'rovlar

#### Har bir talabani u oladigan kurslar bilan chiqarish (`JOIN`)

```sql
SELECT
    t.id AS talaba_id,
    t.ism_familiya,
    k.nomi AS kurs_nomi,
    y.yozilgan_sana,
    y.holat,
    y.baho
FROM talabalar t
LEFT JOIN yozilishlar y ON t.id = y.talaba_id
LEFT JOIN kurslar k ON y.kurs_id = k.id
ORDER BY t.id, k.nomi;

```

#### Har bir kurs bo'yicha yozilgan talabalar soni (`COUNT` agregat so'rovi)

```sql
SELECT
    k.id AS kurs_id,
    k.nomi AS kurs_nomi,
    COUNT(y.talaba_id) AS talabalar_soni
FROM kurslar k
LEFT JOIN yozilishlar y ON k.id = y.kurs_id
GROUP BY k.id, k.nomi
ORDER BY k.id;

```
N:N munosabatlarni junction jadval bilan modellashtirish bo'yicha 4 savollik test tayyorlandi. Unda kompozit birlamchi kalitlar, tashqi kalitlar va ON DELETE xatti-harakatlari tekshiriladi. Qiyinlik darajasi yoki mavzu yo'nalishini istalgan vaqt o'zgartirishingiz mumkin.https://share.gemini.google/yBenEvMm6XLf
