# Lesson 10 Hakkında

**Lesson 10**'da, Python'da yeniden kullanılabilir bileşenler ile doğrudan çalıştırılabilir program kodunu birbirinden ayırmamızı sağlayan **`if __name__ == "__main__":`** tekniği, **`main()`** fonksiyonu yapısı, **modules** ve **packages** kavramları ele alınmaktadır.

## 1. Giriş: Table of Contents

Ders kapsamında işlenecek temel başlıklar şunlardır:

1. **`if __name__ == "__main__":`** (Dunder-Name Tekniği ile Kod Ayrımı)
2. **`main()` Function** (Main Program Akışının Fonksiyon İçerisinde Düzenlenmesi)
3. **Modules** (Modül Yapısı ve Modül Tasarımı)
4. **Packages** (Paket Yapısı ve Çok Dosyalı Proje Organizasyonu)

---

## 2. `if __name__ == "__main__":` (Dunder-Name Tekniği)

Python dosyalarında sıkça karşılaşılan `if __name__ == "__main__":` ifadesi, kodumuzu mantıksal olarak iki ayrı bölüme ayıran temel bir sınır çizgisidir.

* **Üst Bölüm:** Bu satırın üzerinde tanımlanan **constants**, **functions** ve **classes** bileşenleri yer alır. Bu bileşenler başka programlarda da `import` edilerek tekrar kullanılabilecek genel yapıları barındırır.

* **Alt Bölüm:** `if __name__ == "__main__":` bloğunun altında kalan kısım, yalnızca o dosyanın doğrudan çözmeyi hedeflediği spesifik probleme ait main program akışını veya test kodlarını içerir.

### 2.1 Neden `if __name__ == "__main__":` Kullanılır?

Bir Python dosyası içerisinde tanımladığımız **functions**, **classes** ve **constants** bileşenlerini başka bir projede veya script'te `import` ederek yeniden kullanmak isteyebiliriz. 
Ancak bu dosyayı başka bir programa `import` ettiğimizde, dosyanın alt kısmındaki main program kodunun (veya test çıktılarının) otomatik olarak çalışmasını istemeyiz.

`if __name__ == "__main__":` bloğu, bir Python dosyasının hem bağımsız bir program olarak çalıştırılabilmesini hem de yan etki oluşturmadan başka dosyalara **library** veya modül olarak `import` edilebilmesini sağlar.

### 2.2 `__name__` Özel Değişkeni Nasıl Çalışır?

`__name__` (okunuşuyla *dunder name*), Python interpreter'ı tarafından her modül için arka planda otomatik olarak atanan özel bir değişkendir. 
Dikkat edilmesi gereken nokta, `if __name__ == "__main__":` ifadesinde sol taraftaki `__name__` bir değişken iken sağ taraftaki `"__main__"` bir string değeridir.

Python bu değişkene dosyanın nasıl çağrıldığına göre iki farklı değer atar:

1. **Dosya Doğrudan Çalıştırıldığında (`python dosya.py`):** Python `__name__` değişkenine `"__main__"` string değerini atar.

2. **Dosya Başka Bir Yerden `import` Edildiğinde (`import dosya`):** Python `__name__` değişkenine o dosyanın `.py` uzantısı olmadan kendi adını (`"dosya"`) atar.

Kendi ortamımızda yalnızca `print(__name__)` içeren `main_file.py` dosyasının doğrudan çalıştırılması ve `IPython` üzerinden `import` edilmesi:

```text
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-10$ python main_file.py 
__main__
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-10$ python -m IPython

In [1]: import main_file
main_file
```

(Kirk kendi ortamında `main_ex3.py` ve `foo.py` örnekleriyle dosyanın doğrudan çalıştırıldığında `"__main__"`, `import` edildiğinde ise `"main_ex3"` ve `"foo"` değerlerini ürettiğini gösterir.)

### 2.3 Satır Satır Çalışma Mantığı: Doğrudan Çalıştırma vs `import`

Python bir dosyayı çalıştırdığında veya `import` ettiğinde her zaman en üst satırdan başlayarak aşağıya doğru satır satır işler.

