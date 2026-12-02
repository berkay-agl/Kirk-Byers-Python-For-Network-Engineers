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
> * **`sys.path` ve `$PYTHONPATH`** → Python interpreter'in `import` edilen library'leri hangi path'lerde arayacağını belirleyen path listesi ve environment değişkeni.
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

1. **Library'yi Arama ve Bulma:** Python öncelikle `re` library'sinin built-in olarak doğrudan kendi içine gömülü olup olmadığına bakar; değilse **`sys.path`** adı verilen path listesini kullanarak ilgili path'leri tarar ve library dosyasını bulur.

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

## 4. `sys.path` (Python'ın Library Arama Yolları)

Python interpreter'ı kodumuzda bir `import` komutu ile karşılaştığında ilgili library'yi sistem üzerinde bulmak için belirli bir arama sırası izler.
Bu süreç basitleştirilmiş haliyle iki aşamadan oluşur: Python ilk olarak aranan library'nin doğrudan kendi içine gömülü yani **built-in** modüller arasında olup olmadığına bakar; eğer built-in değilse **`sys.path`** listesini kullanarak bu listedeki path'leri baştan sona sırayla tarar.

### 4.1 Built-in Library Kontrolü (`sys` ve `time`)

`sys` ve `time` gibi modüller doğrudan Python interpreter'ının kendi içerisine derlenmiş olan **built-in module** örnekleridir:

```python
In [1]: import sys

In [2]: sys
Out[2]: <module 'sys' (built-in)>

In [3]: import time

In [4]: time
Out[4]: <module 'time' (built-in)>
```

* **Built-in Önceliği:** Bu modüller zaten doğrudan interpreter'ın içinde bulunduğu için Python `sys.path` üzerindeki path'leri aramaya gerek duymadan onları doğrudan belleğe yükler.

### 4.2 `sys.path` Listesi ve Standart Python REPL Kuralı

`sys.path`, Python'ın built-in olmayan library'leri ararken sırayla kontrol ettiği **path**'leri tutan standart bir Python `list` yapısıdır:

```python
In [5]: from rich import print

In [6]: import sys

In [7]: print(sys.path)
[
    '/home/berkay/Desktop/Python-All/Python-For-Network-Engineers/Week-9',
    '/usr/lib/python313.zip',
    '/usr/lib/python3.13',
    '/usr/lib/python3.13/lib-dynload',
    '',
    '/home/berkay/Desktop/Python-All/Python-For-Network-Engineers/Week-9/py313_venv/lib/python3.13/site-packages'
]
```

* **Standart Python REPL vs IPython Farkı:** `sys.path` listesinin gerçek ve ham değerini görmek için mutlaka standart Python REPL (`>>>`) kullanılmalıdır. `IPython`, çalışma sırasında `sys.path` üzerinde kendi iç müdahalelerini yaparak listeyi değiştirdiği için gerçek değeri görmek adına uygun değildir.

* **Boş String (`''`) ve Current Working Directory:** Standart Python REPL'de `sys.path` listesinin ilk elemanı boş string (`''`) olarak görünür; bu ifade **current working directory** (o an içinde bulunulan çalışma path'i) anlamına gelir ve Python'ın bir library'yi ararken ilk baktığı yer her zaman burasıdır.

```
>>> from rich import print
>>> import sys
>>> print(sys.path)
['', '/usr/lib/python313.zip', '/usr/lib/python3.13', '/usr/lib/python3.13/lib-dynload', '/home/berkay/Desktop/Python-All/Python-For-Network-Engineers/Week-9/py313_venv/lib/python3.13/site-packages']
>>> 
```

### 4.3 Farklı Library Türlerinin `sys.path` Üzerinden Çözümlenmesi

Python bir library'yi `sys.path` listesindeki path'lerde sırayla arar ve bulduğu ilk konumdan yükler:

#### 1. Standart Library Modülü (`re`)

`re` import edildiğinde Python listeyi sırayla tarar ve standart library path'i (`/usr/lib/python3.13`) altında `re/__init__.py` dosyasını bularak yükler:

```python
In [8]: import re

In [9]: re.__file__
Out[9]: '/usr/lib/python3.13/re/__init__.py'
```

#### 2. C Tabanlı Dinamik Library (`math` ve `lib-dynload`)

