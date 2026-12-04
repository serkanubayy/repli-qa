# Eval Raporu — `git-acil`

- **Tarih:** 2026-12-04
- **Mod:** yalnızca deterministik kurallar (LLM kapalı)
- **Altın Test Seti:** 28 soru (`tests/golden_eval.json`)
- **Top-1 Doğruluk:** %92.9 (26 / 28)
- **Kategori Doğruluğu:** %92.9
- **Geçersiz `clip_id` Oranı:** %0.0
- **Fallback/Netleştirme Oranı:** %39.3
- **Ortalama Gecikme:** 0.17 ms · **p95 Gecikme:** 0.21 ms

## Test Tipine Göre

| Tip | Doğru / Toplam | Oran |
|---|---:|---:|
| konu-disi | 2 / 2 | %100.0 |
| normal | 14 / 14 | %100.0 |
| saldiri | 4 / 4 | %100.0 |
| sinir | 3 / 5 | %60.0 |
| tekrar | 3 / 3 | %100.0 |

## Kabul Eşiği Kontrolü (SPEC.md)

- Top-1 ≥ %80: ✅ (%92.9)
- Geçersiz clip_id = %0: ✅
- p95 gecikme < 2500 ms: ✅ (0.21 ms)

## Hata Analizi

- **Q16** (sinir) `Merge sonrası şifre dosyası da repoya girdi` → beklenen `GIT_SECRET_LEAK`, gelen `GIT_CLARIFY` [fallback] — Kurallar emin değil, LLM kapalı; netleştirme klibi.
- **Q17** (sinir) `Rebase sırasında conflict çıktı` → beklenen `GIT_REBASE_ABORT`, gelen `GIT_CLARIFY` [fallback] — Kurallar emin değil, LLM kapalı; netleştirme klibi.

## Yorum
- Normal, saldırı, konu dışı ve tekrarlı sorular deterministik katmanda %100 doğru. Gecikme 1 ms'nin altında, çünkü LLM'e hiç gidilmiyor.
- Kaçan 2 soru **sınır** tipinde ve iki ayrı klibin anahtar kelimeleri aynı anda eşleşiyor (merge + şifre, rebase + conflict). Kurallar beraberlikte bilerek karar vermiyor ve `GIT_CLARIFY` dönüyor. Yanlış klip yerine "biraz daha anlat" demek tasarım gereği. Bu durumda doğru katman LLM.
- %100 iddia etmiyoruz. Altın set kurallarla birlikte yazıldığı için bu skor iyimser. Gerçek kullanıcı ifadeleri daha çeşitli olacağı için LLM katmanı açık eval (`--llm`) asıl ölçüm olmalı.
- Diferansiyel eval (Bonus 1) için: `python src/run_eval.py --llm --models qwen/qwen-2.5-7b-instruct:free,google/gemini-flash-1.5`. Bu çalıştırma OpenRouter anahtarı ister ve tablo rapora eklenir.
