# Network Mühendisleri İçin Python - Türkçe Notlar

[![Status](https://img.shields.io/badge/Status-Devam_Ediyor-green.svg)]()
[![Course](https://img.shields.io/badge/Course-Kirk_Byers_Learning_Python-blue.svg)]()
[![Language](https://img.shields.io/badge/Language-Python_3-yellow.svg)]()

Merhaba! Bu repository, network otomasyonu dünyasına adım atmak isteyen Türk network mühendisleri için Türkçe bir kaynak oluşturmak amacıyla hazırlanmıştır. 

Sanıyorum ki Türkiye'de bu spesifik kursu hafta hafta Türkçe notlandırıp açık kaynak olarak sunan ilk repo. 
Amacım, benimle aynı yoldan geçen veya network otomasyonunu öğrenmek isteyen meslektaşlarıma faydalı bir referans noktası sunmaktır.

## Kurs Hakkında

Bu repodaki notlar ve kodlar, **Twin Bridges Technology** kurucusu ve **Netmiko** kütüphanesinin yaratıcısı olan **Kirk Byers**'ın 10 haftalık e-posta tabanlı [Learning Python](https://pynet.twb-tech.com/) kursu takip edilerek **15 Eylül** itibarıyla oluşturulmaya başlanmıştır. 

*   **Hedef Kitle:** Temel programlama mantığına aşina, Python öğrenmek isteyen Network Mühendisleri.
*   **Ortam:** Herhangi bir network cihazına (switch/router) bağlanma zorunluluğu yoktur; dersler Python temelleri üzerine kuruludur.
*   **Orijinal Kayıt:** Kursun orijinaline ve güncel İngilizce materyallerine [buradan](https://pynet.twb-tech.com/free-python-course.html) kayıt olabilirsiniz.

### Çalışma Metodolojisi ve İçerik Üretim Süreci

Bu depodaki içerikler, İngilizce bilmeyen veya teknik detayları Türkçe olarak eksiksiz kavramak isteyen networkçüler için şu şekilde hazırlıyorum:

* **Video ve Transkript Analizi:** Kirk Byers'ın e-posta ile paylaştığı ders videoları (Vimeo linkleri) baştan sona izlenmekte, ardından altyazı ve transkript dökümleri çıkarılmaktadır.
  
* **Türkçeleştirme ve Formatlama:** Videolarda anlatılan tüm teorik mantık, Claude/Gemini(öğrenci olduğum için Pro sürümünde genelde onu tercih ediyorum) yapay zeka desteğiyle adım adım Türkçeye çevrilmekte, hiçbir kritik detay atlanmadan `weekX.md` formatında okunabilir ve yapılandırılmış ders notlarına dönüştürülmektedir.
  
* **Uygulamalı Kod ve Egzersizler:** Videolardaki kod örnekleri ve hafta sonu egzersizleri otomatik çeviriye bırakılmadan, **bizzat tarafımdan baştan sona test edilerek çalıştırılmakta** ve çözümleri doğrulanmış kod blokları halinde repoya eklenmektedir.

> Böylece ingilizce seviyeniz ne olursa olsun, kursun orijinal içeriğinden hiçbir şey kaçırmadan doğrudan Türkçe dökümanlar ve çalışan kod örnekleri üzerinden ilerleyebilirsiniz.

---

## Ders Programı ve İlerleme Durumu

Kurs 10 haftalık bir süreci kapsıyor. Tamamlanan haftaların üzerine tıklayarak ilgili dersin Türkçe notlarına ve kodlarına ulaşabileceksiniz:

- [X] [**Hafta 1: Neden Python?, REPL, ve Strings**](/1-Hafta/)
  - Python'un özellikleri, Interpreter Shell, Standart Input/Output, `dir` ve `help` komutları.
- [X] [**Hafta 2: Sayılar, Booleans, Dosyalar, Listeler ve Tuple'lar**](/2-Hafta/)
  - Mutable ve Immutable object mantığı.
- [x] [**Hafta 3: Koşullu İfadeler, Döngüler ve List Comprehensions**](/3-Hafta/)
  - `if/elif/else`, `for`, `while` döngüleri ve Generator ifadeleri.
- [x] [**Hafta 4: Kümeler (Sets), Dictionaries ve Exceptions**](/4-Hafta/)
  - Veri yapıları arasında geçişler, dict kullanımları ve `try/except` blokları.
- [x] [**Hafta 5: Regular Expressions - RegEx**](/5-Hafta/)
  - Special karakterler, Capture Groups, Anchors ve `re` library'si.
- [X] [**Hafta 6: Fonksiyonlar**](/6-Hafta/)
  - Fonksiyon tanımlama ve Lambda ifadeleri.
- [X] [**Hafta 7: Bölüm 1 Classes and Objects**](/7-Hafta/)
  - Object-Oriented Programming'e (OOP) giriş, `__init__` method'u, Attributes ve Methods.
- [X] [**Hafta 8:  Bölüm 2 Classes and Objects**](/8-Hafta/)
  - Data Class'lar, Inheritance ve Composition.
- [x] [**Hafta 9: Libraries, Virtual Environments ve pip**](/9-Hafta/)
  - `sys.path`, paket yönetimi (`pip`) ve izole Python environments yaratma.
- [ ] [**Hafta 10: Modules and Packages**](/Final-10-Hafta/)
  - `__name__` variable'ı, `main()` fonksiyonu ve kendi Python paketlerimizi oluşturma.

## Yasal Uyarı & Teşekkür

Bu repo tamamen **eğitim ve topluluk paylaşımı** amacıyla kişisel bir çabayla hazırlanmıştır. Kursun fikri mülkiyeti ve orijinal materyalleri **Kirk Byers / Twin Bridges Technology**'ye aittir. Network otomasyonu topluluğuna yaptığı bu devasa katkılardan dolayı Kirk'e teşekkürler...

- BERKAY AĞGÜL
