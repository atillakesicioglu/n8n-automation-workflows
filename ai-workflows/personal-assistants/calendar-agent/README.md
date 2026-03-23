# Calendar Agent

## 🇬🇧 English
- **What it does:** Creates, lists, updates, and deletes Google Calendar events through an AI agent.
- **Trigger type:** `Execute Workflow Trigger`.
- **Services used:** OpenAI, Google Calendar.
- **Logic summary:** reads `query` -> agent chooses calendar tools (create/get/update/delete) -> returns success text or fallback.
- **Setup:** connect OpenAI + Google Calendar OAuth, ensure timezone as required.
- **Required credentials/env:** `openAiApi`, `googleCalendarOAuth2Api`.
- **Expected input/output:** input `{ "query": "..." }`; output `{ "response": "..." }`.

## 🇹🇷 Türkçe
- **Ne yapar:** AI ajanı ile Google Calendar etkinliği oluşturur, listeler, günceller, siler.
- **Tetikleyici tipi:** `Execute Workflow Trigger`.
- **Kullanılan servisler:** OpenAI, Google Calendar.
- **Adım özeti:** `query` alınır -> ajan uygun takvim aracını seçer -> başarı/hata metni döner.
- **Kurulum:** OpenAI + Google Calendar OAuth bağlayın, saat dilimi ayarını kontrol edin.
- **Gerekli credential/env:** `openAiApi`, `googleCalendarOAuth2Api`.
- **Beklenen giriş/çıkış:** giriş `{ "query": "..." }`; çıkış `{ "response": "..." }`.