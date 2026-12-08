# MedNavbat — shifokorga onlayn navbat platformasi

MedNavbat bemorlarga shifokorni topish, DEMO karta bilan to‘lash va navbatni real vaqtda kuzatish imkonini beradi.
Klinika administratorlari esa shifokorlar, jonli navbatlar, to‘lovlar va hisobotlarni bitta paneldan boshqaradi.

| Portal | Manzil | Kim uchun |
|---|---|---|
| Bemor portali | `http://127.0.0.1:8000/patient/` | bemorlar (mobil uchun, 360 px dan) |
| Admin panel | `http://127.0.0.1:8000/admin/` | hudud administratorlari va superadmin (kompyuter uchun) |

Har bir portal **bitta mustaqil HTML fayl** (`patient/patient.html`, `admin/admin.html`): CSS, JavaScript va SVG
ikonkalar ichida, tashqi CDN yo‘q. Ikkala portal ham bitta Python backend va bitta bazaga ulanadi
(REST API + WebSocket).

Interfeys o‘zbek, rus va ingliz tillarida, qorong‘i va yorug‘ mavzuda ishlaydi. Dizayn uslubi — milliy-futuristik
glassmorphism: girih, islimiy va atlas-adras naqshlari.

---

## Tez boshlash

Talab: **Python 3.11+** (3.14 da sinovdan o‘tgan).

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

Yoki bitta buyruq bilan: `./run.sh` (Linux/macOS) yoki `run.bat` (Windows). Ular `.venv` ni yaratadi va paketlarni
o‘rnatadi.

Birinchi ishga tushishda `data/mednavbat.db` yaratiladi va namunaviy ma’lumotlar yoziladi:

- 47 ta shifokor (14 hudud);
- 150+ bemor;
- 90 kunlik tashriflar, to‘lovlar va chegirmalar;
- bugungi jonli navbatlar.

| Buyruq | Vazifasi |
|---|---|
| `python main.py --host 0.0.0.0` | Shu Wi-Fi dagi telefondan ochish: `http://<kompyuter-IP>:8000/patient/` |
| `python main.py --port 8080` | Boshqa port |
| `python main.py --reset-db` | Bazani tozalab, demo ma’lumotlarni qayta yozish |
| `python main.py create-superadmin` | Superadmin yaratish yoki parolini almashtirish |

### Demo hisoblar

| Rol | Login | Parol | Izoh |
|---|---|---|---|
| Superadmin | `superadmin` | `Super@2026` | barcha hududlar, adminlarni tasdiqlaydi |
| Admin | `admin` | `Admin@2026` | Toshkent shahri |
| Admin | `admin_samarqand` | `Admin@2026` | Samarqand |
| Admin (tasdiqlanmagan) | `admin_pending` | `Admin@2026` | superadmin tasdiqlamaguncha kira olmaydi |
| Bemor | `bemor` | `Bemor@2026` | Aziz Karimov — Nigora Abdullayeva navbatida №9 |

- **Taklif kodi:** `MEDNAVBAT-2026`. Admin ro‘yxatdan o‘tishda kiritsa, hisob darhol faollashadi.
- Hisoblar va kod `.env` orqali o‘zgartiriladi.
- `DEMO_MODE=1` bo‘lsa, kirish sahifasida "To‘ldirish" tugmalari chiqadi.

### DEMO to‘lov

**Haqiqiy pul yechilmaydi.** Server faqat karta formatini tekshiradi:

- 16 raqam;
- amal qilish muddati o‘tmagan;
- Visa/Mastercard uchun CVV.

Karta raqami va CVV bazaga ham, loglarga ham yozilmaydi. Faqat karta turi va oxirgi 4 raqam saqlanadi.

| Karta | Natija |
|---|---|
| `8600 1234 1234 1234` (Uzcard), `9860 …` (Humo) | muvaffaqiyatli, CVV so‘ralmaydi |
| `4111 1111 1111 1111` (Visa) + istalgan 3 xonali CVV | muvaffaqiyatli |
| `4000 0000 0000 0002` | bank rad etdi |
| `4000 0000 0000 9995` | mablag‘ yetarli emas |

