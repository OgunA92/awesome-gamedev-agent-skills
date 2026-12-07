---
name: canli-ekran-sis
description: Canlı Ekran fanusundaki sis/pus - ışın yürütmeli sis (M_SisIsin), yalnız fanus içinde kalma, her kamera uzaklığında görünme, titremesizlik. Sis, pus, hacimsel ışık, ışık huzmesi işlerinde kullan.
---

# Sis (`[sis-mesafe]` işinden dersler)

## Bugünkü yapı

- Ana sis: **ışın yürütmeli** `M_SisIsin` (üreten betik `Scripts/make_sis_isin.py`). Piksel başına dünya uzayında sabit adımlı ışın; adım sayısı kaliteye göre 48/36/24. Öncelik 10, After DOF. Netlik ve yoğunluk kamera uzaklığından bağımsız.
- Işın fanus tabanının dışbükey zarfına (1 cm içeride) sert kırpılır: sis fanus dışına taşmaz.
- Sahne geneli sis (oda pusu) sıfır. Oyuncunun yerel sis hacimleri ışınlı sisin içinde çizilir, bileşenleri oyunda gizli.
- Froxel hacimsel sis (`M_SisHacim`) yalnız `-SisFroxel` ile; froxel pus kutusu kaldırıldı (fanus kenarından blok blok taşıyordu). 'Genel sis' ayarı ışınlı sisin taban pusunu ölçekler.
- Rüzgârla sürüklenme: `canli-ekran-ruzgar` §sis notu (MPC_Ruzgar ikinci MPC olur; bir malzeme en çok 2 MPC).

## Bayraklar

`-SisAdim= -SisParlak= -SisPusK= -SisGenelEski -SisMesafeEski -SisFroxel -SisHareketTest` (sonuncusu sabit adımlı zoom/çevirme, her kare görüntü: titreme ölçümü).

## Gotchas

- Froxel çizim aralığını (VolumetricFogStartDistance/Distance) HER KARE değiştirme: geçmiş kare araması bozulur, zoom/çevirmede titrer. Aralık sabit ve fanusu en uzak kameradan kapsamalı.
- Ogün'ün büyük fanusunda (183×102×120 cm) uzak yörünge 440 cm ve üstten görünüm: test hep bu kameralarla da yapılır.
- Sis camın arkasından/dışarıdan da görünmeli ve sahne derinliğinde durmalı; cam önceliği -10, sis 10.
