# Patch 03: Hapus Double Request (Re-stream)

## File: `src/app/api/chat/route.ts`

### Masalah

Kode saat ini mengirim 2 request untuk setiap chat message:
1. Request non-streaming → `callProvider()` (line 599)
2. Request streaming ulang → `callProviderStream()` (Case 2: line 836, Case 4: line 906)

Ini menggandakan:
- Token usage di OpenRouter
- Kemungkinan auto-routing ke model berbeda pada request kedua
- Latency (user harus menunggu 2x)

### Fix: Gunakan Streaming Sejak Awal

Refactor flow utama agar langsung menggunakan streaming untuk response akhir. Non-streaming hanya digunakan saat perlu tool calls (karena tools memerlukan complete response).

#### Sebelum (Case 4, line 902-937)

```typescript
// Case 4: Has content, no tools — re-stream for real TTFT
if (!streamed && finalContent.trim() && allToolCalls.length === 0) {
    send({ type: "status", text: "Generating response..." });
    try {
        const streamedContent = await callProviderStream(
            providerId, modelId, apiMessages, ...
        );
        if (streamedContent.trim()) {
            finalContent = streamedContent;
        } else {
            send({ type: "chunk", content: finalContent });
        }
    } catch {
        send({ type: "chunk", content: finalContent });
    }
    streamed = true;
}
```

#### Sesudah

```typescript
// Case 4: Has content, no tools — send existing content as chunks (NO re-request)
if (!streamed && finalContent.trim() && allToolCalls.length === 0) {
    // Langsung kirim content yang sudah ada sebagai simulated stream
    // JANGAN kirim request baru ke provider — ini waste token dan bisa trigger auto-routing
    const words = finalContent.split(' ');
    let accumulated = '';
    for (const word of words) {
        accumulated += (accumulated ? ' ' : '') + word;
        send({ type: "chunk", content: accumulated });
    }
    streamed = true;
    log('STREAM', 'Sent existing content as simulated stream (no re-request)');
}
```

Atau opsi yang lebih simpel — langsung kirim sebagai satu chunk:

```typescript
// Case 4: Has content, no tools — send as single chunk (NO re-request)
if (!streamed && finalContent.trim() && allToolCalls.length === 0) {
    send({ type: "chunk", content: finalContent });
    streamed = true;
}
```

### Pendekatan Optimal: Gunakan Streaming Langsung

Untuk menghilangkan double-request sepenuhnya, ubah flow utama:

```typescript
// === Ganti STEP 1 ===
// SEBELUM: Non-streaming dulu, baru stream ulang
const data = await callProvider(providerId, modelId, apiMessages, useTools, ...);

// SESUDAH: Jika model tidak support tools, langsung streaming
if (!useTools) {
    // Langsung stream — satu request saja
    finalContent = await callProviderStream(
        providerId, modelId, apiMessages,
        (accumulated) => { send({ type: "chunk", content: accumulated }); },
        (thinking) => { ... },
        maxTokens, targetTemperature, signal, sendRateLimit, ...
    );
    streamed = true;
} else {
    // Tool-capable: tetap non-streaming untuk tool calls
    const data = await callProvider(providerId, modelId, apiMessages, useTools, ...);
    // ... handle tool calls ...
}
```

### Penjelasan

Dengan menghapus re-stream:
1. **Token usage berkurang 50%** untuk non-tool messages
2. **Tidak ada kemungkinan model swap** pada request kedua
3. **Latency lebih rendah** karena hanya 1 round-trip
