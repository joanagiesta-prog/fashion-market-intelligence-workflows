# Fashion Market Intelligence Workflows

An anonymized portfolio demonstration of two n8n automation workflows for collecting research signals, normalizing data, and classifying fashion-related information.

These AI-assisted workflows are adapted from previous project work. Company identity, original market configuration, internal research taxonomy, spreadsheet identifiers, account metadata, credentials and real data have been removed or replaced with synthetic examples. Both workflows are inactive by default.

## Workflow overview

| File | Demonstrated capabilities |
| --- | --- |
| [google-trends-demo.json](google-trends-demo.json) | Scheduled research, related queries, time-series analysis, rule-based classification, deduplication, bounded query budgets, Google Sheets audit |
| [tiktok-ads-demo.json](tiktok-ads-demo.json) | API authentication pattern, ad library queries, data normalization, creative deduplication, image-based classification using Gemini |

### Google Trends pipeline

Taxonomy input → related queries → normalization and exact dictionary matching → budgeted discovery → time-series and attribute queries → duplicate checks → spreadsheet audit and history.

The relative Google Trends index is not sales, absolute search volume or proof of demand.

### TikTok ads pipeline

Example query list → access token → ad-library search → normalize and deduplicate creative records → optional Gemini image classification → evidence validation.

Ads and creative classification do not demonstrate consumer demand or audience demographics. The prompts require visible image evidence and avoid inventing product attributes.

## Import and configure

1. Import the JSON into an n8n instance you control. Keep the workflows inactive until you have validated permissions, configuration and costs.
2. For Google Trends, configure a SerpApi query-auth credential and your own Google Sheets OAuth connection. Replace `REPLACE_WITH_YOUR_SPREADSHEET_ID` in each Sheets node. Create the tabs named in the workflow; the CSV files provide synthetic taxonomy and output header examples. Format `ativo` as a boolean in Sheets.
3. For TikTok, configure approved API access and your own credentials. The access-token node references environment variables `TIKTOK_CLIENT_KEY` and `TIKTOK_CLIENT_SECRET`; in environments that block access to variables from nodes, use a securely managed credential or secret configuration. Never commit actual keys. Configure Gemini credentials separately and verify the model availability.
4. Ireland and English are illustrative settings, not the original market. Verify the supported API regions, model and node versions, rate limits, privacy requirements and usage costs before enabling a schedule.
5. The public example uses a deliberately small synthetic category dictionary and query list. Extend it only with data you are authorized to use.

## Verification and limitations

Both exports were parsed as JSON. Node connection targets and JavaScript syntax in Code nodes were checked. No live external API calls, spreadsheet writes, or end-to-end n8n execution were performed. API eligibility, provider versions and runtime behavior require verification in a configured environment.

No live research results, private account identifiers, API credentials or original spreadsheet records are included.
