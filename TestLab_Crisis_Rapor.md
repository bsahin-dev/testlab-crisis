# TestLab Crisis — Proje Açıklama Raporu

## 1. Proje Tanımı

TestLab Crisis, ISO/IEC/IEEE 29119 yazılım test standartlarını interaktif bir şekilde öğretmek amacıyla geliştirilmiş web tabanlı bir eğitici simülasyon oyunudur (serious game). Oyun, kullanıcıyı bir bankacılık yazılım projesinin Test Yöneticisi rolüne sokarak, gerçekçi kriz senaryoları altında karar vermeye zorlar. Alınan her karar, projenin yedi farklı metriğini doğrudan etkileyerek oyuncunun ISO 29119 standartlarını pratikte öğrenmesini sağlar.

Oyunun temel felsefesi "yaparak öğrenme" ilkesine dayanır. Geleneksel eğitim yöntemlerinde ISO 29119 gibi standartlar genellikle teorik olarak aktarılır ve öğrenciler bu bilgileri gerçek dünya koşullarında nasıl uygulayacaklarını kavramakta zorlanır. TestLab Crisis, bu sorunu çözmek için oyunlaştırma tekniklerini kullanarak öğrenme sürecini aktif, etkileşimli ve ölçülebilir hale getirir.

---

## 2. Hedef Kitle ve Kullanım Alanları

Oyun öncelikle yazılım mühendisliği öğrencileri için tasarlanmış olmakla birlikte, yazılım test süreçlerini öğrenmek isteyen herkes tarafından kullanılabilir. Üniversite derslerinde tamamlayıcı öğretim materyali olarak, kurumsal eğitim programlarında test süreçlerinin anlatımında veya bireysel öğrenme aracı olarak kullanılabilir. Oyunun tek bir HTML dosyasından oluşması, herhangi bir kurulum veya özel yazılım gerektirmemesi sayesinde dağıtımı son derece kolaydır.

---

## 3. Oyun Yapısı ve Akışı

### 3.1. Giriş Ekranı

Oyun, kullanıcıyı karşılayan bir giriş ekranı ile başlar. Bu ekranda oyunun amacı, ISO 29119 standardının kısa bir tanımı, oyun kuralları ve metriklerin listesi yer alır. Oyuncu bu bilgileri okuduktan sonra "Start Mission" butonuna basarak oyuna başlar.

### 3.2. Faz Sistemi

Oyun toplam 12 fazdan oluşur ve her faz yazılım test yaşam döngüsünün farklı bir aşamasını temsil eder. Fazlar doğrusal bir sıra ile ilerler ve oyuncu her fazda bir senaryo ile karşılaşır. Bu fazlar sırasıyla Test Planlama, Test Plan İçeriği, Risk Değerlendirme, Test Tasarım Teknikleri, Test Senaryosu Önceliklendirme, Test Yürütme, Test Ortamı Sorunları, Olay Yönetimi, Olay Raporu Yazma, İzleme ve Kontrol, Test Tamamlama Kriterleri ve Yayın Kararı aşamalarından oluşur.

Her fazda ekranın üst kısmında yedi metriğin anlık durumu çubuk grafikleriyle gösterilir. Fazın numarası, adı, senaryo metni ve cevap alanı ana içerik bölgesinde yer alır. Ayrıca her fazın üst kısmında bir geri sayım zamanlayıcısı bulunur.

### 3.3. Soru Türleri

Oyunda iki farklı soru türü kullanılır. Birinci tür çoktan seçmeli sorulardır ve 12 fazın 8 tanesinde bu format kullanılır. Her çoktan seçmeli soruda dört seçenek sunulur. Bu seçeneklerden biri ISO 29119 standartlarına tam uyumlu doğru cevaptır, biri standartlara tamamen aykırı yanlış cevaptır ve diğer ikisi kısmen doğru cevaplardır. Her seçeneğin farklı metrik etkileri vardır; doğru cevaplar metrikleri olumlu yönde etkilerken yanlış cevaplar olumsuz etkiler.

