# Andorid tarafında yapılan değişiklikler

## Uygulanan değişiklik için kullanılan promt:

Bu görevde yalnızca aşağıdaki üç işi yap. Başka hiçbir dosyaya, davranışa veya metne dokunma.

=== GÖREV 1: Dokunmatik kontrolde istenmeyen döndürmeyi düzelt ===
Dosya: lib/dokunmatik_kontroller.dart

Sorun: onPanEnd içinde döndürme, yalnızca "yatay sürükleme / soft drop / hard drop başlamadı" koşuluna bakarak tetikleniyor. Bu yüzden 20 px'e ulaşmadan bırakılan kısa aşağı çekişler ve her uzunluktaki yukarı kaydırmalar döndürme yapıyor.

Yapılacaklar:
1. State sınıfına sabit ekle: static const double _dokunmaToleransi = 10; (logical pixel).
2. Yeni alan ekle: double _enUzakMesafe = 0;
3. onPanStart içinde _enUzakMesafe = 0; yap.
4. onPanUpdate içinde, oyun aktifken delta hesaplandıktan hemen sonra _enUzakMesafe değerini mevcut değer ile delta.distance'ın büyük olanıyla güncelle. Bu, dokunuş boyunca başlangıç noktasından ulaşılan en uzak mesafedir (bırakma anındaki konum değil).
5. onPanEnd içindeki mevcut "if (!_surukleniyor && !_softDropCalisti && !_hardDropCalisti)" koşuluna "&& _enUzakMesafe <= _dokunmaToleransi" ekle. Bu bloğun içi (iki parmak ters döndürme, 280 ms çift dokunma hard drop, tek dokunma döndürme) olduğu gibi kalsın.
6. onPanCancel içinde _enUzakMesafe = 0; yap.

Değiştirme:
- Yatay sürükleme eşiği (delta.dx.abs() > 10) aynen kalsın.
- Soft drop eşiği (delta.dy > 20) aynen kalsın.
- Hard drop eşiği (hucreGenisligi * 5) aynen kalsın.
- Çift dokunma hard drop mantığı ve 280 ms süresi aynen kalsın.
- Oyun aktif değilken çalışan onPanEnd dalı aynen kalsın.
- KontrolButonlari sınıfına dokunma.

Beklenen davranış:
- Dokunuş boyunca her yöne en fazla 10 px hareket → bırakınca eskisi gibi döndürme (ve mevcut çift dokunma / iki parmak davranışları).
- 10 px'i aşan ama yatay kaydırma veya soft drop eşiğine ulaşmayan hareket (ör. 15 px aşağı, ya da yukarı kaydırma) → bırakınca hiçbir şey olmaz.
- Yatay ve aşağı sürükleme davranışları değişmez.

=== GÖREV 2: "Nasıl Oynanır" içindeki reklam izni açıklaması ===
Dosyalar: lib/nasil_oynanir_dialog.dart, lib/demo_oyun_ekrani.dart, lib/riza_yoneticisi.dart

Karar: Oyun ekranındaki reklam izni / kişiselleştirme butonu yalnızca Google'ın gizlilik seçenekleri formunun zorunlu olduğu bölgelerde görünüyor. "Nasıl Oynanır" içindeki bu butonu anlatan madde (htAdConsentTitle / htAdConsentDesc) de tam olarak aynı bölgelerde görünmeli; form zorunlu olmayan yerlerde bu madde hiç görünmemeli.

Yapılacaklar:
1. Butonun görünme koşulunu (demo_oyun_ekrani.dart, riza.rizaUiGoster) ve "Nasıl Oynanır" maddesinin görünme koşulunu (nasil_oynanir_dialog.dart, rizaUiGoster) kontrol et. İkisi de aynı kaynaktan (RizaYoneticisi.rizaUiGoster, yani privacyOptionsRequirementStatus == required) besleniyorsa HİÇBİR DEĞİŞİKLİK YAPMA ve sonuçta "zaten aynı koşula bağlı" diye bildir.
2. "Nasıl Oynanır" içinde reklam izni butonunu anlatan, rizaUiGoster koşuluna bağlı olmayan başka bir yer (başka bir madde, giriş metni, farklı bir diyalog) bulursan, onu da aynı koşula bağla ve bulduğun yeri bildir.
3. Butonun ya da maddenin koşulu farklı çıkarsa, ikisini de aynı RizaYoneticisi.rizaUiGoster değerine bağla.
4. Bu görevde l10n metinlerini değiştirme.

=== GÖREV 3: Satır silme modunda kredi rozetine basılınca bilgi şeridi ===
Dosya: lib/demo_oyun_ekrani.dart (+ l10n dosyaları)

Şu an _krediRozetiBasildi(), _satirSilmeModu true iken hiçbir şey yapmadan dönüyor.

Yapılacaklar:
1. _krediRozetiBasildi() içinde: _satirSilmeModu true ise üstte bilgi şeridi göster ve fonksiyondan çık. Diğer erken çıkış koşulları (oyunBitti, reklam molası açık, game over modu, yer paneli açık) mevcut haliyle sessizce çıkmaya devam etsin.
2. Bilgi şeridi:
   - Ekranın üst kısmında, oyun tahtasının üzerinde görünsün. Alttaki kontrol butonlarını ve alttaki silme modu etiketini (_silmeModuEtiketi) örtmesin.
   - Dokunuşları engellemesin (altındaki oyun alanı ve butonlar kullanılabilir kalsın).
   - Buton içermesin, 3 saniye sonra kendiliğinden kaybolsun.
   - Şerit açıkken rozete tekrar basılırsa ikinci bir şerit açılmasın.
   - Renkler uygulamadaki mevcut renk paletinden seçilsin, yeni renk ekleme.
   - Satır silme modu ve oyun durumu değişmesin; şerit yalnızca bilgi verir.
