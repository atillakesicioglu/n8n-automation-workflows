# Trendyol Customer Q&A

## 🇬🇧 English
- **What it does:** Automates Trendyol customer question handling using RAG over product data and Trendyol API calls.
- **Trigger type:** Manual trigger (designed as an execution pipeline).
- **Services used:** Google Drive/xls ingestion, Supabase vector store, OpenAI agent, HTTP requests to Trendyol endpoints.
- **Logic summary:** ingests product file to vector DB -> fetches marketplace questions -> AI prepares context-grounded responses -> posts answers back via API.
- **Setup:** configure Trendyol API credentials (`SELLER_ID`, `API_KEY`, `API_SECRET`), Supabase table/query, source file access.
- **Required credentials/env:** Supabase, OpenAI, Trendyol API auth, Google Drive/HTTP credentials.
- **Expected input/output:** input via manual run; output answered question records and API post operations.

## 🇹🇷 Türkçe
- **Ne yapar:** Trendyol müşteri sorularını ürün verisine dayalı RAG yaklaşımıyla otomatik yanıtlar.
- **Tetikleyici tipi:** Manuel tetikleyici (pipeline akışı).
- **Kullanılan servisler:** Google Drive/xls ingest, Supabase vector store, OpenAI agent, Trendyol API HTTP çağrıları.
- **Adım özeti:** ürün verisi vektör veritabanına işlenir -> soru listesi çekilir -> AI bağlama dayalı cevap üretir -> yanıtlar API ile geri yazılır.
- **Kurulum:** Trendyol API bilgileri (`SELLER_ID`, `API_KEY`, `API_SECRET`), Supabase tablo/sorgu ve kaynak dosya erişimi ayarlanmalı.
- **Gerekli credential/env:** Supabase, OpenAI, Trendyol API yetkilendirmesi, Google Drive/HTTP credential’ları.
- **Beklenen giriş/çıkış:** giriş manuel çalıştırma; çıkış yanıtlanan soru kayıtları ve API gönderimleri.