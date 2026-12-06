# Tahta: konuşurken çizen bir yapay zekâ öğretmen

Yazan: **Adem Batur**.

Tahta, beyaz tahta başında ders anlatan bir yapay zekâ öğretmendir. Sesli anlatır ve aynı anda çizer; çizgiler tek tek gelir, resim anlatımla birlikte büyür. İstediğiniz an duraklatabilirsiniz; dersin ortasında soru sorma da yerleşik (canlı bir derste uçtan uca henüz denenmedi). Türkçe ve İngilizce ders anlatır.

[English README](README.md)

<p align="center">
  <img src="images/gallery/newton_lesson_en.gif" width="900" alt="Tahta Newton'un ikinci yasası üzerine İngilizce bir ders çiziyor: zeminde bir kutu, kuvvet ve ivme okları, ardından m = 2 kg, a = 3 m/s² ve F = 2 × 3 = 6 N">
  <br>
  <sub>Newton'un ikinci yasası üzerine İngilizce bir dersin tamamı, 6 Aralık 2026'da tahtadan kaydedildi (Claude Sonnet 5.5). Kaydedilmiş dersin yeniden oynatılmasıdır; bu yüzden modeli beklemek yok. 1,5 kat hızlandırılmış, sessiz. Bu tahtada "F = m × a" formülünün F harfi çizilmedi.</sub>
  <br>
  <b><a href="https://adembtr.github.io/board/">▶ Dersin tamamını sesli izleyin</a></b>
</p>

