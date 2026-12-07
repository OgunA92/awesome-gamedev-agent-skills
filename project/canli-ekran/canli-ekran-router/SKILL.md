---
name: canli-ekran-router
description: Canlı Ekran (E:\OYUN_UE, UE 5.8 canlı ekosistem terraryumu) projesinde her işin başında okunur; değişmez kuralları verir ve işe uyan proje becerisini seçer. Sis, rüzgâr, cam, bitki/ışık simülasyonu, derleme/paket, doğrulama, git.
---

# Canlı Ekran yönlendirici

Proje: Unreal 5.8 (`D:\UE_5.8`), tek C++ modülü `E:\OYUN_UE\CanliEkranUE\Source\CanliEkranUE`, betikler `CanliEkranUE\Scripts`, belgeler `E:\OYUN_UE\Docs`. Bilgisayara cihaz araçlarıyla (`device_bash`, klasör `E:\OYUN_UE`) erişilir.

## Önce bunu oku, sonra yalnız gerekeni

Beceriler `oguna92/awesome-gamedev-agent-skills` deposunda `project/canli-ekran/<ad>/SKILL.md`. Hesapta kayıtlı değilse oradan oku (her thread'de depo klonlu).

| İş | Beceri |
|---|---|
| Derleme, editör betiği, paketleme, BUILD.lock | `canli-ekran-derleme-paket` |
| Kayıt, commit, eski sürüme bakma | `canli-ekran-git` |
| Kanıt: ekran görüntüsü, FPS/bütçe, kalite kapısı, iki sahne | `canli-ekran-dogrulama` |
| Sis, hacimsel ışık, pus | `canli-ekran-sis` |
| Rüzgâr, fan, bitki/su/toz hareketi | `canli-ekran-ruzgar` |
| Fanus camı, duvarlar, kameraya dönük duvar | `canli-ekran-cam-fanus` |
| Bitki birey modeli, ışık alanı, büyüme, M_Plant, katalog, yeni sistem | `canli-ekran-bitki-sim` |
| İş bitti | `canli-ekran-beceri-guncelle` (her işin son adımı) |

## Değişmez kurallar (sormadan uygula)

1. Görüntü tamamen nettir: alan derinliği, hareket bulanıklığı yok. Ön cam yok, camda buğu/damla yok.
2. Sahneye yalnız Ogün'ün Fab varlıkları ve onaylı Poly Haven taramaları girer; kodla görsel nesne üretilmez (gizmo/arayüz hariç). İndirme ve satın alma yalnız Ogün'ün kendi onayıyla.
3. Godot sürümüne (`...\OYUN\CanliEkran`) dokunulmaz.
4. `build_scene.py` ve `import_fab.py` ÇALIŞTIRILMAZ (seviyeyi siler). Yeni varlık `ice_aktar_v2_hazirla.py` + `ice_aktar_v2.py`. Tür verisi elle düzenlenmez: tek kaynak `katalog_v2_uret.py`.
5. Yerleştirme engeli eklenmez: oyun uyarır, reddetmez.
6. Performans: izleme 30 FPS, düzenleme ≥52 FPS (1080p). Dengeli ≤15 ms, DuvarKagidi ≤12 ms GPU.
7. Yeni sistem `ATerrariumActor`'a alan/işlev eklemez (`Docs/MIMARI.md` §1, §6).
8. Ogün'e soru sorulmaz: yol haritası önerisi varsayılır, karar belgeye yazılır, sonda özetlenir.
9. Komut satırı bayrağı ekleyen, yol haritasının Ek C'sine satır ekler.

## Bağlam ekonomisi

`GERCEKCILIK_YOL_HARITASI.md` 400+ KB: tamamını okuma. `grep -n '^## \|^### '` ile başlıkları al, yalnız kendi paket kartını ve §3, §8.3'ü `sed -n` ile oku. Sıradaki işler için `Docs/SIRADAKI_ISLER.md` başı yeterli.
