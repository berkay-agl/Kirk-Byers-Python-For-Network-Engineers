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

## 3. Library'lerin Kod İçerisinde Kullanımı (`import`)

Environment'ımıza kurulu olan veya Python içinde built-in bulunan bir library'yi kodumuzda kullanmak için genellikle iki temel `import` yapısından birini kullanırız (`import foo` veya `from foo import bar`):

```python
import re
```

### 3.1 `import` Çalıştırıldığında Arka Planda Neler Olur?

`import re` ifadesi çalıştırıldığında Python interpreter'ı adım adım şu süreci izler:

1. **Library'yi Arama ve Bulma:** Python öncelikle `re` library'sinin built-in olarak doğrudan kendi içine gömülü olup olmadığına bakar; değilse **`sys.path`** adı verilen path listesini kullanarak ilgili dizinleri tarar ve library dosyasını bulur.

2. **Dosya Konumunu Doğrulama (`__file__`):** Bulunan library'nin disk üzerindeki tam yolu `.__file__` attribute'ü üzerinden görüntülenebilir. Örneğin Kirk kendi ortamında Python 3.11 altında `/usr/local/lib/python3.11/re/__init__.py` yolunda yer alırken, kendi sistemimizde Python 3.13 altında `/usr/lib/python3.13/re/__init__.py` konumunda yer alır.

3. **Dosya İçeriğini Satır Satır Yükleme:** Python, tespit ettiği `__init__.py` dosyasını en üst satırdan en alt satıra doğru okuyarak içeriğini yüklemeye ve çalıştırmaya başlar. *(Not: Eğer ilgili library daha önce zaten import edilmişse burada ek nüanslar devreye girer.)*

Kirk'in ortamındaki `pdbr` debugger çıktısı:

```text
(Pdbr) re.__file__
'/usr/local/lib/python3.11/re/__init__.py'
```

Kendi sistemimizdeki (`Python 3.13`) `IPython` incelemesi:

```python
In [1]: import re

In [2]: re.__file__
Out[2]: '/usr/lib/python3.13/re/__init__.py'
```

### 3.2 Recursive Import Çözümlemesi ve Circular Imports

Python `re/__init__.py` dosyasını yukarıdan aşağıya doğru çalıştırırken, bu dosyanın kendi içerisinde de başka `import` ifadeleriyle karşılaşır.

`re/__init__.py` içerisindeki import satırları:

```python
import enum
from . import _compiler, _parser
import functools
import _sre
```

Python `import enum` satırına geldiğinde `re/__init__.py` yüklemesini duraklatıp `enum.py` dosyasını bulur ve onu da satır satır yüklemeye başlar. `enum.py` içerisindeki alt import'lar da aynı şekilde çözümlenir:

```python
import sys
import builtins as bltns
from functools import partial
from types import MappingProxyType, DynamicClassAttribute
```

* **Dependencies Zincirinin Yüklenmesi:** Bir library kendi içinde başka modüllere (`enum`, `_compiler`, `_parser`, `functools`, `_sre` vb.), o modüller de kendi alt modüllerine (`sys`, `builtins`, `types`, `operator` vb.) bağımlı olduğu için Python tüm bu dependency'leri **recursive** yani özyinelemeli olarak yükler.

* **Circular Imports Yönetimi:** İki modülün birbirini karşılıklı olarak import etmesi durumunda - buna **circular imports** deniliyor - sonsuz döngüye girmemek için Python'ın dahili çözümleme mekanizmaları mevcuttur.

### 3.3 `import re` Sürecinin Temel Çıkarımları 

1. `import re` komutu Python'ın `re` library'sini bulmasını ve içeriğini en üstten en alta kadar satır satır yüklemesini tetikler.
2. Bu sürecin bir parçası olarak `re` library'sinin ihtiyaç duyduğu tüm alt library'ler ve onların da dependency'leri recursive olarak yüklenir.
3. Library'ler genel olarak kodumuzda tekrar tekrar kullanabileceğimiz bileşenler tanımlar: **classes**, **functions** ve **constants**.

> * `.__file__` → Import edilen bir modülün veya paketin disk üzerinde hangi `.py` (veya `__init__.py`) dosyasından yüklendiğini gösteren özel attribute.
> * **recursive import resolution** → Import edilen bir dosyanın içindeki tüm alt `import` ifadelerinin ve onların dependency'lerinin derinlemesine takip edilerek sırayla belleğe yüklenmesi süreci.
> * **circular imports** → İki veya daha fazla modülün birbirini doğrudan ya da dolaylı olarak karşılıklı import etmesi durumu.
 
---

### 3.4 Library Import Yöntemleri ve Namespace Yönetimi

Bir library'yi programımıza dahil ederken kullandığımız `import` syntax'ı, o library içerisindeki fonksiyonların, class'ların ve constant'ların programımızdaki **namespace**'e hangi isimlerle getirileceğini belirler.

