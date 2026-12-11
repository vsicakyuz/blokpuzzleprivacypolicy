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

---

## Bugün (11 Aralık 2026) — Android / Windows oturumu özeti

**Proje:** `D:\DEV\Projects\blok_puzzle`  
**Paket:** `com.volkan.blok_puzzle`  
**Sürüm:** `1.0.0+1` → **`1.0.1+2`**  
**Git:** commit `cd066d5`, annotated tag **`V12`**  
**Author:** Volkan `<vsicakyuz@outlook.com.tr>`  
**Cihaz:** SM X110 — eski paket kaldırıldı, temiz release APK kuruldu  
**Bu md’deki prompt bölümüne dokunulmadı; aşağıdaki kısım uygulama kaydıdır.**

---

## 1) Bu promptla yapılan değişiklikler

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
  // iki parmak ters döndürme / 280 ms çift dokunma hard drop / tek dokunma döndürme
}
```

`onPanCancel`: `_enUzakMesafe = 0;`

**Sonuç:** 10 px üstü ama soft/yatay eşiğine ulaşmayan hareketlerde (kısa aşağı, yukarı kaydırma) bırakınca döndürme yok.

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

- ARB: `app_tr`, `app_en` (+ metadata), `app_de`, `app_es`, `app_fr`, `app_id`, `app_ko`, `app_ku`, `app_pt`, `app_ru`, `app_tl`
- `flutter gen-l10n` → `app_localizations.dart` + `app_localizations_*.dart`

`flutter analyze`: No issues found.

---

## 2) Prompt sonrası — karşılaşılan sorunlar ve ek düzeltmeler

### 2.1 Nasıl Oynanır — yanlış konum ifadesi + eksik Tüm İstatistikler

**Sorun (cihaz / metin incelemesi):**
- Gizlilik maddesi “oyun alanının **altındaki** satır” diyordu; gerçek UI’da linkler **Blok Puzzle başlığının altında**, oyun alanının **üstünde**, Nasıl Oynanır ile **aynı satırda**.
- Tüm İstatistikler için Nasıl Oynanır’da madde yoktu.

**Dosyalar:**
- `lib/nasil_oynanir_dialog.dart` — `htLinksSection` altına Tüm İstatistikler maddesi eklendi (`Icons.bar_chart`, `l.allStats`, `l.htAllStatsDesc`).
- Tüm dil ARB’leri + generated l10n:
  - `htLinksSection`: örn. TR «Alt bağlantılar» → **«Başlık altı bağlantılar»**; EN «Bottom links» → **«Links under the title»**
  - `htPrivacyDesc`: konum metni başlık altı / oyun alanı üstü olacak şekilde düzeltildi
  - `htAllStatsDesc`: **yeni** — aynı konum, Nasıl Oynanır ve Gizlilik yanında; dokununca geçmiş oyun/istatistik

### 2.2 Çift parmak ters çevirme çalışmıyordu

**Sorun:** Kullanıcı iki parmakla dokununca ters çevirme tetiklenmiyordu.

**Kök neden:** `Listener` `onPointerUp` / `onPointerCancel`, `GestureDetector.onPanEnd`’den **önce** `_isaretSayisi`’ni düşürüyordu. `onPanEnd` içinde `final ikiParmak = _isaretSayisi >= 2` çoğu zaman **false** kalıyordu.

**Dosya:** `lib/dokunmatik_kontroller.dart`

**Çözüm (özet):**
```dart
bool _ikiParmakJest = false; // jest boyunca kilit

onPointerDown: () {
  _isaretSayisi++;
  if (_isaretSayisi >= 2) _ikiParmakKilitle();
}

onPanEnd: () {
  if (_ikiParmakJest) {
    widget.dondurTers?.call();
  } else if (/* tek parmak + tolerans */) { /* döndür / hard drop */ }
  _ikiParmakJest = false;
}
```

### 2.3 Çift parmak denemesinde blok sağa kayıyordu

**Sorun:** İki parmak basınca parça yatay kayıyor, ters çevirme yine gelmiyordu.

**Kök neden:** İkinci parmak inince GestureDetector pan `localPosition` zıplıyor → `delta.dx > 10` yatay sürükleme sanılıyor → `yatayHucreOfseti` ile sütun değişiyor; ayrıca `_surukleniyor` / mesafe bayrakları ters çevirmeyi engelliyordu.

**Dosya:** yine `lib/dokunmatik_kontroller.dart`

**Çözüm — `_ikiParmakKilitle()`:**
```dart
void _ikiParmakKilitle() {
  _ikiParmakJest = true;
  if (_sonOfset != 0) {
    _sonOfset = 0;
    widget.yatayHucreOfseti?.call(0); // sürükleme başlangıç sütununa geri
  }
  _surukleniyor = false;
  _softDropCalisti = false;
  _hardDropCalisti = false;
  _enUzakMesafe = 0;
  widget.softDropBitir?.call();
}
```

- `_ikiParmakJest` iken `onPanUpdate` **hemen return** (kaydırmayı yut).
- `onPanEnd`’de iki parmak varsa mesafe eşiğine bakmadan `dondurTers`.

**Doğrulama:** Tablette test — kullanıcı onayı: ters çevirme düzgün çalışıyor, sağa kayma yok.

---

## 3) Sürüm, paketleme, git

| Madde | Detay |
|--------|--------|
| `pubspec.yaml` | `version: 1.0.1+2` |
| Temizlik | `flutter clean` → `pub get` → `gen-l10n` |
| Release AAB | `build/app/outputs/bundle/release/app-release.aab` (~73.4 MB) |
| Release APK | `build/app/outputs/flutter-apk/app-release.apk` (~72.9 MB) |
| Kurulum | `adb uninstall com.volkan.blok_puzzle` + APK install (SM X110) |
| Commit | `V12: 1.0.1+2 dokunma ve arayüz düzeltmeleri` (`cd066d5`) |
| Tag | annotated **`V12`**, tagger Volkan |

Not: `git add -A` ile V12 commit’ine o anki working tree’deki store asset güncellemeleri de girdi; Mac tarafındaki asıl uygulama kodu yukarıdaki dosyalardır.

---

## 4) Dosya → ne değişti (Mac’te hızlı bakış)

| Dosya | Ne oldu |
|--------|---------|
| `lib/dokunmatik_kontroller.dart` | 10 px tolerans + `_enUzakMesafe`; sonra `_ikiParmakJest` / `_ikiParmakKilitle` (pointer race + pan zıplaması) |
| `lib/demo_oyun_ekrani.dart` | Silme modu rozet bilgi şeridi (Görev 3); dispose timer |
| `lib/nasil_oynanir_dialog.dart` | Tüm İstatistikler maddesi eklendi |
| `lib/l10n/app_*.arb` (11 dil) | `adButtonInactiveInDeleteMode`; `htLinksSection` / `htPrivacyDesc` düzeltme; `htAllStatsDesc` yeni |
| `lib/l10n/app_localizations*.dart` | gen-l10n çıktısı |
| `pubspec.yaml` | 1.0.1+2 |
| `lib/riza_yoneticisi.dart` | Değişmedi (Görev 2 yalnızca doğrulama) |

---

## 5) Çift parmak nasıl denenir (kısa)

1. Oyun oynanıyor olsun.
2. Oyun alanına iki parmağı aynı anda, kısa ve sabit dokun (kaydırma yok).
3. Kaldır → parça **ters** döner.
4. Tek parmak kısa dokunuş = saat yönü döndürme.
)
