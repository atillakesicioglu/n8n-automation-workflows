# Email Agent

## 🇬🇧 English
- **What it does:** AI email assistant for send/reply/draft/search/label operations in Gmail.
- **Trigger type:** `Execute Workflow Trigger` (called by other workflows).
- **Services used:** OpenAI, Gmail.
- **Logic summary:** receives `query` -> AI Agent chooses Gmail tools -> returns `response` or fallback error text.
- **Setup:** import workflow, connect OpenAI + Gmail OAuth, call this workflow from parent orchestration flow.
- **Required credentials/env:** `openAiApi`, `gmailOAuth2`.
- **Expected input/output:** input `{ "query": "..." }`; output `{ "response": "..." }`.

## 🇹🇷 Türkçe
- **Ne yapar:** Gmail üzerinde gönderme/yanıtlama/taslak/arama/etiketleme işlemlerini AI ile yönetir.
- **Tetikleyici tipi:** `Execute Workflow Trigger` (başka workflow tarafından çağrılır).
- **Kullanılan servisler:** OpenAI, Gmail.
- **Adım özeti:** `query` alır -> AI Agent uygun Gmail aracını çağırır -> `response` veya hata metni döner.
- **Kurulum:** workflow’u içe aktarın, OpenAI + Gmail OAuth bağlayın, üst workflow’dan çağırın.
- **Gerekli credential/env:** `openAiApi`, `gmailOAuth2`.
- **Beklenen giriş/çıkış:** giriş `{ "query": "..." }`; çıkış `{ "response": "..." }`.