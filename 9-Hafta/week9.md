# Lesson 9 Hakkında

**Lesson 9**'da, Python'da **library**'lerin nasıl bulunduğu, **PIP** kullanılarak nasıl kurulduğu, kod içerisinde nasıl kullanıldığı,
Python'ın library'leri nerede arayacağını nasıl bildiği (`sys.path`, `$PYTHONPATH`) ve Python environment'larının **virtual environment**'lar ile nasıl yönetildiği ele alınmaktadır.

## 1. Giriş: Table of Contents

Ders kapsamında işlenecek temel başlıklar şunlardır:

1. **Libraries** (Library Kaynakları, Kurulumu ve Kullanım Temelleri)
2. **`sys.path`** (Python'ın Library Arama Yolları)
3. **`$PYTHONPATH`** (Environment Değişkeni ile Arama Yolu Yönetimi)
4. **Virtual Environments** (İzole Python Environment'ları)
5. **PIP** (Python Paket Yöneticisi ve Dependencies Yönetimi)

---

## 2. Libraries ve Environment Overview

Python'da library'ler ile çalışırken cevaplamamız gereken 5 temel soru ve karşılık gelen araç/yöntemler şunlardır:

1. **İşimize yarayacak library'leri nasıl buluruz?** → Google Search, **PyPI** (`pypi`)
2. **Library'leri nasıl kurarız?** → **PIP**
3. **Library'leri kodumuzda nasıl kullanırız?** → `import foo`, `from foo import bar`
4. **Python library'leri nerede arayacağını nasıl bilir?** → `sys.path`, `$PYTHONPATH`
5. **Python environment'larımızı nasıl yönetiriz?** → Virtual environments, `poetry`, `pipenv`, `pyenv`

### 2.1 Library Bulma ve Temin Etme Kaynakları

İhtiyacımız olan library'lere ulaşabileceğimiz üç temel kaynak bulunur:

* **Python Built-in Library'ler:** Python kurulumuyla birlikte standart olarak gelen library'lerdir. Tam listesine resmi dokümantasyondaki [https://docs.python.org/3/library/index.html](https://docs.python.org/3/library/index.html) adresinden ulaşılabilir. Örnekler: `re`, `getpass`.
* **PyPI (Python Package Index) Üzerinden Kurulan Library'ler:** Üçüncü parti paketlerin barındırıldığı merkezi depo olan **PyPI** üzerinden `pip install` komutu ile indirilen library'lerdir. `pip install` çalıştırıldığında PyPI ile iletişime geçilir, ilgili library indirilir, kurulur ve o library'nin ihtiyaç duyduğu tüm **dependencies**'ı da otomatik olarak kurulur. Örnekler: `rich`, `pdbr`.
* **Bizim veya Ekibimizin Geliştirdiği Library'ler:** Kendi yazdığımız ya da takım arkadaşlarımızın oluşturduğu özel library'lerdir. Bu tür library'ler genellikle **Git** (GitHub / GitLab) veya benzeri bir **VCS - Version Control System** üzerinde yönetilir ve saklanır.

> * **PyPI (Python Package Index)** → Üçüncü parti Python paketlerinin barındırıldığı ve `pip` aracının paketleri indirmek için başvurduğu merkezi paket deposu.
> * **`sys.path` ve `$PYTHONPATH**` → Python interpreter'in `import` edilen library'leri hangi dizinlerde arayacağını belirleyen path listesi ve environment değişkeni.
> * **VCS (Version Control System)** → Kendi geliştirdiğimiz veya ekip içinde paylaşılan library'lerin kod geçmişini ve sürümlerini yönetmek için kullanılan Git (GitHub, GitLab vb.) gibi sistemler.

---

### 2.2 PyPI (`pypi.org`) Üzerinden Library İnceleme ve Seçim Kriterleri

**PyPI (Python Package Index)** (`pypi.org`), Python topluluğu tarafından geliştirilen paketlerin paylaşıldığı resmi yazılım deposudur.
Arama çubuğu üzerinden (örneğin `netmiko` araması yapılarak) ilgili library'ye ait proje sayfasına ulaşıldığında, bir paket projede kullanılmadan önce kritik teknik ve hukuki detaylar incelenebilir:

* **Kurulum Komutu ve Genel Tanım:** Sayfanın en üstünde paketin güncel kurulum komutu (`pip install netmiko==4.8.0`) ve library'nin temel amacını açıklayan proje açıklaması (*"Multi-vendor library to simplify CLI connections to network devices"*) yer alır.

* **Sürüm Geçmişi (`Release history`) ve Aktivite Durumu:** Menüdeki **Release history** sekmesine tıklandığında library'nin yayınlanmış tüm sürümleri (örneğin en güncel `4.8.0` sürümü ile birlikte `4.7.0`, `4.6.0`, `4.5.0`, `4.4.0` gibi geçmiş sürümler) ve bu sürümlerin yayınlanma tarihleri (örneğin `4.8.0` için *Sep 21, 2026*) görüntülenir. Bu bölüm, library'nin aktif olarak geliştirilip geliştirilmediğini ve güncel tutulup tutulmadığını anlamak için incelenir.
  
* **İndirilebilir Dosyalar (`Release files`) ve Proje Bağlantıları:** **Release files** sekmesinden source dağıtım (`netmiko-4.8.0.tar.gz`) ve compiled (`netmiko-4.8.0-py3-none-any.whl`) paket dosyalarına erişilebilirken, *Project links* altından kaynak kodunun bulunduğu **Repository** (GitHub) bağlantısına gidilebilir. Ayrıca sayfadaki rozetler ve GitHub istatistikleri üzerinden topluluk katkısı ve proje sağlığı değerlendirilebilir.
  
* **Lisans Kontrolü ve Requirements (`License` / `Requires`):** Paketin hangi açık kaynak lisansı altında dağıtıldığı (`License: MIT`), geliştiricisi (*Author: Kirk Byers / Maintainer: ktbyers*) ve hangi Python sürümleriyle uyumlu olduğu (`Requires: Python <4.0, >=3.10`) yer alır. Kullanacağımız library'nin projemiz için uygun bir open-source lisansa sahip olup olmadığı ve Python sürüm gereksinimleri bu alandan doğrulanır.

> * **Release history** → Bir library'nin PyPI üzerindeki tüm sürüm numaralarını ve yayın tarihlerini gösteren, projenin güncelliğini ve bakım sıklığını doğrulamaya yarayan kayıt sekmesi.
> * **License & Requires** → PyPI proje sayfasında paketin açık kaynak lisans türünü (örneğin `MIT`), geliştiricisini ve desteklediği Python sürüm aralığını (`>=3.10, <4.0`) gösteren teknik bilgi alanı.

---