Kirk'ün kendi ortamında (Python 3.11) `import math` yapıldığında `math.__file__` çıktısı `/usr/local/lib/python3.11/lib-dynload/math.cpython-311-x86_64-linux-gnu.so` yolunu gösterir.

* **`lib-dynload` ve `.so` (Shared Object) Dosyaları:** `lib-dynload` path'i, C dilinde compile edilmiş ve Python tarafından dinamik olarak yüklenen shared object (`.so`) dosyalarını barındırır. *(Not: **math** tamamen C tabanlı bir modüldür. Benim kullandığım Python 3.13 derlemesinde bu modül harici bir .so dosyası yerine doğrudan Python binary'sinin içine built-in olarak gömüldüğü için sys.path aramasına girmez ve .**file** attribute bulunmaz.)*

#### 3. Virtual Environment Üzerine PIP ile Kurulan Library (`rich`)

`pip install` ile virtual environment içerisine kurulan üçüncü parti library'ler, `sys.path` listesinin sonundaki ilgili virtual environment'ın `site-packages` path'inden yüklenir:

```python
In [14]: import rich

In [15]: rich.__file__
Out[15]: '/home/berkay/Desktop/Python-All/Python-For-Network-Engineers/Week-9/py313_venv/lib/python3.13/site-packages/rich/__init__.py'
```

* **`site-packages` Path'i:** Virtual environment aktifken `pip install` ile kurduğumuz tüm harici paketler (`rich`, `netmiko` vb.) `<venv_path>/lib/pythonX.Y/site-packages` altına kurulur ve Python tarafından bu path'ten okunur.

### 4.4 İsim Çakışması Tehlikesi: Mevcut Library'leri Ezmek 

`sys.path` listesinin en başında **current working directory** yer aldığı için, çalışma path'imizde Python'ın standart veya harici library'leriyle aynı isimde bir `.py` dosyası (`math.py`, `re.py`, `netmiko.py` vb.) oluşturmak son derece tehlikelidir.

Kirk'ün gösterdiği senaryoda çalışma path'inde `math.py` adlı bir dosya oluşturulduğunda:

```text
$ ls math.py
math.py

$ python
Python 3.11.0 (main, Nov 17 ...
>>> import math
Hello
>>> math.__file__
'/home/ktbyers/EP/math.py'
```

* **Standart Library'nin Bozulması:** Python `sys.path` aramasına current working directory ile başladığı için, gerçek `math` library'sine ulaşamadan bizim oluşturduğumuz `math.py` dosyasını yükler ve standart `math` library'sini tamamen ezer.

* **Dosya İsimlendirme Kuralı:** Kendi yazdığımız Python dosyalarına veya özel library'lerimize asla standart Python modülleriyle veya kurulu üçüncü parti paketlerle (`re.py`, `math.py`, `sys.py`, `netmiko.py` vb.) aynı ismi vermemeliyiz; aksi halde programda kaynağı zor anlaşılan garip hatalar ortaya çıkar.

### 4.5 `sys.path` Temel Çıkarımları

* **`sys.path` İşlevi:** Python'ın `import` edilen library'leri bulmak için sırayla taradığı path yolları listesidir.

* **Kendi Library'lerimizi Konumlandırma:** Kendi yazdığımız veya ekip içinde paylaştığımız özel library'leri Python'ın bulabilmesi için onları **current working directory** altına veya **`site-packages`** path'ine yerleştirebilir; ya da `sys.path` listesini / `$PYTHONPATH` environment değişkenini düzenleyerek Python'ın arama yapacağı yeni path'ler ekleyebiliriz.

