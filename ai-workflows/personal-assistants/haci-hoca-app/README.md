# Haci Hoca App

## 🇬🇧 English
- **What it does:** Webhook-based persona chatbot with session memory (character role-play in Turkish).
- **Trigger type:** Webhook (`POST /chat`).
- **Services used:** Gemini chat model, memory buffer.
- **Logic summary:** receives `message` + `sessionId` -> AI Agent answers in fixed persona -> webhook returns response.
- **Setup:** publish webhook endpoint, bind Gemini credential, connect session key mapping.
- **Required credentials/env:** `googlePalmApi`.
- **Expected input/output:** input `{ "message": "...", "sessionId": "..." }`; output chatbot text response.

## 🇹🇷 Türkçe
- **Ne yapar:** Webhook üzerinden çalışan, oturum hafızalı persona sohbet botudur.
- **Tetikleyici tipi:** Webhook (`POST /chat`).
- **Kullanılan servisler:** Gemini chat modeli, memory buffer.
- **Adım özeti:** `message` ve `sessionId` alınır -> AI Agent persona kurallarıyla yanıt üretir -> webhook yanıt döner.
- **Kurulum:** webhook endpoint’i yayınlayın, Gemini credential bağlayın, session key eşlemesini doğrulayın.
- **Gerekli credential/env:** `googlePalmApi`.
- **Beklenen giriş/çıkış:** giriş `{ "message": "...", "sessionId": "..." }`; çıkış bot metni.