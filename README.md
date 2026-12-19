# Yeni IoT Cihazlarında Etiketsiz Botnet Tespiti: N-BaIoT Üzerinde DANN ile Cihazlar Arası Aktarım

**Ders:** Mühendislikte Yapay Sinir Ağları İleri Uygulamaları — Aktarımlı Öğrenme Proje Ödevi (2026-2027 Güz)
**Öğrenci:** Selinnur Erdek (26502405030) — Sakarya Uygulamalı Bilimler Üniversitesi, Bilgisayar Mühendisliği
**Öğretim Üyesi:** Dr. Öğr. Üyesi Muhammed Ali Nur Öz

## Problem
Ağa yeni bir IoT cihazı eklendiğinde o cihaz için etiketli saldırı verisi yoktur ve başka cihazlarda eğitilen modeller cihazlar arası trafik farkı (alan kayması) nedeniyle başarım kaybeder. Bu projede bir cihazda (kaynak) öğrenilen botnet bilgisinin yeni bir cihaza (hedef) **önceden eğitilmiş ağırlık kullanmadan**, alan-çekişmeli sinir ağı (**DANN**, Ganin & Lempitsky) ile aktarılması incelenmiştir.

## Ana sonuçlar (makro F1, 9 sınıf; doğruluk ve kayıp not defterinin 9b bölümünde)
| Yöntem | Hedef etiketi | Ortalama F1 (3 ana çift) |
|---|---|---|
| Sıfırdan eğitim (temel model) | sınıf başına 5 / 10 / 50 | 0,761 / 0,807 / 0,903 |
| Kaynak-only (uyarlama yok) | 0 | 0,836 |
| Kaynak-only + hedef ölçek | 0 | 0,890 |
| **DANN (λ=0,1 / 0,3)** | **0** | **0,904 / 0,914** |
| Yarı denetimli DANN (λ=0,1) | sınıf başına 5 / 10 / 50 | 0,896 / 0,923 / 0,952 |

- Hiç hedef etiketi kullanmayan DANN, sınıf başına 50 etiketle sıfırdan eğitilen modelle aynı düzeydedir; aktarımla 10 etiket, sıfırdan 50 etiketi geçer.
- Termostat → kamera aktarımında DANN başarımı 0,755'ten (kaynak-only) 0,903'e çıkarmıştır.
- 42 cihaz çiftinde (λ=0,1) ortalama başarım 0,856'dan 0,883'e yükselmiş, 32 çift iyileşmiştir. Kazancı MMD mesafesi değil (ρ = 0,02), DANN öncesi kalan açık belirler (ρ = 0,67).
- Veri kalitesi denetiminde Gafgyt TCP/UDP sınıflarının neredeyse tamamen tekrar eden kayıtlardan oluştuğu (%18,3 eğitim–test sızıntısı) bulunmuş ve bu sınıflar çıkarılmıştır.

## Depo yapısı
```
notebooks/   ysa_aktarimli_ogrenme.ipynb — tüm iş akışı; bütün tablolar ve şekiller çıktılarında
```

## Çalıştırma (Google Colab)
1. `notebooks/ysa_aktarimli_ogrenme.ipynb` dosyasını Colab'da açın.
2. *Çalışma zamanı → Çalışma zamanı türünü değiştir → T4 GPU*.
3. *Çalışma zamanı → Tümünü çalıştır* (≈ 27 dk). Veri UCI'den otomatik indirilir; sonuçlar Drive'da `MyDrive/ysa_proje_final` klasörüne kaydedilir.

| Not defteri bölümü | İçerik |
|---|---|
| 0–3 | Kurulum, veri indirme ve örnekleme, eğitim–test bölmesi, veri kalitesi denetimi |
| 4–6 | Ortak model/eğitim fonksiyonları, karışıklık matrisi, kaynak-only matrisi ve MMD |
| 7 | Temel model (az etiketle sıfırdan eğitim) |
| 8–9a | DANN ve karşılaştırılan yöntemler, λ duyarlılığı, sonuç tabloları ve öğrenme eğrisi |
| 9b | Ek ölçümler: makro F1, doğruluk (accuracy) ve kayıp (loss); tek başına çalışır |
| 10 | 42 cihaz çifti taraması |
| 11 | t-SNE, katman ve sınıf hizalama analizi |

## Veri seti
N-BaIoT — Meidan vd. (2018), UCI Machine Learning Repository, CC BY 4.0:
https://archive.ics.uci.edu/dataset/442/detection+of+iot+botnet+attacks+n+baiot
Veri boyutu nedeniyle (örneklenmiş hâli ~338 MB) depoya eklenmemiştir; not defteri veriyi otomatik indirir.

## Gereksinimler
Python 3, `pip install -r requirements.txt` (Colab'da hepsi hazır gelir; yalnızca `unrar` not defterinde kurulur).
