# Bilimden Hikâyeye · öğrenci sitesi

www.bilimdenhikayeye.com adresinde yayınlanan site. Tasarım Claude Design'da hazırlanıp düz (statik) HTML olarak dışa aktarıldı. Derleme adımı yok; Vercel dosyaları olduğu gibi sunar.

Eğitmen paneli bu repoda YOKTUR ve buraya eklenmemelidir.

## Dosyalar
- `index.html`: sayfanın kendisi (statik dışa aktarım + paylaşım etiketleri, Luma ve KVKK bağlantıları)
- `kvkk.html`: KVKK aydınlatma metni taslağı (`/kvkk` adresinde)
- `assets/`: ders görselleri (`ders-1.svg` … `ders-6.svg`) ve eğitmen fotoğrafları (`ayca.jpg`, `ceyhun.jpg`)
- `og-image.png`: link paylaşıldığında görünen önizleme görseli (1200×630)
- `favicon.svg`: sekme ikonu
- `vercel.json`: temiz URL ve güvenlik başlıkları

## Tasarım güncellenince
Yeni dışa aktarımda görseller sayfanın içine gömülü gelir; bunlar `assets/` klasörüne dosya olarak çıkarılır. Ayrıca şunlar korunur:
- `<head>` içindeki açıklama, favicon ve paylaşım (og) etiketleri
- Paket "Seç" butonlarının Luma bağlantısı (https://luma.com/hfk4r25l)
- Paketlerin altındaki kayıt notu ve alt bilgideki `/kvkk` bağlantısı
