# Patch 01: Fix Duplikat Model ID di `getModelById`

## File: `src/lib/models.ts`

### Sebelum (Bermasalah)

```typescript
export function getModelById(id: string): AIModel | undefined {
  return AVAILABLE_MODELS.find(m => m.id === id);
}
```

### Sesudah (Fix)

```typescript
/**
 * Get model by ID only — returns first match.
 * ⚠️ Prefer getModelByIdAndProvider() when providerId is available.
 */
export function getModelById(id: string): AIModel | undefined {
  return AVAILABLE_MODELS.find(m => m.id === id);
}

/**
 * Get model by ID AND provider — disambiguates duplicate model IDs across providers.
 * This is the preferred lookup when both modelId and providerId are known.
 */
export function getModelByIdAndProvider(id: string, providerId: ProviderId): AIModel | undefined {
  return AVAILABLE_MODELS.find(m => m.id === id && m.providerId === providerId);
}
```

### Penjelasan

`getModelById` menggunakan `Array.find()` yang return elemen pertama yang cocok. Karena ada model dengan ID yang sama di provider berbeda (contoh: `openai/gpt-oss-120b` ada di `openrouter-paid` DAN `groq`), fungsi ini bisa return model dari provider yang salah.

Solusi: Tambahkan `getModelByIdAndProvider()` yang match berdasarkan ID DAN providerId.