> * **`sys.path`** → Python interpreter'ının built-in olmayan modül ve paketleri ararken baştan sona sırayla kontrol ettiği path yollarını içeren liste.
> * **current working directory (`''`)** → `sys.path` listesinin en başında yer alan ve Python'ın bir modülü ararken ilk olarak baktığı aktif çalışma path'i.
> * **`site-packages`** → Virtual environment (veya sistem Python'ı) içerisinde `pip install` ile kurulan üçüncü parti library'lerin depolandığı standart path.

---

## 5. `$PYTHONPATH` (Environment Değişkeni ile Arama Yolu Yönetimi)

**`$PYTHONPATH`**, Python'ın `sys.path` listesini doğrudan değiştirmemize ve Python interpreter'ının library ararken kontrol edeceği yeni **path**'leri environment düzeyinde tanımlamamıza olanak tanıyan bir **environment variable**'dır.

### 5.1 Linux ve macOS Üzerinde `$PYTHONPATH` Tanımlama

Linux veya macOS sistemlerde `export` komutu (tamamı büyük harfle `PYTHONPATH`) kullanılarak `sys.path` listesine yeni bir path eklenebilir; birden fazla path eklenecekse aralarına iki nokta üst üste (`:`) konularak tanımlama yapılabilir. Bu tanımın her oturumda kalıcı olması için ilgili `export` satırı shell config dosyasına (`.bashrc`, `.zshrc` vb.) eklenebilir.

Kendi ortamımızda `PYTHONPATH` tanımlama ve doğrulama adımları:

```text
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ export PYTHONPATH=/home/berkay/Desktop/Python-All/Python-For-Network-Engineers/Week-9/py313_venv/bin
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ env | grep PYTHONPATH
PYTHONPATH=/home/berkay/Desktop/Python-All/Python-For-Network-Engineers/Week-9/py313_venv/bin
```

`PYTHONPATH` tanımlandıktan sonra standart Python REPL (`python`) içerisinden `sys.path` kontrolü:

```text
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ python
Python 3.13.5 (main, Aug 10 2026, 12:06:59) [GCC 14.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from rich import print
>>> import sys
>>> print(sys.path)
[
    '',
    '/home/berkay/Desktop/Python-All/Python-For-Network-Engineers/Week-9/py313_venv/bin',
    '/usr/lib/python313.zip',
    '/usr/lib/python3.13',
    '/usr/lib/python3.13/lib-dynload',
    '/home/berkay/Desktop/Python-All/Python-For-Network-Engineers/Week-9/py313_venv/lib/python3.13/site-packages'
]
```

* **Arama Sırasındaki Yeri:** `$PYTHONPATH` ile eklenen path, `sys.path` listesinde **current working directory (`''`)** elemanının hemen ardından (ikinci sıraya) yerleşir.

### 5.2 Farklı Bir Path'deki Özel Library'yi Import Etme

`$PYTHONPATH` ile tanımlanan path içerisine yerleştirilen herhangi bir Python dosyası, o path'in içinde olmasak dahi (örneğin `Week-9` path'indeyken `py313_venv/bin` altındaki dosyayı) doğrudan `import` edilebilir:

```text
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ touch ./py313_venv/bin/lib.py
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ ls ./py313_venv/bin
activate  activate.csh  activate.fish  Activate.ps1  ipython  ipython3  **lib.py**  markdown-it  pip  pip3  pip3.13  __pycache__  pygmentize  python  python3  python3.13
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ python
Python 3.13.5 (main, Aug 10 2026, 12:06:59) [GCC 14.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import lib
>>> lib.__file__
'/home/berkay/Desktop/Python-All/Python-For-Network-Engineers/Week-9/py313_venv/bin/lib.py'
```

* **Çalışma Path'i Bağımsızlığı:** `lib.py` dosyası current working directory içerisinde olmamasına rağmen Python `sys.path` üzerindeki ikinci sıraya eklenen `$PYTHONPATH` yolunu tarayarak modülü bulur ve yükler. (Kirk kendi ortamında `~/learning_python/bin/my_lib.py` dosyasını oluşturup `import my_lib` ile aynı davranışı gösterir.)

### 5.3 Windows Ortamında `sys.path` ve `PYTHONPATH`

Windows sistemlerde de `sys.path` aynı mantıkla çalışır (`py` komutu ile standart Python REPL başlatılarak kontrol edilebilir):

```text
(py311_venv) C:\Users\Administrator\VENV\py311_venv\Scripts>py
Python 3.11.0 (main, Oct 24 2022, 18:26:48) [MSC v.1933 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> from rich import print
>>> import sys
>>> print(sys.path)
[
    '',
    'C:\\Users\\Administrator\\AppData\\Local\\Programs\\Python\\Python311\\python311.zip',
    'C:\\Users\\Administrator\\AppData\\Local\\Programs\\Python\\Python311\\DLLs',
    'C:\\Users\\Administrator\\AppData\\Local\\Programs\\Python\\Python311\\Lib',
    'C:\\Users\\Administrator\\AppData\\Local\\Programs\\Python\\Python311',
    'C:\\Users\\Administrator\\VENV\\py311_venv',
    'C:\\Users\\Administrator\\VENV\\py311_venv\\Lib\\site-packages'
]
```

