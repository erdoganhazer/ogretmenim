# Süreç günlüğü — web taşıma

## 10.11.2026 — Aşama 2: motor tarayıcıya taşındı
- `planlayici.js`: planlayici.py birebir. 2.700 rastgele senaryoda Python ile fark 0 (Python `//` bölmesi için `pyFloorDiv`).
- `rapor.js`: rapor.py birebir. 2.800 senaryoda fark 0. Python `"%.1f"` yarıda çifte yuvarlar (1,25 → 1,2) — `f1` bunu taklit eder.
  rapor.py'de hata bulundu: not temalarında "isteksiz" kodunun önerisi `isteksizlik` anahtarında; bu tema en sık çıkınca rapor çöküyordu. Web sürümünde düzeltildi.
- `cekirdek.js`: motor.py'nin veri kuralları (koleksiyon CRUD, veli/öğrenci yetkileri, doğrulamalar, ödev kaynak listesi), plan işlemleri, plan özeti, rapor üretimi,
  gelişim/istatistik/yazılı/kelime özetleri, oyun geçmişi, sınıf atlama ve /api yönlendiricisi. Karşılaştırmalı test motor.py'yi HTTP'siz, sabit saat ve sıralı kimlikle
  çalıştırıp her adımda yanıtı ve tüm veriyi karşılaştırır: ~6.000 rastgele adımda fark 0.
- İşlem günlüğü ve alıştırma kayıtları dosya yerine veri nesnesinin içinde (`gunluk`, `alistirmalar`).
- Hata olan istekte veri işlem öncesine döner (eski motorda bellekte yarım kalabiliyordu).
- `depo.js`: veri şimdilik tarayıcının deposunda (IndexedDB); app.js'deki `api()` artık sunucuya değil tarayıcıdaki motora gidiyor. Firestore bağlantısı 3. aşamada.
- Web'de olmayacaklar (sunucu gerektiriyordu): eşitleme, güncelleme, ağ, yedek klasörü, müzik klasörü, fotoğraf/ek yükleme. Giriş ekranı gelince veli.js yerine hesaplar.

## 10.11.2026 — Aşama 3: giriş, roller, bulut
- Firebase projesi: `ogretmenim-d0524` (Spark). Ayar: `web/js/firebase_ayar.js`. SDK npm'den paketlendi: `web/js/vendor/firebase.js` (araclar/fb; CDN'e bağlı değil, çevrimdışı çalışır).
- Hesaplar kullanıcı adı + şifre. Firebase'de sahte e-posta (`<ad>.<sürüm>@ogretmenim.example.com`); `girisler/{ad}` kullanıcı adını e-postaya çevirir.
- Roller: yönetici (veli yetkisi + hesap yönetimi), veli (atandığı öğrenciler), öğrenci. `kisiler/{id}`, `uidler/{authUid}`.
- İlk açılışta hiç yönetici yoksa giriş ekranı "yönetici hesabını oluştur" olur (`sistem/kurulum` bir kez yazılır).
- Şifre sıfırlama: ücretsiz planda başkasının şifresi değiştirilemediği için yönetici kişiye yeni giriş hesabı açar, eskisinin bağını keser; veri aynı kalır.
- Veri modeli: `ogrenciler/{oid}` ana belge + kayıt başına belge (`odevler/`, `dersler/`, …, `ders_notlari/`), `plan/ayarlar`, `plan_gun/{tarih}`,
  `alistirmalar/{gün}` ve `gunluk/{gün}` (yalnız eklenir). Çeviri: `web/js/motor/parcala.js` (gidiş-dönüş testi: test/parcala_test.js).
- Eşitleme (`Bulut.Esitleyici`): her istekten sonra yalnız değişen belgeler toplu yazılır; başka cihazdaki değişiklik anında gelir. Firestore yerel önbelleğiyle internetsiz çalışır.
- Kurallar `firestore.rules`; testleri `test/kurallar` (emülatör ister; GitHub Actions'ta `kurallar.yml` çalıştırır — buradaki ortam Google'a bağlanamıyor).
- Arayüz denemesi sahte Firebase ile (test/sahte_firebase.js): kurulum → öğrenci ve veli hesabı → veli ödev girer → öğrenci girer, velinin ödevini değiştiremez, "yaptım" diyebilir, gelişimi göremez.
- Eski veli şifresi (PIN) penceresi devre dışı; yetki oturumdan gelir (giris.js).

