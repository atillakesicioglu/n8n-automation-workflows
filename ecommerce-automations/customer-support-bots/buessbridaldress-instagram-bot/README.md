# BuessBridalDress Instagram Bot

## 🇬🇧 English
- **What it does:** Instagram DM automation with delayed message buffering and AI-based bridal sales conversation.
- **Trigger type:** Webhook (Meta verify + message receive).
- **Services used:** Instagram Graph API via HTTP, Supabase buffer table, Gemini/OpenAI-based AI agent, optional calendar tools.
- **Logic summary:** incoming DM stored in buffer -> waits and groups messages -> generates brand-consistent reply -> splits long text -> sends back through Instagram API.
- **Setup:** configure Meta webhook and page access token, Supabase `buffer` table, AI credentials.
- **Required credentials/env:** Supabase, OpenAI/Gemini, Instagram Graph API token.
- **Expected input/output:** input Instagram messaging payload; output one or multiple DM text replies.

## 🇹🇷 Türkçe
- **Ne yapar:** Instagram DM mesajlarını gecikmeli tamponlayıp AI ile gelinlik satış diliyle yanıtlayan otomasyondur.
- **Tetikleyici tipi:** Webhook (Meta doğrulama + mesaj alımı).
- **Kullanılan servisler:** Instagram Graph API (HTTP), Supabase buffer tablosu, Gemini/OpenAI tabanlı AI ajanı.
- **Adım özeti:** DM buffer’a yazılır -> bekleyip mesajlar birleştirilir -> marka diline uygun yanıt üretilir -> uzun metin bölünerek IG API ile gönderilir.
- **Kurulum:** Meta webhook + access token, Supabase `buffer` tablosu ve AI credential’ları yapılandırılmalı.
- **Gerekli credential/env:** Supabase, OpenAI/Gemini, Instagram Graph API token.
- **Beklenen giriş/çıkış:** giriş Instagram payload’u; çıkış tekli/çoklu DM yanıtları.