Windows Command Prompt (`cmd`) üzerinden `set` komutu kullanılarak `PYTHONPATH` environment variable'ı tanımlanabilir (alternatif olarak Windows GUI environment değişkenleri arayüzü veya IDE ayarları da kullanılabilir):

```text
set PYTHONPATH=C:\Users\Administrator\bin
```

Tanımlama sonrası `print(sys.path)` çıktısında `C:\\Users\\Administrator\\bin` path'inin `''` elemanının hemen altına eklendiği görülür:

```text
>>> print(sys.path)
[
    '',
    'C:\\Users\\Administrator\\bin',
    'C:\\Users\\Administrator\\AppData\\Local\\Programs\\Python\\Python311\\python311.zip',
    'C:\\Users\\Administrator\\AppData\\Local\\Programs\\Python\\Python311\\DLLs',
    'C:\\Users\\Administrator\\AppData\\Local\\Programs\\Python\\Python311\\Lib',
    'C:\\Users\\Administrator\\AppData\\Local\\Programs\\Python\\Python311',
    'C:\\Users\\Administrator\\VENV\\py311_venv',
    'C:\\Users\\Administrator\\VENV\\py311_venv\\Lib\\site-packages'
]
```

### 5.4 IDE Üzerinden `PYTHONPATH` Yapılandırması (VSCode / PyCharm)

Windows veya macOS üzerinde geliştirme yaparken genellikle **VSCode** veya **PyCharm** gibi bir IDE kullanılır ve bu IDE'lerin config ayarları üzerinden de `PYTHONPATH` environment variable'ı tanımlanabilir.

VSCode `settings.json` içerisinde hem macOS (`osx`) hem de Windows entegre terminalleri için çalışma alanının altındaki `src` path'ini `PYTHONPATH` olarak ayarlama örneği:

```json
"terminal.integrated.env.osx": {
    "PYTHONPATH": "${workspaceFolder}/src"
},
"terminal.integrated.env.windows": {
    "PYTHONPATH": "${workspaceFolder}/src"
}
```

* **Ortak Ekip Library'leri İçin Kullanım:** Kendi yazdığımız veya ekibimizle paylaştığımız özel library'leri (**functions**, **classes**, **constants**) ortak bir path'de tuttuğumuzda, `$PYTHONPATH` environment variable'ına bu path'i ekleyerek tüm uygulamalarımızın bu library'lere doğrudan erişmesini sağlarız.

> * **`$PYTHONPATH`** → Python interpreter'ının `sys.path` listesine runtime zamanında yeni path yolları eklemesini sağlayan işletim sistemi **environment variable**'ı.
> * **`export` / `set`** → Linux/macOS shell'inde (`export PYTHONPATH=...`) ve Windows Command Prompt'ta (`set PYTHONPATH=...`) environment variable tanımlamak için kullanılan komutlar.

---

## 6. Virtual Environments 

Python ile çalışırken belirli bir Python sürümü ve bu sürüme kurulu library setinden oluşan bir **environment** içerisinde hareket ederiz. 
Birden fazla proje veya uygulamayı tek bir global Python kurulumu üzerinde yürütmek yerine her uygulama, library veya test süreci için izole **virtual environment**'lar oluşturmak temel best practice'tir.

### 6.1 Neden Virtual Environment Kullanmalıyız?

Sistem üzerinde varsayılan olarak gelen Python kurulumunu yani **system Python**'ı doğrudan projelerimiz için kullanmamamızın dört temel teknik nedeni vardır:

* **Eski ve Desteği Bitmiş Sürümler:** Örneğin Kirk'ün bağlandığı AWS Linux 2 sunucusunda varsayılan `python` komutu `/usr/bin/python` altında çok eski olan **Python 2.7.18** sürümünü, `python3` komutu ise `/usr/bin/python3` altında desteği sona ermiş **Python 3.7.16** sürümünü işaret etmektedir.

* **İşletim Sistemini Bozma Riski:** Sistem Python'ı doğrudan işletim sisteminin kendi arka plan script'leri ve araçları tarafından kullanılır; bu environment'a harici library kurmak veya mevcut paketleri yükseltmek işletim sisteminin kararlılığını bozabilir.

