# Patch 02: Nonaktifkan OpenRouter Auto-Routing

## File: `src/app/api/chat/route.ts`

### Masalah

OpenRouter free tier tidak menerima parameter `provider`, sehingga OpenRouter bebas memilih provider mana yang dipakai (auto-routing). Ini menyebabkan model yang tidak dipilih user (R1, DeepSeek V3) ikut terpakai.

### Fix: `callProvider()` — tambah provider control untuk semua OpenRouter request

#### Sebelum (line 335-348)

```typescript
const body: Record<string, unknown> = {
    model: modelId,
    messages,
    temperature: (providerId === 'mistral' && useTools) ? 0.1 : temperature,
    max_tokens: maxTokens,
};
if (useTools) {
    body.tools = tools;
    body.tool_choice = "auto";
}
// OpenRouter Paid: lock provider to DeepInfra
if (providerId === 'openrouter-paid') {
    body.provider = { order: ["DeepInfra"] };
}
```

#### Sesudah

```typescript
const body: Record<string, unknown> = {
    model: modelId,
    messages,
    temperature: (providerId === 'mistral' && useTools) ? 0.1 : temperature,
    max_tokens: maxTokens,
};
if (useTools) {
    body.tools = tools;
    body.tool_choice = "auto";
}

// === PROVIDER ROUTING CONTROL ===
// OpenRouter Paid: lock provider to DeepInfra
if (providerId === 'openrouter-paid') {
    body.provider = {
        order: ["DeepInfra"],
        require_parameters: true, // Hanya gunakan provider yang support semua parameter
    };
}
// OpenRouter Free: disable auto-routing, force model yang dipilih user
if (providerId === 'openrouter') {
    body.provider = {
        // require_parameters memastikan hanya provider yang support parameter
        // yang diminta akan digunakan — mencegah silent model swap
        require_parameters: true,
    };
    // Nonaktifkan route fallback — jika model gagal, return error, jangan ganti model
    body.route = "fallback";  // "fallback" hanya fallback ke provider lain untuk model YANG SAMA
}

log('PROVIDER ROUTING', `provider=${providerId}, model=${modelId}, providerConfig=${JSON.stringify(body.provider || 'none')}, route=${body.route || 'default'}`);
```

### Fix yang sama untuk `callProviderStream()` (line 404-414)

Apply perubahan yang identik di fungsi `callProviderStream`:

```typescript
// === PROVIDER ROUTING CONTROL ===
if (providerId === 'openrouter-paid') {
    body.provider = {
        order: ["DeepInfra"],
        require_parameters: true,
    };
}
if (providerId === 'openrouter') {
    body.provider = {
        require_parameters: true,
    };
    body.route = "fallback";
}
```

### Penjelasan Parameter OpenRouter

| Parameter | Fungsi |
|-----------|--------|
| `provider.order` | Urutan provider yang harus dicoba |
| `provider.require_parameters` | Hanya gunakan provider yang support semua parameter yang diminta |
| `route: "fallback"` | Hanya fallback ke provider lain untuk MODEL YANG SAMA (tidak ganti model) |

Referensi: https://openrouter.ai/docs/provider-routing
