# PROVIA

**Stajdan önce deneyim.**

PROVIA, yazılım öğrencilerini gerçek şirket projelerinde takım olarak buluşturan ve katkılarını şirketlere görünür kılan bir öğrenci takım çalışması ve staj platformudur.

![PROVIA Ana Sayfa](docs/screenshots/desktop-home.png)

## Neden PROVIA?

Stajlar deneyim istiyor, deneyim kazanmanın yolu da staj. PROVIA bu döngüyü kırmak için var:

- **Öğrenciler** teoriyle mezun oluyor; gerçek proje deneyimleri yok.
- **Takım kurmak** ve doğru takım arkadaşını bulmak zor.
- **Şirketler** yeteneği CV'den ayırt edemiyor.

İlk hedef kitlemiz, ilk stajını arayan **1. ve 2. sınıf yazılım öğrencileri** ve genç yetenek arayan şirketler.

## Nasıl çalışır?

1. **Keşfet:** Şirket destekli, gerçek senaryolu projelere katıl.
2. **Takımla üret:** Görev panosu ve GitHub teslimiyle takımca çalış.
3. **Kanıtla:** Yapay zekâ katkı raporu, XP, sıralama ve doğrulanmış portfolyo kazan.

| Projeleri keşfet | Takımla çalış | Sıralama | Portfolyo |
|:---:|:---:|:---:|:---:|
| ![Keşfet](docs/screenshots/mobile-kesfet.png) | ![Alanım](docs/screenshots/mobile-alanim.png) | ![Sıralama](docs/screenshots/mobile-siralama.png) | ![Profil](docs/screenshots/mobile-profil.png) |

## Özellikler

| Modül | Ne yapar? |
|---|---|
| **Ana Sayfa** | Seviye ve XP ilerlemesi, aktif projeler, teslim tarihleri, öneriler ve son aktiviteler |
| **Projeleri Keşfet** | Arama ve filtrelerle gerçek proje senaryolarına göz atma ve katılma |
| **Çalışma Alanı (Alanım)** | Yapılacak / Devam / Bitti görev panosu, GitHub teslimi ve AI değerlendirmesi |
| **Liderlik Tablosu** | Aylık ve yıllık; bireysel ve takım sıralamaları |
| **Profil ve Portfolyo** | Yetenekler, rozetler ve doğrulanmış projeler; diğer öğrencilere takım daveti |
| **Takımlar** | Açık takımlara başvurma, takım kurma, takım arkadaşı bulma |
| **Etkinlikler** | Atölye, hackathon ve kariyer etkinliklerine kayıt; XP ödülü |
| **Şirket Paneli** | Rol ve teknoloji seçerek proje görevi yayınlama, yetenek havuzunu filtreleme, mülakata davet |

![Şirket Paneli](docs/screenshots/desktop-sirket.png)

> **MVP notu:** Yapay zekâ değerlendirmesi ve şirket verileri bu sürümde **simülasyondur** ve demo amaçlıdır. İlerleme verileri her hesap için cihazda (`shared_preferences`) saklanır.

## Gelir modeli

- **Öğrenciler:** Aylık abonelikle gerçek projelere, takımlara, AI katkı raporuna ve doğrulanmış portfolyoya erişir.
- **Şirketler:** Proje yayınlar, doğrulanmış öğrencileri seçer ve mülakata davet eder.
- **Sonraki aşama:** Üniversite ve kulüplerle sponsorlu hackathon ve etkinlikler.

## Sürdürülebilir Kalkınma Amaçları

PROVIA, Birleşmiş Milletler'in iki Sürdürülebilir Kalkınma Amacına doğrudan katkı sağlar:

- **Amaç 4, Nitelikli Eğitim:** Teorik eğitimi gerçek proje deneyimiyle tamamlar.
- **Amaç 8, İnsana Yakışır İş ve Ekonomik Büyüme:** Gençleri ilk stajlarına ve işlerine hazırlar.

## Teknolojiler

- [Flutter](https://flutter.dev) **3.38.9** (Dart 3.10): Android ve web
- `google_fonts` (Inter, JetBrains Mono), `lucide_icons`, `shared_preferences`

> ⚠️ Flutter sürümünü **3.38.9**'da tutun. `lucide_icons 0.257` daha yeni Flutter sürümlerinde derlenmiyor.

## Kurulum ve çalıştırma

```bash
git clone https://github.com/Efelgz/provia-mobile.git
cd provia-mobile
flutter pub get
flutter run              # bağlı telefon veya emülatör
flutter run -d chrome    # web
```

Uygulama açıldığında **Hızlı Demo Girişi** ile demo hesabıyla (Deniz Aydın, 1450 XP) hemen deneyebilirsiniz.

Android APK oluşturmak için:

```bash
flutter build apk --release --split-per-abi
```

Testler ve statik analiz:

```bash
flutter analyze
flutter test
```

## Proje yapısı

```
lib/
├── main.dart              # Uygulama kabuğu: kenar menü, alt gezinme, sayfa yönetimi
├── core/
│   ├── data/              # Demo verileri
│   ├── services/          # Kalıcı ilerleme (storage) ve oturum durumu
│   ├── theme/             # Zinc tasarım sistemi
│   └── widgets/           # Ortak bileşenler ve logo
├── models/                # Veri modelleri
└── features/
    ├── auth/              # Tanıtım sayfası, giriş ve kayıt
    ├── dashboard/         # Ana Sayfa
    ├── marketplace/       # Projeleri Keşfet
    ├── workspace/         # Çalışma Alanı
    ├── leaderboard/       # Liderlik Tablosu
    ├── profile/           # Profil ve Portfolyo
    ├── teams/             # Takımlar
    ├── events/            # Etkinlikler
    └── company/           # Şirket Paneli
```

## Ekip

| | Rol |
|---|---|
| **Efe Ilgaz Köksal** | Sistem mimarisi ve AI entegrasyonu |
| **İrem İlayda Kırdök** | Proje keşfi ve ürün tasarımı |