İkinci tür açık uçlu sorulardır ve 4 fazda bu format kullanılır. Açık uçlu sorularda oyuncuya bir metin alanı sunulur ve serbest formatta cevap yazması istenir. Sistem, oyuncunun cevabını önceden tanımlanmış anahtar kavramlarla karşılaştırarak değerlendirir. Her açık uçlu sorunun 7 ile 9 arasında anahtar kavramı vardır. Örneğin "Test Plan İçeriği" sorusunda aranan kavramlar test hedefleri, kapsam, takvim, kaynaklar, risk analizi, giriş kriterleri, çıkış kriterleri, test ortamı ve test stratejisidir. Oyuncunun cevabında bu kavramların ne kadarını bahsettiğine göre puan hesaplanır. Yüzde altmış ve üzerini bulan oyuncu doğru, yüzde otuz ile altmış arası kısmen doğru, yüzde otuzun altı ise yanlış olarak değerlendirilir.

### 3.4. Geri Bildirim Mekanizması

Her cevaptan sonra bir geri bildirim penceresi açılır. Bu pencerede oyuncunun cevabının doğru, kısmen doğru veya yanlış olduğu belirtilir. ISO 29119 standardına göre neden bu cevabın doğru veya yanlış olduğu açıklanır. Metriklerdeki değişimler artı ve eksi göstergeleriyle listelenir. Çoktan seçmeli sorularda kazanılan temel puan, zaman bonusu ve seri bonusu ayrı ayrı gösterilir. Açık uçlu sorularda ise bulunan kavramlar yeşil, eksik kalanlar kırmızı etiketlerle gösterilir ve ideal cevap metni paylaşılır. Bu geri bildirim mekanizması, oyunun öğretici yönünün temelini oluşturur; oyuncu sadece puan almakla kalmaz, neden o puanı aldığını da öğrenir.

---

## 4. Proje Metrikleri

Oyun boyunca yedi proje metriği sürekli olarak izlenir ve ekranın üst kısmında görsel çubuklarla gösterilir. Bu metrikler şunlardır:

Kalite metriği 60 başlangıç değeriyle başlar ve ürünün genel kalite seviyesini temsil eder. Yüksek değer daha iyi kalite anlamına gelir. Doğru test kararları kaliteyi artırırken, hata raporlamayı atlamak veya test planı oluşturmamak gibi yanlış kararlar kaliteyi düşürür.

Risk metriği 50 başlangıç değeriyle başlar ve diğer metriklerden farklı olarak ters çalışır; düşük değer iyidir, yüksek değer kötüdür. Risk tabanlı test uygulamak riski azaltırken, riskleri görmezden gelmek riski artırır. Bu tasarım kararı, öğrencilere gerçek dünyada risk kavramının nasıl çalıştığını öğretmeyi amaçlar.

Bütçe metriği 80 başlangıç değeriyle başlar ve kalan proje bütçesini temsil eder. Gereksiz testler veya gecikme bütçeyi azaltır.

Süre metriği 80 başlangıç değeriyle başlar ve kalan proje zamanını temsil eder. Test süreçlerini durdurmak veya geciktirmek süreyi azaltır.

Test kapsamı metriği 40 başlangıç değeriyle başlar ve test edilen işlevselliğin yüzdesini temsil eder. Kapsamlı test planları ve risk tabanlı yaklaşımlar kapsamı artırır.

Ekip morali metriği 70 başlangıç değeriyle başlar ve test ekibinin motivasyon seviyesini temsil eder. Şeffaf iletişim ve doğru kararlar morali artırırken, baskıcı yönetim ve kriz olayları morali düşürür.

Müşteri memnuniyeti metriği 65 başlangıç değeriyle başlar ve müşterinin projeden duyduğu memnuniyeti temsil eder. Kaliteli ürün teslimi ve şeffaf raporlama memnuniyeti artırır.

Metrik çubukları renk kodlaması ile anlık durumu iletir. Yeşil renk iyi durumu (65 ve üzeri, risk için 35 ve altı), sarı renk uyarı bölgesini, kırmızı renk ise tehlike bölgesini gösterir. Metrik değerleri değiştiğinde çubuklar yumuşak bir animasyonla güncellenir.

---

## 5. Oyunlaştırma Unsurları

### 5.1. Zamanlayıcı Sistemi

Her faz bir geri sayım zamanlayıcısı ile sınırlandırılmıştır. Çoktan seçmeli sorularda 60 saniye, açık uçlu sorularda 90 saniye süre verilir. Zamanlayıcı çubuğu kalan süreye göre renk değiştirir: sürenin yüzde ellisinden fazlası kaldığında yeşil, yüzde yirmi beş ile elli arasında sarı ve nabız animasyonu, yüzde yirmi beşin altında kırmızı ve hızlı nabız animasyonu gösterilir. Süre tamamen dolduğunda çoktan seçmeli sorularda otomatik olarak yanlış seçenek seçilir, açık uçlu sorularda ise yazılan metin ne varsa onunla değerlendirilir. Hızlı cevap veren oyuncular zaman bonusu kazanır: sürenin yüzde yetmişinden fazlası kaldıysa 10 puan, yüzde kırkından fazlası kaldıysa 5 puan ek bonus verilir. Bu sistem, gerçek yazılım projelerindeki zaman baskısını simüle eder.

