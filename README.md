# Audit Sistem Routing Model — nimbus-brain1

## Ringkasan

Audit lengkap terhadap sistem pemilihan dan routing model di project **nimbus-brain1**. Ditemukan bahwa model yang tidak dipilih user (R1, DeepSeek V3, dll.) ikut terpakai di OpenRouter usage karena **OpenRouter secara default menggunakan auto-routing** — ketika provider utama gagal atau rate-limited, OpenRouter diam-diam fallback ke model/provider lain tanpa sepengetahuan user.

---

## Temuan Bug

### BUG #1: OpenRouter Auto-Routing Tidak Dinonaktifkan (CRITICAL)

**File:** `src/app/api/chat/route.ts` (line 335-348, 404-414)

**Masalah:**
Saat mengirim request ke OpenRouter (free tier), kode **TIDAK** mengirim parameter `provider` untuk mengontrol routing. OpenRouter punya fitur auto-routing bawaan yang:

1. Otomatis memilih provider termurah/tercepat yang tersedia
2. Jika provider gagal, fallback ke provider lain
3. Bisa mengirim request ke model BERBEDA jika model yang diminta tidak tersedia di provider tertentu

Ini artinya meskipun user memilih `openai/gpt-oss-120b:free`, OpenRouter bisa saja me-route request ke DeepSeek R1, DeepSeek V3, atau model lain yang muncul di usage log.

**Kode bermasalah:**
```typescript
// callProvider() — line 335-348
const body: Record<string, unknown> = {
    model: modelId,
    messages,
    temperature: ...,
    max_tokens: maxTokens,
};
// ❌ Tidak ada parameter `provider` untuk OpenRouter free!
// Hanya openrouter-paid yang punya provider lock:
if (providerId === 'openrouter-paid') {
    body.provider = { order: ["DeepInfra"] };
}
```

**Dampak:** OpenRouter free tier menggunakan auto-routing default, bisa memilih provider/model apapun. Ini yang menyebabkan R1 dan DeepSeek V3 muncul di usage meskipun tidak dipilih user.

**Fix:** Tambahkan parameter `provider` dengan `require_parameters: true` dan/atau `route: "fallback"` yang dikontrol, atau lock ke provider spesifik per model.

---

### BUG #2: `getModelById()` Mengembalikan Model Pertama yang Cocok (Duplikat ID)

**File:** `src/lib/models.ts` (line 374-376)

**Masalah:**
Fungsi `getModelById` menggunakan `Array.find()` yang mengembalikan elemen **pertama** yang cocok. Tetapi ada beberapa model dengan ID yang SAMA di provider berbeda:

```
ID: "openai/gpt-oss-120b"      → OpenRouter Paid (line 235) DAN Groq (line 261)
ID: "openai/gpt-oss-120b:free" → OpenRouter Free (line 90)
```

Jika `modelId = "openai/gpt-oss-120b"` dikirim, `getModelById()` selalu mengembalikan entry pertama (openrouter-paid), padahal bisa jadi user memilih dari Groq.

**Kode bermasalah:**
```typescript
export function getModelById(id: string): AIModel | undefined {
    return AVAILABLE_MODELS.find(m => m.id === id);
    // ❌ Tidak mempertimbangkan providerId! Jika ada duplikat ID, 
    // selalu return yang pertama ditemukan.
}
```

**Fix:** Ubah `getModelById` menjadi menerima parameter `providerId` untuk disambiguasi.

---

### BUG #3: Provider Resolution di API Route Bisa Salah

**File:** `src/app/api/chat/route.ts` (line 510-511)

**Masalah:**
```typescript
const model = getModelById(modelId);
const providerId: ProviderId = incomingProvider || model?.providerId || DEFAULT_PROVIDER_ID;
```

