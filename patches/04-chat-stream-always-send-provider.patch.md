# Patch 04: Selalu Kirim Provider dari Frontend

## File: `src/lib/chat-stream.ts`

### Masalah

```typescript
if (provider) body.provider = provider;
```

Jika `provider` adalah empty string `""` (falsy di JavaScript), maka provider TIDAK dikirim ke backend. Backend kemudian fallback ke `model?.providerId` dari `getModelById()` — yang bisa salah karena duplikat ID (BUG #2).

### Fix

#### Sebelum (line 30-34)

```typescript
const body: Record<string, unknown> = { messages, model };
if (personality) body.personality = personality;
if (conversationId) body.conversationId = conversationId;
if (mode) body.mode = mode;
if (provider) body.provider = provider;
```

#### Sesudah

```typescript
const body: Record<string, unknown> = { messages, model };
if (personality) body.personality = personality;
if (conversationId) body.conversationId = conversationId;
if (mode) body.mode = mode;
// Provider WAJIB dikirim — jangan conditional
// Ini mencegah backend fallback ke getModelById() yang bisa salah karena duplikat ID
body.provider = provider;
```

### Penjelasan

Dengan selalu mengirim `provider`:
1. Backend tidak perlu resolve provider dari `getModelById()` (yang bisa salah)
2. Jika frontend belum siap (belum hydrate), undefined/null tetap terkirim dan backend bisa handle dengan error yang jelas
3. Mencegah silent provider mismatch
