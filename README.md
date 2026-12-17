# Hasan Şeker • Kişisel Portföy

[hasanseker.com.tr](https://hasanseker.com.tr/) adresindeki kişisel portföyüm. Sürü Yemlik Paneli ve Sınav Defteri projelerime, GitHub ve LinkedIn profillerime buradan ulaşabilirsiniz.

## Yerel önizleme

Site HTML, CSS ve JavaScript ile hazırlandı. Derleme gerektirmez. Python 3 ile depo klasöründen şu komutu çalıştırın.

```sh
python -m http.server 8080 --bind 127.0.0.1 --directory public
```

Tarayıcıda [localhost:8080](http://localhost:8080/) adresini açın. Sağ üstteki düğmeyle açık ve koyu tema arasında geçiş yapabilirsiniz. Tarayıcı tercihinizi sonraki ziyaretler için saklar.

## Yayınlama

Statik site kökü `public/` dizinidir. Alan adı değişirse `index.html`, `robots.txt` ve `sitemap.xml` içindeki adresleri birlikte güncelleyin. Yayın sırasında sunucuda bulunan Google doğrulama dosyasını koruyun.

Bricolage Grotesque yazı tipi dosyaları [SIL Open Font License 1.1](public/OFL.txt) ile dağıtılır.