Kendi ortamımızdaki `main_file.py` içeriği:

```python
PI = 3.14

def func_merhaba():
    print("Merhabaaa!")

class BirClass():
    pass

if __name__ == "__main__":
    print("Main bölümü.")
```

Bu dosyanın iki farklı kullanım senaryosunda Python interpreter'ı şu adımları izler:

* **Senaryo 1 — Doğrudan Çalıştırma (`python3 main_file.py`):**
1. En üstten başlar; `PI` constant'ını tanımlar.
2. `func_merhaba()` fonksiyonunu ve `BirClass` class'ını bellekte tanımlar *(henüz çağırmadığı için içlerindeki kodları çalıştırmaz)*.
3. `if __name__ == "__main__":` satırına geldiğinde dosya doğrudan çalıştırıldığı için koşul `True` döner ve blok içerisindeki `print("Main bölümü.")` çalıştırılır.

```text
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-10$ python3 main_file.py 
Main bölümü.
```

* **Senaryo 2 — Modül Olarak `import` Etme (`import main_file`):**
1. En üstten başlar; `PI`, `func_merhaba()` ve `BirClass` bileşenlerini bellekte tanımlar.
2. `if __name__ == "__main__":` satırına geldiğinde `__name__` değişkeninin değeri `"main_file"` olduğu için koşul `False` döner ve Python bu noktada durarak alt bloğu hiç çalıştırmaz.
3. Main bölüm çalışmamış olmasına rağmen ayırıcı çizginin üzerindeki tüm bileşenler (`main_file.PI`, `main_file.func_merhaba()`) kullanılabilir durumdadır.

```python
In [1]: import main_file

In [2]: main_file.PI
Out[2]: 3.14

In [3]: main_file.func_merhaba
Out[3]: <function main_file.func_merhaba()>

In [4]: main_file.func_merhaba()
Merhabaaa!
```

### 2.4 Önerilen Kod Organizasyonu ve Sıralama Yapısı

Bir Python dosyasını hem temiz hem de yeniden kullanılabilir şekilde yapılandırmak için bileşenlerin şu sırayla yerleştirilmesi önerilir:

1. **Constants:** Dosyanın en üstünde sabit değerler (`PI = 3.14` vb.) tanımlanır.

2. **Functions:** Yeniden kullanılabilir fonksiyonlar tanımlanır.

3. **Classes:** Yeniden kullanılabilir class yapıları tanımlanır.

4. **`if __name__ == "__main__":`:** Ayırıcı çizgi olarak eklenir ve main program kodu bu bloğun altına yerleştirilir.

(Constants, functions ve classes kendi aralarında ihtiyaca göre farklı sıralanabilir; ancak main program bloğunda kullanılacak tüm fonksiyon ve class'ların mutlaka `if __name__ == "__main__":` satırının üzerinde tanımlanmış olması gerekir.)

Kendi ortamımızda bu tam yapıyı uyguladığımız `main_file.py` örneği ve çıktısı:

```python
PI = 3.14

def func_merhaba():
    print("Merhabaaa!")

class BirClass():
    def __init__(self, x, y):
        self.x = x
        self.y = y

if __name__ == "__main__":
    print("Main bölümü.")
    func_merhaba()
    print(5 * PI)
```

```text
(py313_venv) berkay@berkay:~/Desktop/Python-All/Python-For-Network-Engineers/Week-10$ python main_file.py 
Main bölümü.
Merhabaaa!
15.700000000000001
```

> * **`__name__` (dunder name)** → Python interpreter'ının her dosya için otomatik atadığı özel değişken; dosya doğrudan çalıştırıldığında `"__main__"`, `import` edildiğinde ise dosyanın `.py` uzantısız adını alır. 
> * **`if __name__ == "__main__":`** → Dosya içerisindeki yeniden kullanılabilir tanımlar (**constants**, **functions**, **classes**) ile yalnızca doğrudan çalıştırıldığında çalışması gereken main program kodunu birbirinden ayıran standart Python yapısı.

---
