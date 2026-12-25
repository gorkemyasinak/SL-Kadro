# Kadrola — oyun planı

25 Aralık 2026 · taslak v2

## 1. Özet

Sekiz menajer (insan ya da bot) 2026-27 Süper Lig kadrolarından oyuncu seçerek kendi takımını kurar, ardından bu sekiz takım kısa bir turnuva oynar. Maçlar oynanmaz, simüle edilir; oyuncunun işi doğru kadroyu kurmak ve devre arasında taktiğini seçmektir. Sekiz takımlı bir gece yaklaşık 13 dakika sürer.

Önerdiğim ana kararlar:

| Konu | Öneri | Neden |
|---|---|---|
| Konumlandırma | Arkadaşlarla draft turnuvası: aynı çarktan oyuncu kapışıp karşı karşıya oynamak | Tek kişilik "çark çevir, kadro kur, simüle et" oyunları çok ve kolay kopyalanıyor (bölüm 2.1); bizi ayıran çok oyunculu taraf |
| Modlar | Arkadaş odasında turnuva (4 ya da 8 takım), herkese açık eşleşmede bire bir (rövanşlı iki maç), sonradan bota karşı | Turnuva arkadaş grubuyla en iyi çalışır; bire bir tek rakiple dolduğu için gerçek insanla hızlı eşleşir |
| Seçim (draft) biçimi | Kulüp çarkı: her turda sana bir kulüp düşer, o kulübün kadrosundan bir oyuncu alırsın | "Kadrolardan seçme" fikrinin en doğal hali; sekiz kişi aynı anda seçer, kimse sıra beklemez |
| Turnuva | 4'erli iki grup, ardından yarı final ve final; elenenler sıralama maçları oynar | Herkes 5 maç oynar, kimse erken elenip çıkmaz |
| Maç | 60-90 saniyelik simülasyon, devre arasında tek karar: taktik | Mobilde kısa oturum; online tarafı hafif ve hileye kapalı |
| Teknoloji | Expo (React Native) + TypeScript, Node sunucu, Postgres | Maç motoru tek dilde yazılır, hem telefonda (bota karşı) hem sunucuda (online) çalışır |
| Gerçek isimler | Prototipte isim var, logo ve fotoğraf yok; ticari yayından önce lisans ve hukuk görüşü | En büyük risk burada, bkz. bölüm 6 |

## 2. Şu anki durum: lig ve kadrolar

- 2026-27 sezonunda 18 takım var. Yeni gelenler Erzurumspor FK, Amed SK ve Çorum FK; düşenler Antalyaspor, Kayserispor ve Fatih Karagümrük.
- Lig devre arasında. Haber kaynaklarına göre lider Galatasaray (39 puan), ardından Beşiktaş (35) ve Trabzonspor (34) geliyor; Amed dördüncü, Eyüpspor son sırada. Kaynaklar arasında bir-iki puanlık farklar var, resmi cetveli doğrulamadım.
- Yabancı kuralı "10+4": A takım listesinde en fazla 14 yabancı, bunların en az 4'ü 2003 ve sonrası doğumlu. İlk 11'de yabancı sınırı yok.
- 18 takımın kadrosunu Wikipedia'dan çektim: 517 oyuncu (65 kaleci, 171 defans, 161 orta saha, 120 forvet), 247'si Türk, 270'i yabancı.
  - Okunur liste: `docs/kadrolar-2026-27.md`
  - Veri dosyası: `data/squads-2026-27.json`

Bu verinin sınırları:

- Kadrolar yaz transfer dönemi sonunu yansıtıyor (takıma göre 27 Ağustos - 4 Ekim 2026). Ocak 2027 transfer dönemi dahil değil; dönem kapanınca veri yenilenmeli.
- Wikipedia gönüllülerce düzenleniyor ve hata içerebiliyor. Örneğin Konyaspor'da Mostafa Mohamed defans, Galatasaray'da Roland Sallai defans olarak yazılmış. Mevkiler yalnızca dört geniş kategori (kaleci, defans, orta saha, forvet); sağ bek, stoper, kanat gibi ayrım yok.
- Oyuncu gücü (rating), yaş, boy gibi alanlar yok. Bunlar ayrıca üretilmeli (bölüm 5).

### 2.1 Benzer oyunlar: 38-0 türü

