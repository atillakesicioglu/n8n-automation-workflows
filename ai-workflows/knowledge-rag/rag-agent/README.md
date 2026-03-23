# RAG Agent

## 🇬🇧 English
- **What it does:** Ingests a PDF to Supabase vector store and answers chat questions via retrieval.
- **Trigger type:** Chat trigger + manual trigger (for ingestion run).
- **Services used:** Google Drive, OpenAI (LLM + embeddings), Supabase vector store, Postgres chat memory.
- **Logic summary:** manual run downloads source PDF -> chunks/embeds/stores docs; chat trigger uses retriever tool + memory to answer user questions.
- **Setup:** configure Drive file access, Supabase `documents` table + `match_documents` query, Postgres memory, OpenAI credentials.
- **Required credentials/env:** `openAiApi`, `supabaseApi`, `postgres`, Google Drive access.
- **Expected input/output:** chat input text; output grounded answer using stored document context.

## 🇹🇷 Türkçe
- **Ne yapar:** PDF’i Supabase vektör veritabanına yükler ve retrieval ile sohbet sorularını yanıtlar.
- **Tetikleyici tipi:** Chat trigger + manuel tetikleyici (ingestion için).
- **Kullanılan servisler:** Google Drive, OpenAI (LLM + embedding), Supabase vector store, Postgres chat memory.
- **Adım özeti:** manuel çalıştırmada PDF indirilir/parçalanır/embed edilip kaydedilir; chat tetikleyicide retriever tool + hafıza ile yanıt üretilir.
- **Kurulum:** Drive erişimi, Supabase `documents` tablosu ve `match_documents` sorgusu, Postgres memory, OpenAI credential’larını ayarlayın.
- **Gerekli credential/env:** `openAiApi`, `supabaseApi`, `postgres`, Google Drive erişimi.
- **Beklenen giriş/çıkış:** giriş sohbet metni; çıkış doküman bağlamına dayalı yanıt.