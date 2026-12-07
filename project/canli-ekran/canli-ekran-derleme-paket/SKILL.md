---
name: canli-ekran-derleme-paket
description: Canlı Ekran projesinde C++ derleme (UBT), editör Python betiği, oyun paketleme (BuildCookRun → Build_guncel) ve BUILD.lock kilidi. Derlemeden, paketten, oyun koşusundan veya ekran çekiminden önce kullan.
---

# Derleme, editör betiği, paket

## BUILD.lock (zorunlu)

Derleme, editör betiği, paketleme, oyun koşusu, ekran çekimi, FPS ölçümü öncesi:
1. `E:\OYUN_UE\BUILD.lock` varsa içeriğini oku (sahibi thread adı) ve boşalmasını bekle (30–60 sn aralıkla, sonsuza değil; sahibi uzun süre bırakmazsa koordinatöre yaz).
2. Yoksa oluştur, içine kendi thread adını yaz. İş bitince (hata olsa da) sil. Yalnız kendi kilidini sil.
3. Önce kendi değişikliklerini commit et (`canli-ekran-git`).

## Komutlar (PowerShell, cihazda)

- DDC: `${env:UE-LocalDataCachePath}="E:\UE_DDC"`.
- Editör derlemesi: `D:\UE_5.8\Engine\Build\BatchFiles\Build.bat CanliEkranUEEditor Win64 Development -Project="E:\OYUN_UE\CanliEkranUE\CanliEkranUE.uproject" -WaitMutex`. Editör açıksa canlı kodlama ikilisi kilitli olabilir.
- Editör Python betiği: `Scripts\run_editor_script.ps1 -Script <py> -LogName X.log` (zaman aşımı ve kapanışta takılmayı kendisi çözer; malzeme/MI değişiklikleri hep böyle betikle yapılır: `make_*.py`, `fix_*.py`).
- Paket: `D:\UE_5.8\Engine\Build\BatchFiles\RunUAT.bat BuildCookRun -project=E:\OYUN_UE\CanliEkranUE\CanliEkranUE.uproject -noP4 -platform=Win64 -clientconfig=Development -build -cook -stage -pak -iostore -archive -archivedirectory=E:\OYUN_UE\Build_guncel -unattended -utf8output > E:\OYUN_UE\package_<ad>.log`.

## Paketlemeden önce

- `Build_guncel`'i `Build_guncel_yedek_<tarih>_<ad>` olarak yedekle (Ogün `Baslat\*.bat` ile bunu açar).
- `git log` ile başka thread'lerin son commit'lerini gör; HEAD'den paketle, onların işini geri alma.
- Pakette yeni özelliği dene, sonra FPS'i ölç (`canli-ekran-dogrulama`).

## Gotchas

- Türkçe karakterli yol derleyiciyi bozar: her şey `E:\OYUN_UE` altından (eski `F:` yolları belgelerde kalmış olabilir, `E:` kullan).
- Unity derlemede anonim ad alanı yardımcıları çakışır (C2084): yardımcılara dosyaya özel önek ver. Yeni `.cpp`'nin ilk başlığı kendi `.h`'si olmalı (IWYU); şüphede `-DisableUnity` ile dene.
- `Content/*` çoğu git dışı (Megascans/Flora MI'leri, `M_Yosun`): betikle yapılan değişiklik yalnız diskte durur; betiği commit et ki tekrar koşulabilsin.
- Toplu MI betiği yalnız hedef klasöre dokunmalı (rüzgârda 51 taş MI'si yanlışlıkla değişmişti).
- Paket günlüğünde `error`/`Warning: ... Failed` ara; `BUILD SUCCESSFUL` görmeden "paketlendi" deme.
