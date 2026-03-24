# Patch 07: Tambah Retry Limit untuk Mistral Rate Limit

## File: `src/app/api/chat/route.ts`

### Masalah

```typescript
if (response.status === 429 && providerId === 'mistral') {
    const waitTimeSec = parseInt(resetDelayStr, 10) || 10;
    if (waitTimeSec < 150) {
        await new Promise(resolve => setTimeout(resolve, waitTimeSec * 1000));
        return callProvider(...); // ❌ Recursive tanpa batas!
    }
}
```

Recursive call tanpa counter bisa infinite loop jika Mistral terus return 429.

### Fix: Tambah retry counter

#### Sebelum — `callProvider` signature (line 321-331)

```typescript
async function callProvider(
  providerId: ProviderId,
  modelId: string,
  messages: Record<string, unknown>[],
  useTools: boolean,
  maxTokens = 1024,
  temperature = 0.7,
  signal?: AbortSignal,
  onRateLimit?: (rateLimit: GroqRateLimit) => void,
  onStatus?: (text: string) => void,
) {
```

#### Sesudah

```typescript
const MAX_RATE_LIMIT_RETRIES = 3;

async function callProvider(
  providerId: ProviderId,
  modelId: string,
  messages: Record<string, unknown>[],
  useTools: boolean,
  maxTokens = 1024,
  temperature = 0.7,
  signal?: AbortSignal,
  onRateLimit?: (rateLimit: GroqRateLimit) => void,
  onStatus?: (text: string) => void,
  _retryCount = 0, // Internal retry counter
) {
  // ... existing code ...

  if (!response.ok) {
    if (response.status === 429 && providerId === 'mistral') {
      if (_retryCount >= MAX_RATE_LIMIT_RETRIES) {
        throw new Error('⚠️ Mistral rate limit exceeded. Terlalu banyak retry. Coba lagi nanti.');
      }
      const resetDelayStr = response.headers.get('ratelimit-reset') || response.headers.get('retry-after') || "10";
      const waitTimeSec = parseInt(resetDelayStr, 10) || 10;
      if (waitTimeSec < 150) {
        if (onStatus) onStatus(`⏳ Rate limited. Retry ${_retryCount + 1}/${MAX_RATE_LIMIT_RETRIES}. Menunggu ${waitTimeSec}s...`);
        await new Promise(resolve => setTimeout(resolve, waitTimeSec * 1000));
        return callProvider(providerId, modelId, messages, useTools, maxTokens, temperature, signal, onRateLimit, onStatus, _retryCount + 1);
      }
    }
    // ... rest of error handling ...
  }
```

Apply yang sama untuk `callProviderStream`.

### Penjelasan

Dengan retry limit max 3:
1. Tidak bisa infinite loop
2. User tetap mendapat feedback yang jelas
3. Retry tetap berfungsi untuk rate limit sementara
