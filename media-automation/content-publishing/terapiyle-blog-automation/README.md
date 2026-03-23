# Terapiyle Blog Automation

## 🇬🇧 English
- **What it does:** End-to-end AI content pipeline: Turkish blog topic -> SEO title -> long HTML article -> cover image -> alt text -> publish TR/EN/FR posts via API.
- **Trigger type:** Form trigger.
- **Services used:** OpenAI/Gemini, SerpAPI tool, Google Drive (folders/images), HTTP publishing APIs.
- **Logic summary:** topic intake -> title generation -> article JSON/HTML generation -> cover prompt/image creation -> image upload/share -> metadata assembly -> TR post create -> EN/FR translation + publish.
- **Setup:** configure API endpoints/keys, Drive folder IDs, model credentials, and output parsers.
- **Required credentials/env:** OpenAI, Google Gemini, SerpAPI, Google Drive OAuth, HTTP API keys.
- **Expected input/output:** input `Blog Konusu`; output created posts and generated media assets.

## 🇹🇷 Türkçe
- **Ne yapar:** Türkçe blog konusu alıp SEO başlık, uzun HTML içerik, kapak görseli, alt metin üretir; ardından TR/EN/FR gönderileri API üzerinden yayınlar.
- **Tetikleyici tipi:** Form trigger.
- **Kullanılan servisler:** OpenAI/Gemini, SerpAPI, Google Drive, HTTP yayın API’leri.
- **Adım özeti:** konu alınır -> başlık üretilir -> içerik hazırlanır -> kapak prompt/görseli oluşturulur -> görsel yüklenir/paylaşılır -> TR yayın yapılır -> EN/FR çeviri ve yayın tamamlanır.
- **Kurulum:** API endpoint/anahtarları, Drive klasör ID’leri, model credential’ları ve parser ayarları yapılmalı.
- **Gerekli credential/env:** OpenAI, Google Gemini, SerpAPI, Google Drive OAuth, HTTP API anahtarları.
- **Beklenen giriş/çıkış:** giriş `Blog Konusu`; çıkış oluşturulan yazılar ve üretilen görsel varlıkları.