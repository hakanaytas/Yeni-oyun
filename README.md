# Baskın 3D · Yeni oyun

[Telefonda veya bilgisayarda oyna](https://hakanaytas.github.io/Yeni-oyun/)

İlk girişte oyuncu adını kaydet. Bot maçı veya oda seç, ardından maç türünü ve silahını belirle. Telefonda sol çubukla hareket et, sağda sürükleyerek nişan al. Bilgisayarda WASD, fare ve R tuşunu kullan.

## 3D modeller

[Quaternius • Toon Shooter Game Kit](https://quaternius.com/packs/toonshootergamekit.html) (CC0). [GitHub kaynak paketi](https://github.com/Papyszoo/CC0-Public-Domain-Models/tree/6eff5b79357bff6bf9b578f7a50b29d8cb42ed74/packs/quaternius-toonshootergamekit). modeller.js dosyası yedi GLB modelini gzip biçiminde içerir. 20 silah seçeneği model, renk ve boyutları paylaşır. WebGL veya gzip açma desteği bulunmayan cihazlarda klasik görünüm kullanılır.

## Yayın

GitHub Pages üzerinden /Yeni-oyun/ yolunda çalışır. Oyun kodu ve modeller bu depodadır. Ortak dokular, stiller, ses efektleri, ağ kodu ve kütüphaneler aynı sitedeki /cephe/ yolundan yüklenir. Çevrimiçi odalar mevcut Baskın Firebase altyapısını kullanır. İnternet bağlantısı gerekir.

## Liman 21 güncellemesi

Menüdeki oklarla üç karakteri inceleyebilir, parmağınla modeli döndürebilirsin. Bu alan önizleme içindir. Bot maçında İstanbul → Boğaz • Liman 21 haritasını seç. Tank, barikat, sandık ve kum torbaları güvertede siper görevi görür. Çevrimiçi maçlar ve araç koruma modu önceki güzergâhları korur. Rıhtımdaki dekor araçları sürülemez.

Ek modellerin 35’i Quaternius Toon Shooter Game Kit paketinden, üçü [Kenney Car Kit](https://github.com/Papyszoo/CC0-Public-Domain-Models/tree/6eff5b79357bff6bf9b578f7a50b29d8cb42ed74/packs/kenney-car-kit) paketinden alınmıştır (CC0). Karakter dosyaları kullanılmayan animasyon ve ekipmanları çıkartılmış gzip GLB modelleridir. core.js, Three.js r160 GLTFLoader ve SkeletonUtils kodunu içerir (MIT lisansı dosyanın sonunda).
