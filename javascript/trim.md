# JavaScript'te trim() Kullanımı

## Nerede karşılaştım?
JavaScript öğrenmek için YouTube'da izlediğim eğitim videosunda string metotlarını çalışırken trim() metoduyla karşılaştım.

## Ne öğrendim?
trim() metodunun bir metnin başındaki ve sonundaki boşlukları temizlediğini öğrendim. trimStart() sadece başlangıçtaki, trimEnd() ise sadece sondaki boşlukları temizler. Metnin ortasındaki boşluklar korunur. Bu metotlar orijinal metni değiştirmeden yeni bir metin döndürür.

## Örnek
Kullanıcı adını girerken yanlışlıkla başına veya sonuna boşluk ekleyebilir. Aşağıdaki örnekte trim() ile bu boşlukları temizliyorum.

```javascript
let isim = "   Sima   ";
isim = isim.trim();

console.log(isim); // Sima 
```

## Kaynak
[YouTube - JavaScript Eğitim Videosu](https://www.youtube.com/watch?v=1XeIENDlSzg)

[MDN Web Docs - String.prototype.trim()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/trim)
