---
name: canli-ekran-cam-fanus
description: Canlı Ekran fanus kutusu ve koyu (füme) şeffaf cam duvarlar - M_CamDuvar, CamPM, kameraya dönük duvarın gizlenmesi, çizim sırası, duvar kaynağı/hortum. Cam, duvar, tavan, kutu boyutu işlerinde kullan.
---

# Fanus ve cam (`TerrariumBox.cpp`, `[cam-duvar]` işi)

- Ön dışındaki her kenar ve tavan, İÇE bakan TEK yüzlü düz camla (`CamPM`, `BuildCamDuvar`) kaplanır: dış yüzü kameraya dönük panel arka yüz ayıklamasıyla kendiliğinden gizlenir. Düzenleme modunda kameraya dönük eski duvarlar ayrıca gizlenir (nokta çarpımı kuralı) - bu kural korunur.
- `M_CamDuvar` (`Scripts/make_cam_duvar.py`): opaklık 0,45, kenar 0,8, Fresnel üs 4, Before DOF, öncelik -10, kırılma yok, gölge düşürmez. Su, sis (10), bitkiler hep camın üstüne çizilir.
- Eski opak duvarlar gizli gölge vericisi olarak kalır (ışık davranışı değişmesin).
- Bayraklar: `-CamDuvarYok` (eski görünüm), `-CamOpak=`, `-CamKenar=`, `-HortumYok`.
- Kural 1: ÖN CAM YOK, camda buğu/damla yok.

## Gotchas

- Şeffaf camda havada asılı nesne görünür: duvar kaynağı oluğu camın içinden başlar (ağız ≥2,4 cm içeride), pompa hortumu vantuzla toprağa iner.
- Yeni yarı saydam malzeme eklerken önceliği cam (-10) ve sis (10) ile karşılaştır; yanlış sırada sis camın arkasında kaybolur.
- Kutu boyutu aracı (çokgen fanus, yeniden örnekleme) camı, sis kırpma zarfını ve su kesitini birlikte etkiler: boyut değişiminde üçünü de çek.
