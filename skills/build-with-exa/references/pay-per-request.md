# Pay-per-Request Reference

Call `/search` and `/contents` without an API key by paying for each request with x402 or MPP.

## Canonical Docs Links

- Base docs URL: `https://exa.ai/docs`
- x402: `/integrations/payments/x402/quickstart`
- World AgentKit free requests: `/integrations/payments/x402/agentkit`
- MPP on Tempo: `/integrations/payments/mpp/quickstart`

## Contents

- When to use it
- How it works
- Read the price
- Pay with x402
- Critical pitfalls

## When to use it

Use it when an agent has a funded wallet and no Exa account. When `EXA_API_KEY` is available, use the key: it covers every endpoint and has no 10-result cap. Do not add wallet code to an integration that already has a key.

| Protocol | Pays with | Client |
| --- | --- | --- |
| x402 | USDC on Base, Solana, Arc, or World Chain | `@x402/fetch` (TypeScript), `x402` (Python) |
| MPP | USDC.e on Tempo | `mppx` (TypeScript), `pympp` (Python) |

## How it works

1. Send the request with no API key. Exa answers `402` with the price and payment options: x402 in the `PAYMENT-REQUIRED` header, MPP in `WWW-Authenticate: Payment`.
2. The client signs a payment for one option and sends the request again.
3. Exa returns the results once the payment settles.

The request body is the same as with an API key.

## Read the price

This needs no wallet. The amount is in USDC units with 6 decimals, so `"7000"` is $0.007.

```bash
curl -s -o /dev/null -D - -X POST "https://api.exa.ai/search" \
  -H "Content-Type: application/json" \
  -d '{"query": "latest developments in LLMs", "contents": {"highlights": true}}' \
  | tr -d '\r' | awk 'tolower($1) == "payment-required:" {print $2}' | base64 -d
```

## Pay with x402

```bash
npm install @x402/fetch @x402/core @x402/evm viem
```

```typescript
import { wrapFetchWithPayment } from "@x402/fetch";
import { x402Client, x402HTTPClient } from "@x402/core/client";
import { ExactEvmScheme } from "@x402/evm/exact/client";
import { privateKeyToAccount } from "viem/accounts";

const signer = privateKeyToAccount(process.env.WALLET_PRIVATE_KEY as `0x${string}`);
const client = new x402Client()
  .register("eip155:8453", new ExactEvmScheme(signer)) // pay on Base only
  .setSpendControls({ maxAmountPerPayment: "$0.02" }) // the client's default is $1
  .registerPolicy((_version, accepts) => accepts.filter((a) => !a.extra?.verifyingContract)); // skip Circle Gateway entries
const fetchWithPayment = wrapFetchWithPayment(fetch, client);

const response = await fetchWithPayment("https://api.exa.ai/search", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ query: "latest developments in LLMs", contents: { highlights: true } }),
});
if (!response.ok) throw new Error(`Exa answered ${response.status}: ${await response.text()}`);

const { results } = await response.json();
const receipt = new x402HTTPClient(client).getPaymentSettleResponse((name) => response.headers.get(name));
console.log(results, receipt.transaction);
```

For Python, Solana, Circle Gateway, and MPP, follow the docs linked above.

## Critical pitfalls

- Do not send an API key with the request. With `x-api-key` or `Authorization: Bearer`, Exa bills the key and ignores the payment.
- Only `/search` and `/contents` take payments. `/answer`, `/agent`, and `/monitors` need an API key.
- Set a spending limit. The cap above is per payment, so an agent that runs unattended also needs a total budget: fund its wallet with only what it may spend.
- Ask for 10 results or fewer. Exa lowers a larger `numResults` to 10 without an error.
- Skip entries with `extra.verifyingContract` unless the wallet has a Circle Gateway balance. Payments from a wallet without one fail verification.
- Do not poll for prices. After 5 unpaid requests in 60 seconds from one IP, Exa answers `429`.
- Never put a wallet key in client-side code or in a prompt.