## 10.11.2026 — Depo ve yayın
- Proje `erdoganhazer/ogretmenim` deposuna yüklendi. Web: `yayin.yml` main'deki `web/` klasörünü GitHub Pages'e yayınlar (Settings › Pages › Source: GitHub Actions gerekir).
- `kurallar.yml`'e `yayinla` işi eklendi: testler yeşilse ve dal main ise `firebase deploy --only firestore:rules` (`FIREBASE_SERVICE_ACCOUNT` sırrı, google-github-actions/auth).
  Artık kuralları konsola elle yapıştırmak gerekmiyor; `firebase.json` değişikliği de iş akışını tetikler.

## 10.11.2026 — Telefon ve tablet görünümü
- `tema.css` sonuna iki blok: ≤1023 px'te sayfa doğal kayar (eskiden gövde sabit yükseklikteydi, içerik kesiliyordu), üst şerit yapışkan ve sığar,
  ana sekmeler alt gezinme çubuğuna iner; ≤760 px'te tüm ızgaralar tek sütun, pencereler ekran genişliğinde, oyun/sınav penceresi tam ekran.
- `index.html`: sekme yazıları simge + ad olarak ayrıldı (`.sk-ikon`, `.sk-ad`); Sınav provası düğmesi telefonda yalnız simge.
- Denetim: sahte Firebase ile 360, 390, 820, 1024, 1280 px'te tüm sayfalar ve 8 dersin oyunları açıldı; yatay taşma yok, masaüstü görünümü aynı.

## 10.11.2026 — Giriş "network-request-failed" düzeltmesi
- Neden: `guvenlik.js` (eski yerel motor için) bütün fetch isteklerine `X-OgretmeniM` başlığı ekliyordu. Firebase Auth bu başlığa CORS izni vermediği
  için tarayıcı isteği kesiyordu (Firestore fetch kullanmadığı için etkilenmedi). Artık başlık yalnız aynı kaynağa giden isteklere ekleniyor.
- Doğrulama: gerçek Firebase'e, var olmayan hesapla giriş denemesi — eski kod `auth/network-request-failed`, yeni kod `auth/invalid-credential`.
- Not: sahte Firebase ile yapılan arayüz denemeleri bunu yakalayamaz; giriş akışı gerçek projeyle de denenmeli.

## 10.11.2026 — Aşama 5: yüklenebilir uygulama (PWA)
- `manifest.webmanifest` (ad her yerde ÖğretmeniM), simgeler `img/uygulama-*.png` (maskable dahil), iPhone için `apple-touch-icon` ve meta etiketleri.
- `sw.js`: yayında sürüm + dosya listesiyle damgalanır; sitenin dosyalarını önbelleğe alır, Firebase'e dokunmaz; eski önbelleği siler.
  Yerelde damgasız olduğu için hiçbir şey önbelleğe almaz.
