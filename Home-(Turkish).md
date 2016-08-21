# PoGo-UWP Nedir?
PoGo-UWP [Niantic’in Pokemon™ Go](http://pokemongo.nianticlabs.com/) iOS/Android uygulamasına erişmenizi sağlayan bir UWP (Universal Windows Platform) aracı uygulamasıdır. Aracı uygulama olması demek size oyunun serverlarına erişebilmenizi ve Android/iOS’ta oynayan arkadaşlarınızla aynı dünyada oynamanızı sağlıyor demektir.

# Neden PoGo-UWP?

- Çünkü yeni şeyler öğrenmek her zaman cooldur
- Çünkü yapılabilir bir şey
- Çünkü Microsoft “yeterli tutkuyu göstermediğim” sebebiyle iş başvurumu reddetti ve bu onlara aksini kanıtlıyor

# Yapılacaklar
Nelerle uğraştığımızı görmek için [Kilometre taşı listemize](https://github.com/ST-Apps/PoGo-UWP/milestones) bakın.

# Bilinen sorunlar
Bilinen sorunlar için “[Issues” sekmesine](https://github.com/ST-Apps/PoGo-UWP/issues) bakınız.

# Nasıl yardım edebilirim
Eğer geri bildirim vermek veya bug bildirmek istiyorsanız lütfen [GitHub Issues](https://github.com/ST-Apps/PoGo-UWP/issues) sekmesini kullanın (ücretsiz GitHub hesabı açmanız gerekir). Dev’ler için işi daha kolay hale getirmek için lütfen kendiniz bir bug bildirmeden önce aynı sorunu sizden önce bildiren olmuş mu bir bakın ki fazlalık yaratmayın.

# Yükleme (basit)
[Video anlatım](https://www.youtube.com/watch?v=9SjUPlOYd_0&feature=youtu.be) (teşekkürler [tofylion](https://github.com/tofylion))

- [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/) hesabı açın
- Android/iOS uygulamasına giriş yapıp başlangıç Pokemon’unuzu seçin ([Bluestacks](http://www.bluestacks.com/) gibi bir emulatör kullanabilirsiniz)
- Resmi uygulamadan çıkış yapın
- Telefonunuzun bellek ayarını SD kartından Telefon Hafızası’na çevirin (teşekkürler [nr23730](https://github.com/nr23730))
- [Device Portal](https://msdn.microsoft.com/en-us/windows/uwp/debug-test-perf/device-portal-mobile)’ı (Cihaz Portalı) aktive edin
- APPS sayfasına gidin
- App Yükle altında PokemonGo-UWP_versiyon.appx seçin
- “Add Dependency”e iki kere basın ve Dependencies klasöründeki dosyaları ekleyin
- “Deploy” altındaki “Go”ya basın ve “Done” çıkana kadar bekleyin
- App’i cihazınızda başlatın
- Giriş yapın
- İyi eğlenceler!

# Yaptığımı destekleyin
Bu projenin amacı öğrenmek ve deney yapmak, ama eğer yaptığımı desteklemek istiyorsanız aşağıdakilerden birini yapabilirsiniz:

- Ücretsiz One Auth App’imi indirin
- [![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CZB2MWEN2JZAN)

# Yükleme (Dev)
[Dev Wiki](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev)’ye bakın.

# Sıkça Sorulan Sorular

**Windows Phone 8.1’de de çalışır mı?**
Hayır, ama kodları isteyen WP8.1’e portlayabilir

**Oyun 3 boyutlu modeller ve Augmented Reality destekliyor mu?**
Hayır. Ben tek başımayım, Niantic değilim.

**Android/iOS’ta kullandığım hesabımı kullanabilir miyim?**
Evet.

**Düşük bellekli cihazlarda da çalışır mı?**
Test etmedim ama çalışması lazım. 512MB-ram’li emulatörlerde çalışıyor, dolayısıyla gerçek cihazlarda da çalışacağından eminim.

**Device Portal error 0x80073cf6 veriyor**
Bellek seçeneklerinizi SD karttan telefon belleğine değiştirin. Daha fazla bilgi [burada](https://github.com/ST-Apps/PoGo-UWP/issues/11)

Eğer App zaten yüklüydüyse cihazınızı kapatıp açmanız gerekebilir ([f1516904](https://github.com/f1516904) bilgilendirdi)

# Yasal
Bu kod hiçbir şekilde Niantic, The Pokemon Company, Nintendo ve şirketleri ile alakalı değildir ve Niantic, The Pokemon Company, Nintendo ve şirketleri tarafından izin verilmemekte, bakımı yapılmamakta ve desteklenmemektedir. Bu bağımsız ve resmi olmayan bir API’dir ve sadece eğitim amaçlıdır. Kullandığınız taktirde sorumluluk sizin üzerinizdedir.

# Alıntılar
Bu uygulama [Pokemon-go-Rocket-API](https://github.com/DetectiveSquirrel/Pokemon-Go-Rocket-API) bazlıdır, [Pokemon-Go-App-Assets-and-Images](https://github.com/Superviral/Pokemon-GO-App-Assets-and-Images) varlıklarını kullanmaktadır.