# Blok Puzzle — 15→30 seviye genişletme: ön planlama (taslak)

**Durum:** Henüz nihai karar yok. Kod yok. Fikir alışverişi + benzer oyun notları.  
**Tarih:** 16 Aralık 2026 (Mac / Cursor sohbeti)  
**Amaç:** Android (Windows) ve iOS (Mac) tarafında aynı planı okuyup, birkaç AI ile tartıştıktan sonra nihai karara varmak.

> Bu dosya uygulama kodu değildir. `sonraki_dokunuslar.md` (V12/V13 dokunma düzeltmeleri) ile karıştırılmasın.

---

## 1) Neden genişletme?

- Oyun şu an **14 seviye** civarında “tavan” hissedebiliyor.
- 50 yaş bandı bile (kazara da olsa) **13**’e çıkabiliyor; gençler 14’ü görüyor.
- Genel gözlem: oyun “bitince” ilgi düşer → **ikinci bir periyot** (yeni mekanikler) lazım.
- Strateji: hızı körlemesine artırmak yerine **yeni dinamikler** (kilit, sonra çift blok).

---

## 2) Konuşulan seviye iskeleti (tercih edilen rampa)

Erken fikir: 15 hız köprüsü → 16’dan itibaren çift blok → 30’a kadar.

**Gözden geçirilmiş / daha sağlıklı rampa (sohbet sonu eğilimi):**

| Bant | Mekanik | Hız notu |
|------|---------|----------|
| **15** | Tek blok (köprü) | 14’e yakın (~80–90 ms bandı fikri) |
| **16–20** | Tek blok + **satırda ~1 kilit** (seyrek / random veya kontrollü) | Mevcut tek-blok temposuna yakın; asıl zorluk kilit |
| **21–25** | Tek blok + **daha fazla kilit** (örn. 2 kilit / daha sık) | Yoğunluk artar |
| **26–30** | **Çift blok düşüşü** | Giriş hızı ≈ **seviye 5** (~410 ms); sonra yavaş sıkılaşma, 14’teki 80 ms’ye ani zıplama yok |

**Neden bu sıra:** Önce strateji (kilit), sonra koordinasyon (çift blok). İkisini 16’da birden vermemek.

### Mevcut hız eğrisi (referans — `PuanlamaSistemi.dusmeAraligiMs`)

- Seviye 0–9: 800 ms’den her seviyede −78 ms (800…98)
- 10–14: 96, 92, 88, 84, 80
- 15+ (bugün): 80 sabit
- **Seviye 5 = 410 ms**, **seviye 6 = 332 ms**
- Çift blok açılışı için öneri: **~410 ms (sev. 5)**; 6 (332) öğrenmeyi zorlaştırır

---

## 3) Çift blok modu (26–30 veya erken alternatif 16+)

### Volkan’ın önerileri
- İki blok aynı anda düşer; **her blok ayrı kontrol**
- Hangi bloğa yakın noktaya basılırsa o kontrol edilir; **iki elle iki parmak** → ikisi birden
- Hold kutusu **ikiye bölünür** (sol blok solda, sağ blok sağda)
- Hold jesti fikri: **bloğu yukarı çekmek**
- 16+ (veya çift blok bandında) **alt kontrol butonları pasif/kaldırılır** → sadece ekran jesti
- Çift sıra buton (her blok için ayrı panel) **istenmiyor** (yerleşim / el düzeni sorunu)

### Sticky sahiplik (karara yakın)
- İlk dokunuş bloğa **sahiplik** kilitler; jest boyunca diğer bloğun üzerinden geçilse bile **çalınmaz**
- Parmak kesilip tekrar basılınca da karışıklık olmamalı: sahiplik **parça tahtaya oturana kadar** hatırlansın
- Emniyet: diğer bloğa **açıkça** basılırsa sahiplik geçebilir
- Yakınlık-sürekli-yenileme (her frame en yakın) **önerilmiyor** → kontrol zıplar

### Agent önerileri
- 16’da jest-only geçişte **kısa zorunlu ipucu** + Nasıl Oynanır “Çift blok” bölümü şart
- 1–15 butonlar kalabilir; çift blok bandında kaybolsun (yeni dönem hissi)
- Seçilen bloğa kısa görsel vurgu
- İki blok çok yakınken belirsizlikte sol/sağ yarı kırılımı opsiyonel netleştirici
- Erişilebilirlik: ileride ince alternatif düşünülebilir; ilk tasarım jest-first

### Bilinçli açık sorular (henüz kilitlenmedi)
- İki bloktan biri oturunca diğeri ne olur?
- Yer kalmadı / satır sil / kredi / skor “10 satır = seviye” çift dönemde aynı mı?
- Reklam rozeti jestlerle çakışmasın

---

