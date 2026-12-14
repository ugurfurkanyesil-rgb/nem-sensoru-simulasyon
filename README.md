# Kapasitif bağıl nem sensörü: simülasyonlar

EEM359 Algılayıcılar ve Dönüştürücüler dersi, 11. Grup sunumu için hazırlanan tarayıcı simülasyonları.
Kurulum gerekmez; her dosya tek başına çalışan bir HTML sayfasıdır.

| Dosya | İçerik |
| --- | --- |
| `kapak.html` | Nem → polimer → kapasite, canlı C grafiği |
| `bagil-nem.html` | Sabit su buharında sıcaklık değişince RH’nin değişmesi (Pv = 11 hPa varsayımsal) |
| `prensip.html` | Polimere giren su ve HS1101LF kapasitesi |
| `karakteristik.html` | HS1101LF C–RH eğrisi, tablo noktaları ve doğrusal yaklaşım |
| `osiloskop-555.html` | 555 astable: Vc ve Vout izleri, frekans ve 100 ms sayım |

## Kaynaklar
- HS1101LF datasheet (Humirel / TE Connectivity): C = 180 pF @55 %RH, 0,31 pF/%RH, polinom ve tablo
- TI HDC1080 datasheet (SNAS672A)
- WMO, Guide to Meteorological Instruments and Methods of Observation (CIMO Guide, No. 8): ew = 6,112·exp(17,62·t / (243,12 + t)) hPa

## Kabuller
- 555 frekansı için f ∝ 1/C ideal modeli (55 %RH’de 6660 Hz referans)
