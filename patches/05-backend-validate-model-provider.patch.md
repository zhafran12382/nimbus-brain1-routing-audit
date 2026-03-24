# Patch 05: Validasi Model-Provider Match di Backend

## File: `src/app/api/chat/route.ts`

### Masalah

Backend menerima `modelId` dan `provider` dari frontend tapi tidak memvalidasi apakah model tersebut memang tersedia di provider yang dipilih. Ini bisa menyebabkan:
- Model Groq dikirim ke OpenRouter
- Model OpenRouter dikirim ke Mistral
- dll.

### Fix: Tambah validasi setelah resolve provider

#### Sebelum (line 505-528)

```typescript
export async function POST(req: NextRequest) {
  const { messages, model: modelId = DEFAULT_MODEL_ID, ..., provider: incomingProvider } = await req.json();
  const signal = req.signal;

  const model = getModelById(modelId);
  const providerId: ProviderId = incomingProvider || model?.providerId || DEFAULT_PROVIDER_ID;

  // ... langsung lanjut tanpa validasi ...
```

#### Sesudah

```typescript
import { getModelByIdAndProvider } from '@/lib/models';

export async function POST(req: NextRequest) {
  const { messages, model: modelId = DEFAULT_MODEL_ID, ..., provider: incomingProvider } = await req.json();
  const signal = req.signal;

  // 1. Resolve provider — WAJIB dari frontend
  if (!incomingProvider) {
    log('WARN', `No provider sent from frontend for model=${modelId}. Using model lookup fallback.`);
  }

  // 2. Cari model dengan provider yang benar
  let providerId: ProviderId;
  let model;

  if (incomingProvider) {
    // Frontend mengirim provider — gunakan itu dan validasi
    providerId = incomingProvider as ProviderId;
    model = getModelByIdAndProvider(modelId, providerId);

    if (!model) {
      // Model tidak ditemukan di provider yang dipilih — error, jangan fallback!
      log('ERROR', `Model "${modelId}" not found in provider "${providerId}". Rejecting request.`);
      return new Response(
        JSON.stringify({
          error: `Model "${modelId}" tidak tersedia di provider ${providerId}. Pilih model yang sesuai.`
        }),
        { status: 400, headers: { 'Content-Type': 'application/json' } }
      );
    }
  } else {
    // Fallback: cari dari model config (legacy, kurang aman)
    model = getModelById(modelId);
    providerId = model?.providerId || DEFAULT_PROVIDER_ID;
  }

  // 3. Log untuk audit trail
  log('REQUEST', `provider=${providerId}, model=${modelId}, provider_source=${incomingProvider ? 'frontend' : 'fallback'}`);

  // ... lanjut seperti biasa ...
```

### Penjelasan

1. Provider dari frontend diprioritaskan (bukan dari `getModelById`)
2. Jika model tidak ada di provider yang dipilih → return error, BUKAN fallback diam-diam
3. Logging menunjukkan apakah provider datang dari frontend atau dari fallback