#### 1. Doğrudan Library Adıyla Import (`import re`)

`import re` kullanıldığında, `re` library'si içerisindeki tüm bileşenler programımıza `re.` **prefix**'i yani ön ekle gelir:

```python
In [1]: import re

In [2]: re.search
Out[2]: <function re.search(pattern, string, flags=0)>

In [3]: re.findall
Out[3]: <function re.findall(pattern, string, flags=0)>

In [4]: re.MULTILINE
Out[4]: re.MULTILINE
```

* **Prefix Zorunluluğu:** `search`, `findall` fonksiyonlarına veya `MULTILINE` constant'ına erişmek için mutlaka başına `re.` koymamız gerekir (`re.search`, `re.findall`, `re.MULTILINE`).

#### 2. `from ... import ...` Syntax'ı ile Doğrudan İsim Aktarımı

Alternatif olarak `from <library> import <object>` syntax'ını kullanarak belirli bileşenleri doğrudan kendi isimleriyle programımıza dahil edebiliriz:

```python
In [5]: from re import search, findall, MULTILINE

In [6]: search
Out[6]: <function re.search(pattern, string, flags=0)>

In [7]: findall
Out[7]: <function re.findall(pattern, string, flags=0)>

In [8]: MULTILINE
Out[8]: re.MULTILINE
```

* **Prefix Olmadan Doğrudan Kullanım:** Bu yöntemde isimlerin başına `re.` eklenmez; `search`, `findall` ve `MULTILINE` doğrudan belirtildikleri isimlerle program içinde kullanılır.

* **Arka Plandaki İşleyiş Değişmez:** `from re import search, findall, MULTILINE` yazıldığında Python yine `re` library'sini bulur ve `re/__init__.py` dosyasını tüm alt import'larıyla birlikte **en üstten en alta kadar satır satır (ve recursive olarak) işler**. Yani bu syntax yalnızca programımıza getirilen isimlendirme biçimini değiştirir, arka plandaki dosya yükleme sürecini değiştirmez veya kısaltmaz.

#### 3. Aliasing (`as`) ile İsim Değiştirme

Mevcut programımızda isim çakışması varsa veya farklı bir prefix/isim kullanmak istiyorsak `as` anahtar kelimesiyle **alias** yani takma ad tanımlayabiliriz:

```python
In [9]: import re as ornek_re

In [10]: ornek_re.search
Out[10]: <function re.search(pattern, string, flags=0)>

In [11]: from re import search as ornek_re_search

In [12]: ornek_re_search
Out[12]: <function re.search(pattern, string, flags=0)>
```

* **Library veya Tekil Bileşen Yeniden Adlandırma:** Hem tüm library'nin prefix'i (`import re as ornek_re` → `ornek_re.search`) hem de tek bir fonksiyonun/bileşenin adı (`from re import search as ornek_re_search`) program içerisinde istediğimiz isme dönüştürülebilir.

#### 4. Wildcard Import (`from re import *`) — Kaçınılması Gereken Pratik

`from re import *` syntax'ı, `re` library'si içerisinde tanımlanmış olan tüm isimleri (`search`, `findall`, `MULTILINE`, `IGNORECASE` vb.) başında `re.` prefix'i olmadan doğrudan mevcut programın **namespace**'ine aktarır *(hangi isimlerin aktarılacağı konusunda `__all__` gibi ek nüanslar da bulunur)*.

```python
In [13]: from re import *
```

Kirk, bu yöntemin **neredeyse hiçbir zaman kullanılmaması** gerektiğini iki temel teknik nedene dayandırır:

* **İsim Ezilmesi:** Library içerisinden kontrolsüzce gelen onlarca ismin, mevcut programımızda kendi tanımladığımız değişken veya fonksiyon isimlerinin üzerine yazıp onları ezme riski vardır.
  
* **Kaynak Takibinin İmkansızlaşması:** Kod içerisinde `search` gibi bir fonksiyon kullanıldığında bunun nereden import edildiğini aramak neredeyse imkansız hale gelir; dosya içinde `search` kelimesi aratıldığında import satırında yalnızca `*` görüneceği için ilgili fonksiyonun, class'ın veya constant'ın hangi library'den geldiğini bulmak son derece zorlaşır.

> * **namespace** → Program içerisinde tanımlanan veya import edilen değişken, fonksiyon, class ve constant isimlerinin tutulduğu kapsam alanı.
> * **aliasing (`as`)** → İsim çakışmalarını önlemek veya okunabilirliği artırmak için import edilen library ya da bileşenlere program içinde geçici alias verme yöntemi.
> * **wildcard import (`from x import *`)** → Bir modüldeki tüm isimleri prefix olmadan doğrudan mevcut namespace'e döken, isim çakışmalarına ve kaynak belirsizliğine yol açtığı için kaçınılması gereken import biçimi.

---