---

## Asosiy imkoniyatlar

### Bemor portali

**Hisob**
- Ro‘yxatdan o‘tish. Login band bo‘lsa *"Siz oldin ro‘yxatdan o‘tgansiz"* xabari va kirish havolasi chiqadi.
  Telefon raqami band bo‘lsa ham xuddi shunday ogohlantiriladi.
- Kirish, parolni tiklash, profil va sozlamalar.

**Shifokorlar va to‘lov**
- Shifokorlar katalogi: qidiruv; yo‘nalish, hudud, klinika va narx oralig‘i bo‘yicha filtrlar; narx, tajriba va
  navbat uzunligi bo‘yicha saralash.
- Shifokor profili.
- DEMO karta bilan to‘lov. To‘lovdan keyin navbat raqami beriladi va chek chiqadi.

**Jonli navbat**
- O‘rin WebSocket orqali real vaqtda yangilanadi.
- Oldingizda 7 va 6 kishi qolganda bir martalik ogohlantirish keladi, navbatingiz kelganda alohida xabar.
- **Ovozli xabar** o‘zbek tilida, faqat foydalanuvchi ruxsat berganda yangraydi.
- **"MEN QABULDAN O‘TDIM"** tugmasi faqat 1-o‘rinda ishlaydi. Bosilgach, qolganlar bir o‘ringa suriladi.

**Tarix va bildirishnomalar**
- To‘lovlar, tashriflar tarixi va bildirishnomalar.

**Interfeys**
- Pastki navigatsiya, skeleton yuklanish, toast xabarlar.

### Admin panel

**Dashboard**
- 8 ta KPI karta. Bugungi tushum va bemorlar soni kecha bilan solishtiriladi.
- Grafiklar: kunlik va oylik tushum, haftalik bemorlar oqimi (o‘tgan hafta bilan), navbat holatlari, chegirmalar,
  eng faol shifokorlar.
  Har bir grafikni jadval ko‘rinishiga o‘tkazish mumkin.
- Jonli navbatlar ("Keyingi" tugmasi) va so‘nggi faoliyat.

**Shifokorlar**
- Qo‘shish, tahrirlash, o‘chirish, rasm yuklash.
- Profil oynasi: 14 kunlik statistika.

**Navbatlar**
- "Qabul qilindi" va "Keyingi" amallari.
- "Chiqarish": izoh qoldirish va DEMO to‘lovni qaytarish bilan.

**Bemorlar, to‘lovlar, hisobotlar**
- Bemorlar ro‘yxati va bemor kartasi (tashriflar tarixi).
- To‘lovlar: filtrlar, chek, **CSV eksport**.
- Hisobotlar: 7, 30, 90 kun yoki ixtiyoriy davr; grafiklar, shifokorlar kesimi, CSV, chop etish.

**Tarix va audit**
- Qabul qilingan, bekor qilingan va chiqarilgan navbatlar, chegirmalar, to‘lovlar.
- Audit jurnali.
- Yozuvni tarixdan "o‘chirish" uni faqat yashiradi: statistika va audit saqlanadi.

**Qulayliklar**
- Buyruqlar palitrasi (**Ctrl+K** yoki `/`): sahifalar, shifokorlar, bemorlar va to‘lovlarni tez qidirish.
- Yig‘iladigan yon menyu, mobil ko‘rinishda pastki navigatsiya.
- Sozlamalar: til, mavzu, tovush, animatsiya, ixcham jadvallar.

### Superadmin

- Adminlarni tasdiqlash, rad etish, bloklash va blokdan chiqarish (izoh bilan).
- Parol tiklash so‘rovlari. Superadmin vaqtinchalik parol beradi va u faqat bir marta ko‘rsatiladi.
  Admin birinchi kirishda parolni almashtirishi shart.
