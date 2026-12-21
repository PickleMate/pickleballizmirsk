# PİSK – Pickleball İzmir Spor Kulübü Web Sitesi

## Kurulum ve Kullanım

### Dosya Yapısı
```
pisk/
├── index.html               ← Ana site (tüm sayfalar tek dosya)
└── src/
    ├── assets/
    │   ├── logo.png         ← Kulüp logosu (header ve footer)
│   │   └── favicon.png      ← Tarayıcı sekmesi simgesi
    └── data/
        └── results.json     ← ŞAMPİYONA SKORLARINI BURADAN GÜNCELLEYİN
```

### Logo
Logo `src/assets/logo.png` içinde; header ve footer'da otomatik görünür.

### Dil (TR / EN)
Sağ üstteki TR/EN düğmesi dili değiştirir. Türkçe metinler `index.html` içinde durur.
İngilizceleri dosyanın sonundaki `EN = { ... }` sözlüğündedir. Bir metni değiştirirken
öğenin `data-i="..."` anahtarına bakın ve İngilizcesini de sözlükte güncelleyin.

---

## 🏆 Şampiyona Sonuçları Güncelleme Rehberi

`src/data/results.json` dosyasını herhangi bir metin editörüyle açın.

### Güncellenecek Alanlar

#### 0. Şampiyonayı Açma / Kapatma
```json
{ "active": true }    ← Şampiyona başlayınca true yapın, bitince false
```
`"active": false` iken sitede "Şu anda devam eden bir şampiyona yok" mesajı görünür.

#### 1. Genel Bilgiler
```json
{
  "championship": "İzmir Pickleball Şampiyonası 2027",
  "currentRound": "Çeyrek Final",    ← Aşama adını değiştir
  "lastUpdated": "2025-04-11T14:00:00"  ← Güncelleme zamanı
}
```

#### 2. Maç Skoru Güncelleme
```json
{
  "id": "ET-A-001",
  "player1": "Ali Hoca",
  "player2": "Murat Demir",
  "score": "11-9, 11-7",     ← SKORU BURAYA YAZ (virgülle setleri ayır)
  "status": "Tamamlandı"     ← "Bekliyor" / "Devam Ediyor" / "Tamamlandı"
}
```

#### 3. Puan Durumu Güncelleme
```json
{
  "rank": 1,
  "player": "Ali Hoca",
  "played": 3,    ← Oynanan maç sayısı
  "won": 2,       ← Galibiyet
  "lost": 1,      ← Mağlubiyet
  "points": 4     ← Toplam puan (genellikle galibiyet x 2)
}
```

### Status Değerleri
| Değer | Açıklama | Renk |
|-------|----------|------|
| `"Bekliyor"` | Maç henüz başlamadı | Gri |
| `"Devam Ediyor"` | Maç oynanıyor (turuncu çerçeve + canlı) | Turuncu |
| `"Tamamlandı"` | Maç bitti, skor gösterilir | Mavi |

---

## Renk Paleti (Kurumsal Kimlik)

| Token | Hex | Kullanım |
|-------|-----|----------|
| Navy (Ana) | `#004080` | Başlıklar, kenarlıklar, menü arkaplanı |
| Sky Blue (İkincil) | `#00BFFF` | Vurgular, butonlar, hover efektleri |
| Orange (Aksan) | `#FF8C00` | CTA butonlar, "devam ediyor" göstergesi |

---

## Siteyi Açmak

Dosyaları bir web sunucusundan açın (CORS kısıtlaması nedeniyle çift tıklayarak açmak results.json'u yükleyemez):

```bash
# Python ile basit sunucu:
cd pisk
python3 -m http.server 8080
# Tarayıcıda: http://localhost:8080
```

Veya VS Code Live Server eklentisini kullanın.
