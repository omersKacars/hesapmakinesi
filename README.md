# 🌌 Nebula Calc - Modern Glassmorphism Hesap Makinesi

Nebula Calc, modern web teknolojileri kullanılarak geliştirilmiş, görsel olarak çarpıcı ve kullanıcı dostu bir web tabanlı hesap makinesidir. "Glassmorphism" (buzlu cam) tasarım trendini ve akışkan animasyonlu arka planları kullanarak sıradan bir hesap makinesini estetik bir deneyime dönüştürür.

---

## ✨ Özellikler

- **Göz Alıcı Tasarım (Glassmorphism):** Yarı saydam arka planlar ve bulanıklık efektleriyle modern arayüz.
- **Dinamik Arka Plan:** CSS ile oluşturulmuş, sürekli hareket eden akışkan renk geçişleri (Gradient) ve süzülen "mesh" küreler.
- **Etkileşimli Animasyonlar:** Tuşlara basıldığında küçülme efekti ve ekran güncellemelerinde hafif sıçrama (scale) animasyonu.
- **Gelişmiş Ekran:** Sadece mevcut girdiyi değil, bir önceki sayıyı ve işlemi (geçmişi) de gösteren çift satırlı ekran yapısı.
- **Temel Matematiksel İşlemler:** Toplama (+), Çıkarma (-), Çarpma (×), Bölme (÷) ve Mod/Yüzde (%) alma.
- **Kullanıcı Dostu Hata Yönetimi:** Yanlış girişleri silme (Backspace) ve tümünü temizleme (AC) fonksiyonları.

---

## 🛠️ Kullanılan Teknolojiler

Proje, herhangi bir derleme aracına ihtiyaç duymadan doğrudan tarayıcıda çalışacak şekilde tasarlanmıştır.

- **HTML5:** Sayfa iskeleti.
- **CSS3 & Tailwind CSS (CDN):** Hızlı ve duyarlı (responsive) tasarım. Özel animasyonlar (keyframes) için saf CSS.
- **Vanilla JavaScript:** Hesap makinesinin matematiksel mantığı ve DOM manipülasyonları.
- **Lucide Icons (CDN):** Modern ve hafif ikon seti (Silme ve parlama ikonları için).
- **Google Fonts:** 'Space Grotesk' yazı tipi.

---

## 🚀 Kurulum ve Çalıştırma

Bu proje tek bir HTML dosyasından oluştuğu için kurulum veya sunucu gerektirmez.

1. Proje dizininde bir `index.html` dosyası oluşturun.
2. Sağlanan tüm kodu bu dosyanın içine yapıştırın ve kaydedin.
3. `index.html` dosyasını favori web tarayıcınızda (Chrome, Firefox, Safari, Edge vb.) açın.

> ⚠️ **Not:** Tailwind CSS, Google Fonts ve Lucide Icons dış kaynaklardan (CDN) çekildiği için, uygulamanın stil ve ikonlarının düzgün yüklenmesi için **internet bağlantısı gereklidir**.

---

## 📂 Kod Yapısı

- `<style>`: Arka plan animasyonları (`gradientMove`, `float`), glassmorphism sınıfları ve tuş basım efektleri burada tanımlanmıştır.
- `<body>`: Hesap makinesinin dış iskeleti, ekran ve tuş takımı (Grid yapısı kullanılarak) burada bulunur.
- `<script>`: Hesap makinesinin durumunu (state) tutan değişkenler (`currentInput`, `previousInput`, `operator`) ve işlem mantığını yürüten fonksiyonlar (`calculate`, `appendNumber`, vb.) burada yer alır.

---

## 🔮 Gelecekte Eklenebilecek Geliştirmeler

- [ ] Klavye desteği (Numpad üzerinden rakam girme).
- [ ] Daha karmaşık işlemler (Karekök, üs alma vb.) için "Gelişmiş Mod" butonu.
- [ ] Açık/Koyu (Light/Dark) veya farklı renk temaları arası geçiş.
- [ ] Geçmiş işlemlerin listelendiği bir kenar çubuğu.

---
*Bu proje, modern UI/UX prensipleri ile temel JavaScript mantığını birleştiren bir pratik çalışması olarak geliştirilmiştir.*