- Taklif kodlari: hudud, foydalanish soni va muddati belgilanadi. Kod faqat yaratilganda ko‘rinadi, keyin bekor
  qilish mumkin.
- Boshqa hududga shifokor qo‘shish so‘rovlarini tasdiqlash yoki rad etish.
- Barcha hududlar yoki tanlangan hudud bo‘yicha ko‘rish.

---

## Biznes qoidalar

**Ro‘yxatdan o‘tish**
- Bemor bir login yoki telefon bilan faqat bir marta ro‘yxatdan o‘tadi.
- Admin quyidagilarni kiritadi: familiya, ism, otasining ismi, pasport, tug‘ilgan sana, yosh, hudud, login, parol.
- Admin **18 yoshdan katta** bo‘lishi shart. Kiritilgan yosh tug‘ilgan sanaga mos kelishi kerak: forma buni darhol
  ko‘rsatadi, server esa qayta tekshiradi.
- Ro‘yxatdan o‘tish admin huquqini avtomatik bermaydi. Faollashtirish uchun superadmin tasdig‘i yoki taklif kodi
  kerak. Bemor o‘zini admin qilib ko‘rsata olmaydi: jadvallar, cookie va sessiyalar alohida.

**Hudud**
- Admin faqat o‘z hududi ma’lumotlarini ko‘radi va o‘zgartiradi. Tekshiruv har bir so‘rovda serverda bajariladi.
- Boshqa hududga shifokor qo‘shish uchun admin avval roziligini bildiradi. Keyin shifokor superadmin tasdig‘ini
  kutadi va tasdiqlanmaguncha bemorlarga ko‘rinmaydi.

**Navbat**
- Raqamlar har bir shifokor uchun alohida. Bir vaqtda kelgan so‘rovlar ham takrorlanmas raqam oladi.
- Kimdir navbatdan chiqsa, orqadagilar bir o‘ringa suriladi va xabar oladi.
- Bemorda bir vaqtda ko‘pi bilan 5 ta faol navbat bo‘lishi mumkin.

**Chegirmalar** (faqat serverda hisoblanadi)

| Chegirma | Qachon beriladi |
|---|---|
| 5 % — qayta murojaat | bemor avval kamida bir marta qabulda bo‘lgan |
| 50 % — ikkinchi tashrif | bir oy ichida aynan shu shifokorga ikkinchi marta |

Chegirmalar qo‘shilmaydi: eng foydalisi qo‘llanadi va chekda ko‘rsatiladi.

---

## Xavfsizlik

**Parollar va sessiyalar**
- Parollar `scrypt` bilan, har biriga alohida tuz qo‘shib xeshlanadi.
- Bir necha marta noto‘g‘ri kiritilsa, hisob vaqtincha qulflanadi.
- Server tomonidagi sessiyalar: tasodifiy 256-bit token, bazada faqat uning SHA-256 xeshi saqlanadi.
- Cookie `HttpOnly`, `SameSite=Strict`, HTTPS da `Secure` va `__Host-` prefiksi bilan.
- Bemor va admin uchun alohida cookie.

**So‘rovlarni himoyalash**
- **CSRF:** o‘zgartiruvchi har bir so‘rovda `X-Requested-With` sarlavhasi va Origin tekshiriladi. Tizimga kirgan
  foydalanuvchidan qo‘shimcha ravishda sessiyaga bog‘langan `X-CSRF-Token` talab qilinadi.
- **RBAC:** bemor, admin va superadmin rollari. Hudud cheklovi har bir admin so‘rovida serverda tekshiriladi.
- **SQL injection:** barcha so‘rovlar parametrlangan (SQLAlchemy Core).
- **XSS:** shablonlar avtomatik escape qilinadi.
- **CSP:** har so‘rov uchun yangi `nonce`, inline `onclick` yo‘q.
- Qo‘shimcha sarlavhalar: `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`,
  production da HSTS.