- `js/uygulama.js`: kayıt, yeni sürümde kendiliğinden yenileme (açık pencere varken beklenir), "📲 Uygulamayı yükle" (Android/masaüstü yükleme
  penceresi, iPhone'da adım adım yardım).
- Denendi: manifest okunuyor, 66 dosya önbellekte, internet kesikken uygulama açılıyor, yeni sürüm yayınlanınca önbellek değişip sayfa yenileniyor,
  iPhone görünümünde yardım penceresi açılıyor.

## 12.11.2026 — Toparlama: çelişkiler, roller, ders sayfası, aktarım, bildirim
- **Çelişkiler giderildi:** öğrenci not/ortalama görmez (notlar `sinav_notlari/{id}` ayrı belgede, kural yalnız veliye açık; `Parcala` etkinlikten
  ayırır, birleştirirken geri koyar). Konu Defteri, müzik, ödev ekleri, eski eşitleme/güncelleme/yedek/PIN panelleri kalktı
  (defter.js, disari.js, muzik.js, baglanti.js silindi). Profil fotoğrafı 256 px JPEG olarak profilde. Boş rapor anlamsız cümle kurmuyor.
- **Önemli hata:** mini oyunlar ve Cevap Kontrol sonuçlarını `fetch("/api/alistirma")` ile gönderiyordu; web'de bu adres yok, sonuçlar
  kaybediliyordu. Artık `api()` ile motora gidiyor. Yazılı içeriği de `/hazirlik/...` mutlak yolla aranıyordu (Pages alt klasöründe 404); göreli yapıldı.
- **İçerik paketleri:** `hazirlik/paketler.json` katalog; `yazili1.json` paketi `yazili-5-2026-d1-y1`. Öğrencinin ana belgesinde `icerik.paketler`;
  Hesapları yönet › öğrenci › İçerik paketleri. Atanmamış öğrencide yazılı hazırlık ve otomatik yazılı tarihleri yok. Ana belge `merge` ile yazılır.
- **Roller:** `body.veli-modu` / `.yalniz-veli` / `.yalniz-ogrenci`. Öğrenci: Bugün · Çalışma Masam · Öğren · Derslerim · Defterim.
  Veli: Özet · Dersler · Rapor (+ Ayarlar). Veli girişinde Özet açılır.
- **Ders sayfası** (`ders_sayfa.js`): sınavlar (velide notlu), kaynaklar, ders saatleri, yazılıya hazırlan, Notlarım (`ders_notlari`; öğrenci yazar, veli okur).
- **Veli Özet** (`veli_ozet.js`): durum şeridi, senden beklenenler (aynı türden çoksa tek satır), hızlı giriş, son 7 gün, yaklaşan sınavlar + hazırlık, son notlar.
  "Haberim var" → `ogrenciler/{oid}/veli/bilinen` (o gün tekrar çıkmaz; bildirime de gitmez).
- **Öğrenci dosyası** (`ogrenci_dosyasi.js`, `Motor.disaAktar/iceAktar`): biçim `ogretmenim-ogrenci-dosyasi` v1. Eski yedek .zip (fflate) ya da dosya.
  Önce deneme raporu; uygulamadan önce mevcut veri indirilir. Eşleştirme kimlik, yoksa doğal anahtar; ikinci yükleme hiçbir şey eklemez (test/ice_aktar_test.js).
  Konu Defteri + ekler arşivi tek HTML (fotoğraflar gömülü). Ayarlar › Sınıf › "Dersleri sınıflar arasında taşı".
- **Bildirimler:** istemci `bildirim.js` (FCM token, cihaz `kisiler/{ben}/cihazlar`, tercih `kisiler/{ben}/ayar/bildirim`); `sw.js` push + "Haberim var" eylemi;
  sunucu `araclar/bildirim/gonder.mjs` (firebase-admin) ve kurallar `uyarilar.mjs` (veli Özet'iyle aynı); `.github/workflows/bildirim.yml` 7. ve 37. dakikalarda.
  Günde bir kez, velinin saatinden sonra; gönderilen `ogrenciler/{oid}/veli/gonderilen`. VAPID anahtarı `firebase_ayar.js`.
- **Kelime listeleri** Ayarlar'da (yerel 0.33'teki ekranın web karşılığı).
- Testler: motor karşılaştırma 726 adım 0 fark (web'e özgü `icerik`, `ders_notlari` hariç), parça gidiş-dönüş, içe aktarım, uyarı kuralları; kurallar testine
  `sinav_notlari`, `veli/`, `kisiler/*/cihazlar` eklendi. Uçtan uca: sahte Firebase ile kurulum → hesaplar + paket → eski zip aktarımı → veli Özet/Dersler/Rapor/
  bildirim → öğrenci (notlu etkinlik 0) → ders notu → telefon görünümü; konsol hatası yok.

## 12.11.2026 — Mesajlaşma, bildirim gönderme, sürüm, küçük düzeltmeler
- **Veliler arası özel sohbet:** `konusmalar/{a_b}` (a < b) + `mesajlar/`; yalnız iki üye okur/yazar, mesaj değişmez/silinmez, yalnız aynı ailenin
  velileri arasında. Kişi listesi: veliler aynı ailedeki öbür velileri görür (kural `kisiler` get/list). Mesaj penceresine kişiler satırı.
- **Bildirim kuyruğu:** `bildirim_kuyrugu/{id}` — herkes kendi adına "mesaj", yalnız yönetici "duyuru" bırakır; kimse okuyamaz.
  Gönderen: `araclar/bildirim/mesaj_gonder.mjs` (`.github/workflows/mesaj_bildirim.yml`, 5 dakikada bir; depo açık olduğu için Actions ücretsiz).
  Alıcı/ilişki denetimi `alicilar.mjs` (6 test). Anlık gönderim istenirse yalnız gönderen değişir (Firebase Blaze + Cloud Functions ya da Worker).
- **Öğrenci cihazı** mesaj bildirimi için kaydolabilir (Ayarlar). Bildirime dokununca ilgili sohbet açılır (`?ac=mesaj` / `?ac=konusma:<id>`).
- **Sürüm göstergesi + Güncelle:** `surum.json` hep ağdan, `js/surum.js` önbellekte; denendi: güncel → yeni sürüm → Güncelle → yeni sürümde güncel.
- **Not düzeltme:** zaten mümkündü (Özet › Son notlar, Dersler tablosu, ders sayfası); Özet'te ✎ işareti eklendi. Uçtan uca: 80 → 95, `sinav_notlari` güncellendi.
- **Veli istatistiklerinden kelime bölümü kaldırıldı** (Kelime Defterim kartları ve gelişimdeki "kelime" dersi; motor özeti aynı kaldı).
- **Kelime aracı sessiz destek:** yanlış cevaplanan kelime aynı oturumda da ağırlık kazanır, her turda takıldığı kelimelerden en az ikisi bulunur,
  yanlış soru turda "bir daha deneyelim" yazmadan birkaç soru sonra yeniden gelir, kartlarda takıldığı kelimeler önde.
- Kelime listeleri paneli telefonda taşıyordu (240 px sütun): tek sütun, defterler yatay kayar.
- Sahte Firebase'in koleksiyon dinlemesi gerçek QuerySnapshot gibi `docs` da veriyor.
- Kural testleri yerelde de çalışıyor (Java 21 + emülatör): 19/19. Başarımlar ertelendi (BASARIMLAR_PLANI.md'ye kararlar not edildi).

## 12.11.2026 — Telefonun geri tuşu
- Eskiden geri tuşu uygulamadan çıkıyordu (sayfa geçişleri tarayıcı geçmişine yazılmıyordu). `js/gezinti.js`: her sayfa geçişi ve açılan her pencere
  geçmişe yazılır (adres değişmez). Geri: açık menü kapanır → oyun/sınav penceresinde bir üst ekran → açık pencere kapanır → önceki sayfa.
  Ana sayfada ilk geri "Çıkmak için bir daha geri'ye bas" der; 2 saniye içinde ikincisi çıkar. Pencere ✕/Esc ile kapanınca kaydı geri alınır.
- Denendi (telefon boyutu): Özet → Dersler → ders sayfası → mesaj penceresi, ✕ ile kapanan pencere, oyunda ünite/etkinlik ekranları, çıkış uyarısı.

## 12.11.2026 — Öğrenci notlarını görür (karar değişti)
- İstek: Derslerim'de saat yerine son not ve ortalama; öğrenci de görsün. Kural `sinav_notlari`: okuma `erisir(oid)` (öğrenci kendi notları), yazma yalnız veli.
  Öğrenci cihazı notları yükler (yazmaz). Derslerim kartı: son not + ortalama ("Henüz not yok"), genel ortalama paneli öğrenciye de açık; ders sayfasında notlar.
- Kural testi güncellendi (öğrenci okur, yazamaz/değiştiremez; başka öğrenci göremez): 19/19. Uçtan uca: 80, 90 → Türkçe son 90 ort. 85; genel 75.
- Telefon alt çubuğu sekme sayısına göre bölünüyor (öğrencide 5 sekme olunca "Defterim" ikinci satıra düşüyordu).

## 12.11.2026 — Bildirim zili, ödev bitince bildirim, veli Özet görev listesi
- **🔔 Bildirim zili** (öğrenci ve veli): üst şeritte okunmamış sayısı; açınca son bildirimler, dokununca ilgili yer (sohbet, Özet).
  Gelen kutusu `kisiler/{k}/gelen` (kişiye özel) ve `ogrenciler/{oid}/gelen` (kime: veliler; okuyan veli başına işaretlenir). Mesaj/duyuru/ödev bildirimi
  kuyruğa yazılırken aynı toplu yazımda kutuya da yazılır → zil, telefon bildiriminden bağımsız ve anında. Günlük veli uyarılarını sunucu kutuya yazar.
- **Ödev bitince:** öğrenci cihazında `api()` veri değiştiren isteklerden önce/sonra bitmiş ödevleri karşılaştırır; yeni biten için velilere
  "✅ … bir ödevini bitirdi" (zil + telefon). Veli Ayarlar › Bildirimler › "Öğrenci bir ödevi bitirince" ile telefon bildirimini kapatabilir.
- **Veli Özet:** "📋 Bugünün görevleri" kontrol listesi (✓ tamam, ◐ yarım, ☐ eksik; plan görevleri, her gün yapılacaklar, bugün teslim) + ilerleme çubuğu,
  altında "📅 Haftanın görevleri" (yarından 6 gün, teslimler). Not: `.oz-cubuk` adı "Son 7 gün" grafiğinde kullanılıyordu; yeni çubuk `.oz-gorev-cubuk`.
- Kurallar 20/20, alıcı testi 7/7. Uçtan uca (sahte Firebase, telefon boyutu): duyuru öğrencinin zilinde, ödev bitince velinin zilinde, açınca okundu.
- **Açık sorun:** GitHub zamanlanmış işleri (bildirim.yml, mesaj_bildirim.yml) kurulduğundan beri hiç kendiliğinden çalışmadı; telefon bildirimleri yalnız
  elle başlatınca gitti. Zil bundan etkilenmez.

## 12.11.2026 — Firebase fonksiyonları (GitHub zamanlayıcısı yerine)
- GitHub zamanlanmış işleri hiç tetiklenmedi; karar: Firebase Blaze + Cloud Functions (2. nesil). `functions/index.js`:
  `kuyrukGonder` (Firestore oluşturma tetikleyicisi, anında), `gunlukUyarilar` (onSchedule 30 dk, Europe/Istanbul), `butceUyarisi` (Pub/Sub `butce-uyari`).
- Ortak mantık `functions/ortak/` (alicilar, uyarilar, gonderim); `araclar/bildirim/*.mjs` yalnız elle çalıştırma için ince sarmalayıcı.
  GitHub'daki iki iş artık zamanlanmış değil, yalnız elle (deneme/kuru).
- Bütçe uyarısı: aynı ay aynı eşik bir kez (`sistem/butce.uyarilan`); yöneticilerin gelen kutusuna + cihazlarına.
- Emülatörde denendi (firestore+functions+pubsub): kuyruk kaydı tetikleyiciyle işlenip silindi; bütçe mesajı iki kez gelse de yöneticiye tek bildirim.
- Yükleme: `.github/workflows/fonksiyonlar.yml` (Firestore bölgesini okuyup `functions/.env`'e FONK_BOLGE yazar). Blaze ve roller kullanıcıda.

## 18.11.2026 — Bir haftadan uzun plan
- Planlayıcı zaten son teslime kadar (en çok 21 gün) plan yapıyordu; ekranlar ilk 7 günde kesiyordu. Öğrencinin "Haftalık planım"ı ve velinin
  "Haftanın görevleri" bölümünün altına, plan bir haftayı aşınca "📅 Planın tamamı: N gün daha (… tarihine kadar)" düğmesi; açınca son dolu güne
  (işi ya da teslimi olan son gün) kadar bütün günler, başlık "Planın tamamı" olur; "Yalnız bu haftayı göster" ile geri döner.
- Denendi (telefon boyutu, 2/12/18 gün sonra teslimli ödevler): veli 6 → 15 gün, öğrenci 7 → 16 gün; taşma ve hata yok.

## 18.11.2026 — Firebase fonksiyonları yayında
- Blaze'e geçildi; üç fonksiyon europe-west3'te çalışıyor: kuyrukGonder (anında bildirim), gunlukUyarilar (30 dk), butceUyarisi (Pub/Sub butce-uyari).
- Yolda çıkanlar: Node 20 kaldırılmış → Node 22; Cloud Billing API kapalı → iş akışı gerekli servisleri açıyor; hizmet ajanı izinleri (Cloud Shell);
  Service Usage Consumer + Cloud Run Admin (zamanlayıcının fonksiyonu çağırma izni); `.env` kod incelendikten sonra yüklendiği için bölge
  `bolge.txt`'den okunuyor; yanlış bölgede kalan eski kopya iş akışında siliniyor.

## 19.11.2026 — Samsung A05 düzen hatası
- Belirti (gerçek cihaz, yüklü uygulama): üst şerit saat çubuğunun altında, alt sekme çubuğu Android gezinme çubuğunun altında kalıyordu;
  renkler koyulaşmış (sarı düğme kahverengi), "Dersler" başlığında boş rozet.
- Neden: `viewport-fit=cover` sayfayı sistem çubuklarının altına uzatıyor, ama A05'teki Chrome güvenli alan payını (env(safe-area-inset-*)) 0
  bildiriyor. Renkler: tarayıcının otomatik koyu modu sayfayı ayrıca karartıyordu.
- Düzeltme: `viewport-fit=cover` kaldırıldı (sayfa sistem çubuklarının arasında kalır); `<meta name="color-scheme" content="dark">` ve
  `:root { color-scheme: dark }` (tarayıcı sayfayı karartmaz); `.rozet:empty` gizli. 360×800'de denendi.

## 27.11.2026 — Sınav türleri: dinleme ve konuşma
- `SINAV_TURLERI` (kayitlar.js) ve motordaki `SINAV_TUR_ADLARI` (cekirdek.js) listelerine `dinleme`, `konusma` eklendi. Motor tanımadığı türü
  "yazılı"ya çevirdiği için ikisi birlikte. Web'e özgü ek: eski Python motoruyla karşılaştırma testinde bu türler yoktur.
- Dersler kartında tür başına ortalama (Yazılı / Dinleme / Konuşma) ve tabloda tür adı görünüyor. Yazılı hazırlık yalnız "yazılı" sınavlara bağlı kalır.

## 30.11.2026 — Haftalık planda "🚫 Boş gün" düğmesi
- Haftalık plan kartlarının (öğrenci: Haftalık planım, veli: Özet › Haftanın görevleri) altında "🚫 Boş gün" düğmesi. Basınca o güne
  `ozel_gun` kaydı yazılır (`dk: 0`, not "Boş gün"); planlayıcı o güne iş koymaz, işler başka günlere dağılır. "↩ Planı geri aç" kaydı siler.
- Teslimi tam o gün olan ödev "📦 Teslim" olarak kartta görünmeye devam eder (teslim tarihi değişmez).

## 01.12.2026 — Bugünün listesi saat ilerledikçe kaymaz; veli ve öğrenci aynı sayıyı görür
- Planlayıcı (web'e özgü, eski Python motorundan ayrılır): bugünün kapasitesi "en geç" saatine kadar günün tamamından hesaplanır;
  böylece listede olan iş akşam saat ilerledikçe kendiliğinden yarına atlamaz. Kalan süre yetmeyecekse `zaman_az` uyarısı
  ("⏰ 21:00'e kadar hepsine yetişmeyebilir") öğrencinin ilerleme satırında ve plan özetinde görünür. "En geç" geçince gün kapanır.
- Veli Özet şeridi ve "Bugünün görevleri" sayacı öğrencinin "x / y bitti" hesabını kullanır (bugün bitenler / bunlar + kalanlar).
  Teslimi bugün olup daha önceki bir gün bitirilmiş ödev bugünün listesine ve sayacına girmez.
