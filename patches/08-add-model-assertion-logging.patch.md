# Patch 08: Tambah Logging Model Assertion

## File: `src/app/api/chat/route.ts`

### Masalah

Saat ini logging hanya menunjukkan model yang dikirim ke provider, tapi tidak memverifikasi apakah model yang direspon provider sama dengan yang diminta. OpenRouter bisa saja merespon dengan model yang berbeda.

### Fix: Tambah assertion logging setelah mendapat response

#### Tambah di `callProvider()`, setelah `const data = await response.json()` (line 377)

```typescript
const data = await response.json();

// === MODEL ASSERTION LOG ===
// Verifikasi bahwa model yang dipakai provider sama dengan yang diminta
if (data.model && data.model !== modelId) {
    logError('MODEL MISMATCH', `⚠️ REQUESTED: "${modelId}" → ACTUAL: "${data.model}" (provider: ${providerId})`);
    // Ini indikasi auto-routing oleh provider — model yang dikirim berbeda dari yang diminta
}
if (data.model) {
    log('MODEL VERIFY', `requested=${modelId}, actual=${data.model}, match=${data.model === modelId}`);
}
```

#### Tambah di `callProviderStream()`, parse dari SSE chunk

Di dalam loop SSE parsing (setelah `const parsed = JSON.parse(data)`):

```typescript
// Log model dari stream response untuk verifikasi
if (parsed.model && parsed.model !== modelId) {
    logError('MODEL MISMATCH', `⚠️ Stream REQUESTED: "${modelId}" → ACTUAL: "${parsed.model}" (provider: ${providerId})`);
}
```

#### Tambah di response done event (line 993-1002)

```typescript
send({
    type: "done",
    content: finalContent,
    tool_calls: allToolCalls.length > 0 ? allToolCalls : undefined,
    model_used: modelId,
    model_requested: modelId,  // Model yang diminta user
    provider_used: providerId,
    thinking_content: thinkingContent || undefined,
    thinking_duration_ms: Date.now() - thinkingStartAt,
    conversationId: conversationId || undefined,
});
```

### Penjelasan

Dengan logging ini:
1. Bisa mendeteksi kapan OpenRouter mengganti model (mismatch)
2. Vercel logs akan menunjukkan setiap kali terjadi model swap
3. Data ini bisa digunakan untuk debug usage yang tidak sesuai
4. Jika mismatch terdeteksi, bisa ditambah error throw di masa depan
