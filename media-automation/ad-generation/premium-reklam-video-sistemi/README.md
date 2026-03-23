# Premium Reklam Video Sistemi

## 🇬🇧 English
- **What it does:** Reads ad jobs from Google Sheets and routes generation through Veo/Sora/Nano+Veo pipelines, then writes finished video URL back.
- **Trigger type:** Manual trigger.
- **Services used:** Google Sheets, OpenAI prompt generation, Kie AI endpoints (Nano/Veo/Sora), image analysis, wait/poll loops.
- **Logic summary:** pick first `Status=Ready` row -> branch by `Model` -> generate image/video assets -> poll until success -> update row as `Finished` with output URL.
- **Setup:** connect Sheets + AI credentials, configure model endpoints and auth headers.
- **Required credentials/env:** Google Sheets OAuth, OpenAI, HTTP header auth for Kie APIs.
- **Expected input/output:** input job row from sheet; output updated sheet row with `Finished Video`.

## 🇹🇷 Türkçe
- **Ne yapar:** Google Sheets’te `Ready` durumundaki reklam işleri için model bazlı (Veo/Sora/Nano+Veo) video üretimi yapar ve sonuç linkini sheet’e yazar.
- **Tetikleyici tipi:** Manuel tetikleyici.
- **Kullanılan servisler:** Google Sheets, OpenAI prompt üretimi, Kie AI endpoint’leri, görsel analiz, bekleme/polling döngüleri.
- **Adım özeti:** `Ready` satırını alır -> `Model` alanına göre dallanır -> görsel/video üretir -> başarıya kadar sorgular -> satırı `Finished` ve video URL ile günceller.
- **Kurulum:** Sheets + AI credential’ları ve Kie API auth/header yapılandırması yapılmalı.
- **Gerekli credential/env:** Google Sheets OAuth, OpenAI, Kie API için HTTP header auth.
- **Beklenen giriş/çıkış:** giriş sheet iş satırı; çıkış `Finished Video` alanı güncellenmiş satır.