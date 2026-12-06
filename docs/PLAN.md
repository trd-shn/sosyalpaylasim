# Sosyal Paylaşım Paneli — Plan

## Amaç
Drive'daki hazır içerikleri Instagram, Facebook, TikTok ve YouTube'a
planlı olarak paylaşan, tek kullanıcılı web paneli.
Kullanıcının birden çok markası/hesap grubu var. Üstteki seçiciyle grup değiştirilir.

## Kararlar
- Paylaşım: platform API'lerine doğrudan bağlantı.
- Drive düzeni: her gönderi bir klasör (medya + `metin.txt`).
- Giriş: e-posta + şifre. Tek kullanıcı.
- Hesap grupları: her grubun kendi sosyal hesapları ve Drive klasörü olur.

## Mimari
- **Arayüz:** React + Vite. GitHub Pages üzerinde, GitHub Actions ile otomatik yayın.
- **Arka uç:** Supabase.
  - Auth: e-posta + şifre.
  - Postgres: kullanıcılar, bağlı hesaplar, gönderiler, plan.
  - Edge Functions: OAuth dönüşleri, Drive okuma, paylaşım.
  - pg_cron: her dakika zamanı gelen gönderileri paylaşır.
  - Vault: platform token'ları şifreli saklanır.
- Gizli anahtarlar sadece Supabase'de durur. Tarayıcıya hiç gitmez.

## Veri Modeli
- `brands`: hesap grubu (ad, Drive ana klasörü).
- `connected_accounts`: gruba bağlı hesaplar (platform, hesap adı, token ref).
- `posts`: Drive klasörü, metin, medya, hedef hesaplar, plan zamanı.
- `post_targets`: gönderi × hesap; durum (bekliyor, paylaşılıyor, paylaşıldı, hata), hata mesajı, platform linki.

Tüm tablolarda RLS: sadece giriş yapmış sahip erişir.

## Kullanıcı Akışı
1. Giriş yap.
2. Hesap grubu oluştur veya seç.
3. Gruba Google (Drive + YouTube), Meta (Instagram + Facebook) ve TikTok hesaplarını bağla.
4. Grubun Drive ana klasörünü seç. Alt klasörler gönderi olarak listelenir.
5. Gönderi seç, hedef hesapları ve tarihi seç, planla.
6. Takvim ve liste görünümünde durumu izle.
7. Üstteki seçiciyle başka gruba geç.

## Platform Notları
- Instagram: Business/Creator hesap ve bağlı Facebook sayfası gerekir.
- Facebook: sayfa paylaşımı.
- TikTok: denetim onayı gelene kadar paylaşımlar gizli düşer.
- YouTube: günlük yükleme kotası var.

## Kullanıcının Yapması Gereken (kaçınılmaz)
Bunları sadece hesap sahibi yapabilir. Claude adım adım rehber hazırlar.
1. Google Cloud projesi + OAuth istemcisi (Drive, YouTube).
2. Meta geliştirici uygulaması (Instagram, Facebook).
3. TikTok geliştirici uygulaması.

Uygulama incelemesi gerekmez: sadece kendi hesaplar kullanılır.
İstisna: TikTok denetimi olmadan paylaşımlar gizli düşer.

## Aşamalar
1. Supabase projesi, şema, RLS, giriş, hesap grupları. Arayüz iskeleti, Pages yayını.
2. Google bağlantısı, Drive klasör okuma, gönderi oluşturma.
3. Planlama, pg_cron, YouTube paylaşımı.
4. Instagram + Facebook paylaşımı.
5. TikTok paylaşımı.
6. Takvim görünümü, hata bildirimleri, son rötuşlar.