* **İşletim Sistemi Güncellemelerinden Etkilenme Riski:** İşletim sistemine gelen bir güncelleme sistem Python'ı üzerindeki paketleri değiştirebilir ve bu durum bizim yazdığımız uygulamaların beklenmedik şekilde bozulmasına yol açabilir.

* **Uygulamalar Arası Dependency İzolasyonu:** Sistem üzerindeki tüm uygulamalarımızın aynı tek Python environment'ını paylaşmasını istemeyiz; farklı projelerin farklı Python veya library sürümlerine ihtiyaç duyması durumunda her proje kendi izole virtual environment'ına sahip olmalıdır.

Kendi sistemimizde varsayılan sistem `python3` kontrolü:

```text
berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ which python3
/usr/bin/python3
berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ python3 --version
Python 3.13.5
```

### 6.2 Virtual Environment Oluşturma (`-m venv`)

Virtual environment oluşturmak için öncelikle hangi Python sürümünü kullanmak istiyorsak o Python binary'sini seçer ve Python'ın standart library'sinde yer alan **`venv`** modülünü `-m venv` parametresiyle çalıştırırız.

* **Linux / macOS Syntax'ı:** `python3.11 -m venv test_venv` (veya sistemdeki hedef Python sürümüyle `python3 -m venv py313_venv`)
* **Windows Syntax'ı::** `py -m venv test_venv`

Bu komut çalıştırıldığında içinde bulunduğumuz path altında belirtilen isimde izole bir virtual environment klasörü oluşturulur.

### 6.3 Virtual Environment Aktivasyonu (`activate`) ve Çıkış (`deactivate`)

Oluşturulan bir virtual environment'ı kullanmaya başlamak için o environment'ın `activate` script'inin çalıştırılması gerekir:

#### 1. Linux ve macOS Üzerinde Aktivasyon (`source`)

`source {path-to-venv}/bin/activate` komutu çalıştırılarak virtual environment aktif hale getirilir:

```text
berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ python3 -m venv py313_venv
berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ source py313_venv/bin/activate
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ which python3
/home/berkay/Desktop/Python-All/Python-For-Network-Engineers/Week-9/py313_venv/bin/python3
```

* **Prompt Değişimi ve Symlink Yönlendirmesi:** Aktivasyon sonrasında shell prompt'unun başında `(py313_venv)` etiketi görünür; `which python` veya `which python3` çalıştırıldığında sistem Python'ı (`/usr/bin/python3`) yerine doğrudan oluşturduğumuz virtual environment içerisindeki `bin/python3` linkinin kullanıldığı doğrulanır. (Kirk kendi ortamında `source ~/VENV/test_venv/bin/activate` sonrası `which python` çıktısının `~/VENV/test_venv/bin/python` olduğunu gösterir.)

#### 2. Windows Üzerinde Aktivasyon

Windows Command Prompt (`cmd`) veya PowerShell üzerinde ilgili virtual environment path'i altındaki `Scripts\activate` komutu çalıştırılarak aktivasyon sağlanır:

```text
C:\Users\Administrator\CODE\pynet-ons-dec22>.\.venv\Scripts\activate
(.venv) C:\Users\Administrator\CODE\pynet-ons-dec22>
```

#### 3. IDE Üzerinden Aktivasyon (VSCode)

**VSCode** gibi bir IDE kullanırken Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) üzerinden **`Python: Select Interpreter`** seçeneği seçilir ve önceden oluşturulmuş virtual environment altındaki Python yolu (`./.venv/bin/python`) işaretlenir. Bu seçim yapıldıktan sonra VSCode içerisinden açılan her yeni entegre terminal otomatik olarak `source .../bin/activate` komutunu çalıştırıp ilgili virtual environment'ı aktif eder.

#### 4. Virtual Environment'tan Çıkış (`deactivate`)

Hem Linux/macOS hem de Windows sistemlerde aktif virtual environment'tan çıkmak için terminalde **`deactivate`** komutunu çalıştırmak yeterlidir:

```text
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ deactivate
```

* **Sistem Python'ına Dönüş:** `deactivate` çalıştırıldığında prompt başındaki virtual environment etiketi kaybolur ve shell yeniden varsayılan sistem Python'ına yönlenir.

### 6.4 Yeni Oluşturulan Virtual Environment'ın İçeriği (`pip list`)