- So‘rovlar soni cheklangan: kirish, ro‘yxatdan o‘tish, parol tiklash, bron qilish, pasportni ko‘rish, rasm yuklash
  va CSV eksport.

**Shaxsiy ma’lumotlar**
- Pasport raqami AES-256-GCM bilan shifrlanadi. Takrorlanishni tekshirish uchun HMAC indeks ishlatiladi.
- Admin o‘z pasportini to‘liq ko‘rishi uchun parolini qayta kiritadi. Superadmin pasportni ko‘rganda ham bu audit
  jurnaliga yoziladi.

**Rasmlar va audit**
- Rasm turi fayl ichidagi baytlar bo‘yicha tekshiriladi, nomi tasodifiy beriladi, hajmi cheklangan.
- Audit jurnali: kirishlar, tasdiqlashlar, shifokor va navbat amallari, eksportlar.

---

## Sozlamalar

Barcha sozlamalar muhit o‘zgaruvchilari yoki `.env` fayli orqali beriladi. Namuna va izohlar `.env.example` da:

```bash
cp .env.example .env
```

### PostgreSQL

```bash
pip install "psycopg[binary]"
# .env:
DATABASE_URL=postgresql://user:parol@localhost:5432/mednavbat
```

Jadvallar birinchi ishga tushishda yaratiladi. Raqam berish PostgreSQL da `SELECT … FOR UPDATE`, SQLite da
`BEGIN IMMEDIATE` bilan himoyalangan.

### Production

Quyidagilarni `.env` da o‘rnating:

```
MEDNAVBAT_ENV=production
SECRET_KEY=<kamida 32 belgi>
SUPERADMIN_PASSWORD=<kuchli parol>
```

Shu bilan birga:

- Ilovani HTTPS beradigan reverse-proxy (Nginx yoki Caddy) orqasida ishga tushiring. WebSocket uchun `Upgrade`
  sarlavhalarini o‘tkazing va `TRUST_PROXY=1` qo‘ying.
- **Bitta jarayon (worker) bilan** ishga tushiring: jonli xabarlar markazi va so‘rovlar cheklovi xotirada ishlaydi.
- Haqiqiy to‘lov kerak bo‘lsa, `PAYMENT_PROVIDER=click` yoki `payme` ni tanlang va merchant kalitlarini kiriting.
  Bunda navbat raqami faqat provayder to‘lovni tasdiqlagandan keyin beriladi.

---

## Loyiha tuzilmasi

```
MedNavbatV2/
├── main.py                  ishga tushirish va CLI buyruqlari
├── backend/
│   ├── backend.py           FastAPI ilova: sahifalar, REST API, WebSocket, xavfsizlik middleware
│   ├── services.py          biznes mantiq: ro‘yxatdan o‘tish, navbat, to‘lov, chegirma, audit
│   ├── analytics.py         dashboard, hisobotlar, ro‘yxatlar, qidiruv, CSV
│   ├── database.py          sxema (SQLAlchemy Core), SQLite/PostgreSQL ulanishi
│   ├── security.py          parol, sessiya, shifrlash, validatsiya, rate limit
│   ├── payments.py          DEMO, Click va Payme provayderlari
│   ├── realtime.py          WebSocket kanallari
│   ├── messages.py          xato xabarlari (uz/ru/en)
│   ├── seed.py              demo ma’lumotlar va tovush fayllari
│   └── config.py            sozlamalar, hududlar, konstantalar
├── patient/patient.html     bemor portali (yig‘ilgan, bitta fayl)
├── admin/admin.html         admin panel (yig‘ilgan, bitta fayl)
├── frontend/                portallarning manba fayllari va build.py
├── static/                  shriftlar, tovushlar, favicon, yuklangan rasmlar
├── data/                    SQLite baza va maxfiy kalit (gitga kirmaydi)
└── tests/
    ├── test_api.py          backend testlari (pytest)
    └── e2e/                 brauzer testlari (Playwright)
```

