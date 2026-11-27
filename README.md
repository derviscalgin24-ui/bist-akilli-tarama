# BIST Akıllı Tarama Pro — ilk prototip

## Neler var?
- Android uyumlu, mobil öncelikli PWA arayüzü
- Genel bakış, tarama, takip listesi, CSV veri içe aktarma ve puanlama ekranları
- Cihazda yerel saklama (localStorage)
- CSV şablonu dışa aktarma
- İnternet bağlantısı olmadan açılabilmesi için basit servis çalışanı

## Önemli sınırlamalar
Bu sürüm canlı BIST veri terminali değildir. Demo kayıtlarında fiyat ve finansal değerler sıfır/boş bırakılmıştır; gerçek fiyat veya bilanço iddiası yoktur. Gerçek tarama için CSV dosyası yükleyin.

## Android'e kurulum
1. Dosyaları HTTPS destekleyen bir statik barındırma alanına yükleyin (ör. GitHub Pages).
2. Android Chrome ile sitenin adresini açın.
3. Tarayıcı menüsünden “Ana ekrana ekle” veya “Uygulamayı yükle” seçeneğini kullanın.

Yerel dosyayı doğrudan açmak PWA kurulumu için yeterli olmayabilir; HTTPS gerekir.

## CSV alanları
symbol,name,price,change,volume,pe,pb,roe,net_debt,operating_cash,equity_growth,rsi,macd,source,date

Sayılar nokta ile ondalık biçimde girilmelidir. Bu prototip basit CSV ayrıştırma kullanır; alanların içinde virgül kullanmayın.

## Sonraki geliştirme adımları
1. Güvenilir ücretsiz veri kaynaklarının doğrulanması ve otomatik veri alımı
2. KAP finansal tablolarından dönemsel bilanço verilerinin ayrıştırılması
3. Teknik indikatörlerin OHLCV serilerinden hesaplanması
4. Sektör bazlı karşılaştırma ve daha sağlam puanlama
5. Android paketleme / bildirimler
