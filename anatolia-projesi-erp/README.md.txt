# Anatolia Roast Kahve Kavurma — Odoo ERP Uçtan Uca Simülasyon

Odoo bulut deneme ortamında kahve kavurma ve dağıtım yapan **Anadolu Kavurma** işletmesi için kurguladığım uçtan uca iş akışı çalışması.

## Kullanılan Modüller
- **Satınalma:** Tedarikçi tanımları, siparişler ve mal kabul kayıtları
- **Stok:** Yeşil kahve (`HAM-001`), paket (`AMB-001`) ve kavrulmuş kahve takibi
- **Üretim:** Ürün reçetesi, malzeme uygunluk kontrolü ve üretim emirleri
- **Satış ve Faturalama:** Müşteri kaydı, satış siparişi (`S00001`), fatura ve tahsilat (`INV/2026/00001`)

## Adım Adım Yaptıklarım
1. **Tanımlamalar:** Tedarikçiler, müşteri (*Tunus Espresso Bar*) ve ürün kartları oluşturuldu.
2. **Mal Kabul:** 50,00 birim yeşil kahve ve 50,00 birim paket girişi onaylandı.
3. **Üretim:** Malzemeler **Uygun** hale getirildikten sonra üretim emri yürütüldü.
4. **Satış ve Tahsilat:** 9.000,00 ₺ tutarındaki `S00001` siparişi faturalandı ve ödeme alındı.

## Ekran Görüntüleri
- `ekran-goruntuleri/01_uygulama_ekrani.png` — Modül görünümü
- `ekran-goruntuleri/02_ham_madde_karti.png` — Yeşil kahve kartı
- `ekran-goruntuleri/03_mamul_karti.png` — Kavrulmuş kahve kartı
- `ekran-goruntuleri/04_satis_urun_listesi.png` — Satış ekranındaki ürün
- `ekran-goruntuleri/05_yesil_kahve_teslim.png` — Yeşil kahve mal kabulü
- `ekran-goruntuleri/06_ambalaj_teslim.png` — Paket mal kabulü
- `ekran-goruntuleri/07_uretim_emri_hazir.png` — Üretim emri uygunluk durumu
- `ekran-goruntuleri/08_musteri_ve_siparis.png` — Müşteri ve sipariş kaydı
- `ekran-goruntuleri/09_odenen_fatura.png` — Ödenmiş fatura

## Karşılaştığım Durumlar ve Notlar
- Liste ekranlarındaki hazır filtreler onaylanmış kayıtları gizleyebiliyor; kontrol ederken filtreleri temizlemek gerekiyor.
- Üretim tüketimi ile stok raporunun aynı anda tutarlı görünmesi için mal kabul, üretim kapanışı ve fatura sırasını birlikte kontrol etmek önemli.