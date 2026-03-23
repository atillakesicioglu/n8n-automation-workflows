# 3D Printer Shorts

## 🇬🇧 English
- **What it does:** Daily automation that picks a random video from Google Drive, analyzes it, generates SEO metadata, and uploads to YouTube Shorts.
- **Trigger type:** Schedule trigger.
- **Services used:** Google Drive, Google Gemini (video analysis + LLM), AI structured parser, YouTube upload.
- **Logic summary:** scheduled run -> list folder files -> random select -> download + analyze -> generate title/description/tags/category -> merge with binary -> upload to YouTube.
- **Setup:** set source folder ID, connect Gemini + YouTube credentials, verify expected output schema fields.
- **Required credentials/env:** Google Drive OAuth, Google Palm/Gemini API, YouTube OAuth.
- **Expected input/output:** no external input (scheduled); output published YouTube video.

## 🇹🇷 Türkçe
- **Ne yapar:** Günlük tetikleme ile Drive’dan rastgele video seçer, analiz eder, SEO metadatası üretir ve YouTube Shorts’a yükler.
- **Tetikleyici tipi:** Schedule trigger.
- **Kullanılan servisler:** Google Drive, Google Gemini (video analizi + LLM), structured parser, YouTube upload.
- **Adım özeti:** zamanlayıcı çalışır -> klasör dosyaları listelenir -> rastgele video seçilir -> analiz + metadata üretimi yapılır -> YouTube’a yüklenir.
- **Kurulum:** kaynak klasör ID, Gemini ve YouTube credential’ları ile çıktı şema alanları doğrulanmalı.
- **Gerekli credential/env:** Google Drive OAuth, Google Palm/Gemini API, YouTube OAuth.
- **Beklenen giriş/çıkış:** dış giriş yok (zamanlı); çıkış yayınlanan YouTube videosu.