### 5.2. Seri Sistemi

Peş peşe doğru cevaplar veren oyuncu bir seri oluşturur. İki ardışık doğru cevap 5 puan bonus kazandırırken, üç veya daha fazla ardışık doğru cevap 10 puan bonus kazandırır. Seri oluştuğunda ekranın sağ üst köşesinde ateş emojili bir rozet belirir ve seri sayısını gösterir. Herhangi bir yanlış veya kısmen doğru cevap seriye son verir. Bu mekanizma oyuncuyu tutarlı ve dikkatli kararlar vermeye teşvik eder.

### 5.3. Kriz Olayları

Oyunun altıncı ve onuncu fazlarında otomatik kriz olayları tetiklenir. Altıncı fazda kilit bir geliştiricinin hastalanması senaryosu ekip moralini 10 puan, süreyi 5 puan düşürür. Onuncu fazda test ortamı sunucusunun çökmesi senaryosu süreyi 5 puan, morali 10 puan düşürür. Kriz olayları özel bir pencere ile gösterilir, ekranda titreme efekti uygulanır ve cezalar otomatik olarak uygulanır. Oyuncu kriz etkisini gördükten sonra o fazın sorusunu cevaplamaya geçer. Bu olaylar, yazılım projelerinde yaşanan beklenmedik sorunları temsil eder ve oyuncunun olumsuz koşullar altında doğru karar verme becerisini test eder.

### 5.4. Puanlama

Puanlama sistemi birden fazla bileşenden oluşur. Çoktan seçmeli sorularda doğru cevap 30 puan, kısmen doğru cevap 15 puan, yanlış cevap 0 puan kazandırır. Açık uçlu sorularda bulunan anahtar kavram oranı ile 30 çarpılarak temel puan hesaplanır. Bunlara ek olarak hızlı cevap için zaman bonusu ve peş peşe doğru cevaplar için seri bonusu eklenir. Oyun sonunda yeşil bölgede kalan her metrik için ayrıca 10 puan bonus verilir.

---

## 6. Senaryo İçerikleri

### 6.1. Test Planlama Fazı

Bu fazda oyuncuya bir bankacılık yazılım projesinin gereksinimlerinin teslim alındığı ve altı haftalık bir teslim süresinin olduğu senaryosu sunulur. Test planı oluşturmak için ilk adımın ne olması gerektiği sorulur. Doğru cevap, ISO 29119-2'ye uygun kapsamlı bir test planı oluşturmaktır. Bu plan test hedeflerini, kapsamı, kaynakları, takvimi ve riskleri tanımlamalıdır. Sadece fonksiyonel gereksinimleri kapsayan basit bir plan oluşturmak kısmen doğrudur çünkü fonksiyonel olmayan riskleri göz ardı eder. Test planını atlayıp doğrudan test etmeye başlamak ise ISO 29119'u ihlal eder.

### 6.2. Test Plan İçeriği Fazı

Bu açık uçlu soruda oyuncudan ISO 29119-3'e göre bir test planının hangi temel unsurları içermesi gerektiğini listelemesi istenir. Aranan kavramlar test hedefleri, kapsam, takvim, kaynaklar, risk analizi, giriş kriterleri, çıkış kriterleri, test ortamı ve test yaklaşımıdır. Bu soru, oyuncunun test dokümantasyonu hakkındaki bilgisini ölçer.

### 6.3. Risk Değerlendirme Fazı

Risk değerlendirme sırasında ödeme modülünün daha önce hiç test edilmediği ve karmaşık üçüncü taraf entegrasyonları içerdiği tespit edilir. Doğru yaklaşım, risk tabanlı test uygulayarak ödeme modülünü yüksek riskli olarak sınıflandırmak ve maksimum test çabasını buraya yönlendirmektir. Tüm modülleri eşit test etmek adil görünse de kaynakları israf eder. Ödeme modülünü üçüncü taraf bileşeni diye görmezden gelmek ise ciddi bir hatadır.

### 6.4. Test Tasarım Teknikleri Fazı

