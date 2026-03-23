# Beyscollection RAG Bot

## 🇬🇧 English
- **What it does:** E-commerce chat assistant that answers product questions using Supabase vector search over uploaded catalog data.
- **Trigger type:** Public chat webhook trigger.
- **Services used:** Chat trigger/webhook response, Gemini/OpenAI models, Supabase vector store, Google Drive file ingestion.
- **Logic summary:** chat request -> AI agent calls retrieval tool for product info -> formats stock/price/options response; separate manual path ingests spreadsheet into vector store.
- **Setup:** run ingestion path first (download xls -> parse -> summarize -> vector insert), then expose chat endpoint.
- **Required credentials/env:** OpenAI, Google Gemini, Supabase, Google Drive.
- **Expected input/output:** input customer chat message; output concise product answer with availability context.

## 🇹🇷 Türkçe
- **Ne yapar:** Yüklenen ürün verisini Supabase vektör aramayla kullanan e-ticaret sohbet asistanıdır.
- **Tetikleyici tipi:** Herkese açık chat webhook tetikleyici.
- **Kullanılan servisler:** Chat trigger/webhook response, Gemini/OpenAI, Supabase vector store, Google Drive ingest.
- **Adım özeti:** chat mesajı gelir -> AI retrieval aracından ürün bilgisi çeker -> stok/fiyat/seçenek odaklı yanıt üretir; ayrı bir manuel yol veri ingest işlemini yapar.
- **Kurulum:** önce ingest yolunu çalıştırın (xls indir -> parse -> özetle -> vektör ekle), sonra chat endpoint’ini yayınlayın.
- **Gerekli credential/env:** OpenAI, Google Gemini, Supabase, Google Drive.
- **Beklenen giriş/çıkış:** giriş müşteri mesajı; çıkış kısa ve ürün odaklı yanıt.