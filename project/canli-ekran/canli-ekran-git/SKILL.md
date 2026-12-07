---
name: canli-ekran-git
description: Canlı Ekran (E:\OYUN_UE) yerel git deposunda commit, etiket ve eski sürüme bakma kuralları. Kayıt yapmadan, dosya geri almadan veya geçmişe bakmadan önce kullan.
---

# Git kuralları (`E:\OYUN_UE\Docs\GIT_KURALLARI.md` özeti)

Tek çalışma klasörü, tek dal `main`, uzak depo yok. Birden çok thread aynı anda çalışır.

1. Mesaj: `[thread-adi] ne yapıldı`.
2. `git add -A` / `git add .` YASAK. Yalnız kendi dosyalarını adıyla ekle.
3. Derleme/paketten önce (kilidi almadan) commit et.
4. Kabul geçince etiket: `git tag <PAKET>-tamam`, paket için `paket-YYYY-MM-DD`.
5. `checkout --`, `restore`, `reset --hard`, `stash`, `clean`, dal değiştirme YASAK: başkasının yarım işini siler.
6. Eski hâl çalışma klasörüne değil başka yere: `cmd /c "git -C E:\OYUN_UE show <kayit>:<yol> > E:\OYUN_UE\gecici\x"` (PowerShell `>` kodlamayı bozar). `.uasset` için `| git lfs smudge`.
7. `index.lock` hatası: birkaç saniye bekle, tekrar dene; elle silme.
8. Uzağa gönderim yalnız Ogün'ün onayıyla.

## İzlenen yerler

`Baslat/ Docs/ Tasarim/`, `.uproject`, `Source/ Config/ Scripts/`, `Content/Data/ Materials/ Maps/`. Başka klasör izlenecekse `.gitignore`'a `!` satırı ve belgeye not. `.uasset/.umap`/görsel LFS'te.

## Gotchas

- Sıcak dosyalar (`TerrariumActor.*`, `TerraSim.*`, `GodPanel.cpp`, `M_Plant`): düzenlemeden hemen önce yeniden oku, küçük değiştir, hemen commit et. Bir thread daha önce başka bir işin satırlarını yanlışlıkla geri aldı (b2deaf6 düzeltmesi): commit öncesi `git diff` ile yalnız kendi satırların mı bak.
