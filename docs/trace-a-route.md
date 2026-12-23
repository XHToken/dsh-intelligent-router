# Trace a request through the DSH Intelligent Router

Use this guide after the [first-request walkthrough](quickstart.md). Work in a test profile with two provider/model pairs that already respond when selected directly in DeepSeek Harness.

## Confirm the route that served the request

1. Open **Settings → Built-in plugins → LLM Router**. Choose the default group, enable both members, and use the **order** strategy for the comparison.
2. Start a fresh chat with **AUTO – Intelligent Router**. Send a short prompt whose expected response you can check.
3. Record the group, chosen provider/model, final result, and any fallback event for that request. Repeat with the same group and prompt when comparing two configurations.
4. If the first candidate differs from the group order, check matching rules and the **Stays** setting. A matching rule can put its target first. Cache affinity can also put a previously successful member ahead of the normal order. See [routing strategies and rules](routing-strategies.md).

## Interpret a missing answer or a fallback event

| What you see | What to check |
|---|---|
| `NO_ROUTE` | The default group exists and contains at least one enabled, usable candidate. |
| `GROUP_DISABLED` | The selected default group is disabled in the router settings. Select a working group or re-enable it. |
| `429`, a transient provider error, or a connection timeout | Check whether fallback is enabled, whether another candidate is available, and whether the attempt limit leaves room for it. |
| `401`, `403`, or an invalid model name | Check the credentials or model ID on the selected provider. The router stops on a permanent error. |

The host-side `router/fallback` event identifies the failed member and may include an error code. The router emits it before checking the remaining attempt allowance, so check the final result and the provider that completed the request. One AUTO request can have more than one failed candidate attempt.

The current [Monitoring Dashboard component](../src/settings-ui.tsx) displays placeholder metrics. Use the completed request and host events during troubleshooting. When sharing a trace, include the group, strategy, Stays mode, provider/model IDs, and error codes. Remove credentials, ticket text, and account information.

[Router implementation](../src/router.ts) · [First-request walkthrough](quickstart.md)

