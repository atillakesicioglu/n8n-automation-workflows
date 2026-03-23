# Aldekon WhatsApp Assistant

## 🇬🇧 English
- **What it does:** Multilingual WhatsApp sales/support assistant for ALDEKON with strict RAG policy, PDF catalog sending, and escalation/reporting flows.
- **Trigger type:** WhatsApp trigger.
- **Services used:** WhatsApp Cloud API, OpenAI, Supabase (history), Supabase vector retrieval, Google Sheets, Google Drive.
- **Logic summary:** inbound WhatsApp -> store history -> AI produces structured JSON (`detected_language`, `send_pdf`, `transfer_to_agent`, `response_message`) -> sends reply and optional language-specific catalog; includes admin report path.
- **Setup:** configure WhatsApp credentials, Supabase tables (`aldekon`, `aldekon-histories`), Google Drive file links, Google Sheets photo source.
- **Required credentials/env:** WhatsApp trigger/API, OpenAI, Supabase, Google Drive, Google Sheets.
- **Expected input/output:** input WhatsApp message events; output customer reply, optional PDF/images, optional internal escalation notifications.

## 🇹🇷 Türkçe
- **Ne yapar:** ALDEKON için çok dilli, RAG kuralı sıkı uygulanmış WhatsApp satış/destek asistanıdır; katalog gönderimi ve raporlama/aktarımı içerir.
- **Tetikleyici tipi:** WhatsApp tetikleyici.
- **Kullanılan servisler:** WhatsApp Cloud API, OpenAI, Supabase (geçmiş), Supabase vector retrieval, Google Sheets, Google Drive.
- **Adım özeti:** gelen mesaj kaydedilir -> AI yapılandırılmış JSON üretir (`detected_language`, `send_pdf`, `transfer_to_agent`, `response_message`) -> yanıt ve gerekirse dil bazlı katalog gönderilir; ayrıca yönetici rapor yolu vardır.
- **Kurulum:** WhatsApp credential’ları, Supabase tabloları (`aldekon`, `aldekon-histories`), Google Drive katalog dosyaları ve Google Sheets kaynakları yapılandırılmalı.
- **Gerekli credential/env:** WhatsApp trigger/API, OpenAI, Supabase, Google Drive, Google Sheets.
- **Beklenen giriş/çıkış:** giriş WhatsApp event’i; çıkış müşteri mesajı, opsiyonel PDF/görseller ve opsiyonel iç bildirim.