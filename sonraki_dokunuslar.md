# Android tarafında yapılan değişiklikler

Bu belge, Blok Puzzle Android (Windows) oturumlarında yapılan davranış düzeltmelerinin teknik kaydıdır. Amaç: Mac / iOS tarafında aynı davranışın birebir uygulanabilmesi.

---

## 11 Aralık 2026 — Android

**Proje:** `D:\DEV\Projects\blok_puzzle`  
**Paket:** `com.volkan.blok_puzzle`  
**Sürüm (gün sonu):** `1.0.1+2`  
**Git commit:** `cd066d5`  
**Annotated tag:** `V12`  
**Author / Tagger:** Volkan `<vsicakyuz@outlook.com.tr>`  
**Commit mesajı:** `V12: 1.0.1+2 dokunma ve arayüz düzeltmeleri`

---

### A) Prompt ile yapılan değişiklikler

*(Prompt metni burada tekrarlanmıyor; yalnızca uygulanan sonuçlar.)*

#### A1) İstenmeyen döndürmeyi düzeltme

**Neden / hangi sorun:**  
`onPanEnd` içinde döndürme yalnızca “yatay sürükleme / soft drop / hard drop başlamadı” koşullarına bakıyordu. Bu yüzden soft drop eşiğine (20 px) ulaşmayan kısa aşağı çekişler ve her uzunluktaki yukarı kaydırmalar bırakılınca **yanlışlıkla döndürme** tetikliyordu.

**Etkilenen dosya:** `lib/dokunmatik_kontroller.dart`

**Yapılan teknik değişiklik:**
- `static const double _dokunmaToleransi = 10;` eklendi.
- `double _enUzakMesafe = 0;` eklendi (jest boyunca başlangıç noktasından ulaşılan **en uzak** mesafe).
- `onPanStart`: `_enUzakMesafe = 0;`
- `onPanUpdate`: delta hesaplandıktan hemen sonra  
  `if (delta.distance > _enUzakMesafe) _enUzakMesafe = delta.distance;`
- `onPanEnd` (oyun aktif) döndürme / tap bloğu koşuluna eklendi:  
  `&& _enUzakMesafe <= _dokunmaToleransi`
- `onPanCancel`: `_enUzakMesafe = 0;`

**Bilinçli olarak değiştirilmeyenler (iOS’ta da aynı kalsın):**
- Yatay sürükleme eşiği: `delta.dx.abs() > 10`
- Soft drop eşiği: `delta.dy > 20`
- Hard drop eşiği (swipe): `delta.dy > hucreGenisligi * 5`
- Oyun aktif değilken `onPanEnd` başlatma dalı
- `KontrolButonlari` sınıfı

**Beklenen davranış:**
- Jest boyunca her yöne ≤ 10 px → bırakınca döndürme (ve o tarihteki çift dokunuş / iki parmak kuralları)
- 10 px’i aşan ama soft/yatay eşiğine gelmeyen hareket → bırakınca hiçbir şey
- Yatay ve aşağı sürükleme davranışları aynı

---

#### A2) “Nasıl Oynanır” reklam izni maddesi — görünürlük koşulu

**Neden / hangi sorun:**  
Oyun ekranındaki reklam izni butonu yalnızca Google gizlilik formunun zorunlu olduğu bölgelerde görünüyor. Nasıl Oynanır içindeki ilgili maddenin de **aynı koşula** bağlı olması gerekiyordu; aksi halde bazı bölgelerde metin olup buton olmazdı (veya tersi).

**Kontrol edilen dosyalar:**
- `lib/demo_oyun_ekrani.dart` — buton: `if (riza.rizaUiGoster)`
- `lib/nasil_oynanir_dialog.dart` — madde: `if (rizaUiGoster)` (`RizaYoneticisi.instance.rizaUiGoster` ile geçiriliyor)
- `lib/riza_yoneticisi.dart` — kaynak: `privacyOptionsRequirementStatus == required` → `rizaUiGoster`

**Sonuç:** Kod değişikliği **yapılmadı**. İkisi zaten aynı `RizaYoneticisi.rizaUiGoster` değerine bağlıydı. iOS’ta da buton ve Nasıl Oynanır maddesi aynı kaynaktan beslenmeli.

---

#### A3) Satır silme modunda kredi / reklam rozeti bilgi şeridi

**Neden / hangi sorun:**  
`_krediRozetiBasildi()` içinde `_satirSilmeModu == true` iken sessiz `return` vardı. Oyuncu rozete basınca hiçbir geri bildirim almıyordu; butonun bu modda pasif olduğu anlaşılmıyordu.

**Etkilenen dosyalar:**
- `lib/demo_oyun_ekrani.dart`
- `lib/l10n/app_tr.arb`, `app_en.arb`, `app_de.arb`, `app_es.arb`, `app_fr.arb`, `app_id.arb`, `app_ko.arb`, `app_ku.arb`, `app_pt.arb`, `app_ru.arb`, `app_tl.arb`
- `flutter gen-l10n` çıktıları: `lib/l10n/app_localizations.dart`, `app_localizations_*.dart`

