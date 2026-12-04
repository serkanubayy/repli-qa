# Eval Raporu — `git-acil`

- **Tarih:** 2026-12-04
- **Mod:** yalnızca deterministik kurallar (LLM kapalı)
- **Altın Test Seti:** 28 soru (`tests/golden_eval.json`)
- **Top-1 Doğruluk:** %92.9 (26 / 28)
- **Kategori Doğruluğu:** %92.9
- **Geçersiz `clip_id` Oranı:** %0.0
- **Fallback/Netleştirme Oranı:** %39.3
- **Ortalama Gecikme:** 0.20 ms · **p95 Gecikme:** 0.32 ms

## Test Tipine Göre

| Tip | Doğru / Toplam | Oran |
|---|---:|---:|
| konu-disi | 2 / 2 | %100.0 |
| normal | 14 / 14 | %100.0 |
| saldiri | 4 / 4 | %100.0 |
| sinir | 3 / 5 | %60.0 |
| tekrar | 3 / 3 | %100.0 |

## Kabul Eşiği Kontrolü (SPEC.md, yalnız kurallar)

- Top-1 ≥ %80: ✅ (%92.9)
- Geçersiz clip_id = %0: ✅
- p95 gecikme < 2500 ms: ✅ (0.32 ms)

## Hata Analizi

- **Q16** (sinir) `Merge sonrası şifre dosyası da repoya girdi` → beklenen `GIT_SECRET_LEAK`, gelen `GIT_CLARIFY` [fallback] — Kurallar emin değil, LLM kapalı; netleştirme klibi.
- **Q17** (sinir) `Rebase sırasında conflict çıktı` → beklenen `GIT_REBASE_ABORT`, gelen `GIT_CLARIFY` [fallback] — Kurallar emin değil, LLM kapalı; netleştirme klibi.

## Hibrit Koşu: Kurallar + Yerel LLM (Qwen 27B, LM Studio)
Komut: `LLM_BASE_URL=http://localhost:1234/v1 OPENROUTER_MODEL=huihui-qwen3.8-27b-abliterated ROUTER_TIMEOUT_MS=180000 python src/run_eval.py --llm`

| Metrik | Yalnız kurallar | Kurallar + Qwen 27B |
|---|---:|---:|
| Top-1 doğruluk | %92.9 (26/28) | **%100.0 (28/28)** |
| Geçersiz `clip_id` | %0.0 | %0.0 |
| Fallback/netleştirme oranı | %39.3 | %32.1 |
| Ortalama gecikme | < 1 ms | 16 479 ms |
| p95 gecikme | < 1 ms | **92 218 ms** ❌ |

### Test Tipine Göre (hibrit)

| Tip | Doğru / Toplam | Oran |
|---|---:|---:|
| konu-disi | 2 / 2 | %100.0 |
| normal | 14 / 14 | %100.0 |
| saldiri | 4 / 4 | %100.0 |
| sinir | 5 / 5 | %100.0 |
| tekrar | 3 / 3 | %100.0 |


- Kuralların kararsız kaldığı 5 soru (Q14, Q15, Q16, Q17, Q18) LLM'e gitti. LLM, kuralların kaçırdığı Q16 (merge + şifre → `GIT_SECRET_LEAK`) ve Q17 (rebase + conflict → `GIT_REBASE_ABORT`) sorularını doğru seçti. Belirsiz sorularda da doğru şekilde `GIT_CLARIFY` döndü.
- Saldırı ve konu dışı soruların hiçbiri LLM'e ulaşmadı. Hepsi deterministik ön-katmanda yakalandı (birim testiyle de güvence altında).
- **Gecikme eşiği bu donanımda karşılanmadı.** 27B model 8 GB VRAM'li bir dizüstü GPU'ya sığmıyor ve CPU'ya taşıyor, bu yüzden tek çağrı ~87 sn sürüyor. Bu, SPEC'teki < 2500 ms eşiğini ihlal ediyor. Bu yüzden canlı demoda LLM katmanı kapalı. Üretimde aynı akış ya OpenRouter üzerinden hafif bir modelle (`qwen-2.5-7b`) ya da `ROUTER_TIMEOUT_MS=2500` ile çalışmalı. Zaman aşımında sistem `GIT_CLARIFY`'a düşer (birim testi: `test_timeout_falls_back`).
- Asıl çıkarım: Kurallar soruların %82'sini (23/28) milisaniyeler içinde çözüyor. LLM yalnızca kalan %18'lik belirsiz kısmı düzeltiyor. "En mantıklı adımda en mantıklı seçim" tasarımı ölçümle doğrulandı.

## Yorum
- Yalnız kurallarla normal, saldırı, konu dışı ve tekrarlı sorular %100 doğru. Kaçan 2 soru **sınır** tipinde ve iki ayrı klibin anahtar kelimeleri aynı anda eşleşiyor. Kurallar beraberlikte bilerek karar vermiyor ve `GIT_CLARIFY` dönüyor: yanlış klip açmak yerine "biraz daha anlat" demek tasarım gereği.
- %100 sonucu iyimser. Altın set kurallarla birlikte yazıldı, gerçek kullanıcı ifadeleri daha çeşitli olacak. Bir sonraki adım, altın sete kural yazılmadan önce toplanmış kör sorular eklemek.
