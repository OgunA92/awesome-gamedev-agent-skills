---
name: canli-ekran-ruzgar
description: Canlı Ekran ortak rüzgâr alanı - RuzgarAlani, URuzgarAlaniSubsystem, MPC_Ruzgar, fan aleti; tüm bitkilerin, suyun, tozun (ve sis/petlerin) aynı rüzgârı okuması. Rüzgâr, fan, sallanma, WPO işlerinde kullan.
---

# Rüzgâr (`Docs/RUZGAR_SISTEMI.md`, işin kalanları belgenin sonunda)

## Tek alan, tek doğru

Sim (AmbientWind/Yaw/Gust, fanlar) → `FRuzgarBag::Adim` → `URuzgarAlaniSubsystem` (yumuşatma, evre) → `MPC_Ruzgar` (27 vektör) → malzemeler. C++ tarafı `RuzgarAt(P)` aynı formülü kullanır. Saf matematik `RuzgarAlani.h/.cpp` (`Ruzgar::Hesapla`, `JetHiz`); HLSL eşi `Scripts/ruzgar_malzeme.py` içindeki `ALAN_HLSL` - ikisi birlikte değişir.

- Bitki: `M_Plant` `RuzgarBitki` (pivotta alan, yalnız dikey bileşen döner). Su: `M_Flow`/`M_Water2` `RuzgarDalga`. Toz: `M_Toz`. Yeni malzeme/sis/pet: `MF_RuzgarAlani(Konum cm)` → `Ruzgar` m/s, `Esinti` −1..1.
- Tür karakteri özel ilkel veride. Kayıt parçası `RUZG`.
- Bayraklar: `-RuzgarTest`, `-RuzgarDenetim`. Kanıt: `ruzgar_kanit.ps1` + `ruzgar_kanit.py yanyana ...` (WebM, kare farkı).

## Gotchas

- Bitki MI'lerinde `WindScale` 1 olmalı (aloe 0,3); taş/kütük/kabuk MI'leri 0. Toplu betik yalnız bitki klasörlerine dokunsun.
- Yeni bitki hareket etmiyorsa: MI'si `M_Plant` türevi mi, WindScale>0 mı, pivot verisi var mı.
- Fazı zamanla çarpma (evre sıçrar); evre C++'ta toplanır. Fan aç/kapa yumuşatılmış alanla, sıçrama kare farkıyla kontrol edilir.
- WPO sallanma bitki gölge önbelleğini her kare geçersiz kılar (~5 ms VSM): küçük bitkilerde gölge geçişinde salınımı kıs / `ShadowCacheInvalidationBehavior`.
- MI değişiklikleri git dışı (Content/*): betik commit edilir.