Yeni oluşturulan bir virtual environment başlangıçta tamamen **boş** bir Python environment'ıdır; içerisinde üçüncü parti hiçbir library yüklü değildir.

Kendi ortamımızda yeni oluşturduğumuz `py313_venv` içerisindeki `pip list` çıktısı:

```text
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ pip list
Package Version
------- -------
pip     25.1.1
```

* **Minimal Başlangıç Paketleri:** Python 3.13 ile oluşturulan temiz bir virtual environment'ta yalnızca **`pip`** paketi yer alır *(Kirk'ün Python 3.11 ortamında ise yalnızca `pip 22.3` ve low-level paketleme aracı olan `setuptools 65.5.0` yüklü olarak gelir)*. Kurmak istediğimiz tüm harici library'leri (`rich`, `netmiko` vb.) bu temiz environment içerisine sonradan kurarız.

### 6.5 Farklı Python Sürümlerini Sisteme Kurma Yöntemleri

Virtual environment oluştururken hedeflediğimiz Python sürümünün (`python3.10`, `python3.11`, `python3.13` vb.) öncelikle sistemde kurulu olması gerekir. İşletim sistemine göre farklı Python sürümlerini kurmak için şu yöntemler kullanılır:

* **macOS ve Windows:** Doğrudan resmi [python.org](https://www.python.org) web sitesinden istenen Python sürümlerinin kurulum dosyaları indirilerek kurulabilir; Windows tarafında ek olarak **Microsoft Store (Windows Store)** üzerinden de farklı Python sürümleri tek tıkla yüklenebilir.

* **Linux Paket Yöneticileri (`apt` / `yum`):** Ubuntu/Debian tabanlı sistemlerde `apt`, RHEL/CentOS/Amazon Linux tabanlı sistemlerde `yum` (veya `dnf`) paket yöneticileri kullanılarak sistem düzeyinde birden fazla Python sürümü kurulabilir; server altyapılarında bu sürümlerin önceden kurulduğu hazır bir **gold virtual machine image** oluşturmak da yaygın bir yöntemdir.

* **Linux Source Code Üzerinden Compile Etme:** Python'ın kaynak kodu indirilip sistemde manuel olarak compile edilerek kurulabilir; ancak dependencies ve compile adımları nedeniyle Linux üzerinde zahmetli bir süreçtir.

* **`pyenv` Aracı:** Farklı Python sürümlerini sisteme kolayca kurmak ve aralarında zahmetsizce geçiş yapmak için kullanılan popüler bir Python sürüm yönetim aracıdır.

Kendi sistemimizde ve Kirk'ün server'ında kurulu Python sürümlerinin tab tamamlama (`python3` + `Tab`) ile listelenmesi:

```text
# Kendi sistemimiz:
berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-9$ python3
python3            python3.13         python3.13-config  python3-config     python3-qr

# Kirk'ün Linux sunucusu:
ktbyers@pydev2 ~/VENV
$ python3
python3             python3.7           python3.9
python3.10          python3.7-config    python3.9-config
python3.10-config   python3.7m          python3-config
python3.11          python3.7m-config
python3.11-config   python3.7m-x86_64-config
```

### 6.6 `virtual environments` Temel Çıkarımları

* **Çoklu Environment Stratejisi:** Tek bir sistem üzerinde farklı uygulamalar, farklı library sürümleri veya kod testleri için çok sayıda ayrı virtual environment oluşturup ihtiyaç duydukça aralarında geçiş yapmak standart çalışma biçimidir.

> * **system Python** → İşletim sisteminin kendi araçları ve arka plan script'leri için kullandığı, üçüncü parti paket kurulumlarıyla müdahale edilmemesi gereken varsayılan Python kurulumu.
> * **`python3 -m venv <isim>`** → Hedeflenen Python sürümünün yerleşik `venv` modülünü çalıştırarak izole bir virtual environment oluşturan komut.
> * **`activate` / `deactivate**` → Oluşturulan virtual environment'ı aktif hale getiren (`source .../bin/activate` veya `...\Scripts\activate`) ve çıkış yaparak sistem Python'ına döndüren (`deactivate`) komutlar.
> * **`pyenv`** → Aynı sistem üzerinde birden fazla Python sürümünü kolayca kurmaya ve yönetmeye yarayan sürüm yönetim aracı.