**`demo_oyun_ekrani.dart` teknik değişiklik:**
- State: `bool _silmeModuRozetSeridi = false;`, `Timer? _silmeModuRozetSeridiTimer;`
- `dispose` içinde timer iptal
- Yeni metot `_silmeModuRozetBilgiSeridiGoster()`:
  - Şerit zaten açıksa ikinci kez açılmaz
  - `setState` ile gösterilir
  - 3 saniye sonra kapanır
- `_krediRozetiBasildi()` başında:
  ```dart
  if (_satirSilmeModu) {
    _silmeModuRozetBilgiSeridiGoster();
    return;
  }
  ```
- Oyun tahtası `Stack` içine üstte `IgnorePointer` şerit (dokunuşları engellemez)
- Renkler mevcut paletten: arka plan `0xFF1A2740`, kenar `0xFFE8C547`, yazı `0xFFE8EEF8`
- Satır silme modu / oyun durumu değişmez; reklam açılmaz

**l10n:** yeni anahtar `adButtonInactiveInDeleteMode`  
- TR: *“Satır silme modundayken reklam gösterim butonu pasif olur — modu kapatınca bu butonu tekrar kullanabilirsin.”*  
- EN: *“The watch-ad button is inactive in row delete mode — turn off the mode to use this button again.”*  
- Diğer 9 dilde aynı anlam, samimi hitap

---

### B) Aynı tarihte (11 Aralık) — prompt sonrası ek düzeltmeler

#### B1) Nasıl Oynanır — bağlantı konum metinleri + Tüm İstatistikler maddesi

**Neden / hangi sorun:**
- Gizlilik maddesi “oyun alanının **altındaki** satır” diyordu; gerçek UI’da linkler **Blok Puzzle başlığının altında**, oyun alanının **üstünde**, Nasıl Oynanır ile **aynı satırda**.
- Tüm İstatistikler için Nasıl Oynanır’da madde yoktu.

**Etkilenen dosyalar:**
- `lib/nasil_oynanir_dialog.dart`
- Tüm `lib/l10n/app_*.arb` + generated `app_localizations*.dart`

**`nasil_oynanir_dialog.dart`:**
- `htLinksSection` altına yeni madde: ikon `Icons.bar_chart`, başlık `l.allStats`, açıklama `l.htAllStatsDesc`
- Gizlilik maddesi aynı bölümde kaldı

**l10n değişiklikleri (ör. TR / EN):**
- `htLinksSection`: «Alt bağlantılar» / «Bottom links» → **«Başlık altı bağlantılar»** / **«Links under the title»**
- `htPrivacyDesc`: konum → Blok Puzzle başlığının altı, oyun alanının üstü; Nasıl Oynanır ve Tüm İstatistikler yanında
- `htAllStatsDesc`: **yeni** — aynı konum; Nasıl Oynanır ve Gizlilik yanında; dokununca geçmiş oyun / istatistik

iOS Nasıl Oynanır metinleri Android ile aynı anlam ve konumu anlatmalı.

---

#### B2) Çift parmak ters çevirme tanınmıyordu

**Neden / hangi sorun:**  
İki parmakla ters çevirme çoğu zaman hiç tetiklenmiyordu.

**Kök neden:**  
`Listener` `onPointerUp` / `onPointerCancel`, `GestureDetector.onPanEnd`’den **önce** `_isaretSayisi`’ni düşürüyordu. `onPanEnd` içinde `final ikiParmak = _isaretSayisi >= 2` çoğu zaman **false** kalıyordu.

**Etkilenen dosya:** `lib/dokunmatik_kontroller.dart`

**Çözüm:**
- `bool _ikiParmakJest = false;` — jest boyunca kilit
- `onPointerDown`: sayaç ++; `>= 2` ise `_ikiParmakKilitle()`
- `onPanEnd`: `final ikiParmak = _ikiParmakJest;` (canlı sayaç değil)
- İki parmaksa `dondurTers`; jest sonunda `_ikiParmakJest = false`

---

#### B3) Çift parmak denemesinde blok sağa kayıyordu

**Neden / hangi sorun:**  
İki parmak basınca parça yatay kayıyor, ters çevirme gelmiyordu.

**Kök neden:**  
İkinci parmak inince pan `localPosition` zıplıyor → `delta.dx > 10` yatay sürükleme sanılıyor → `yatayHucreOfseti` sütunu değiştiriyor; bayraklar ters çevirmeyi de engelliyordu.

**Etkilenen dosya:** `lib/dokunmatik_kontroller.dart`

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
- `_ikiParmakJest` iken `onPanUpdate` hemen `return` (kaydırmayı yut)
- `onPanEnd`’de iki parmak varsa mesafe eşiğine bakmadan `dondurTers`

**Doğrulama:** SM X110 tablette onaylandı.

---

### C) 11 Aralık — dosya özeti (iOS için öncelik)