### Frontendni o‘zgartirish

Portallar `frontend/` dagi manba fayllardan yig‘iladi:

| Fayl | Vazifasi |
|---|---|
| `core.*` | ikkala portal uchun umumiy qism |
| `patient.*` | bemor portali |
| `admin*.js`, `admin.css` | admin panel |
| `charts.js` | grafiklar |
| `sprite.svg` | ikonkalar |

O‘zgartirgandan keyin qayta yig‘ing:

```bash
python frontend/build.py           # ikkala portal
python frontend/build.py admin     # faqat admin panel
```

`patient.html` yoki `admin.html` ni to‘g‘ridan-to‘g‘ri tahrirlasangiz, keyingi `build.py` ularni qayta yozadi.

---

## Testlar

```bash
pip install -r requirements-dev.txt

# Backend (24 ta test). Ular:
#   ro‘yxatdan o‘tish va yosh qoidalari, CSRF va rollar, qulflanish, hudud cheklovi;
#   bir vaqtdagi bronlarda raqamlar takrorlanmasligi, qayta raqamlash, 7/6 ogohlantirishlar;
#   chegirmalar, DEMO to‘lov, WebSocket hodisalari, superadmin vositalari, xavfsizlik sarlavhalari.
python -m pytest -q

# Brauzer testlari: har biri alohida vaqtinchalik server va bazada ishlaydi.
python -m playwright install chromium
python tests/e2e/run.py            # turli ekran o‘lchamlari, ikkala mavzu
python tests/e2e/run.py --quick    # har portal uchun bitta o‘lcham
```

Brauzer testlari ikkala portalning asosiy oqimlarini real Chromium da bosib chiqadi. Ular quyidagilarni ham
tekshiradi:

- konsol xatolari;
- CSP buzilishlari;
- gorizontal toshib chiqishlar.

Skrinshotlar `tests/e2e/shots/` ga yoziladi. Tizimdagi Chromium ni ishlatish uchun:
`CHROMIUM_PATH=/usr/bin/chromium python tests/e2e/run.py`.

---

## API (qisqacha)

| Yo‘l | Vazifasi |
|---|---|
| `GET /api/meta` | hududlar, versiya, demo rejimi, server vaqti |
| `/api/patient/auth/*` | `register`, `login`, `logout`, `me`, `session`, `reset/request`, `reset/confirm` |
| `/api/patient/*` | `home`, `summary`, `specialties`, `doctors`, `search`, `booking/quote`, `booking`, `appointments` (`complete`, `cancel`), `payments`, `notifications`, `profile`, `profile/password`, `settings` |
| `/api/admin/auth/*` | `register`, `login`, `logout`, `logout-all`, `me`, `session`, `reset-request` |
| `/api/admin/*` | `dashboard`, `doctors` (CRUD, `appointments`, `next`), `uploads/photo`, `patients`, `queues`, `appointments` (`complete`, `remove`), `payments`, `reports`, `export/{kind}.csv`, `history`, `search`, `notifications`, `profile/password`, `profile/passport`, `settings` |
| `/api/admin/admins`, `invites`, `requests` | faqat superadmin: tasdiqlash, bloklash, vaqtinchalik parol, taklif kodlari, boshqa hudud so‘rovlari |
| `/api/payments/click/*`, `/api/payments/payme` | Click va Payme merchant callback lari (`PAYMENT_PROVIDER` tanlanganda) |
| `WS /ws/patient`, `WS /ws/admin` | jonli hodisalar |

Barcha xato javoblari bir xil shaklda keladi:

```json
{"error": {"code": "...", "message": "...", "fields": {}}}
```

`message` foydalanuvchi tanlagan tilda keladi (`X-Lang: uz | ru | en` sarlavhasi).

Development rejimida to‘liq interaktiv hujjat: `http://127.0.0.1:8000/api/docs` (Swagger UI; production da o‘chiq).
# AMedNavbat
