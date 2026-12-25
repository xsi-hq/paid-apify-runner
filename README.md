# XSI-Ai paid Apify runner

Run any of the **22 paid XSI-Ai Apify Actors** without installing anything.

The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

- Browser runner: https://xsi-hq.github.io/paid-apify-runner/
- Google Colab notebook: https://colab.research.google.com/github/xsi-hq/paid-apify-runner/blob/main/paid-apify-runner.ipynb
- StackBlitz (same page, editable): https://stackblitz.com/github/xsi-hq/paid-apify-runner
- Apify profile: https://apify.com/xsi
- Public site: https://xsi-ai.com
- Catalog: https://xsi-hq.github.io/paid-apify-catalog/

## How it works

1. Open the browser runner or the Colab notebook.
2. Pick one of the 22 Actors. A working example input is prefilled.
3. Paste your own Apify token. It is sent only to `https://api.apify.com` and is never stored.
4. Run. Apify bills the run to your own Apify account, capped by `maxTotalChargeUsd` (default 1 USD).

Each Actor can also be called directly:

```sh
curl -X POST "https://api.apify.com/v2/acts/xsi~pdf-to-markdown/run-sync-get-dataset-items?maxTotalChargeUsd=1&timeout=300" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"urls":["https://arxiv.org/pdf/1706.03762"],"ocr":"auto"}'
```

## The 22 Actors

| Actor | Apify | Run in browser |
|---|---|---|
| pdf-to-markdown | https://apify.com/xsi/pdf-to-markdown | https://xsi-hq.github.io/paid-apify-runner/?actor=pdf-to-markdown |
| sitemap-url-extractor | https://apify.com/xsi/sitemap-url-extractor | https://xsi-hq.github.io/paid-apify-runner/?actor=sitemap-url-extractor |
| ats-jobs-api | https://apify.com/xsi/ats-jobs-api | https://xsi-hq.github.io/paid-apify-runner/?actor=ats-jobs-api |
| tech-stack-detector | https://apify.com/xsi/tech-stack-detector | https://xsi-hq.github.io/paid-apify-runner/?actor=tech-stack-detector |
| domain-rdap-checker | https://apify.com/xsi/domain-rdap-checker | https://xsi-hq.github.io/paid-apify-runner/?actor=domain-rdap-checker |
| website-brand-kit | https://apify.com/xsi/website-brand-kit | https://xsi-hq.github.io/paid-apify-runner/?actor=website-brand-kit |
| saas-pricing-page-extractor | https://apify.com/xsi/saas-pricing-page-extractor | https://xsi-hq.github.io/paid-apify-runner/?actor=saas-pricing-page-extractor |
| official-company-registries | https://apify.com/xsi/official-company-registries | https://xsi-hq.github.io/paid-apify-runner/?actor=official-company-registries |
| agent-readiness-audit | https://apify.com/xsi/agent-readiness-audit | https://xsi-hq.github.io/paid-apify-runner/?actor=agent-readiness-audit |
| web-bot-auth-identity-monitor | https://apify.com/xsi/web-bot-auth-identity-monitor | https://xsi-hq.github.io/paid-apify-runner/?actor=web-bot-auth-identity-monitor |
| mcp-remote-conformance-interop-qa | https://apify.com/xsi/mcp-remote-conformance-interop-qa | https://xsi-hq.github.io/paid-apify-runner/?actor=mcp-remote-conformance-interop-qa |
| erc8004-agent-registration-validator | https://apify.com/xsi/erc8004-agent-registration-validator | https://xsi-hq.github.io/paid-apify-runner/?actor=erc8004-agent-registration-validator |
| agents-md-validator | https://apify.com/xsi/agents-md-validator | https://xsi-hq.github.io/paid-apify-runner/?actor=agents-md-validator |
| agent-skills-discovery | https://apify.com/xsi/agent-skills-discovery | https://xsi-hq.github.io/paid-apify-runner/?actor=agent-skills-discovery |
| mcp-server-card-validator | https://apify.com/xsi/mcp-server-card-validator | https://xsi-hq.github.io/paid-apify-runner/?actor=mcp-server-card-validator |
| oauth-protected-resource-validator | https://apify.com/xsi/oauth-protected-resource-validator | https://xsi-hq.github.io/paid-apify-runner/?actor=oauth-protected-resource-validator |
| c2pa-ai-disclosure-validator | https://apify.com/xsi/c2pa-ai-disclosure-validator | https://xsi-hq.github.io/paid-apify-runner/?actor=c2pa-ai-disclosure-validator |
| x402-payment-requirements-verifier | https://apify.com/xsi/x402-payment-requirements-verifier | https://xsi-hq.github.io/paid-apify-runner/?actor=x402-payment-requirements-verifier |
| agent-tool-schema-linter | https://apify.com/xsi/agent-tool-schema-linter | https://xsi-hq.github.io/paid-apify-runner/?actor=agent-tool-schema-linter |
| mcp-tool-change-monitor | https://apify.com/xsi/mcp-tool-change-monitor | https://xsi-hq.github.io/paid-apify-runner/?actor=mcp-tool-change-monitor |
| openapi-spec-finder-diff | https://apify.com/xsi/openapi-spec-finder-diff | https://xsi-hq.github.io/paid-apify-runner/?actor=openapi-spec-finder-diff |
| federal-register-ecfr-for-agents | https://apify.com/xsi/federal-register-ecfr-for-agents | https://xsi-hq.github.io/paid-apify-runner/?actor=federal-register-ecfr-for-agents |

Machine-readable list with example inputs: [actors.json](actors.json).

XSI-Ai · https://xsi-ai.com