**Durum, Aralık 2026:** çalışan bir prototip; henüz herkese açık değil. Bu depo bir vitrindir: resimler, ilgili çalışmalarla karşılaştırma ve plan. Kod ve çizim biçiminin açık belirtimi daha sonra eklenecek (bkz. [Yol haritası](#yol-haritası)).

**Uygulamanın ötesindeki amaç:** her yapay zekâ öğretmenin kullanabileceği açık ve herkese ait bir çizim biçimi (bkz. [Neden açık bir çizim biçimi](#neden-açık-bir-çizim-biçimi)).

## Ne yapar

- Türkçe ya da İngilizce soru sorarsınız.
- Öğretmen sesli cevap verir ve aynı anda tahtaya çizer. Her çizgi sesle aynı anda gelir.
- Dersi istediğiniz an duraklatabilirsiniz. Dersin ortasında soru sorma yerleşik: tahta genellikle söylediği cümleyi bitirir, sonra aynı tahtada cevap verir. Uygulamanın otomatik testleri duraklatmayı ve konuşurken gönderilen bir soruyu kapsıyor, ama akışın tamamını canlı bir derste uçtan uca henüz denemedik.
- Biten bir ders baştan oynatılabilir. Tekrar oynatma kayıtlı dersi kullanır, modeli yeniden çağırmaz.
- Çizimler renkli çizgi resimlerdir: şemalar, grafikler, matematik adımları, etiketli hayvan ve yapı resimleri.

Tek cümleyle nasıl çalışır: bir dil modeli her çizimi bize ait kısa bir çizim biçiminde yazar; bizim çizicimiz bunu çizgilere çevirip konuşmayla aynı anda oynatır.

## Neden açık bir çizim biçimi

Aşağıda karşılaştırdığımız ticari yapay zekâ öğretmenlerinin hiçbiri çizim biçimini yayımlamıyor; sayfalarında bulamadık (Aralık 2026). Bir yapay zekânın dersi nasıl çizdiği bize göre herkese açık olmalı: herkesin ücretsiz uygulayabileceği, belgelenmiş, her yapay zekâ öğretmenin, öğretmen aracının ve araştırma projesinin okuyup yazabileceği bir biçim. Böylece çizilmiş bir ders tek bir uygulamaya kilitli kalmaz; başkaları onu yeniden oynatabilir, denetleyebilir ve geliştirebilir. Tahta, bu biçimi kurup denediğimiz yer. Belirtim ve bir başvuru çizicisi açık lisansla burada yayımlanacak (bkz. [Yol haritası](#yol-haritası)).

## Denediklerimiz

6 Aralık 2026'daki canlı provada, dördü Türkçe biri İngilizce beş soru sorduk. Bilgisayarda bir tarayıcı, canlı sunucumuz ve tahtanın varsayılan modeli Claude Sonnet 5.5 kullanıldı.

- Beş dersin hepsi sonuna kadar, sesle birlikte çizildi.
- Biten bir ders, yeni model çağrısı olmadan baştan oynatıldı.

**Bilinen sınırlar (Aralık 2026)**

- Telefon düzeni henüz tam doğrulanmadı.
- Bir prova cevabında tahta başlığı ve etiketleri iki kez çizdi. Bu hata hâlâ açık.
- Yerleşim kayabiliyor: provada bir başlık görünümün alt kenarına düştü, bir tablo çizimin yanına değil altına gitti.

## SketchAgent ile aynı 15 kavram (MIT CSAIL ve Stanford)

Bildiğimiz en yakın yayımlanmış çalışma SketchAgent. Çok kipli bir dil modeli, ek eğitim olmadan, bir çizim dili üzerinden çizgi çizgi eskiz çiziyor.

> Yael Vinker, Tamar Rott Shaham, Kristine Zheng, Alex Zhao, Judith E Fan, Antonio Torralba (MIT ve Stanford).
> **SketchAgent: Language-Driven Sequential Sketch Generation.** CVPR 2025, sayfa 23355–23368.
> [arXiv:2411.17673](https://arxiv.org/abs/2411.17673) · [proje sayfası](https://sketch-agent.csail.mit.edu/) · [kod](https://github.com/yael-vinker/SketchAgent)

Proje sayfalarında 15 kavramlık bir galeri var. Tahtamızdan aynı 15 kavramı çizmesini istedik.

**Nasıl yaptık**

- Model: Claude Opus 5.5, tahtamızın çizim servisi üzerinden. Her kavram için Türkçe tek bir kısa istek gönderdik, örneğin "Bir kelebek çiz." Çizimlerimizdeki etiketlerin Türkçe olması bundan.
- Her çizim için tek model çağrısı. Taslak yok, birkaç denemeden en iyisini seçmek yok, sonuca bakıp düzeltmek yok. Model hiçbir örnek resim görmedi.
- İlk tur, 30 Kasım 2026, efor ayarı "xhigh": 15 çağrının 12'si çizim döndürdü. Kalan 3'ünde (Tac Mahal, Özgürlük Heykeli, tuvale resim çizen robot) model 32.000 jetonluk çıktı sınırının tamamını düşünmeye harcadı ve çizim döndürmedi.
- Bu 3'ünü 1 Aralık 2026'da daha düşük efor ayarıyla ("high") bir kez daha çalıştırdık. Üçü de çizdi. Aşağıdaki her çizim, o kavram için elde ettiğimiz ilk çizimdir. Başka ayarlarla yapılan sonraki testler kelebeği yeniden çizdi ve robotu yeniden denedi; bu sonuçlar burada gösterilmiyor ve sayılmıyor.
- Çizimleri kimse puanlamadı: kullanıcı çalışması da otomatik sınıflandırıcı da yok. Bakın ve kendiniz değerlendirin.

**Bu birebir bir kıyaslama değildir.** SketchAgent, Claude 3.5 Sonnet (2024 modeli) kullandı ve basit, insan elinden çıkmış gibi siyah-beyaz eskizleri hedefliyor. Makaleleri tam olarak bunu ölçüyor: 50 QuickDraw kategorisinden 500 eskizde CLIP sınıflandırıcısıyla tanınma, 150 katılımcılı iki seçenekli bir insan çalışması, 30 katılımcılı bir ortak çizim çalışması ve 54 eskizde sohbetle düzenleme testi. Biz daha yeni ve daha büyük bir model kullandık; hedefimiz ders için renkli, etiketli resimler. Bizim çizimlerimiz daha ayrıntılı; onlarınkiler bilerek daha sade ve dikkatli bir değerlendirmeyle geliyor. Onların çizim dili ve kodu açık (MIT lisansı); bizimki henüz açık değil.

Onların 15 eskizi [proje sayfalarında](https://sketch-agent.csail.mit.edu/) CC BY-NC-SA 4.0 lisansıyla duruyor; bu yüzden her birini yalnızca beyaz zemin ekleyerek (koyu tema için), aynı lisansla gösteriyoruz. Kod depolarındaki tanıtım resmi MIT lisanslı ve bir kelebek, bir Tac Mahal ve tuvalli bir robot içeriyor. O resmin kırpılmış parçalarını kaynak göstererek kullanıyoruz (bkz. [CREDITS.md](CREDITS.md)).

| # | Kavram (onların yazdığı gibi) | SketchAgent | Bizim tahta, Claude Opus 5.5 |
|---|---|---|---|
| 01 | butterfly (kelebek) | <img src="images/sketchagent/theirs/sketchagent_01_butterfly.png" width="300" alt="SketchAgent kelebek eskizi"><br><sub>tanıtım resimlerinden<br>[galerideki eskizleri](https://yael-vinker.github.io/sketch-agent/static/gallery/00_butterfly.svg)</sub> | <img src="images/sketchagent/ours/01_butterfly.png" width="300" alt="Bizim kelebek"> |
| 02 | camel (deve) | <img src="images/sketchagent/theirs/sketchagent_02_camel.png" width="270" alt="SketchAgent eskizi: camel"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/01_output_camel.svg)</sub> | <img src="images/sketchagent/ours/02_camel.png" width="270" alt="Bizim deve"> |
| 03 | elephant (fil) | <img src="images/sketchagent/theirs/sketchagent_03_elephant.png" width="300" alt="SketchAgent eskizi: elephant"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/02_output_elephant.svg)</sub> | <img src="images/sketchagent/ours/03_elephant.png" width="300" alt="Bizim fil"> |
| 04 | frog (kurbağa) | <img src="images/sketchagent/theirs/sketchagent_04_frog.png" width="300" alt="SketchAgent eskizi: frog"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/03_output_frog.svg)</sub> | <img src="images/sketchagent/ours/04_frog.png" width="300" alt="Bizim kurbağa"> |
| 05 | raccoon (rakun) | <img src="images/sketchagent/theirs/sketchagent_05_raccoon.png" width="300" alt="SketchAgent eskizi: raccoon"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/04_output_raccoon.svg)</sub> | <img src="images/sketchagent/ours/05_raccoon.png" width="300" alt="Bizim rakun"> |
| 06 | Taj Mahal (Tac Mahal) | <img src="images/sketchagent/theirs/sketchagent_06_taj_mahal.png" width="270" alt="SketchAgent Tac Mahal eskizi"><br><sub>tanıtım resimlerinden<br>[galerideki eskizleri](https://yael-vinker.github.io/sketch-agent/static/gallery/05_Taj_Mahal.svg)</sub> | <img src="images/sketchagent/ours/06_taj_mahal.png" width="270" alt="Bizim Tac Mahal"><br><sub>ikinci tur</sub> |
| 07 | Big Ben | <img src="images/sketchagent/theirs/sketchagent_07_big_ben.png" width="280" alt="SketchAgent eskizi: Big Ben"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/06_output_Big%20Ben.svg)</sub> | <img src="images/sketchagent/ours/07_big_ben.png" width="280" alt="Bizim Big Ben"> |
| 08 | Mount Fuji (Fuji Dağı) | <img src="images/sketchagent/theirs/sketchagent_08_mount_fuji.png" width="300" alt="SketchAgent eskizi: Mount Fuji"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/07_output_Mount%20Fuji.svg)</sub> | <img src="images/sketchagent/ours/08_mount_fuji.png" width="300" alt="Bizim Fuji Dağı"> |
| 09 | Statue of Liberty (Özgürlük Heykeli) | <img src="images/sketchagent/theirs/sketchagent_09_statue_of_liberty.png" width="280" alt="SketchAgent eskizi: Statue of Liberty"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/08_output_Statue%20of%20Liberty.svg)</sub> | <img src="images/sketchagent/ours/09_statue_of_liberty.png" width="280" alt="Bizim Özgürlük Heykeli"><br><sub>ikinci tur</sub> |
| 10 | Sydney Opera House (Sidney Opera Binası) | <img src="images/sketchagent/theirs/sketchagent_10_sydney_opera_house.png" width="300" alt="SketchAgent eskizi: Sydney Opera House"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/09_output_Sydney%20Opera%20House.svg)</sub> | <img src="images/sketchagent/ours/10_sydney_opera_house.png" width="300" alt="Bizim Sidney Opera Binası"> |
| 11 | DNA Double Helix (DNA çift sarmalı) | <img src="images/sketchagent/theirs/sketchagent_11_dna.png" width="300" alt="SketchAgent eskizi: DNA Double Helix"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/10_output_DNA%20Double%20Helix.svg)</sub> | <img src="images/sketchagent/ours/11_dna.png" width="300" alt="Bizim DNA çift sarmalı"> |
| 12 | Double-slit experiment (çift yarık deneyi) | <img src="images/sketchagent/theirs/sketchagent_12_double_slit.png" width="300" alt="SketchAgent eskizi: Double-slit experiment"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/11_output_Double-slit%20experiment.svg)</sub> | <img src="images/sketchagent/ours/12_double_slit.png" width="300" alt="Bizim çift yarık deneyi"> |
| 13 | Flowchart (akış şeması) | <img src="images/sketchagent/theirs/sketchagent_13_flowchart.png" width="300" alt="SketchAgent eskizi: Flowchart"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/12_output_Flowchart5.svg)</sub> | <img src="images/sketchagent/ours/13_flowchart.png" width="300" alt="Bizim akış şeması"> |
| 14 | Pendulum motion (sarkaç hareketi) | <img src="images/sketchagent/theirs/sketchagent_14_pendulum.png" width="320" alt="SketchAgent eskizi: Pendulum motion"><br><sub>SketchAgent, Vinker vd.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, beyaz zemin eklendi<br>[kaynak](https://yael-vinker.github.io/sketch-agent/static/gallery/13_output_Pendulum%20motion.svg)</sub> | <img src="images/sketchagent/ours/14_pendulum.png" width="320" alt="Bizim sarkaç hareketi"> |
| 15 | A robot drawing on a canvas (tuvale resim çizen robot) | <img src="images/sketchagent/theirs/sketchagent_15_robot_canvas.png" width="270" alt="SketchAgent robot ve tuval eskizi"><br><sub>tanıtım resimlerinden<br>(sohbetle düzenleme örneği: "Draw a robot",<br> sonra "Add a paintbrush and a canvas")<br>[galerideki eskizleri](https://yael-vinker.github.io/sketch-agent/static/gallery/14_partial_board.svg)</sub> | <img src="images/sketchagent/ours/15_robot_canvas.png" width="270" alt="Bizim tuvale resim çizen robot"><br><sub>ikinci tur</sub> |


<sub>SketchAgent eskizleri: © Vinker vd., MIT CSAIL + Stanford; resmi [proje sayfasından](https://sketch-agent.csail.mit.edu/), [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) lisanslı. Değişiklik: koyu temada görünsünler diye beyaz zemin eklendi (aynı boyut, başka hiçbir şey değişmedi); bu PNG kopyaları aynı CC BY-NC-SA 4.0 lisansıyla paylaşılıyor ve bu deponun CC BY 4.0 lisansının kapsamında değil. Üç tanıtım kırpması (01, 06, 15. satırlar) MIT lisanslı (bkz. [CREDITS.md](CREDITS.md)).</sub>

## Ticari ürünler, Aralık 2026 itibarıyla

Her ürünün kendi herkese açık sayfalarına 6 Aralık 2026'da baktık (bağlantılar son sütunda). Ürünler hızla değişiyor; bu tabloyu Aralık 2026 itibarıyla bir anlık görüntü sayın. "Belirtilmemiş", o sayfalarda bulamadığımız anlamına gelir; özelliğin olmadığı anlamına gelmez. Bu ürünlerin ekran görüntüsünü ya da logosunu koymuyoruz. Tırnak içindeki ifadeler ürünlerin kendi İngilizce sayfalarından alıntıdır.

| Ürün | Konuşurken çizer | Ses | Araya girilebilir | Türkçe | Açık çizim biçimi | Fiyat (ABD doları) | Kaynak |
|---|---|---|---|---|---|---|---|
| **Tahta** (bu proje) | Evet, çizgi çizgi, sesle aynı anda | Evet | Duraklatma: evet. Ders ortasında soru: yerleşik, uçtan uca henüz denenmedi | Evet, İngilizce de | Henüz yok; planlı (bkz. [Yol haritası](#yol-haritası)) | Henüz herkese açık değil | bu depo |
| **Aristotle** | Evet: "draws steps, diagrams, and images" (çizgi düzeyi belirtilmemiş) | Evet | Evet: "can be interrupted anytime" | Belirtilmemiş | Sayfalarında bulunamadı | Intro: 3 ücretsiz bir saatlik oturum. Scholar: ayda 49 $, 8 oturum. Infinite: ayda 199 $, sınırsız | [ana sayfa](https://www.heyaristotle.com/), [fiyatlar](https://heyaristotle.com/pricing) |
| **AskSia** (Sia Agent, macOS ve Windows uygulaması) | Evet: "Diagrams, curves, equations and steps appear as it explains them" | Evet | Evet: "Hit Interrupt or just start talking" | 7 öğretim dili listesinde yok | Sayfalarında bulunamadı | İndirmesi ücretsiz; bir kerelik 1.000 kredi ("up to 2 hours of live tutoring"). Ücretli fiyatlar bu sayfada yok | [agent sayfası](https://www.asksia.ai/agent) |
| **Dudely** | Evet: "draws the explanation step by step on a live whiteboard" | Evet (canlı sesli ders Pro'da) | Evet: "interrupt and ask why at any point" | Belirtilmemiş | Sayfalarında bulunamadı | Ücretsiz: günde 3 soru. Pro: ayda 12,99 $, 450 dakika | [ana sayfa](https://dudely.co/), [fiyatlar](https://dudely.co/pricing) |
| **Helio** | Evet: "draws it with you, out loud" | Evet | Evet: "Say wait, ask why, or write on the board" | Sitesi Türkçe; 16 dil diyor, liste verilmemiş | Sayfalarında bulunamadı | Ücretsiz: ayda 30 dakika. Ücretli: ayda 15, 50, 100 ya da 200 $ | [ana sayfa](https://helio.education/), [fiyatlar](https://helio.education/pricing) |
| **xplain** | Evet: "Each drawing appears on the word that names it" | Evet | Evet: "Stop it any time and ask why" | Evet: 28 dilden biri | Sayfalarında bulunamadı | Davetle. "xplain takes no payments during early access"; her hesap 10 $ krediyle başlar | [ana sayfa](https://xplain.to/) |
| **Knowunity** | Tahtaya çizim belirtilmemiş (yapay zekâ sohbet öğretmeni) | Belirtilmemiş | Belirtilmemiş | Türkçe sitesi var | Sayfalarında bulunamadı | Uygulama ücretsiz; ücretli Knowunity Pro var (fiyatı bu sayfalarda yok) | [Türkçe site](https://knowunity.com.tr/), [yardım: abonelikler](https://knowunity.com/help/subscriptions-and-billing) |

## Galeri

Tahta uygulamasının varsayılan modeli Claude Sonnet 5.5 ile çizdiği tahtalar. Uygulama ekran görüntüleri, tahta alanına kırpıldı.

<table>
  <tr>
    <td align="center"><img src="images/gallery/triangle_angles_tr.png" width="360" alt="Üçgenin iç açıları neden 180 derece"><br><sub>Üçgenin iç açıları neden 180°? (5 Aralık 2026)</sub></td>
    <td align="center"><img src="images/gallery/sine_cosine_tangent_tr.png" width="360" alt="Dik üçgende sinüs, kosinüs, tanjant"><br><sub>Dik üçgende sinüs, kosinüs ve tanjant (5 Aralık 2026)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/gallery/pirate_ship.png" width="360" alt="Korsan gemisi"><br><sub>Korsan gemisi (5 Aralık 2026)</sub></td>
    <td align="center"><img src="images/gallery/dragon.png" width="360" alt="Ejderha"><br><sub>Ejderha (5 Aralık 2026)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/gallery/hagia_sophia.png" width="360" alt="Ayasofya"><br><sub>Ayasofya (5 Aralık 2026)</sub></td>
    <td align="center"><img src="images/gallery/person_live.png" width="300" alt="Bir insan"><br><sub>Bir insan, canlı prova (6 Aralık 2026)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/gallery/parabola_live_tr.png" width="360" alt="y = x² grafiği, tepe noktası ve simetri notlarıyla"><br><sub>y = x² grafiği, canlı prova (6 Aralık 2026)</sub></td>
    <td align="center"><img src="images/gallery/functions_live_en.png" width="340" alt="Fonksiyonlar üzerine İngilizce ders"><br><sub>"What is a function?", canlı prova (İngilizce, 6 Aralık 2026)</sub></td>
  </tr>
</table>

## Yol haritası

- Çizim biçiminin (modelin yazdığı kısa dilin) açık belirtimi ve bir başvuru çizicisi, açık lisansla.
- Kod, daha sonra.
- İkisi de bu depoda yayımlanacak. Şu an ikisi de burada değil.

## Lisans

- Bu depodaki metin ve bize ait resimler: [CC BY 4.0](LICENSE). Lütfen "Adem Batur" diye kaynak gösterin.
- Başkalarına ait resimler kendi lisanslarını korur. Bkz. [CREDITS.md](CREDITS.md).
- Burada henüz kod yok, bu yüzden henüz kod lisansı da yok.