Chain resolution ini bermasalah karena:
1. `getModelById(modelId)` bisa return model dari provider yang salah (BUG #2)
2. Jika `incomingProvider` tidak dikirim dari frontend (undefined/empty), maka `model?.providerId` dipakai — tapi ini bisa salah karena duplikat ID
3. Fallback ke `DEFAULT_PROVIDER_ID` (`openrouter`) bisa mengirim model Groq ke OpenRouter

**Contoh skenario bug:**
- User memilih model `openai/gpt-oss-120b` dari Groq di UI
- Frontend mengirim `{ model: "openai/gpt-oss-120b", provider: "groq" }`
- TAPI jika frontend lupa mengirim `provider` (karena race condition atau state bug), `getModelById` return `openrouter-paid` → model dikirim ke OpenRouter paid, bukan Groq

**Fix:** Selalu kirim providerId dari frontend, dan validasi match antara modelId dan providerId di backend.

---

### BUG #4: Frontend `sendChatStream` Mengirim Provider Sebagai String Kosong

**File:** `src/lib/chat-stream.ts` (line 34) + `src/app/chat/page.tsx` (line 341)

**Masalah:**
```typescript
// chat-stream.ts
if (provider) body.provider = provider;
```

JavaScript mengevaluasi empty string `""` sebagai falsy. Jika `providerId` di frontend adalah empty string (bisa terjadi saat hydration atau state belum terinisialisasi), maka `provider` TIDAK dikirim ke backend.

Backend kemudian fallback ke `model?.providerId` dari `getModelById()` → BUG #2 & #3.

**Fix:** Pastikan provider SELALU dikirim (bukan conditional), dan validasi di backend.

---

### BUG #5: Case 2 & 4 Re-stream Mengirim Request Ganda ke Provider

**File:** `src/app/api/chat/route.ts` (line 824-936)

**Masalah:**
Setelah mendapat response non-streaming (Case 2 dan Case 4), kode mengirim request **kedua** ke provider untuk "re-stream" konten:

```typescript
// Case 4: Has content, no tools — re-stream for real TTFT
if (!streamed && finalContent.trim() && allToolCalls.length === 0) {
    const streamedContent = await callProviderStream(
        providerId, modelId, apiMessages, ...
    );
}
```

Ini berarti **setiap chat message mengirim 2 request ke OpenRouter** — satu non-streaming dan satu streaming. Ini:
1. Menggandakan usage/token di OpenRouter
2. Request kedua bisa di-route ke model/provider berbeda oleh auto-routing
3. Membuang budget API

**Fix:** Gunakan streaming sejak awal (satu request saja), atau hapus re-stream yang redundan.

---

### BUG #6: Memory Extraction Menggunakan Model User (Extra API Call)

**File:** `src/app/api/chat/route.ts` (line 1007)

**Masalah:**
```typescript
extractMemories(messages.slice(-MEMORY_EXTRACTION_CONTEXT_SIZE), modelId, providerId).catch(...)
```

Setelah selesai merespon user, kode menjalankan `extractMemories` yang mengirim request TAMBAHAN ke provider yang sama dengan model yang sama. Ini:
1. Menambah usage di OpenRouter tanpa sepengetahuan user
2. Token yang terpakai tidak terlihat di UI
3. Auto-routing bisa me-route ke model lain

**Fix:** Gunakan model murah/internal (bukan model pilihan user) untuk memory extraction, atau nonaktifkan jika tidak diperlukan.

---

### BUG #7: Mistral Rate Limit Retry Bisa Loop Tanpa Batas

**File:** `src/app/api/chat/route.ts` (line 363-370, 429-436)

**Masalah:**
```typescript
if (response.status === 429 && providerId === 'mistral') {
    const waitTimeSec = parseInt(resetDelayStr, 10) || 10;
    if (waitTimeSec < 150) {
        await new Promise(resolve => setTimeout(resolve, waitTimeSec * 1000));
        return callProvider(...); // Recursive call — no retry limit!
    }
}
```

Tidak ada batas retry. Jika Mistral terus-menerus return 429, fungsi ini recursive call tanpa counter, bisa loop.

**Fix:** Tambahkan retry counter (max 3).

---

## Root Cause Utama

**Kenapa R1 dan DeepSeek V3 muncul di OpenRouter usage?**

Gabungan dari:
1. **OpenRouter auto-routing** aktif (tidak ada parameter `provider` yang membatasi)
2. **Double request** (non-stream + re-stream) menggandakan kemungkinan auto-routing
3. **Memory extraction** mengirim request tambahan yang bisa di-route ke model lain
4. **Duplikat model ID** menyebabkan model bisa terkirim ke provider yang salah

---

## File yang Perlu Diubah

| No | File | Perubahan |
|----|------|-----------|
| 1 | `src/app/api/chat/route.ts` | Tambah `provider` lock untuk OpenRouter free, hapus double request, tambah logging model assertion, fix retry limit |
| 2 | `src/lib/models.ts` | Fix `getModelById` untuk handle duplikat ID, tambah `getModelByIdAndProvider` |
| 3 | `src/lib/chat-stream.ts` | Selalu kirim provider (non-conditional) |
| 4 | `src/app/chat/page.tsx` | Pastikan providerId selalu valid sebelum request |
| 5 | `src/types/index.ts` | Tidak perlu diubah |
| 6 | `src/hooks/useModelSelection.ts` | Tidak perlu diubah (sudah benar) |

---

## Daftar Patch

Lihat file-file patch di folder `patches/` untuk implementasi fix lengkap.
