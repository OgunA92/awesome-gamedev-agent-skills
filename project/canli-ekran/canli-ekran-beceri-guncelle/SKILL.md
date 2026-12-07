---
name: canli-ekran-beceri-guncelle
description: Canlı Ekran projesinde her iş bitiminde, sonuç mesajından önce çalıştır - işten çıkan dersleri, değişen kuralları, yeni bayrak/dosyaları ilgili canli-ekran-* becerisine birkaç satırla ekler, eskiyen bilgiyi siler, becerileri kısa tutar; sonra kendi Öğrenilenler bölümünü günceller.
---

# Becerileri güncelle (her işin son adımı)

## Çekirdek (DEĞİŞMEZ: bu bölüm ve Adımlar düzenlenmez; yalnız Ogün değiştirir)

- Kaynak: `oguna92/awesome-gamedev-agent-skills` deposu, `project/canli-ekran/<beceri>/SKILL.md`. Hesaptaki kopya ancak Ogün öneri kartını kaydedince değişir.
- Satır sınırı: her beceri ≤80 satır, router ≤50, bu dosyanın Öğrenilenler bölümü ≤10 madde. Sınır aşılırsa ekleme yapmadan önce en eski/en az değerli satırı sil.
- Yalnız doğrulanmış, tekrar edecek bilgi yazılır. Genel UE bilgisi, iş hikâyesi, ölçüm ayrıntısı yazılmaz (onlar `Docs/`'a gider); belgeye işaret edilir, kopyalanmaz.
- Çelişen veya eskiyen satır silinir, yanına "eski" notu düşülmez.
- Az token: yalnız değişecek dosyayı oku; tüm becerileri yükleme.

## Adımlar

1. **Topla:** bu işin yeni tuzakları (belirti → neden → çözüm), değişen kural/yol/eşik, yeni dosya-betik-bayrak, eskiyen bilgi. Yoksa "beceri değişikliği gerekmedi" de ve 6. adıma geç.
2. **Seç:** `canli-ekran-router` tablosundan beceri. Hiçbiri tutmuyor ve konu tekrar edecekse yeni beceri (`canli-ekran-<konu>`) aç, router tablosuna satır ekle.
3. **Düzenle:** 1–5 satır ekle/değiştir, eskiyeni sil, satır sınırını kontrol et (`wc -l`).
4. **Kaydet:** depoda güncel `main`'den `git checkout -B claude/beceri-<is>`; yalnız değişen dosyaları ekle; commit `[<thread-adi>] beceri: <ne>`; push; PR aç (`Canlı Ekran becerileri: <is>`). Push reddedilirse `git fetch` + merge, zorla gönderme.
5. **Hesaba öner:** `propose_skills`, `kind: improvement`, `target: <beceri>`, yalnız fark `edits` olarak. Araç yoksa PR linki yeter.
6. **Kendini güncelle:** bu çalıştırmada güncelleme sürecine dair yeni bir ders çıktıysa (ör. bir adım gereksizdi, bir hata tekrarlandı) aşağıdaki Öğrenilenler'e tek satır ekle veya birini değiştir. Yalnız o bölüme dokun. 4–5. adımlara dahil et.
7. Sonuç mesajına tek satır: "Beceri güncellendi: <beceri> (<ne>)".

## Öğrenilenler (bu çalıştırmalar günceller, ≤10 madde)

- Beceriler depodan okunur; hesapta kayıtlı olmayan bir beceriyi router'daki yoldan `cat` ile oku.
