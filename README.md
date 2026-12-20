# BKV Girişim Kulübü – Bilgi ve Yönetim Paneli

Sürdürülebilir Tarım Kulübü panelinin şablonundan uyarlanmıştır. Ortak modüller (giriş ve roller, görev, not, yoklama, öğrenci talepleri, mesajlar, belgeler, tablo-grafik, barkod/satış, Eagle Ai) korunmuş; tarım modülleri (Bokashi, Üretim, Tohum Bankası, Hava Durumu) menüden çıkarılmıştır.

## Yeni girişim modülleri
> Firestore kurallarını (`firestore.rules`) her güncellemede Firebase Console → Rules sekmesine yeniden yapıştırıp Publish edin; sezon modülü yeni koleksiyonlar kullanır.
| Sekme | Ne yapar | Firestore koleksiyonu |
|---|---|---|
| 🏁 Sezon & Sıralama | Mini şirketler, haftalık görevler, mentor onayı, sanal bütçe, canlı sıralama (Pitch puanıyla birleşir) | `gr_takimlar`, `gr_gorevler`, `gr_teslim` |
| 🧩 İş Modeli Tuvali | Her şirket için 9 kutu ve mentor yorumları | `gr_tuval`, `gr_yorum` |
| 💡 Fikir Bankası | Fikir/proje ekleme, oylama, durum takibi (Fikir → Doğrulama → Prototip → Pazarda) | `gr_fikirler` |
| 💰 Gelir-Gider | Kasa, aylık özet, CSV dışa aktarma | `gr_kasa` |
| 📦 Ürün & Stok | Maliyet, fiyat, kâr marjı, stok uyarısı; "1 Sat" geliri kasaya yazar | `gr_urunler` |
| 🎤 Pitch & Mentor | Takvim ve jüri puanlama (4 kriter, sıralama) | `gr_pitch`, `gr_puan` |

## Kurulum (yaklaşık 15 dakika)
1. **Yeni bir Firebase projesi oluşturun** (console.firebase.google.com). Başka kulübün projesini KULLANMAYIN; veriler karışır.
2. Proje ayarlarından bir **Web uygulaması** ekleyin ve verilen `firebaseConfig` değerlerini `index.html` içindeki `const firebaseConfig = { ... }` bloğuna yapıştırın (`BURAYA_...` alanları).
3. **Authentication → Sign-in method:** E-posta/Şifre'yi etkinleştirin (isterseniz Google'ı da).
4. **Firestore Database** oluşturun. **Rules** sekmesine `firestore.rules` dosyasının içeriğini yapıştırıp **Publish** deyin.
5. **Authentication → Settings → Authorized domains:** `ahmetutkuavci-sudo.github.io` (veya yayın alan adınız) ekli olsun.
6. Siteyi açıp **ilk kaydı** yapın. Firestore → `users` koleksiyonunda bu e-postanın belgesinde `role` alanını `admin` yapın.
7. GitHub'da yeni bir depo açıp bu klasörün içeriğini yükleyin, Settings → Pages'ten yayınlayın.

## Notlar
- `Logo.jpg` ve `Login Screen.png` geçici görsellerdir; kulübün gerçek logosuyla değiştirin.
- Veriler tarayıcıda `girisim:` önekiyle saklanır; aynı alan adındaki diğer kulüp panelleriyle karışmaz.
- Eagle Ai asistanının bilgi bankası hâlâ tarım kulübü içeriğiyle hazırlanmıştır; girişim içeriğiyle güncellenmesi gerekir. API anahtarı `config.js` ile verilir (depoya konmaz).
- Genel kural (şablondan gelen): `gr_` dışındaki koleksiyonlarda giriş yapan her kullanıcı okuyup yazabilir. Öğrenci verisi ve para hareketi için ileride koleksiyon koleksiyon sıkılaştırın.