Kullanıcı kayıt modülü için test senaryoları tasarlanması gerekir. Modül e-posta formatı, şifre gücü ve yaş aralığı gibi doğrulama kuralları içerir. Doğru yaklaşım, ISO 29119-4'te tanımlanan sınır değer analizi ve denklik bölümleme tekniklerini uygulamaktır. Bu teknikler minimum test senaryosu ile maksimum hata tespiti sağlar. Sadece geçerli girdilerle test etmek negatif testi tamamen göz ardı eder.

### 6.5. Test Senaryosu Önceliklendirme Fazı

Bu açık uçlu soruda oyuncuya 200 test senaryosundan sadece 120 tanesini çalıştırmaya yetecek zaman olduğu bildirilir ve önceliklendirme stratejisini açıklaması istenir. Aranan kavramlar risk tabanlı önceliklendirme, iş kritikliği, kullanıcı kullanım sıklığı, yasal uyumluluk gereksinimleri, hata geçmişi, kapsam etkisi ve şiddet eşlemesidir.

### 6.6. Test Yürütme Fazı

Bu faz bir kriz olayı ile başlar: kilit bir geliştirici hastalanır. Ardından test yürütme sırasında test senaryolarının yüzde kırkının başarısız olduğu ve teslim tarihine iki hafta kaldığı senaryosu sunulur. Doğru yaklaşım, başarısız test senaryolarını şiddetine göre önceliklendirmek, tüm hataları resmi olarak raporlamak ve kalan test çabasını yeniden planlamaktır. Küçük hataları bilinen sorun olarak işaretleyip devam etmek test bütünlüğünü ihlal eder.

### 6.7. Test Ortamı Sorunları Fazı

Test ortamının kararsız olduğu, testlerin bir çalıştırmada geçip diğerinde kod değişikliği olmadan başarısız olduğu bildirilir. Doğru yaklaşım, kararsız ortamda testi durdurmak, kök nedeni araştırmak ve ISO 29119'a göre kontrollü bir test ortamı oluşturmaktır.

### 6.8. Olay Yönetimi Fazı

Yayından bir hafta önce kimlik doğrulama modülünde kritik bir hata bulunur ve düzeltmesi üç gün sürecektir. Doğru yaklaşım, hatayı resmi olarak kaydetmek, kritik öncelik atamak, geliştirme ekibiyle koordine etmek ve düzeltmeden sonra yeniden test etmektir. Hatayı düzeltmeden yayınlamak profesyonel ve ISO standartlarını ihlal eder.

### 6.9. Olay Raporu Yazma Fazı

Bu açık uçlu soruda oyuncudan resmi bir olay raporunda bulunması gereken bilgileri listelemesi istenir. Aranan kavramlar hata özeti, şiddet ve öncelik, yeniden üretme adımları, beklenen ve gerçek sonuç, ortam detayları, ekran görüntüsü veya kanıt, atanan kişi ve durum takibidir.

### 6.10. İzleme ve Kontrol Fazı

Bu faz sunucu çökmesi kriz olayıyla başlar. Test kapsamının yüzde altmış iki olduğu, hata giderme verimliliğinin düşük olduğu ve üç gün kaldığı bildirilir. Proje yöneticisi durum raporu ister. Doğru yaklaşım, test kapsamı, şiddete göre hata sayıları, risk durumu ve gerçekçi yayın hazırlığı değerlendirmesi içeren şeffaf ve metrik tabanlı bir rapor sunmaktır. Her şeyin yolunda olduğunu söylemek ciddi bir profesyonel ihlaldir.

### 6.11. Test Tamamlama Kriterleri Fazı

Bu açık uçlu soruda oyuncudan testin tamamlandığını belirlemek için ölçülebilir kriterler tanımlaması istenir. Aranan kavramlar test kapsam eşiği, hata metrikleri, geçme oranı, risk değerlendirmesi, gereksinim kapsamı, paydaş onayı ve performans kriterleridir.

### 6.12. Yayın Kararı Fazı

Son fazda oyuncudan final metriklere dayanarak yayın kararı vermesi istenir. Doğru yaklaşım, objektif çıkış kriterlerine dayalı karar vermektir: Kalite 65 ve üzeri, Risk 45 ve altı, Test Kapsamı yüzde 60 ve üzeri ve açık kritik hata olmaması durumunda yayınlanabilir, aksi halde gecikme önerilir.

---

## 7. Sonuç Ekranı

