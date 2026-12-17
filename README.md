<p align="center"><img src="gorseller/kovan-takip-ikon.png" width="120" alt="Kovan Takip simgesi"></p>

# Kovan Takip — internetsiz çalışan arıcılık uygulaması

> **Geliştirici: furxtan · Powered by furxtan**

**English summary:** Kovan Takip is an offline-first beekeeping app for a real family apiary of about 100 hives in the Thrace region of Türkiye. Its main user is a beekeeper over 65, so the interface is built for large buttons, gloves and sunlight. It records apiaries, hives, queens (with a full lineage tree), inspections and actions, generates reminders with a rule engine, and shows weather and climate thresholds. Built with Expo / React Native (TypeScript), SQLite on the device and Supabase (Postgres + Auth) for sync. Status: development/demo, not a commercial product.

---

## Neden?

Babam yaklaşık 100 kovanla arıcılık yapıyor. Arılıkta internet yok, muayene eldivenle ve güneş altında yapılıyor, kullanıcı teknolojiye uzak olabilir. Kâğıt deftere yazılan bilgiler kayboluyor ve hatırlatmalar unutuluyor. Bu uygulama sahada hızlı kayıt ve otomatik hatırlatma için tasarlandı.

## Özellikler

- **Offline-first:** veriler telefonda SQLite'ta tutulur, internet gelince Supabase ile eşitlenir (kuyruk, push/pull, çakışma günlüğü, "son yazan kazanır" kuralı).
- **Arılık, kovan, ana arı:** ana arı ayrı tabloda tutulur ve kovandan kovana geçer; `mother_queen_id` alanıyla soy ağacı gösterilir.
- **Kimlik sistemi:** her kovanın değişmeyen iç kimliği (UUID), boyadaki numarası ve resmî plaka numarası ayrı tutulur; QR etiket basma ve tarama ile kovan sayfası açılır.
- **Hızlı muayene:** son kovandan +1/−1 geçiş, büyük sayı tuş takımı, "Kaydet ve sıradaki kovan".
- **Görev/kural motoru:** muayene ve işlemlerden otomatik hatırlatma üretir.
- **Hava ve iklim:** Open-Meteo (anahtar gerektirmez) ile hava durumu, geçmiş iklim verisinden mevsim takvimi ve eşik tavsiyeleri.
- **Güvenlik:** Supabase satır düzeyi güvenlik (RLS); başkasının kovanına kayıt bağlanmasını engelleyen sahiplik kontrolleri.
- **Arayüz tamamen Türkçe.**

## Teknoloji

Expo SDK 57 · React Native 0.86 · React 19 · TypeScript · Expo Router · expo-sqlite · expo-camera (QR) · expo-location · Supabase (Postgres, Auth) · Open-Meteo

## Proje yapısı (asıl depodaki)

```
app/                 ekranlar (arılık, kovan, ana arı, muayene, görevler, hava, QR tarama)
src/db/              SQLite şeması, 8 migration, repository katmanı
src/sync/            eşitleme kuyruğu, push/pull, çakışma günlüğü
src/rules/           görev üretim kural motoru
src/lib/             hava, iklim, konum, QR etiket yardımcıları
src/components/      büyük düğmeli, sade tasarım bileşenleri
supabase/migrations/ 13 SQL migration (RLS dahil)
```

## Geliştirme süreci

- 20–24 Ağustos 2026, 42 commit, adım adım şartnameyle (Faz 1 şartnamesi depoda).
- Yapay zekâ destekli geliştirildi (Claude Code); kararlar ve kurallar `CLAUDE.md` / `AGENTS.md` dosyalarında.
- Lisans: MIT.

## Durum ve eksikler (dürüst)

- Geliştirme/demo aşaması; gerçek arıcılık sezonunda saha denemesi henüz yapılmadı.
- Otomatik test yok; canlı Supabase arka ucu kurulmadı.
- Sıradaki: README ve testler, saha pilotu, kullanıcı geri bildirimi.

## Yayınlanabilir dosyalar

Asıl kod GitHub'da **özel** depoda (`kovan-takip`). Herkese açmadan önce:

| Dosya / klasör | Karar |
|---|---|
| `app/`, `src/`, `supabase/`, `assets/`, `package.json`, `tsconfig.json`, `app.json`, `LICENSE`, `kovan-takip-faz1-sartname.md` | Yayınlanabilir |
| `.claude/settings.local.json` | **Kaldırılmalı** (yerel ayar, depoya yanlışlıkla girmiş) |
| `CLAUDE.md`, `AGENTS.md`, `prompt-paketi.md` | İsteğe bağlı; yayınlamadan önce kişisel bilgi (yaş, konum) gözden geçirilmeli |
| Commit geçmişi | Temiz tek commit'lik yeni bir depo önerilir |

---

**Geliştirici: furxtan · Powered by furxtan**
