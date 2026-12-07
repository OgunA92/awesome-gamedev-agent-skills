---
name: canli-ekran-dogrulama
description: Canlı Ekran'da bir değişikliği kanıtlama - ekran görüntüsü (shot.ps1), kalite kapısı, performans bütçesi ve FPS ölçümü (perf_matris), iki sahne kuralı, Ogün'ün kaydını koruma. Görüntüye veya simülasyona dokunan her işin sonunda kullan.
---

# Doğrulama ve kanıt

"Yaptım" kanıt değildir. Görüntü/simülasyon işi her kabul ölçütünü İKİ sahnede gösterir: varsayılan fanus (`-TerraFresh -KutuSifirla`) ve Ogün'ün kaydının kopyası. Her koşu `BUILD.lock` altında.

## Araçlar (`CanliEkranUE\Scripts`)

- `shot.ps1 -Out E:\OYUN_UE\Shots\<is>\x.png -Extra "-TerraHour=11 -TerraFresh" [-Exe <paket exe>] [-RenderOffScreen] -Log <benzersiz>.log` → ısınma, FPS, görüntü. Paralel çekimde her biri ayrı `-Log`.
- `kalite_kapisi.ps1 [-Hizli]` → iki sahne, altın karelerle fark, 3 basamak GPU süresi, ölüm özeti, rapor `Docs/Raporlar/`. Altın tabanı (`-TabanYaz`) yalnız kareleri gözle kontrol ettikten sonra.
- `perf_matris.ps1 -Exe <paket>\Windows\CanliEkranUE.exe -Out ...` → `[Butce] OLCUM` satırları, `matris.md`.
- Önce/sonra: değişikliğin kapatma bayrağıyla (`-SisMesafeEski`, `-CamDuvarYok` gibi) aynı kareyi çek, yan yana koy.
- Kalite rubriği: `RUBRIK.md`; karne `Scripts/karne_olcum.py`.

## Bütçe (1080p, RX 6700 XT)

Dengeli ≤15 ms GPU (bugün 12,1/13,5), DuvarKagidi ≤12 ms, oyun iş parçacığı ort. ≤12 ms. Kalan pay ~1,5 ms: yeni sistem aşarsa `PERFORMANS_BUTCESI.md`'yi güncelle. Önce/sonra `-ShotProfile` (GPU) ve `-PerfOlc` (CPU) ver.

## Gotchas

- Ogün'ün kaydı salt okunur (paketli oyun: `%LOCALAPPDATA%\CanliEkran`). Deneme `kayit_kopyala.ps1` ile kopya + `-UserDir`/`-KayitKlasoru` ile. `-KayitOku` telafiden geçirir, gerçek hâli göstermez.
- Ogün oyunu açıksa ekranı bölme: `-RenderOffScreen`.
- `[AutoShot] FPS` satırı kare hızı için esastır.
- Görüntüyü kendin aç ve bak (Read ile PNG); sadece günlük satırına güvenme. Kişiye gösterilecek kanıtı `C:\Users\oguna\Desktop\AI Konuları\OYUN\kanit\<is>\` altına, video ise 25 MB altı.
- Uzun belirsiz koşu yerine sabit adımlı kanıt bayrakları (`-SisHareketTest`, `-RuzgarTest`) kullan.
