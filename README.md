# Bilimden Hikâyeye · öğrenci sitesi

www.bilimdenhikayeye.com adresinde yayınlanan site. Tasarım Claude Design'da ("Bilimden Hikâyeye – Site Revizyonu", `Main` artboard'u) hazırlanıp dışa aktarıldı. Derleme adımı yok; Vercel dosyaları olduğu gibi sunar.

Eğitmen paneli bu repoda YOKTUR ve buraya eklenmemelidir.

## Dosyalar
- `index.html`: sayfanın kendisi (Claude Design `Main.dc.html` dışa aktarımı + paylaşım etiketleri)
- `_runtime/`: sayfayı tarayıcıda çalıştıran dosyalar (React ve Claude Design çalışma zamanı). Düzenlenmez.
- `assets/`: tasarımdaki görseller
- `og-image.png`: link paylaşıldığında görünen önizleme görseli (1200×630)
- `favicon.svg`: sekme ikonu
- `vercel.json`: temiz URL ve güvenlik başlıkları

## Tasarım güncellenince
Claude Design'dan projeyi yeniden dışa aktarın; `Main.dc.html` → `index.html` olarak, `_runtime/` ve sayfanın kullandığı `assets/` dosyalarıyla birlikte yerine koyun. `index.html`'in `<head>` kısmındaki paylaşım etiketlerini koruyun.