Oyun sona erdiğinde oyuncunun performansına göre dört farklı sonuçtan biri gösterilir. Başarılı Yayın sonucu için kalitenin 65 ve üzeri, riskin 45 ve altı, kapsamın 60 ve üzeri olması ve toplam skorun 120 ve üzeri olması gerekir. Riskli Yayın sonucu kalitenin 50 ile 64 arasında veya riskin 46 ile 65 arasında olduğu ve skorun 75 ile 119 arasında olduğu durumlarda verilir. Geciken Yayın sonucu sürenin veya bütçenin 30 ve altına düştüğü ve skorun 45 ile 74 arasında olduğu durumlarda verilir. Proje Başarısızlığı sonucu ise kalitenin 50'nin altına veya riskin 70'in üzerine çıktığı ve skorun 45'in altında olduğu durumlarda verilir.

Sonuç ekranında yedi metriğin son değerleri renkli olarak gösterilir, toplam skor taban puan ve yeşil bölge bonusu olarak ayrıştırılır ve tüm fazlardaki kararlar bir günlük halinde listelenir. Oyuncu isterse oyunu tekrar oynayabilir.

---

## 8. Görsel Tasarım

Oyun koyu profesyonel bir tema kullanır. Ana arkaplan koyu lacivert, kart arkaplanları koyu gri tonlarındadır. Mavi ve mor gradyanlar vurgu renkleri olarak kullanılır. Yeşil olumlu geri bildirimi, kırmızı olumsuz geri bildirimi, sarı ise uyarı durumunu temsil eder.

Görsel efektler arasında arka planda sürekli hareket eden renkli yüzen parçacıklar, zamanlayıcıda süre azaldıkça başlayan nabız animasyonları, kriz olaylarında ekran titreme efekti, karar sonrası ekranda beliren ve yukarı kayarak kaybolan puan yazısı, peş peşe doğru cevaplarda sağ üstte beliren seri rozeti, modal pencerelerinde arka plan bulanıklaştırma efekti, butonlarda fare üzerine gelince ışık geçiş efekti ve metrik çubuklarında yumuşak geçiş animasyonları bulunmaktadır.

Bu efektlerin her biri yalnızca estetik amaçlı değil, aynı zamanda kullanıcıya geri bildirim sağlayan işlevsel unsurlardır.

---

## 9. Teknik Altyapı

Oyun tamamen HTML, CSS ve JavaScript kullanılarak geliştirilmiştir. Hiçbir framework veya kütüphane kullanılmamıştır. Tek harici bağımlılık Google Fonts üzerinden yüklenen Inter yazı tipidir ve bu olmadan da oyun çalışmaya devam eder. Tüm oyun mantığı, stiller ve içerik tek bir HTML dosyasında yer alır.

Açık uçlu soruların değerlendirilmesinde anahtar kelime eşleştirme algoritması kullanılır. Her sorunun önceden tanımlanmış anahtar kavramları ve bu kavramların eşanlamlıları bir dizi olarak saklanır. Oyuncunun girdiği metin küçük harfe dönüştürülür ve her kavramın terimlerinden herhangi birinin metinde geçip geçmediği kontrol edilir. Bu basit ama etkili yaklaşım, oyuncunun cevabındaki temel kavramları güvenilir bir şekilde tespit eder.

Oyun responsive tasarıma sahiptir ve masaüstü ile tablet ekranlarında düzgün çalışır. CSS Grid ve medya sorguları kullanılarak farklı ekran boyutlarına uyum sağlanır.

---

## 10. Eğitimsel Değer ve Sonuç

TestLab Crisis, ISO 29119 yazılım test standartlarının öğretiminde geleneksel yöntemlere güçlü bir alternatif sunar. Oyun, on iki farklı test konseptini gerçekçi senaryolar üzerinden işler ve oyuncuya her kararının sonucunu anında gösterir. Aktif öğrenme yaklaşımı sayesinde bilginin kalıcılığı artırılır. Oyunlaştırma unsurları olan zamanlayıcı, seri sistemi ve kriz olayları öğrenme motivasyonunu yükseltir. Farklı kararların farklı sonuçlara yol açması sayesinde oyun tekrar oynanabilir niteliktedir ve her seferinde farklı stratejiler denenebilir.

Özetle bu oyun, soyut ve karmaşık bir standardı somut, etkileşimli ve eğlenceli bir öğrenme deneyimine dönüştüren, teknik açıdan sade ama eğitimsel açıdan zengin bir uygulamadır.
