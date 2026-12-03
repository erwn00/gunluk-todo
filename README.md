# Günlük
Basit, Türkçe günlük yapılacaklar uygulaması. Bağımlılık, sunucu veya hesap gerektirmez.

## Bilgisayarda
index.html dosyasını aç. Çevrimdışı PWA özelliğini denemek için klasörde `python -m http.server 8000` çalıştırıp `http://localhost:8000` adresini aç.

## iPhone (ücretsiz GitHub Pages)
1. GitHub'da yeni bir public repository oluştur (ör. gunluk-todo).
2. Bu klasördeki dosyaları repository'nin köküne yükle.
3. Settings > Pages > Build and deployment > Source: Deploy from a branch > main > / (root) > Save.
4. Pages bölümünde verilen HTTPS adresini iPhone Safari'de aç.
5. Paylaş > Ana Ekrana Ekle > Web Uygulaması Olarak Aç (varsa) > Ekle.

Görevler cihazın yerel depolamasına yazılır; GitHub'a gönderilmez. Gün değişince yeni günün boş listesi açılır, önceki günün kayıtları depoda kalır ama bu sürümde geçmişi açma ekranı yoktur. Cihaz veya tarayıcı verilerini silmek kayıtları kaybettirebilir. İlk açılış ve çevrimdışı önbellek kurulumu için internet gerekir.
