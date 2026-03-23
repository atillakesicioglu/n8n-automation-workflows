# Kisisel Asistan

## 🇬🇧 English
- **What it does:** Multi-modal WhatsApp personal assistant (text/image/audio), with memory, tools, and daily digest routines.
- **Trigger type:** WhatsApp trigger + scheduled triggers.
- **Services used:** WhatsApp Cloud API, OpenAI, Gemini, Supabase, Gmail, Google Calendar, sub-workflows (email/contact/calendar).
- **Logic summary:** message type routing -> text or media analysis/transcription -> context merge with memory -> AI tool orchestration -> segmented WhatsApp replies; also daily unread-email summary and daily calendar briefing.
- **Setup:** configure WhatsApp webhook/API, Supabase tables, OpenAI/Gemini credentials, Gmail/Calendar credentials, and linked sub-workflow IDs.
- **Required credentials/env:** WhatsApp, OpenAI, Google Gemini, Supabase, Gmail, Google Calendar.
- **Expected input/output:** input from WhatsApp message events; output WhatsApp message(s) + scheduled summary messages.

## 🇹🇷 Türkçe
- **Ne yapar:** Metin/görsel/ses destekli WhatsApp kişisel asistanıdır; hafıza, araç çağrımı ve günlük özet akışları içerir.
- **Tetikleyici tipi:** WhatsApp tetikleyici + zamanlanmış tetikleyiciler.
- **Kullanılan servisler:** WhatsApp Cloud API, OpenAI, Gemini, Supabase, Gmail, Google Calendar, alt workflow’lar.
- **Adım özeti:** mesaj tipi ayrıştırılır -> metin/görsel/ses işlenir -> hafıza ile birleştirilir -> AI araçlarıyla yanıt üretilir -> WhatsApp’a parçalı mesaj gönderilir; ayrıca günlük mail özeti ve takvim bildirimi çalışır.
- **Kurulum:** WhatsApp webhook/API, Supabase tabloları, OpenAI/Gemini, Gmail/Calendar credential’larını ve alt workflow ID’lerini yapılandırın.
- **Gerekli credential/env:** WhatsApp, OpenAI, Google Gemini, Supabase, Gmail, Google Calendar.
- **Beklenen giriş/çıkış:** giriş WhatsApp event verisi; çıkış WhatsApp yanıtları + zamanlanmış bilgilendirme mesajları.