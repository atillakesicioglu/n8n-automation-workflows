# Contact Agent

## 🇬🇧 English
- **What it does:** AI contact assistant for lookup and update operations in Google Contacts.
- **Trigger type:** `Execute Workflow Trigger`.
- **Services used:** OpenAI, Google Contacts.
- **Logic summary:** takes `query` -> AI tool calls (`Get Contacts`, `Add or Update Contact`) -> returns response/fallback.
- **Setup:** connect OpenAI and Google Contacts OAuth; call from parent assistant workflow.
- **Required credentials/env:** `openAiApi`, `googleContactsOAuth2Api`.
- **Expected input/output:** input `{ "query": "..." }`; output `{ "response": "..." }`.

## 🇹🇷 Türkçe
- **Ne yapar:** Google Contacts üzerinde kişi arama ve güncelleme işlemlerini AI ile yapar.
- **Tetikleyici tipi:** `Execute Workflow Trigger`.
- **Kullanılan servisler:** OpenAI, Google Contacts.
- **Adım özeti:** `query` alır -> AI araçları (`Get Contacts`, `Add or Update Contact`) çalışır -> yanıt/hata döner.
- **Kurulum:** OpenAI ve Google Contacts OAuth bağlantılarını kurun; üst asistandan çağırın.
- **Gerekli credential/env:** `openAiApi`, `googleContactsOAuth2Api`.
- **Beklenen giriş/çıkış:** giriş `{ "query": "..." }`; çıkış `{ "response": "..." }`.