---
name: canli-ekran-bitki-sim
description: Canlı Ekran simülasyon ve bitki işleri - birey bitki modeli (S05), ışık alanı (S03, DLI, gölge), büyüme/solma görseli (M_Plant), tür kataloğu, yeni ITerraSystem ekleme. Bitki büyümesi, ışık hesabı, simülasyon, katalog işlerinde kullan.
---

# Simülasyon ve bitkiler

Okunacaklar (yalnız ilgili bölüm): `Docs/MIMARI.md` (§1 tek kural, §6 yeni sistem, §14 birey bitki), `Docs/ISIK_ALANI.md`, `Docs/SIM_V2_TASARIM.md` (büyük: grep ile), `G05_KARARLAR.md`, `G13_KARARLAR.md`.

## Mimari

- Yeni sistem = iki dosya: `ITerraSystem` (`Name/Start/Step/StepInterval/Save/Load`). Fanusa yalnız `ITerraWorld` ile bakar, kalıcı nesne `FEntityRegistry`'de, iletişim `FTerraEventBus`. Arayüzde yoksa `ITerraWorld`'e sorgu ekle, `TerraWorldLink.cpp`'de uygula, MIMARI §3'e satır yaz. `TerrariumActor.h` dahil edilmez.
- Birey bitki: `TerraBitki*.cpp`, `TerrariumBitki*.cpp`; her bitki kimlikli birey. Işık alanı: `LightField`, `TerrariumIsikAlani.cpp`.
- Örnek başına veri tablosu `BitkiVeri` (TerraFloraGecis): 0 hasar, 1 rüzgâr, 2 görünürlük, 3 ... - yeni kanal eklemeden önce tabloya bak.

## Gotchas

- Determinizm: ışık alanı işi duvar saatinden bağımsız (aynı tohum → aynı sonuç). İleri sarmada iş tamamlanır; gerçek zamanda sabit iş bütçesi. Kapı aynı tohumla iki koşunun sağlama toplamını karşılaştırır.
- `M_Plant` tek sahiplidir: aynı anda tek thread yazar (G05/G13/ışık/rüzgâr hepsi dokunur). Betiklerin (`fix_*.py`) öncekilerin bloklarını koruduğunu kontrol et (Transform girişi bir kez bozuldu).
- Parlaklık sınırı: albedo 0,6, geçen ışık 0,55.
- Tür verisi yalnız `katalog_v2_uret.py` ile; JSON'u elle düzenleme.
- Su bütçesi: birey modelinde terleme eski modelin 6–9 katı; değişiklik sonrası 30 günlük su kaybını ölç (`simtest.ps1`, `SimTestCommandlet`).
- Ölüm serbesttir (yerleştirme reddedilmez), ama 6/10/30 günlük ölüm özeti kapıda gerilememeli.
