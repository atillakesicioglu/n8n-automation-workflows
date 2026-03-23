# Muhasebe Otomasyonu

## 🇬🇧 English
- **What it does:** Parses uploaded bank statement files (Yapı Kredi, Ziraat, Garanti), normalizes transaction fields, and appends into a master accounting sheet.
- **Trigger type:** Form trigger (file upload) + manual analysis path.
- **Services used:** n8n extract/transform nodes, Google Sheets, Gemini for classification helper path.
- **Logic summary:** select bank -> parse XLS range -> map/normalize amounts/dates/labels -> append to master sheet; manual path classifies transaction records via AI.
- **Setup:** set source format ranges per bank, map target sheet columns, connect Sheets credential.
- **Required credentials/env:** Google Sheets OAuth, Gemini credential.
- **Expected input/output:** input uploaded statement file + bank selection; output appended normalized ledger rows.

## 🇹🇷 Türkçe
- **Ne yapar:** Yüklenen banka ekstresini (Yapı Kredi, Ziraat, Garanti) parse edip normalize ederek master muhasebe sheet’ine ekler.
- **Tetikleyici tipi:** Form trigger (dosya yükleme) + manuel analiz yolu.
- **Kullanılan servisler:** n8n extract/transform node’ları, Google Sheets, sınıflandırma yardımcı yolu için Gemini.
- **Adım özeti:** banka seçilir -> ilgili XLS aralığı parse edilir -> tutar/tarih/açıklama alanları normalize edilir -> master sheet’e append edilir; manuel yol AI ile sınıflandırma yapar.
- **Kurulum:** banka bazlı aralıklar, hedef sheet kolon eşleşmeleri ve Sheets credential’ı yapılandırılmalı.
- **Gerekli credential/env:** Google Sheets OAuth, Gemini credential.
- **Beklenen giriş/çıkış:** giriş dosya + banka seçimi; çıkış normalize edilmiş muhasebe satırları.