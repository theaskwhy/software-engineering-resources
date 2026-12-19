# Software Engineering Resources

Free, open-source and official references for founders building web and mobile software. Use tools selectively, verify current eligibility and license terms, and avoid duplicating existing systems.

## Development and infrastructure

| Resource | Why it matters |
|---|---|
| [React Native](https://reactnative.dev/docs/getting-started) | Shared mobile code with platform-native behavior. |
| [Expo](https://docs.expo.dev/) | Mobile project configuration, native tooling and build flows. |
| [PostgreSQL](https://www.postgresql.org/docs/) | Portable relational database fundamentals, constraints and transactions. |
| [Cloudflare Workers](https://developers.cloudflare.com/workers/) | Edge/API execution and deployment. Check plan limits before use. |
| [Cloudflare R2](https://developers.cloudflare.com/r2/) | Object storage with an S3-compatible interface; check actual usage charges. |
| [OpenAPI](https://spec.openapis.org/oas/latest.html) | Explicit, versioned service contracts and compatibility checks. |
| [GitHub Actions](https://docs.github.com/actions) | Automate reproducible checks. Verify plan minutes; prefer local checks when equivalent. |

## Testing, accessibility and reliability

| Resource | Why it matters |
|---|---|
| [Playwright](https://playwright.dev/docs/intro) | Reproducible browser journeys and network controls. |
| [axe-core](https://github.com/dequelabs/axe-core) | Automated web accessibility checks; not a substitute for human or native screen-reader testing. |
| [Maestro](https://github.com/mobile-dev-inc/maestro) | Mobile UI journeys; test actual native capabilities on supported devices. |
| [Android vitals](https://developer.android.com/google/play/vitals) | Crash, responsiveness and other device quality signals. |
| [Xcode testing](https://developer.apple.com/documentation/xcode/testing-your-apps-in-xcode) | Native iOS tests and device evidence. |
| [fast-check](https://fast-check.dev/docs/introduction/) | Property-based tests for edge cases and reproducible failure inputs. |
| [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) | Repeatable web performance and quality checks. |
| [Web Vitals](https://web.dev/articles/vitals) | Understand responsiveness, loading and layout stability. |
| [Sentry documentation](https://docs.sentry.io/) | Error tracking and operational visibility; redact sensitive data and cap usage. |

## Security, privacy and AI

| Resource | Why it matters |
|---|---|
| [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) | Web application security verification. |
| [OWASP MASVS](https://mas.owasp.org/MASVS/) | Mobile application security verification. |
| [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/) | Accessibility guidance for inclusive products. |
| [OpenCode](https://opencode.ai/docs/providers/) | Explore coding-agent providers and local models; existing hosted model usage still consumes applicable allowances. |
| [Apple Foundation Models](https://developer.apple.com/documentation/foundationmodels) | Native on-device language model availability and interfaces. |
| [Google ML Kit GenAI](https://developers.google.com/ml-kit/genai) | Android on-device AI APIs; supported hardware and model availability vary. |
| [Model Context Protocol](https://modelcontextprotocol.io/) | Standardized tool integration and authorization boundaries. |
| [MCP Inspector](https://github.com/modelcontextprotocol/inspector) | Inspect local protocol connections using synthetic test data. |

## General lessons for builders

- Start from your existing implementation and official documentation before adding infrastructure or rebuilding features.
- Preserve one authoritative writer per data domain and an explicit rollback/recovery procedure. Test database restore separately from code rollback.
- Measure actual quotas and cost before enabling services. Free trials and promotional credits are not permanent free tiers.
- Test failure paths: offline, disk full, interrupted writes, restarts, stale data, permission denial, invalid input and account changes.
- Pin a tested revision; distinguish author tests, independent review, simulated runs, real-device checks and production evidence.
- A model's answer is not a source of truth. Validate references and return an honest fallback when data or models are unavailable.
- Never upload credentials, private user data or sensitive logs to a tool for convenience.

## Practical reusable skills

- [Project handoff](https://github.com/theaskwhy/project-handoff)
- [Risk-based review gates](https://github.com/theaskwhy/risk-based-review-gates)
- [Open-source privacy scan](https://github.com/theaskwhy/open-source-privacy-scan)
- [Agent permission boundaries](https://github.com/theaskwhy/agent-permission-boundaries)
- [Apple on-device LLM](https://github.com/theaskwhy/apple-on-device-llm)
- [All public agent skills](https://github.com/theaskwhy/skills)

## Related collections

- [Startup credits and free tools](https://github.com/theaskwhy/startup-credits-and-free-tools)
- [App launch and growth resources](https://github.com/theaskwhy/app-launch-and-growth-resources)

Curated December 2026. Recheck versions, pricing, terms and security before use. No tool is guaranteed to work in every project.
