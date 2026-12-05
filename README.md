# SHA-256 ile Dosya Bütünlüğü Kontrolü



Kaynak: https://sha256sum.com/



## Amaç

Bir dosyanın içeriği değiştiğinde SHA-256 hash değerinin de değiştiğini gözlemlemek.



## Örnek 1: Hash oluşturma

Bir metin belgesi oluşturdum ve git bash te alttaki komutu çalıştırdım ve bu metin belgesinin hash değerini gösterdi.

Not:Hash dosyanın parmak izi gibidir ve dosyada bir değişiklik olup olmadadığını alnamamızı sağlar.



```bash

sha256sum deneme1.txt

```



![Örnek 1](ÖRNEK.1.png)



## Örnek 2: İndirilen dosyayı doğrulama

Bu örnekte komutları çalıştırdığım git kurulum dosyasının hash değerlerini doğrulamak istedim github sitesindeki hash değeri ile benim bulduğum hash

değeri birbirlerini doğruluyor.



İndirilen dosya: (https://git-scm.com/install/windows)
Karşılaştırdığım veri (https://github.com/git-for-windows/git/releases/tag/v2.56.1.windows.2)



```bash

sha256sum Git-2.56.1.2-64-bit.exe

```



![Örnek 2](ÖRNEK.2.png)



## Örnek 3: Birden çok dosyayı kontrol etme

Klasöre deneme1 ve deneme2 olacak şekilde iki metin belgesi ekledim ve ilk olarak hash değerlerini kontrol ettim ve sonrasınsında checksums.sha komutu ile dosyaların hash değerlerini kaydettim.Ve sonrasında (ÖRNEK.3.2) göründüğü gibi metin belgesini değiştirdim ve yeniden hash değerlerini kontrol ettim.Değiştirdiğim dosyanın Hash değerlerinin değiştiğini fark ettim ama her zaman dosyalar bu kadar az hash değeri olmuyor belkide binlerce dosyanın hash değerine bakmalıyız ve bunu kontrol edemeyiz işte burda sha256sum -c checksums.sha (ÖRNEK.3.3) komutunu kullanarak hangi dosyaların hash değerinin (dosyanın değiştiğini) kolay bir şekilde öğrenebiliriz.İki dosyayla yaptığım kontrolde deneme1.txt dosyasını değiştirdiğim için bu dosya FAILED, değiştirmediğim deneme2.txt ise OK sonucunu verdi.



```bash
sha256sum deneme1.txt deneme2.txt


sha256sum deneme1.txt deneme2.txt > checksums.sha

# deneme1.txt dosyasını değiştirip kaydettikten sonra alttaki komutu tekrardan çalıştırdım
sha256sum -c checksums.sha

```



![Örnek 3 - ilk hash değerleri](ÖRNEK.3.1.png)

![Örnek 3 - dosyayı değiştirme](ÖRNEK.3.2.png)

![Örnek 3 - kontrol sonucu](ÖRNEK.3.3.png)



## Sonuç

Bu çalışmada hash değerinin aynı bir parmak izi gibi özel olduğunu ufak değişikliklerde bile değerinin değiştiğini gösterdim. İndirdiğim Git kurulum dosyasının hash değeri, yayın sayfasındaki değerle eşleşti.Büyük projelerde hangi dosyalarda değişiklik yapıldığını öğrenmek için hash değerini kolay bir şekilde nasıl karşılaştırabileceğimizi gösterdim.Böylece hash değerinin içerik değişikliğini tespit edebildiğini gördüm.Ancak hash değeri içeriği kimin değiştirdiğini göstermez.

