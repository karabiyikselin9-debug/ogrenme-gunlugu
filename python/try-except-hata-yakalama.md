# Python'da try-except ile Hata Yakalama (Exception Handling)

## Nerede karşılaştım?
Python ile kullanıcıdan sayısal veri alarak bölme ve hesaplama işlemleri yapan basit bir konsol uygulaması geliştirirken karşılaştım. Kullanıcı sayı yerine metin girdiğinde veya bölen değerini sıfır verdiğinde programın aniden hata vererek kapanmasını önlemek için araştırma yaptım.

## Ne öğrendim?
Program çalışırken meydana gelebilecek öngörülebilir çalışma zamanı hatalarının (Exception) programı çökertmeden kontrol altına alınabileceğini öğrendim. Hata oluşturma ihtimali bulunan kodların `try` bloğu içine yazıldığını, oluşabilecek spesifik hata türlerinin ise `except` blokları ile yakalanarak kullanıcıya anlaşılır uyarı mesajları gösterilebildiğini kavradım.

## Örnek
```python
try:
    bolunen = float(input("Bölünecek sayıyı giriniz: "))
    bolen = float(input("Bölen sayıyı giriniz: "))
    sonuc = bolunen / bolen
    print(f"İşlem sonucu: {sonuc}")
except ValueError:
    print("Hata: Lütfen yalnızca geçerli bir sayısal değer giriniz.")
except ZeroDivisionError:
    print("Hata: Bir sayı sıfıra bölünemez.")
```
## Kaynak 
https://docs.python.org/3/tutorial/errors.html
