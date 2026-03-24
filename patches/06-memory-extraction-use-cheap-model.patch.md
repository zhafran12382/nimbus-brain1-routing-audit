# Patch 06: Memory Extraction — Gunakan Model Murah/Internal

## File: `src/app/api/chat/route.ts`

### Masalah

```typescript
extractMemories(messages.slice(-MEMORY_EXTRACTION_CONTEXT_SIZE), modelId, providerId).catch(...)
```

Memory extraction menggunakan model yang SAMA dengan yang dipilih user. Ini:
1. Menambah token usage tanpa sepengetahuan user
2. Bisa ikut di-auto-route oleh OpenRouter ke model lain
3. Membuang budget untuk task yang sangat simpel (cuma extract fakta dari teks)

### Fix: Gunakan model murah/internal untuk memory extraction

#### Sebelum (line 1007)

```typescript
extractMemories(messages.slice(-MEMORY_EXTRACTION_CONTEXT_SIZE), modelId, providerId).catch(err =>
    logError('MEMORY', 'Auto-extract failed:', err)
);
```

#### Sesudah — Opsi A: Gunakan Maia Router (internal, gratis)

```typescript
// Memory extraction pakai model internal — bukan model pilihan user
const MEMORY_MODEL_ID = 'zai/glm-4.5-flash';
const MEMORY_PROVIDER_ID: ProviderId = 'maia';

extractMemories(
    messages.slice(-MEMORY_EXTRACTION_CONTEXT_SIZE),
    MEMORY_MODEL_ID,
    MEMORY_PROVIDER_ID
).catch(err =>
    logError('MEMORY', 'Auto-extract failed:', err)
);
```

#### Sesudah — Opsi B: Nonaktifkan memory extraction saat pakai OpenRouter

```typescript
// Hanya jalankan memory extraction jika bukan OpenRouter (untuk hemat token)
if (providerId !== 'openrouter' && providerId !== 'openrouter-paid') {
    extractMemories(
        messages.slice(-MEMORY_EXTRACTION_CONTEXT_SIZE),
        modelId,
        providerId
    ).catch(err =>
        logError('MEMORY', 'Auto-extract failed:', err)
    );
} else {
    log('MEMORY', 'Skipped auto-extract for OpenRouter to save tokens');
}
```

### Penjelasan

Opsi A lebih baik karena memory extraction tetap jalan tanpa memakan budget OpenRouter user. Maia Router sudah ada internal dan gratis.
