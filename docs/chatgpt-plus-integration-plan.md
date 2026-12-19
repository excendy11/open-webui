# Native Sign in with ChatGPT — implementation brief

## Goal
Add an optional, user-authorized ChatGPT plan connection to a personally controlled, single-user Open WebUI deployment. Preserve the existing Open WebUI chat experience, custom models, filters, knowledge, skills, tools, providers, and data. Do not replace the current installation or introduce a coding-agent dependency.

## Start with discovery
- Inspect this checkout, installed version assumptions, project instructions, licenses, existing provider/Responses pipeline and OAuth/authentication patterns. Check whether native SIWC support already exists; prefer reuse over duplicate implementation.
- Review the current official SIWC documentation and terms before coding:
  - https://developers.openai.com/siwc/quickstart
  - https://developers.openai.com/siwc/token-sharing-open-source
  - https://developers.openai.com/siwc/token-sharing-open-source/sign-in
  - https://developers.openai.com/siwc/token-sharing-open-source/models-and-inference
  - https://developers.openai.com/siwc/token-sharing-open-source/token-reference
  - https://openai.com/policies/sign-in-with-chatgpt-terms/
  - https://docs.openwebui.com/
- Respect Open WebUI licensing and branding. Confirm the official SIWC flow is applicable to this locally hosted, dedicated application; report any compatibility, licensing or deployment blockers rather than improvising a workaround.

## Behavior and security
- Use only the official dynamic client registration and user-consent flow, including PKCE, state, nonce, validated ID-token claims, granted ChatGPT plan scopes, secure callback handling, and token rotation according to the docs. The user must explicitly authorize plan use; do not treat identity sign-in as plan consent.
- Store credentials only on the user's controlled local runtime, isolated per authenticated user and registered application, with secure permissions, atomic rotation and revocation/disconnect. Never send client tokens to a hosted development environment, persist them in browser storage, log them, commit them, or ask for passwords/session cookies. Use mock credentials for cloud tests.
- Add a dedicated connection for the authenticated user. Discover account-eligible models via the official model catalog; use only eligible model slugs and the documented streaming Responses API contract. Do not use copied Codex credentials, unofficial endpoints, an API-key impersonation scheme or a general-purpose proxy.
- Route eligible user-initiated requests through the existing model pipeline so filters (including custom Obsidian context/memory filters), selected skills, tools, and knowledge work where legitimately supported. Explicitly identify unsupported capabilities. Keep background tasks off for this connection unless the user expressly consents; do not switch silently to paid inference.
- Respect plan limits and user authorization. Surface rate limits and reauthorization clearly; do not rotate accounts, share access, evade limits, transfer usage, or allow other users to invoke the connection. Ordinary paid APIs and embeddings are separate and must not be presented as included in the subscription.
- Retain all current authentication options, ordinary provider connections, default behavior, and data. Do not add a public-facing general-purpose inference API. Do not change branding or unrelated UI.

## Phases
1. Inspect architecture, supported deployment and official requirements. Write a short feasibility/design note. If an official supported native path cannot be implemented safely, stop and explain why.
2. Implement a minimal optional, disabled-by-default SIWC connection, authentication and local credential management. Unit-test with simulated OAuth/model catalog responses, no real credentials.
3. Integrate model discovery, streaming response mapping, cancellation, limits, and errors. Preserve the existing Responses pipeline and model configuration; test tool calling only as officially supported.
4. Test isolation, scope and identity validation, rejection of mismatched callbacks, refresh rotation, disconnect, rate-limit errors, and safe disabled-by-default behavior. Test mocked chat requests with filters, tools, existing providers, and existing data. Verify no secrets are logged or committed.
5. Provide a lightweight build path using upstream build tooling, and a manually triggered GitHub Actions workflow for CI/build if appropriate. Do not publish any container or package automatically; provide a reviewable artifact or documented manual workflow. Optimize for a resource-constrained Linux host; no local heavy build required.
6. Provide setup instructions, backup/rollback steps, isolated local test procedure, and explicit supported/unsupported features. Do not alter or deploy over an existing live instance.

## Delivery
Work on the selected branch `chatgpt-plus-integration`. Do not modify `main`, push to upstream, merge a PR, request credentials, or authorize live subscription usage in Codex Cloud. Preserve all upstream licenses. Keep changes focused and report exact tests run, test results, outstanding risks, and any work not completed. A successful mocked test is not proof of a live authenticated request; actual sign-in and smoke tests must happen locally with the user's consent.
