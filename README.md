## Merhabalar 

Ürün mühendisiyim. Karmaşık alan mantığını saf, test edilebilir fonksiyonlara
indirip üstüne sade arayüzler kuruyorum. Aşağıdaki dört proje tam olarak bunun
örneği: her birinde gerçek bir alan problemi, saf TypeScript ile çözülmüş ve
testle korunmuş.

I build product software. My habit is to push the hard part of a domain into
pure, testable functions and keep the interface quiet on top. The four projects
below are exactly that: a real domain problem each, solved in plain TypeScript
and pinned down by tests.

---

### Projeler / Projects

| | Ne yapıyor / What it does | Alan mantığı / The interesting part | |
|---|---|---|---|
| **[Zirve](https://github.com/akkzylmaz-eng/zirve)** | SEO sıralama takibi ve teknik denetim | Ortalama pozisyon yerine tıklanma eğrisi; yamyamlık tespiti; ulaşılabilirlikle indirgenmiş fırsat skoru | [demo](https://zirve-peach.vercel.app) |
| **[Seslen](https://github.com/akkzylmaz-eng/seslen)** | Yapay zeka sesli ajan kokpiti | Kapsama oranı; sweep-line ile tepe eşzamanlılık; operatörlerin gerçekte faturaladığı gibi saniye yuvarlama | [demo](https://seslen.vercel.app) |
| **[Merhaba](https://github.com/akkzylmaz-eng/merhaba)** | Çok kanallı destek kutusu | Mesai saatiyle işleyen SLA; TF-IDF kosinüsle dayanaklı yanıt ve eşik altında devretme; gölgelenen kural tespiti | [demo](https://merhaba-eta.vercel.app) |
| **[Defter](https://github.com/akkzylmaz-eng/defter)** | Serbest meslek defteri | Kuruş cinsinden tam sayı aritmetiği; dilim dilim gelir vergisi; kümülatif geçici vergi; müşteri gecikmesini öğrenen nakit akışı | [demo](https://defter-eta.vercel.app) |

Dördünde toplam **394 test**. Hiçbirinde ekrandaki rakam kayıtlı değil; hepsi
alan fonksiyonlarından üretiliyor.

394 tests across the four. In none of them is a figure on screen stored: every
number is derived by the domain layer at render time.

---

### Kullandıklarım / What I reach for

`TypeScript` · `Next.js 16` · `React 19` · `Tailwind CSS v4` · `Vitest` · `Node` · `Python`

Ayrıca ticari bir yapay zeka ürünü geliştiriyorum; kaynağı kapalı, ama katkı
grafiğindeki yeşilin çoğu oradan geliyor.

I am also building a commercial AI product. The source is closed, but most of
the green on the contribution graph comes from it.

---

📫 [github.com/akkzylmaz-eng](https://github.com/akkzylmaz-eng)