## 4) Kilitli blok mekaniği (16–25 bandı)

### Fikir
- Rasgele (veya kurallı) zamanlarda satırlarda **kilitli hücre/blok**
- Kilit, satırı “tek clear ile bitirme”yi engeller / zorlaştırır

### Konuşulan kilit kırılma modelleri
1. İlk satır tamamlamada silinmez, ikincide silinir (2-hit)
2. Soldan kilide kadar kısmi silinme (anlatması zor; mevcut satır-sil UX ile çatışabilir)
3. **Tercihe yakın model (kredi / satır sil):**  
   - Satır silme modunda hedef satıra temas  
   - **1. kredi harcaması:** kilidi kırar (satır durur)  
   - **2. kredi harcaması:** satırı siler  
   - Formül: **kredi maliyeti ≈ (satırdaki kilit sayısı) + 1**  
     - 1 kilit → 2 kredi; 2 kilit → 3 kredi

### Agent notu
- İlk sürümde “soldan kilide kadar kısmi sil” yerine **tüm satır hedefi + kilit kır / sonra sil** daha az edge-case
- Doğal (oyun içi) satır clear ile kilit etkileşimi **ayrıca netleştirilecek** (henüz final değil)

---

## 5) Ateşli blok + kilit

### Oyun felsefesi (Volkan — net)
- Oyunda ayrı “ceza modu / ödül modu” yok; **dinamik bu**
- Ateş doğru sütunda yol açar, yanlışta tahtayı bozar → kabiliyetle öğrenilir
- Kilide özel cezalandırma/ödüllendirme dili kurulmayacak

### Kural eğilimi
- Ateş mevcut kolon dinamiğini bozmadan iner
- Yolda kilit varsa **kırar/yakar ve aşağı devam eder**
- Kilide özel “orada dur” zorunluluğu yok; oyuncu sütun seçimiyle sonucu belirler

---

## 6) Benzer oyunlar (inceleme checklist)

Referanslar çoğunlukla **iki tahta / iki el**; Blok Puzzle hedefi daha çok **tek alan + çift parça + sticky + jest-only** (daha özgün).

| Oyun | Link / not |
|------|------------|
| Parallel Blocks | itch + mobil; sol/sağ parça ayrı; sync bonus |
| Duobricks | iki taraf aynı anda; WASD + oklar |
| SteppTris | klasik iki parça / iki tuş seti |
| 両手トリス | iki ekran; sol/sağ buton düzeni referansı |
| TwoGrid / Dualtris | çift grid paraleli |

### Alınacak
1. Sol/sağ el = sol/sağ parça netliği  
2. İki bağımsız kontrol kanalı  
3. Yavaş giriş temposu (koordinasyon zorluğu)  
4. Kısa öğretici  
5. Opsiyonel koordinasyon skoru / sync hissi  

### Alınmayacak
1. İki ayrı tahta kopyası olmak  
2. Çift sıra buton panelleri  
3. Ayna/tek tuşla iki parçayı zorla senkron hareket  
4. Sadece klavye hissini körlemesine dokunmaya taşımak  
5. Hardcore ani hız ölüm rampası  

---

## 7) Volkan vs agent — kısa özet tablo

| Konu | Volkan | Agent |
|------|--------|-------|
| 15 köprü | Evet | Evet |
| Çift blok hemen 16 mı? | İlk fikir evet; sonra kilit köprüsü de önerdi | **Kilit 16–25, çift 26–30** eğilimi |
| Çift hız | Sev. 5–6 | **Sev. 5 (~410 ms)** açılış |
| Alt butonlar (çift mod) | İptal / jest-only | Katılıyor; ipucu şart |
| Sticky sahiplik | İlk dokunuş + kesikte de koru | Parça oturana kadar + açık çalma |
| Kredi + kilit | Kilit kır (1) + satır sil (1) | Aynı; maliyet = kilit + 1 |
| Ateş + kilit | Dinamiği bozma; kırabilsin | Kır + devam; ceza dili yok |

---

## 8) Sonraki adımlar (karar sonrası)

1. Birkaç AI ile tartış → nihai karar  
2. Bu MD’yi güncelle (nihai kurallar tek sayfada)  
3. Uygulama: duruma göre **Windows/Android** veya **Mac/iOS** (veya ikisi)  
4. Çift blok jestleri için **fiziksel cihaz** şart (simülatör yetersiz)  
5. Kod / commit yalnız Volkan talimatıyla  

---

## 9) Bugünkü sohbetten tek cümlelik yön

> 15 köprü → 16–25 kilitli tek-blok dönem → 26–30 çift blok (yavaş açılış, jest-only, sticky sahiplik); ateş ve kredi kilidi oyun dinamiğinin parçası olarak kırabilsin; ceza/ödül diye ayrı sistem yok.

