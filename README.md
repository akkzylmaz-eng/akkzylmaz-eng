## Selamlar

Yapay zeka ve otomasyon üzerine ürünler geliştiriyorum.

Genelde işin zor kısmı arayüzde değil, altındaki hesapta oluyor: vergi
dilimleri, SLA süreleri, operatörün saniye yuvarlaması, hangi kelimenin kaç
tıklama getirdiği. O kısmı arayüzden ayırıp test yazmayı, arayüzü de sade
bırakmayı seviyorum. Aşağıdaki dört proje bunun örneği.

I build AI and automation products. The hard part is usually not the interface
but the arithmetic underneath it, so I keep that in plain functions with tests
and let the interface stay quiet. The four projects below are what that looks
like.

---

### Projeler / Projects

**[Zirve](https://github.com/akkzylmaz-eng/zirve)** · [demo](https://zirve-peach.vercel.app)
SEO sıralama takibi. Ortalama pozisyon yerine tıklanma eğrisiyle puanlıyor,
kendi sayfalarının birbirini yediği kelimeleri buluyor. 99 test.

**[Seslen](https://github.com/akkzylmaz-eng/seslen)** · [demo](https://seslen.vercel.app)
Sesli yapay zeka ajanı kokpiti. "Kaç arama açıldı" değil, "kaçını ajan tek
başına bitirdi" sorusuyla başlıyor. Faturayı operatörlerin gerçekte kestiği
gibi, minimum ve artış aralığıyla hesaplıyor. 69 test.

**[Merhaba](https://github.com/akkzylmaz-eng/merhaba)** · [demo](https://merhaba-eta.vercel.app)
Dört kanallı destek kutusu. SLA'yı takvimle değil mesai saatiyle sayıyor: cuma
18:05'te gelip pazartesi 09:05'te yanıtlanan mesaj 63 saat değil 5 dakika
beklemiştir. Asistan bilgi tabanında karşılığı yoksa cevap üretmiyor. 121 test.

**[Defter](https://github.com/akkzylmaz-eng/defter)** · [demo](https://defter-eta.vercel.app)
Kendi işini yapan, faturasını kendi kesen, muhasebesini kendi tutan freelance
çalışanlar için defter. Para kuruş cinsinden tam sayı, gelir vergisi dilim
dilim, geçici vergi kümülatif. Nakit akışı projeksiyonu her müşterinin gerçek
ödeme gecikmesini geçmiş faturalarından öğreniyor. 105 test.

---

### Kullandıklarım

`TypeScript` · `Next.js` · `React` · `Tailwind CSS` · `Vitest` · `Node.js` · `Python`

Bir yandan da ticari bir yapay zeka ürünü geliştiriyorum. Kaynağı kapalı ama
katkı grafiğindeki yeşilin çoğu oradan geliyor.

I am also building a commercial AI product. Closed source, but most of the
green on the contribution graph comes from it.
