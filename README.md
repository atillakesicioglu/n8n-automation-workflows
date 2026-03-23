# n8n Workflow Portfolio

## 🇬🇧 English

Production-style portfolio of exported `n8n` automations, reorganized by business domain.

### Repository Purpose
- Curate real automation workflows in a clean, reusable structure.
- Make each workflow easy to understand, import, and maintain.
- Document triggers, integrations, setup requirements, and expected I/O.

### Project Structure
- `ai-workflows/`
  - `personal-assistants/`
    - `email-agent/`
    - `contact-agent/`
    - `calendar-agent/`
    - `kisisel-asistan/`
    - `haci-hoca-app/`
  - `knowledge-rag/`
    - `rag-agent/`
- `ecommerce-automations/`
  - `customer-support-bots/`
    - `aldekon-whatsapp-assistant/`
    - `beyscollection-rag-bot/`
    - `buessbridaldress-instagram-bot/`
  - `marketplace-automation/`
    - `trendyol-customer-qa/`
- `media-automation/`
  - `youtube-shorts/`
    - `3d-printer-shorts/`
    - `bodycam-shorts-generator/`
  - `ad-generation/`
    - `premium-reklam-video-sistemi/`
  - `content-publishing/`
    - `terapiyle-blog-automation/`
- `data-processing/`
  - `finance/`
    - `muhasebe-otomasyonu/`

### Workflow Summary by Category
- **AI Workflows:** personal assistant agents (email/contact/calendar), webhook persona chatbot, and a Supabase-based RAG agent.
- **E-commerce Automations:** WhatsApp/Instagram customer support bots with RAG, catalog delivery, and marketplace Q&A automation.
- **Media Automation:** AI-based short video generation, metadata generation, and publishing pipelines.
- **Data Processing:** bank statement normalization and accounting data append flow.

### Import into n8n
1. Open n8n.
2. `Workflows` -> `Import from File`.
3. Select the target `workflow.json` file from a workflow folder.
4. Reconnect credentials and environment-specific IDs.
5. Run manual tests before activation.

### Credentials and Secrets
- Credentials are **not portable** and must be recreated in your n8n instance.
- Any hardcoded tokens/keys inside JSON files should be moved to secure credentials or env variables before production use.

---

## 🇹🇷 Türkçe

Dışa aktarılmış `n8n` otomasyonlarının iş alanlarına göre düzenlenmiş, üretim kalitesinde portföy yapısı.

### Repo Amacı
- Gerçek otomasyon workflow’larını temiz ve yeniden kullanılabilir bir düzende sunmak.
- Her workflow’u anlama, içe aktarma ve bakım süreçlerini kolaylaştırmak.
- Tetikleyici, entegrasyon, kurulum gereksinimi ve giriş/çıkış beklentilerini dokümante etmek.

### Proje Yapısı
- `ai-workflows/`
  - `personal-assistants/`
    - `email-agent/`
    - `contact-agent/`
    - `calendar-agent/`
    - `kisisel-asistan/`
    - `haci-hoca-app/`
  - `knowledge-rag/`
    - `rag-agent/`
- `ecommerce-automations/`
  - `customer-support-bots/`
    - `aldekon-whatsapp-assistant/`
    - `beyscollection-rag-bot/`
    - `buessbridaldress-instagram-bot/`
  - `marketplace-automation/`
    - `trendyol-customer-qa/`
- `media-automation/`
  - `youtube-shorts/`
    - `3d-printer-shorts/`
    - `bodycam-shorts-generator/`
  - `ad-generation/`
    - `premium-reklam-video-sistemi/`
  - `content-publishing/`
    - `terapiyle-blog-automation/`
- `data-processing/`
  - `finance/`
    - `muhasebe-otomasyonu/`

### Kategori Bazlı Özet
- **AI Workflows:** e-posta/kişi/takvim asistanları, webhook tabanlı persona chatbot ve Supabase tabanlı RAG ajanı.
- **E-ticaret Otomasyonları:** RAG destekli WhatsApp/Instagram destek botları, katalog gönderimi ve pazaryeri soru yanıtlama akışları.
- **Medya Otomasyonları:** AI ile kısa video üretimi, metadata üretimi ve yayınlama süreçleri.
- **Veri İşleme:** banka ekstresi normalizasyonu ve muhasebe sheet’ine veri aktarımı.

### n8n'e İçe Aktarma
1. n8n’i açın.
2. `Workflows` -> `Import from File`.
3. İlgili workflow klasöründeki `workflow.json` dosyasını seçin.
4. Kimlik bilgileri ve ortama özel ID alanlarını yeniden bağlayın.
5. Aktifleştirmeden önce manuel test yapın.

### Kimlik Bilgileri ve Gizli Veriler
- Kimlik bilgileri **taşınabilir değildir**, kendi n8n ortamınızda tekrar tanımlanmalıdır.
- JSON içinde sabit yazılmış token/anahtar varsa canlıya çıkmadan önce güvenli credential/env yapısına taşınmalıdır.