3. Metin için yeni l10n anahtarı ekle: adButtonInactiveInDeleteMode
   - app_tr.arb: "Satır silme modundayken reklam gösterim butonu pasif olur — modu kapatınca bu butonu tekrar kullanabilirsin."
   - app_en.arb: "The watch-ad button is inactive in row delete mode — turn off the mode to use this button again."
   - Diğer tüm ARB dosyalarına (de, es, fr, id, ko, ku, pt, ru, tl) aynı anlamın doğal çevirisini ekle. Uygulama içi metinler samimi hitapla yazılıyor; çevirilerde de o dilin samimi hitabını kullan.
   - Ardından flutter gen-l10n çalıştır ve üretilen app_localizations dosyalarını güncelle.

Bitince: değiştirdiğin dosyaların listesini ve her dosyada neyi değiştirdiğini özetle. Görev 2'de değişiklik yapmadıysan bunu açıkça yaz. flutter analyze çalıştır ve sonucunu bildir.

## Bu promptla yapılan değişikliklikler ve değişiklikten etkilenen dosyalar:

### Görev 1 — istenmeyen döndürme düzeltmesi

**Dosya:** `lib/dokunmatik_kontroller.dart`

`_DokunmatikKontrollerState` içine dokunuş mesafesi takibi eklendi. Yatay / soft / hard drop eşikleri ve `KontrolButonlari` aynı bırakıldı.

Eklenen alanlar:
```dart
static const double _dokunmaToleransi = 10;
double _enUzakMesafe = 0;
```

`onPanStart`: `_enUzakMesafe = 0;`

`onPanUpdate`: delta hesaplandıktan hemen sonra:
```dart
if (delta.distance > _enUzakMesafe) {
  _enUzakMesafe = delta.distance;
}
```

`onPanEnd` (oyun aktif dalı) döndürme koşulu:
```dart
if (!_surukleniyor &&
    !_softDropCalisti &&
    !_hardDropCalisti &&
    _enUzakMesafe <= _dokunmaToleransi) {
  // iki parmak ters döndürme / 280 ms çift dokunma hard drop / tek dokunma döndürme (aynı)
}
```

`onPanCancel`: `_enUzakMesafe = 0;`

Sonuç: 10 px üstü ama soft/yatay eşiğine ulaşmayan hareketlerde (kısa aşağı, yukarı kaydırma) bırakınca döndürme yok.

### Görev 2 — "Nasıl Oynanır" reklam izni maddesi

**Kod değişikliği yok.**

Kontrol edilen dosyalar:
- `lib/demo_oyun_ekrani.dart` → buton: `if (riza.rizaUiGoster)`
- `lib/nasil_oynanir_dialog.dart` → madde: `if (rizaUiGoster)` (`RizaYoneticisi.instance.rizaUiGoster` ile geçiriliyor)
- `lib/riza_yoneticisi.dart` → kaynak: `privacyOptionsRequirementStatus == required`

İkisi de aynı `RizaYoneticisi.rizaUiGoster` değerine bağlı. `rizaUiGoster` dışında reklam izni butonunu anlatan başka madde bulunmadı.

### Görev 3 — satır silme modunda kredi rozeti bilgi şeridi

**Dosya:** `lib/demo_oyun_ekrani.dart`

State alanları:
```dart
bool _silmeModuRozetSeridi = false;
Timer? _silmeModuRozetSeridiTimer;
```

`dispose` içinde timer iptal ediliyor.

Yeni yardımcı:
```dart
void _silmeModuRozetBilgiSeridiGoster() {
  if (_silmeModuRozetSeridi) return;
  setState(() => _silmeModuRozetSeridi = true);
  _silmeModuRozetSeridiTimer?.cancel();
  _silmeModuRozetSeridiTimer = Timer(const Duration(seconds: 3), () {
    if (mounted) setState(() => _silmeModuRozetSeridi = false);
  });
}
```

`_krediRozetiBasildi()` başı:
```dart
if (_satirSilmeModu) {
  _silmeModuRozetBilgiSeridiGoster();
  return;
}
// diğer erken çıkışlar (oyunBitti, reklam molası, game over, yer paneli) sessizce return (aynı)
```

Oyun tahtası `Stack` içine `IgnorePointer` bilgi şeridi eklendi (üstte, mevcut palet: `0xFF1A2740` / `0xFFE8C547` / `0xFFE8EEF8`). Buton yok; 3 sn sonra kapanır; açıkken tekrar basınca ikinci şerit açılmaz. Alt kontrol butonları ve `_silmeModuEtiketi` örtülmez.

**l10n:** yeni anahtar `adButtonInactiveInDeleteMode`

- `lib/l10n/app_tr.arb`
- `lib/l10n/app_en.arb` (+ `@adButtonInactiveInDeleteMode` metadata)
- `lib/l10n/app_de.arb`
- `lib/l10n/app_es.arb`
- `lib/l10n/app_fr.arb`
- `lib/l10n/app_id.arb`
- `lib/l10n/app_ko.arb`
- `lib/l10n/app_ku.arb`
- `lib/l10n/app_pt.arb`
- `lib/l10n/app_ru.arb`
- `lib/l10n/app_tl.arb`

`flutter gen-l10n` sonrası güncellenen üretilmiş dosyalar:
- `lib/l10n/app_localizations.dart`
- `lib/l10n/app_localizations_*.dart` (tr, en, de, es, fr, id, ko, ku, pt, ru, tl)

`flutter analyze` sonucu: No issues found.