Haziran 2026'da 38-0.app adlı web oyunu (NBA için yapılmış 82-0.com'dan esinlenerek) viral oldu ve onlarca klonu çıktı. Çekirdek döngü bizim kulüp çarkıyla aynı: çark bir kulüp ve sezon getirir, o kadrodan bir oyuncu seçersin, 11 mevki dolunca oyun 38 maçlık sezonu simüle eder ve hedef namağlup bitirmektir. Bir klon İngiltere App Store oyun listesinde bir numaraya çıktı. Süper Lig sürümleri de var (38-0.online, futbolle.com). Bu bilgiler mağaza sayfalarına ve haberlere dayanıyor; oyunlar elle denenmedi.

| | 38-0 türü | Bu oyun |
|---|---|---|
| Rakip | Simüle edilen lig; çoğu sürüm tek kişilik | 8 menajer birbirine karşı |
| Oyuncu havuzu | Tüm zamanlar, efsaneler dahil | Yalnızca 2026-27 sezonu |
| Oyuncu paylaşımı | Çoğunda herkes aynı oyuncuyu alabilir | Bir oyuncu tek takımda |
| Hedef | Namağlup sezon | Kupa: grup, yarı final, final |
| Maç içi karar | Yok | Devre arası taktik kararı |

Sonuçlar: tek kişilik sürüm tek başına ayırt edici değil, bu yüzden arkadaş odası ilk sürümün merkezinde. Oyunun adı "38-0" ya da "34-0" benzeri olmamalı. Eski sezonların kadroları o oyunların cazibesinin bir parçası; sonradan eklenebilecek bir koz olarak not edildi.

## 3. Oyun akışı

### 3.1 Bir oturum

1. **Giriş.** Mod seç: arkadaş odası (turnuva), bire bir (herkese açık eşleşme ya da arkadaşa meydan okuma), sonradan bota karşı. Aşağıdaki adımlar turnuvayı anlatır; bire bir için bölüm 3.7.
2. **Lobi.** Sekiz koltuk dolar. Online'da 30 saniyede dolmayan koltuklara bot oturur, turnuva her zaman başlar.
3. **Diziliş seçimi.** 4-4-2, 4-3-3, 3-5-2, 4-2-3-1 gibi 5-6 hazır dizilişten biri. Diziliş, hangi mevkiden kaç oyuncu gerektiğini belirler.
4. **Draft.** 10 turda 11 oyuncu. Yedek yok. Her tur 20 saniye.
5. **Kadro düzeni.** 30 saniye: oyuncuların dizilişteki yerini ve taktiği (hücum, dengeli, savunma) son kez ayarla.
6. **Turnuva.** Grup maçları (3 maç), ardından yarı final ve final ya da sıralama maçları. Her tur bütün maçlar aynı anda oynanır.
7. **Sonuç.** Kupa, sıralama, maçın oyuncusu, puan ve paylaşılabilir kadro görseli.

### 3.2 Draft: kulüp çarkı

- Her turda her menajere farklı bir kulüp düşer. O kulübün kadrosu açılır, menajer boş mevkilerinden birine uyan bir oyuncuyu seçer.
- Aynı turda bir kulüp yalnızca bir menajere düştüğü için seçimler çakışmaz; sekiz kişi aynı anda seçer.
- Çift seçim hakkı: her menajerin draft boyunca tek hakkı vardır. Hakkını harcadığı turda o kulüpten iki oyuncu alır; yani takımda yalnızca bir kulüpten iki oyuncu bulunabilir. Hak son tura kadar kullanılmadıysa son turda çift seçim zorunlu olur, böylece herkes 10. turda 11 oyuncuyla bitirir.
- Bir oyuncu turnuvada yalnızca bir takımda olabilir. Kulübe senden önce gelen menajer yıldızı aldıysa sen kalanlardan seçersin.
- Adalet: dağıtım tam rastgele değil, dengeli bir çizelgeyle yapılır. 10 turda her menajer 10 farklı kulüp görür; dört büyükler (Galatasaray, Fenerbahçe, Beşiktaş, Trabzonspor) herkese birer kez düşer ve her menajer bazı kulüplere ilk, bazılarına geç gelir.
- Süre dolarsa sistem en uygun oyuncuyu otomatik seçer. Oyuncu bağlantıyı kaybederse yerine bot devam eder, döndüğünde takımını geri alır.
- Strateji buradan doğar: Galatasaray sana 2. turda düştüğünde forveti mi alırsın, kaleciyi mi? Sonraki kulüplerde iyi kaleci çıkacak mı?

