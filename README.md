# Oto Servis ERP

Ankara'daki bir oto servis için yaptığım web tabanlı ERP. Araç kabul, iş emri, stok, cari hesap ve fatura işleri tek yerden yürüyor. Servis eskiden Access ile yapılmış bir masaüstü programı kullanıyordu, Eylül 2026'dan beri her gün bunu kullanıyor.

![Ana sayfa](docs/ekran/01-ana-sayfa.png)

## Neler var

- Araç kabul, iş emri, bakım paketi, garanti ve sigorta takibi, ekspertiz
- Müşteri ve tedarikçi hesapları, ekstre, tahsilat, kasa, çek ve senet
- Stok kartları, giriş fişi, depo transferi, sayım, barkod
- Fatura, irsaliye, sipariş ve teklif
- Personel, mesai ve puantaj
- 30'dan fazla rapor, Excel'e aktarma
- Rol bazlı yetki ve işlem kaydı

Veri tabanında 41 tablo var. Eski programdan 767 cari, 844 araç ve 727 stok kaydını TypeScript betikleriyle taşıdım.

## Ekran görüntüleri

Görüntülerdeki veriler örnektir.

| | |
|---|---|
| ![Açık onarımlar](docs/ekran/02-acik-onarimlar.png) | ![Kabul kartı](docs/ekran/03-kabul-karti.png) |
| Açık onarımlar | Kabul kartı |
| ![Ekspertiz](docs/ekran/08-ekspertiz.png) | ![Garanti ve sigorta](docs/ekran/09-arac-takip.png) |
| Ekspertiz | Garanti ve sigorta takibi |
| ![Araç kabul formu](docs/ekran/04-kabul-formu.png) | ![Araç kartı](docs/ekran/05-arac-karti.png) |
| Araç kabul formu | Araç kartı |
| ![Cari listesi](docs/ekran/06-cari-listesi.png) | ![Stok](docs/ekran/07-stok.png) |
| Cari listesi | Stok listesi |

## Kullanılanlar

Next.js, React, TypeScript, PostgreSQL, Prisma, Auth.js, Zod, Tailwind CSS

## Bakılabilecek yerler

- [`src/lib/yetki.ts`](src/lib/yetki.ts): Yetki kontrolü. Rol genel yetkiyi belirliyor, kullanıcıya özel istisna varsa o geçerli oluyor.
- [`src/lib/numarator.ts`](src/lib/numarator.ts): Belge numarası. Aynı anda kayıt açan iki kişi aynı numarayı almasın diye sayaç transaction içinde artırılıyor.
- [`src/lib/sayi.ts`](src/lib/sayi.ts): Türkçe yazılan sayıları (1.250,50) okuma.
- [`prisma/`](prisma/): Tablolar ve eski programdan veri taşıyan `ice-aktar` dosyaları.

## Çalıştırma

```bash
npm install
npx prisma migrate deploy
npm run db:seed:demo
npm run dev
```

Önce `.env` dosyası oluşturup içine `DATABASE_URL`, `DIRECT_URL`, `AUTH_SECRET` ve `SEED_ADMIN_SIFRE` yazılmalı.

Kod müşterinin izniyle paylaşılıyor. Tüm hakları saklıdır.
