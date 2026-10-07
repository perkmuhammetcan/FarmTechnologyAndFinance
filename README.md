# Farm Technology And Finance (Hasat 2026)

Tek dosyalık statik sitedir: `index.html`. Derleme, veritabanı veya Node/PHP gerekmez.
Harita, içerik ve stiller dosyanın içindedir. Sayfalar `#` ile yönlendirilir (örn. `/#dekar`), bu yüzden sunucuda özel yönlendirme kuralı gerekmez.

## Kurulum
1. `index.html` dosyasını sunucunuzdaki web kök dizinine kopyalayın (örn. `/var/www/farm/`).
2. Nginx kullanıyorsanız `nginx.conf.example` dosyasını kendi alan adınıza göre düzenleyip `sites-available` altına koyun, `nginx -t && systemctl reload nginx`.
   Apache veya başka bir sunucuda dosyayı kök dizinden sunmanız yeterlidir.
3. HTTPS için: `certbot --nginx -d ornek.com -d www.ornek.com`

## Hızlı deneme (yerelde)
    python3 -m http.server 8080   # sonra http://localhost:8080

## Bilmeniz gerekenler
- Yazı tipleri (Fraunces, Manrope) Google Fonts'tan yüklenir. Sunucu dışı istek istemiyorsanız fontları indirip `<link>` yerine `@font-face` ile yerel yükleyebilirsiniz; yüklenmezse sistem yazı tipleri devreye girer.
- İletişim formu henüz bir e-postaya bağlı değil. `index.html` içinde `const CONTACT={email:'',phone:'',address:'İstanbul Teknokent'}` satırına e-posta ve telefon yazınca form, kullanıcının e-posta uygulamasını açacak şekilde çalışır (mailto). Sunucu tarafında gönderim isterseniz bir form arka ucu gerekir.
- İl sınırları OpenStreetMap katkıcılarından (ODbL) alınmıştır; sayfadaki not bu kaynağı belirtir, kaldırmayın.
- Sürüm numarası alt bilgide "Sürüm 1.0.1" olarak yazılıdır; `index.html` içinde aratıp değiştirebilirsiniz.
