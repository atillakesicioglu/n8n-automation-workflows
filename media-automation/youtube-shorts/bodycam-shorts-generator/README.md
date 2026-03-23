# Bodycam Shorts Generator

## 🇬🇧 English
- **What it does:** Human-in-the-loop pipeline to generate viral short video prompts, create Sora videos, approve/revise, and publish to YouTube Shorts.
- **Trigger type:** Form trigger.
- **Services used:** OpenAI prompt generation, Kie AI jobs API (Sora), YouTube resumable upload API, n8n forms for approvals.
- **Logic summary:** form input -> AI creates title/prompt/description -> approval loop -> start video generation -> polling status -> video preview approval -> upload to YouTube.
- **Setup:** configure Kie bearer auth, YouTube OAuth, and form webhooks.
- **Required credentials/env:** OpenAI, Kie API bearer credential, YouTube OAuth.
- **Expected input/output:** input form fields (`Aspect ratio`, `Instructions`); output generated video URL and optional YouTube Shorts publish.

## 🇹🇷 Türkçe
- **Ne yapar:** İnsan onaylı bir süreçte viral kısa video prompt’u üretir, Sora ile video oluşturur, revize/onay alır ve YouTube Shorts’a yayınlar.
- **Tetikleyici tipi:** Form trigger.
- **Kullanılan servisler:** OpenAI, Kie AI jobs API (Sora), YouTube resumable upload API, n8n form onay adımları.
- **Adım özeti:** form verisi alınır -> AI plan üretir -> onay/revizyon döngüsü -> video üretimi ve durum polling -> video onayı -> YouTube yükleme.
- **Kurulum:** Kie bearer auth, YouTube OAuth ve form webhook’ları yapılandırılmalı.
- **Gerekli credential/env:** OpenAI, Kie API bearer credential, YouTube OAuth.
- **Beklenen giriş/çıkış:** giriş form alanları (`Aspect ratio`, `Instructions`); çıkış video linki ve opsiyonel YouTube yayını.