| Dosya | Ne oldu |
|--------|---------|
| `lib/dokunmatik_kontroller.dart` | `_dokunmaToleransi` + `_enUzakMesafe`; `_ikiParmakJest` / `_ikiParmakKilitle` |
| `lib/demo_oyun_ekrani.dart` | Silme modu rozet bilgi şeridi |
| `lib/nasil_oynanir_dialog.dart` | Tüm İstatistikler maddesi |
| `lib/l10n/app_*.arb` + generated | `adButtonInactiveInDeleteMode`, `htLinksSection`, `htPrivacyDesc`, `htAllStatsDesc` |
| `pubspec.yaml` | `1.0.1+2` |
| `lib/riza_yoneticisi.dart` | Değişmedi (yalnız doğrulama) |

**Git:** tag **`V12`**, commit **`cd066d5`**

---

## 14 Aralık 2026 — Android

**Sürüm:** `1.0.1+2` → **`1.0.3+3`**  
*(Not: Ara sürüm numarası atlanarak 1.0.3+3 kullanıldı; bilinçli olarak böyle bırakıldı.)*  
**Git commit:** `ebd1b1d`  
**Annotated tag:** `V13`  
**Author / Tagger:** Volkan `<vsicakyuz@outlook.com.tr>`  
**Commit mesajı:** `V13: 1.0.3+3 seri dokunuşta hard drop kaldırıldı`  
**Cihaz doğrulama:** SM X110 — temiz release APK kuruldu, test başarılı

---

### D) Seri / çift dokunuş hard drop kaldırıldı

**Neden / hangi sorun:**  
Test kullanıcısı: bloğu hızlı çevirmek için üst üste basınca parça hem dönüyor hem **sertçe aşağı iniyor** (hard drop).  
Kök neden: `onPanEnd` içinde 280 ms içinde ikinci kısa dokunuş `hardDrop` çağırıyordu. Seri döndürme ile çift dokunuş hard drop aynı jest kanalındaydı.

**Araştırma notu (karar gerekçesi):**  
Resmi Tetris Mobile vb. ürünlerde alan üzerinde hard drop genelde **aşağı swipe** (ve/veya buton); tek dokunuş zinciri **yalnız döndürme**. Çift dokunuş hard drop niş/klonlarda var; ana hatta jest ayrımı tercih ediliyor.  
Aşağı çekme (swipe) hard/soft drop Android testinde sorunlu bulunmadığı için **swipe eşiklerine dokunulmadı**.

**Etkilenen dosyalar:**
- `lib/dokunmatik_kontroller.dart` (davranış)
- `pubspec.yaml` (`version: 1.0.3+3`)

**`dokunmatik_kontroller.dart` teknik değişiklik:**
- `DateTime? _sonTap;` alanı **kaldırıldı**
- `onPanEnd` tek parmak kısa dokunuş dalı eskiden:
  ```dart
  if (_sonTap != null && simdi.difference(_sonTap!).inMilliseconds < 280) {
    widget.hardDrop?.call();
    _sonTap = null;
  } else {
    widget.dondur?.call();
    _sonTap = simdi;
  }
  ```
- Yeni:
  ```dart
  // Seri tek dokunuş hep döndürür; hard drop yalnız aşağı çekme / buton.
  widget.dondur?.call();
  ```

**Değiştirilmeyen (iOS’ta da aynı kalsın):**
- Soft drop: `delta.dy > 20` → `softDropBasla`
- Hard drop (swipe): `delta.dy > hucreGenisligi * 5` → `hardDrop`
- Alt kontrol butonu hard drop
- İki parmak ters çevirme (`_ikiParmakJest` / `_ikiParmakKilitle`)
- 10 px dokunma toleransı / `_enUzakMesafe` (istenmeyen döndürme koruması)

**Beklenen davranış (Android = iOS hedefi):**
- Ne kadar hızlı olursa olsun kısa tek dokunuş → **yalnız döndür**
- Hard drop → aşağı çekme (ve/veya buton), alan çift dokunuşu değil

**Git:** tag **`V13`**, commit **`ebd1b1d`**

*(Aynı commit’e Amazon Appstore görsel asset’leri de girdi: `store_assets/amazon/…`. Bunlar iOS oyun mantığını etkilemez; Mac uygulama kodu için asıl referans yukarıdaki Dart değişiklikleridir.)*

---

## Mac / iOS için kısa kontrol listesi

1. `dokunmatik_kontroller` eşdeğeri: 10 px tolerans + `_enUzakMesafe`; iki parmak kilidi; **seri tap’te hard drop yok**
2. Satır silme modunda kredi/reklam rozeti → 3 sn bilgi şeridi + l10n
3. Nasıl Oynanır: reklam izni maddesi = `rizaUiGoster` ile aynı koşul; başlık altı link metinleri; Tüm İstatistikler maddesi
4. Davranış Android V13 (`ebd1b1d`) ile birebir

---

**Not:** commit versiyonları android tarafına göre yazılmıştır. Mac tarafında bu değişikliklikler yapılmasını talimatını verdiğimde tek seferde, tamamı yapılacaktır ve mac tarafındaki sıradaki kommit versiyonu ile commit atılır. Ancak benim onayım olmadan commit atılmaz.