Sonradan eklenebilecek çeşitler: yabancı sınırlı mod (ilk 11'de en fazla 6 yabancı gibi), yalnızca yerliler, bütçeli mod (her oyuncunun fiyatı var), kör mod (oyuncu güçleri gizli, futbol bilgisi konuşur).

### 3.3 Takım gücü

- Her oyuncunun 1-99 arası tek bir gücü ve asıl mevkisi olur. Oyuncuya sayı değil 1-5 nokta gösterilir (bölüm 5).
- Oyuncu mevkisinin dışında oynarsa ceza alır.
- Uyum bonusu: aynı ülkeden ya da aynı kulüpten yan yana oynayanlar küçük bonus getirir. Aynı kulüp bonusu yalnızca çift seçimle alınan tek ikilide oluşur. Havuzun yarısı Türk olduğundan milliyet bonusu, biraz daha düşük güçlü yerli oyuncuyu seçmeyi anlamlı kılar.
- Takımın dört hat gücü çıkar: kale, savunma, orta saha, hücum. Bir hatta ne kadar çok oyuncu varsa o hat o kadar güçlü olur; diziliş seçimi bu yüzden önemlidir.

### 3.4 Maç

Karar verildi (25 Aralık 2026).

**Sonuç nasıl çıkar**

- Orta sahası güçlü olan takım daha çok pozisyon bulur.
- Her pozisyonda hücum, rakibin savunması ve kalecisiyle karşılaşır; fark ne kadar lehteyse gol ihtimali o kadar artar.
- Şans payı hedefi: kadrosu belirgin biçimde daha iyi olan takım üç maçtan ikisini kazanır. Başlangıç değeridir; prototipte binlerce maçla ölçülüp oynayarak ayarlanacak. Maç başına ortalama 2,6-2,9 gol hedeflenir.
- Ev sahibi avantajı yok; turnuva tarafsız sahada.

**Oyuncunun kararları**

- Diziliş (drafttan önce): bir hatta ne kadar çok oyuncu varsa o hat o kadar güçlüdür. 3-5-2 çok pozisyon bulur, 4-3-3 pozisyonları daha iyi gole çevirir, 4-4-2 dengelidir.
- Taktik (maçtan önce ve devre arasında): hücum iki takıma da daha çok pozisyon, savunma iki takıma da daha az pozisyon verir; dengeli değişiklik yapmaz. Taktikler arasında gizli bir üstünlük sistemi yoktur, seçim yalnızca risk ayarıdır.
- Oyuncu değişikliği yoktur.

**Gösterim**

- Yaklaşık 75 saniye: ilk yarı 30, devre arası 10, ikinci yarı 30, sonuç 5 saniye.
- Goller, asistler, önemli kurtarışlar ve sarı kartlar oyuncu adlarıyla akar. Sarı kartın oyuna etkisi yoktur. Kırmızı kart, sakatlık ve sonraki maça taşınan ceza yoktur.
- Eleme ve sıralama maçları berabere biterse beşer penaltı, eşitlik sürerse seri atışlar; kaleci ve atıcıların gücü biraz etkiler. 10-15 saniyede gösterilir.
- Her maçın sonunda sonucu açıklayan tek cümle gösterilir (örnek: "Orta sahada üstündün ama rakibin kalecisi maçı çevirdi").

**Teknik not:** aynı başlangıç değeri (seed) her zaman aynı maçı üretir. Online'da maçı sunucu oynatır, telefon yalnızca gösterir; hile yolu kapanır.

### 3.5 Bota karşı ve online

| | Bota karşı | Online |
|---|---|---|
| Rakipler | 7 bot, üç zorluk seviyesi | Gerçek oyuncular, eksik koltuklara bot |
| İnternet | Gerekmez | Gerekir |
| Maç motoru | Telefonda çalışır | Sunucuda çalışır |
| Süre baskısı | İstenirse kapatılır | Her adımda sayaç |
| Kopma | Oyun kaldığı yerden sürer | Bot devralır, oyuncu geri dönebilir |

Arkadaşlarla özel oda bence en önemli online özellik: sekiz kişilik rastgele lobi doldurmak yeni bir oyunda zordur, arkadaş grubu ise kendi lobisini getirir.

### 3.6 Arkadaş odası kuralları

- **Oda.** 2 ile 8 kişi arası. Kurucu 4 ya da 8 takım seçer ve turnuvayı başlatır. Boş koltuklara bot oturur. Turnuva başladıktan sonra yeni kişi katılamaz.
- **Gruplar.** İnsanlar gruplara eşit dağıtılır; örneğin 4 arkadaş ve 4 botla her grupta 2 arkadaş olur.
- **Kimse erken elenmez.** 8 takımda gruptan çıkamayanlar 5-8'incilik için oynar, yarı finali kaybedenler üçüncülük maçı yapar; herkes 5 maç oynar ve turnuva 1'den 8'e sıralamayla biter. 4 takımda herkes herkesle oynar, ardından final ve üçüncülük maçı gelir; herkes 4 maç oynar.
- **Beraberlik.** Grup maçı berabere bitebilir. Eleme ve sıralama maçlarında uzatma yok, doğrudan penaltılar. Grupta eşitlik sırası: puan, averaj, atılan gol, aralarındaki maç, kura.
- **Kopma.** Bağlantısı kopan oyuncunun yerine bot geçer; oyuncu döndüğünde takımını geri alır.
- **Atışma.** Serbest yazışma yok, tek dokunuşla gönderilen hazır tepkiler var. Serbest sohbet küfür ve şikâyet denetimi gerektirir.
- **Rövanş.** Turnuva bitince aynı odada yeni çark başlatılabilir. Oda gecenin skorunu tutar: kim kaç kupa aldı.
- **Süre.** 8 takımlı bir gece yaklaşık 13 dakika: draft 3,5, kadro düzeni yarım, maçlar 9 dakika.
- **İlk sürümde yok:** seyirci modu.

### 3.7 Bire bir

Karar verildi (25 Aralık 2026).

- **Biçim.** İki menajer, rövanşlı iki maç. Toplam skora bakılır, eşitlikte penaltılar. Tek maç şansa fazla açık olduğu için iki maç seçildi.
- **Draft.** İki menajer de aynı 10 kulübü ters sırayla görür: beşine biri, beşine diğeri önce gelir. Dört büyüklerin ikisinde ilk seçim bir tarafta, ikisinde diğer taraftadır. Tek çift seçim hakkı burada da geçerlidir.
- **Süre.** Yaklaşık 7 dakika: draft 3,5, kadro düzeni yarım, iki maç 2,5 dakika.
- **Eşleşme.** Herkese açık eşleşme çıkışta yalnızca bire birdir. Oyuncu tabanı ikiye bölünmesin diye herkese açık turnuva kuyruğu, oyuncu sayısı yettiğinde açılacak. Rakip bulunamazsa bot gelir ve bot olarak etiketlenir.
- **Arkadaşa meydan okuma.** Bir arkadaşa doğrudan bire bir daveti gönderilebilir; sonuç ikili rekabet kaydına işlenir.
- **Kademe.** Kademe puanı herkese açık bire bir sonuçlarından gelir.

### 3.8 Geri dönme nedeni

Karar verildi (25 Aralık 2026). İki kaynak var: arkadaşlar arasındaki rekabetin kaydı ve herkese açık bire bir sonuçlarından doğan sıralama.

**Arkadaş tarafı**

- Takım kimliği: ilk açılışta takım adı ve renk seçilir, üyelik istenmez. Tabloda ve maçta bu ad görünür.
- Ekip: birlikte oynanan grup kaydedilir, tek dokunuşla aynı ekiple yeni turnuva açılır. Ekibin ezeli tablosu (kim kaç kupa aldı, kim kaç kez sonuncu oldu) ve ikili rekabet kaydı tutulur.
- Davet bildirimi: bir arkadaş oda açtığında bildirim gelir. Başka bildirim varsayılan olarak kapalıdır.
- Paylaşım: kadro kartı ve ekip tablosu tek dokunuşla paylaşılır.

**Bire bir tarafı**

- Kademe: herkese açık bire bir eşleşmeyi kazanınca puan kazanılır, kaybedince kaybedilir; puan kademeyi belirler. Kademe adlarında lig markaları kullanılmaz.
- Genel sıralama: en iyiler listesi, oyuncunun kendi sırası ve arkadaşlarının sırası.
- Arkadaş odası turnuvaları ve arkadaşa meydan okumalar kademe puanını etkilemez; aksi halde arkadaşlar birbirine puan kazandırabilir.
- Botlar eşleşmede de bot olarak etiketlenir.

**Ortak**

- Geçmiş: arkadaş odası turnuvaları ve bire bir eşleşmelerin hepsi profilde görünür (tarih, sonuç, kadro).
- Profil istatistikleri: kupalar, en çok seçilen oyuncu, en çok gol atan oyuncu.
- Rozetler: "Dört büyüksüz şampiyon", "Yalnızca yerlilerle kupa", "Namağlup kupa" gibi kendine zorluk koyduran hedefler.
- Hesap bağlama: misafir başlanır; kayıtlar kaybolmasın diye sonradan Apple ya da Google hesabına bağlanır.

**Yapılmayacaklar:** enerji ya da can sistemi, kart toplama ve sandık açma, güç satan öğeler.

### 3.9 Arayüz taslağı

Yedi ekranlık ilk taslak (ana ekran, lobi, kulüp çarkı, kadro, maç, turnuva, sonuç) tasarım tuvalinde: https://claude.ai/artifact/MWywMvPwv9vbzzCr61VMPP (bağlantı yalnızca hesap sahibine açıktır). Taslaktaki oyuncu güçleri, puanlar ve skorlar örnek değerlerdir.

## 4. Teknik mimari

```
packages/engine   Saf TypeScript: draft kuralları, takım gücü, maç simülasyonu, turnuva, botlar
packages/data     Kadro ve güç verisi, veri üretim betikleri
apps/mobile       Expo (React Native) uygulaması: iOS, Android, test için web
apps/server       Node + Colyseus: odalar, eşleşme, sayaçlar, yeniden bağlanma
```

- **Neden TypeScript her yerde:** maç motoru bir kez yazılır; bota karşı modda telefonda, online modda sunucuda aynı kod çalışır. İki ayrı dilde iki motor yazıp eşitlemeye çalışmak bu projedeki en pahalı hata olurdu.
- **Neden Unity değil:** oyun kart ve liste ekranlarından oluşuyor, sahada koşan oyuncu yok. Unity gereksiz ağırlık getirir.
- **Flutter** da arayüz için eşit derecede iyi bir seçenek; tek eksisi motoru sunucuda da çalıştırmak için Dart sunucu gerektirmesi. Flutter tecrüben varsa onu seçeriz.
- **Sunucu:** oda başına tek süreç içi durum, WebSocket. Oyun sayaçlı ve sıra tabanlı olduğu için trafik hafif. Kalıcı veri (hesap, sıralama, maç geçmişi) Postgres'te.
- **Kimlik:** misafir girişle başla, Apple ve Google girişi sonradan bağlanır.
- **Veri paketi:** kadro ve güç verisi uygulamaya gömülmez, sürüm numaralı paket olarak sunucudan iner. Transfer dönemi güncellemesi mağaza onayı beklemeden yayınlanır ve isimler gerektiğinde tek yerden değiştirilebilir.
- **Derleme:** iOS için Apple Developer hesabı (yılda 99 dolar), Android için Google Play hesabı (bir kerelik 25 dolar). iOS derlemesi Expo'nun bulut servisiyle (EAS) yapılır, Mac şart değil.

### 4.1 Kim ne yapacak

Proje sahibi kod yazmıyor; bütün kodu Claude yazar. Bu, bazı seçimleri değiştirir:

- **Sunucu bakım gerektirmemeli.** Kendi yönettiğimiz bir sunucu yerine, güncellemeyi ve ölçeklemeyi kendisi yapan yönetilen bir servis seçilecek. Adaylar Faz 2 başında güncel belgeleriyle karşılaştırılacak; motor bu seçimden bağımsız yazılır.
- **Denemek için kurulum gerekmemeli.** İlk prototipler telefonda bir bağlantıdan açılacak; komut satırı ya da geliştirici aracı gerekmeyecek. Mağaza öncesi sürümler TestFlight ve Android iç test bağlantısıyla dağıtılacak.
- **Proje sahibinin işleri:** oyunu deneyip geri bildirim vermek, tasarım ve kural kararları, arkadaşlarla test, hesaplar (Apple Developer, Google Play, Expo, sunucu servisi) ve ödemeleri, lisans için avukat ve FIFPRO görüşmesi.

## 5. Veri ve oyuncu güçleri

- **Kadro kaynağı.** Prototip için eldeki Wikipedia verisi yeterli. Yayın için ücretli bir veri servisi daha doğru olur: Sportmonks'un aylık 29 avroluk giriş paketi Süper Lig kadrolarını (mevki, forma numarası, sezon istatistikleri) içeriyor. Oyunda kullanım koşullarını servisin sözleşmesinden doğrulamak gerekiyor; bunu henüz yapmadım.
- **Güçler (karar, 25 Aralık 2026).**
  - Her oyuncunun tek bir gücü olur (1-99). Hız, şut, pas gibi ayrı özellikler yok.
  - Oyuncu sayıyı görmez, 1-5 nokta görür. Kabaca dağılım: 5 nokta yaklaşık 15 oyuncu, 4 nokta 60, 3 nokta 180, gerisi 1-2 nokta. Aynı seviyedeki oyuncuları ayırt etmek futbol bilgisine kalır.
  - İlk liste Claude tarafından hazırlanır, proje sahibi dört büyükleri ve tuttuğu takımı gözden geçirir. Sınır: Claude'un bilgisi 2026 ortasına kadar; bu sezonun formunu ve yaz transferlerinin yeni takımlarındaki performansını yansıtmaz.
  - Yayından önce güçler ücretli veri servisinin maç istatistikleriyle gerçek performansa göre ayarlanır. EA gibi oyunların değerleri kopyalanmaz.
- **Mevki.** İlk sürümde dört kategori kalır (kaleci, defans, orta saha, forvet). Wikipedia'daki bariz mevki hataları ilk güç listesiyle birlikte düzeltilir.
- **Sonrası için fikir.** Her Süper Lig haftasından sonra o hafta parlayan oyunculara geçici "formda" işareti. Oyunu gerçek sezona bağlar; ilk sürümde yok.
- **Güncelleme takvimi.** Her transfer dönemi sonunda bir güncelleme (ilki Ocak-Şubat 2027), hatalar arada düzeltilir; sezon sonunda 2027-28 paketi.

## 6. Riskler

1. **İsim ve marka hakları (en büyük risk).** Futbolcu isimlerinin ticari bir oyunda kullanımı kişilik hakkı konusudur; büyük oyunlar bunu FIFPRO'nun toplu lisansıyla çözer ve FIFPRO küçük geliştiricilerin başvurusunu da kabul ediyor. Kulüp isimleri, armalar, formalar ve "Süper Lig" adı ayrıca tescilli markalardır. Apple da üçüncü taraf içerik için hak belgesi isteyebilir. Önerim:
   - Armayı, formayı ve oyuncu fotoğrafını hiç kullanma; kulüpleri şehir adı ve genel renklerle göster.
   - Uygulama adında "Süper Lig" geçmesin.
   - Prototip ve kapalı beta gerçek isimlerle ilerlesin; ticari yayından önce bir fikri mülkiyet avukatına danış ve FIFPRO ile Türkiye Profesyonel Futbolcular Derneği'ne lisans için yaz.
   - Mimari isimleri veri paketinde tuttuğu için, lisans çıkmazsa isimler değiştirilebilir ya da kullanıcı kendi paketini yükleyebilir.
   
   Bu hukuki görüş değildir; Türk hukukundaki somut durumu araştırmada doğrulayamadım.
2. **Online doluluk.** Sekiz gerçek oyuncu bulmak ilk aylarda zor olur. Bot doldurma ve özel odalar bunun için var.
3. **Denge.** Dört büyüklerin oyuncuları ezici olursa draft tek boyutlu kalır. Dengeli dağıtım, uyum bonusu ve mevki cezası buna karşı; binlerce simüle turnuvayla ölçülecek.
4. **Para ödülü.** Türkiye'de bahis ve şans oyunu mevzuatı sıkı; gerçek para ya da paraya çevrilebilir ödül olmamalı.
5. **Ayırt edicilik.** Çekirdek döngü yaygın ve bir gecede kopyalanabiliyor (bölüm 2.1). Kalıcı fark çok oyunculu deneyimin kalitesinden gelmeli: oda kurmanın kolaylığı, kopmaya dayanıklılık, draft sırasındaki gerilim.
6. **Veri doğruluğu.** Yanlış takımda görünen oyuncu güveni hızla düşürür; yayın öncesi kadrolar ikinci bir kaynakla karşılaştırılmalı.

## 7. Yol haritası

Süreler kaba tahmindir. Kodu Claude yazdığı için asıl belirleyici, proje sahibinin deneme, geri bildirim ve hesap açma hızı olacak.

| Faz | İçerik | Çıktı | Süre |
|---|---|---|---|
| 0. Veri | Kadro verisi (hazır), oyuncu güçlerinin ilk listesi ve proje sahibinin gözden geçirmesi | Sürümlü veri paketi | 1 hafta |
| 1. Motor | Draft, takım gücü, maç simülasyonu, turnuva, botlar; denge testleri | Telefonda bir bağlantıdan açılan, bota karşı oynanabilir sade prototip | 2-3 hafta |
| 2. Arkadaş odası | Uygulama ekranları ve sunucu birlikte: oda kodu, davet, 4 ya da 8 takım, bot doldurma, yeniden bağlanma | TestFlight ve Android iç test sürümü; arkadaşlarla baştan sona turnuva | 5-7 hafta |
| 3. Bire bir ve kademe | Herkese açık bire bir eşleşme (rövanşlı iki maç), arkadaşa meydan okuma, kademe puanı, genel sıralama, geçmiş | Tanımadığın oyuncularla bire bir ve sıralama | 2-3 hafta |
| 4. Tek kişilik modlar | Bota karşı (internetsiz) ve günün çarkı; aynı ekranlar ve motor kullanılır | Bota karşı tam oyun, günlük ortak sıralama | 1-2 hafta |
| 5. Yayın | Profil, analitik, gelir modeli, mağaza hazırlığı, lisans durumu | Mağaza yayını | 2-3 hafta |

İlk test sürümü yalnızca arkadaş odasını içerir; mağazaya çıkan ilk sürümde herkese açık bire bir eşleşme de bulunur, çünkü oyunu tek başına indiren biri arkadaşlarını beklemeden oynayabilmelidir (25 Aralık 2026).

Sıra 24 Aralık 2026'da değişti: arkadaş odası tek kişilik sürümün önüne alındı (gerekçe bölüm 2.1). Bedeli, ilk test sürümünün sunucuyu da gerektirmesi ve bu yüzden birkaç hafta daha geç gelmesi. Geliştirme sırasında ekranlar yerel botlarla da çalışacağı için bota karşı mod Faz 4'te az ek işle çıkar.

Faz 1 arayüz gerektirmediği için en hızlı öğreten adım: oyunun eğlenceli olup olmadığı, draftın dengeli olup olmadığı orada görülür.

## 8. Gelir modeli ve maliyetler

Karar verildi (25 Aralık 2026). İlk hedef kâr değil, masrafı çıkarmaktır.

**Gelir**

- Reklam: tam ekran reklam yalnızca doğal molalarda gösterilir; turnuvada sonuç ekranından sonra, bire birde her eşleşmenin (iki maçın) sonunda. Draftta ve maçta reklam yoktur. İlk kez oynayan biri ilk oturumunda reklam görmez; iki reklam arasında en az birkaç dakika olur.
- Reklamsız paket: tek seferlik satın alma. Ev sahibi reklamsızsa odasındaki herkes o turnuvada reklam görmez.
- Görsel paketler: takım arması, kadro kartı temaları, hazır tepki paketleri.
- Veri görüldükten sonra değerlendirilecekler: yalnızca görsel ödüllü sezonluk bilet, abonelik.
- Yapılmayacaklar: oyuncu ya da güç satışı, sandık, enerji sistemi.

**Reklam geliri tahmini.** Türkiye için bulunan tahmin, tam ekran reklamda bin gösterim başına yaklaşık 1,10 dolar; ölçülmüş bir Türkiye verisi değil, bir hesaplama sitesinin ülke grubu tahmini. Kişi başı günde 2 reklam varsayımıyla 1.000 günlük oyuncu ayda yaklaşık 65 dolar, 10.000 günlük oyuncu yaklaşık 650 dolar getirir. Satın alma oranları bilinmiyor; yayından sonra ölçülecek.

**Bir kerelik ve yıllık maliyetler**

| Kalem | Tutar | Not |
|---|---|---|
| Apple Developer | Yılda 99 dolar | Test sürümü için gerekli |
| Google Play | Bir kerelik 25 dolar | |
| Marka başvurusu | 2.820 TL, tescilde 7.010 TL | 2026 tarifesi; Ekim 2026'da değişiklik yapılmış, ödemeden önce doğrulanmalı |
| Alan adı | Yılda 10-15 dolar | Tahmin |
| Avukat görüşmesi | Bilinmiyor | |
| FIFPRO lisansı | Bilinmiyor | Sorulacak |

**Aylık maliyetler**

| Kalem | Tutar | Not |
|---|---|---|
| Sunucu | Küçük ölçekte birkaç dolar ile 25 dolar arası | Tahmin; servis seçilince netleşir |
| Veri servisi | 29 avro | Yayına yakın gerekir |
| Expo | Ücretsiz | Ayda 15 iOS ve 15 Android derlemesi; yetmezse 19 dolar |

Yayına yakın aylık masraf kabaca 40-75 dolar. Mağaza payı: Apple yılda 1 milyon doların altında kazananlardan yüzde 15 alır; Google'ın güncel şartı doğrulanmadı.

**Sıralama.** Kapalı test ve ilk haftalar reklamsız ve ücretsizdir. Reklam ve satın almalar avukat görüşmesinden sonra açılır, çünkü gelir başladığı an lisans sorusu ciddileşir. Gelir açılmadan önce vergi kaydı ya da şirket gerekip gerekmediği bir mali müşavire sorulmalıdır.

## 9. Kararlar

**Açık**

- Gerçek isimler: prototipte gerçek isimlerle ilerleyip lisansı yayın öncesine bırakmak öneriliyor; proje sahibi henüz açıkça onaylamadı.
- Kadrola adı için marka tescili, mağaza adı ve alan adı kontrolü yapılmadı.
- Sunucunun nerede çalışacağı Faz 2 başında seçilecek (bölüm 4.1).

**Verilen kararlar**

| Konu | Karar | Tarih | Bölüm |
|---|---|---|---|
| Draft | Kulüp çarkı, 11 oyuncu ve 10 tur, tek çift seçim hakkı; yedek yok | 25 Aralık 2026 | 3.2 |
| Maç | Simülasyon; devre arasında tek karar taktik, oyuncu değişikliği yok | 24-25 Aralık 2026 | 3.4 |
| Teknoloji | Uygulama ve motor için Expo ve TypeScript | 24 Aralık 2026 | 4 |
| Kapsam sırası | Önce arkadaş odası, sonra bire bir ve kademe, sonra bota karşı ve günün çarkı | 24-25 Aralık 2026 | 7 |
| Oyunun adı | Kadrola | 24 Aralık 2026 | |
| Arkadaş odası kuralları | Sıralama maçları, penaltılar, hazır tepkiler, rövanş | 25 Aralık 2026 | 3.6 |
| Oyuncu güçleri | Tek güç, 1-5 nokta olarak gösterilir; ilk liste Claude'dan, gözden geçirme proje sahibinden | 25 Aralık 2026 | 5 |
| Bire bir | Rövanşlı iki maç; herkese açık eşleşme çıkışta yalnızca bire bir | 25 Aralık 2026 | 3.7 |
| Geri dönme nedeni | Ekip kayıtları ve bire bir kademesi | 25 Aralık 2026 | 3.8 |
| Gelir modeli | Mola reklamı, reklamsız paket, görsel paketler; güç satışı yok | 25 Aralık 2026 | 8 |

## Kaynaklar

- Takımlar ve puan durumu: [en.wikipedia.org — 2026–27 Süper Lig](https://en.wikipedia.org/wiki/2026%E2%80%9327_S%C3%BCper_Lig), [gzt.com](https://www.gzt.com/spor/super-lige-hangi-takimlar-cikti-super-lige-cikan-ve-kume-dusen-takimlar-2026-4226804), [taskoprugazetesi.com](https://www.taskoprugazetesi.com/super-lig-puan-durumu-zirvede-kim-var/16701), [milliyet.com.tr](https://www.milliyet.com.tr/galeri/super-ligde-ilk-devre-sona-erdi-iste-super-ligde-zirve-yarisi-ve-dusme-hattinda-son-durum-7726604)
- Yabancı kuralı: [posta.com.tr](https://www.posta.com.tr/spor/tff-super-ligdeki-yabanci-kuralini-resmen-duyurdu-2995090), [sporx.com](https://www.sporx.com/tff-yabanci-oyuncu-kurali-nedir-guncel-sezonda-nasil-uygulaniyor-SXHBQ1171695SXQ)
- Veri servisi: [sportmonks.com — fiyatlar](https://www.sportmonks.com/football-api/plans-pricing), [sportmonks.com — Süper Lig](https://sportmonks.com/football-api/super-lig-api)
- Lisans: [fifpro.org — ticari lisans](https://www.fifpro.org/who-we-are/commercial), [fordhamiplj.org](https://fordhamiplj.org/2021/11/11/fifa-how-does-the-most-successful-sports-video-game-obtain-player-i-rights/), [freshfields.com](https://www.freshfields.com/en/our-thinking/blogs/technology-quotient/foul-play-ibrahimovic-and-the-role-of-digital-likeness-in-sports-video-games-102gpgj)
- 38-0 türü: [mobilegamer.biz — 38-0-0](https://mobilegamer.biz/the-uks-number-one-ios-game-38-0-0-was-built-overnight-by-an-amateur-using-claude-code/), [mobilegamer.biz — 38-0](https://mobilegamer.biz/38-0-is-the-second-amateur-made-football-drafting-game-to-break-into-the-uk-app-store-top-ten/), [38-0.online](https://38-0.online/online), [futbolle.com](https://futbolle.com/38-0)
- Maliyet ve gelir: [expo.dev — fiyatlar](https://expo.dev/pricing), [Apple — Small Business Program](https://developer.apple.com/app-store/small-business-program/?page=2), [turkpatent.gov.tr — marka ücretleri](https://www.turkpatent.gov.tr/en/trademark-fees), [appadrevenue.com — ülkelere göre reklam fiyatları](https://www.appadrevenue.com/guides/mobile-ad-ecpm-by-country), [Cloudflare — Durable Objects fiyatları](https://developers.cloudflare.com/durable-objects/platform/pricing)
- Benzer draft modları: [ea.com — FC Mobile Drafts](https://www.ea.com/sports/news/drafts-deep-dive), [ea.com — Madden Draft Champions](https://www.ea.com/en-us/news/madden-nfl-25-draft-champions)
