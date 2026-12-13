# Higgins Hub secure document reader

`extract-document` is the reusable server-side document-understanding entry
point. It handles seasonal electric bills, fuel and DEF receipts (including
combined receipts and handwritten TRIP/ODO values), and Open Roads settlements.
All three profiles accept saved images or PDFs. Future document types can add
their own extraction schema without changing the shared scanner.

The browser never receives the OpenAI key. The function downloads a document
through the signed-in user's existing Supabase permissions and sends only the
selected document to the OpenAI Responses API.

## One-time Supabase setup

1. Add `OPENAI_API_KEY` as a Supabase Edge Function secret.
2. Deploy the `extract-document` function.
3. Leave JWT verification enabled.

The built-in `SUPABASE_URL` and `SUPABASE_ANON_KEY` function variables are used
to enforce the same household permissions as the Travel Journal.

## Current model and cost accounting

All document profiles use `gpt-6.1-terra` through the OpenAI Responses API with
low reasoning effort, Standard service, and strict structured outputs. The model
and its rates are set together in `DOCUMENT_READER` in `extract-document/index.ts`.
There is no environment override or fallback for the reader. Update this one
configuration and redeploy the Edge Function for a future migration.

Standard pricing checked December 13, 2026, in USD per million tokens:
$1 uncached input, $0.05 cached input, $1.25 for 30-minute cache writes,
$2.50 for 12-hour cache writes, and $5 output. Above 272,000 input tokens, input
and cache rates double and output is billed at 1.5×. The reader records the
model returned by the API, token counts, and estimated cost for the latest
successful read on `hub_documents`. Historical reads keep their original cost.

OpenAI lists no retirement date for `gpt-6.1-terra` as of December 13, 2026.
The previous reader model, `gpt-5-mini`, reached its published shutdown date on
December 11, 2026. See the [model rates](https://developers.openai.com/api/docs/models/gpt-6.1-terra)
and [API deprecations](https://developers.openai.com/api/docs/deprecations).

To retry a saved bill, open its document review and choose **Read this bill**.
The existing document ID and attachments are used for the new read.

No AI request is made for capture, cropping, straightening, rotation,
compression, PDF preservation, preview, upload, or ordinary document viewing.
