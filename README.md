# Infrastructure security with Defender for AI

> **Disclaimer:** This is a personal sample, not official Microsoft guidance or a supported Microsoft product. It's provided as is, without warranty or support. You're responsible for its use, any costs and any alerts it generates.

Test three AI threat scenarios in your own Azure subscription and see how Microsoft Defender for Cloud reports them:

| Scenario | Alert | Sample test result |
|---|---|---|
| Jailbreak (OWASP LLM01 Prompt Injection) | `AI.Azure_Jailbreak.ContentFiltering.BlockedAttempt` | Request blocked (HTTP 400); alert observed |
| Suspicious user agent | `AI.Azure_AccessFromSuspiciousUserAgent` | Harmless request succeeded; alert observed |
| Wallet abuse (OWASP LLM10 Unbounded Consumption) | `AI.Azure_DOWDuplicateRequests` or `AI.Azure_DOWVolumeAnomaly` | 2,000 identical requests succeeded; no wallet alert observed by the next morning |

These are observations from one test environment, not guarantees. Alert criteria and timing may vary.

> Use a non-production subscription that you own or are authorized to test. These scripts generate real security alerts, so tell your security operations team first.

## Prerequisites

- An Azure subscription with permission to manage Defender for Cloud plans and assign roles
- An Azure OpenAI (or Foundry) resource with a chat model deployment
- Azure CLI, `curl` and Bash (Git Bash on Windows)

## Set up

1. **Turn on the plan.** Go to Defender for Cloud > Environment settings > your subscription > Defender plans, and set **AI services** to **On**.
2. **Turn on prompt evidence** in the plan settings if you want alerts to show the suspicious prompt. Prompts are your data; check your privacy requirements first.
3. **Check the guardrail.** The deployment must block jailbreaks (user prompt attacks). The default guardrail, `Microsoft.DefaultV2`, does. Custom guardrails might not.
4. **Assign roles** to the identity that runs the script:
   - **Cognitive Services OpenAI User** on the AI resource, to send requests
   - **Reader** on the AI resource, for `preflight`
   - **Security Reader** on the subscription, for `preflight` and `alerts`

## Run

```bash
az login
az account set --subscription "<subscription-id>"

export RG="<resource-group>"
export ACCOUNT="<azure-openai-resource-name>"
export DEPLOY="<deployment-name>"

./demo.sh preflight    # plan is on and jailbreaks are blocked
./demo.sh baseline     # a normal request succeeds
./demo.sh jailbreak    # the request is blocked
./demo.sh user-agent   # benign prompt with a suspicious User-Agent header
./demo.sh wallet       # 500 identical requests
./demo.sh alerts       # AI alerts in the subscription
```

The script signs in with Microsoft Entra ID, so no API keys are needed. It assumes the endpoint is `https://<ACCOUNT>.openai.azure.com`.

## See the alerts

Go to Defender for Cloud > **Security alerts** and filter to your AI resource. Alerts can also be investigated in the Microsoft Defender portal.

In the sample test, the jailbreak and suspicious user-agent alerts appeared within a few minutes. With prompt evidence on, the jailbreak alert can show the prompt, caller IP and identity, user agent and application name. HTTP 200 for the user-agent request means it was processed, not that an alert was generated; check the alert separately.

The baseline, jailbreak and wallet scenarios send a `user_security_context` with placeholder values: end-user IP `203.0.113.10` and an all-zero end-user ID (override with `END_USER_ID`). The user-agent scenario follows the workshop request and does not send this context. In a real application, your code passes the real values.

The user-agent scenario uses `Fuzz Faster U Fool v1.5.0`, the header in the executable cell of Microsoft's [Defender for AI workshop notebook](https://github.com/Azure/Microsoft-Defender-for-Cloud/blob/main/Simulations/Microsoft%20Defender%20for%20Cloud%20AI%20Services%20Detections/workshop/files/DfAI-Eval.ipynb).

## About wallet abuse

Microsoft doesn't publish a reproducible request threshold or expected alert latency, so **an alert isn't guaranteed**. In the sample test, neither wallet alert appeared by the next morning after a burst of 2,000 identical successful requests. Run it well ahead of any demo. You can raise the volume with `COUNT` (up to 5000) and `PARALLEL`:

```bash
COUNT=2000 PARALLEL=20 ./demo.sh wallet
```

To preview what alerts look like, use **Security alerts > Sample alerts** and select AI services.

## Run from GitHub Actions

1. Fork or copy this repository. Keep your copy private.
2. Create an Entra app registration or user-assigned identity with a federated credential for GitHub Actions: your repository, environment `demo`.
3. Assign it the roles listed above.
4. Create the `demo` environment and add these variables: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `RG`, `ACCOUNT`, `DEPLOY`.
5. Go to Actions > **Defender for AI demo** > **Run workflow**. Run `preflight` first.

The workflow is a starting template; validate it in your environment. Alerts from these runs show the GitHub runner's IP address.

## Cost and cleanup

Model calls and Defender for AI Services scanning are billed. The plan includes a time- and token-limited free trial; see [Defender for Cloud pricing](https://azure.microsoft.com/pricing/details/defender-for-cloud/). When you finish, turn off the plan if you don't need it and remove the role assignments you added.

## References

- [AI threat protection](https://learn.microsoft.com/azure/defender-for-cloud/ai-threat-protection)
- [Enable threat protection for AI services](https://learn.microsoft.com/azure/defender-for-cloud/ai-onboarding)
- [Alerts for AI services](https://learn.microsoft.com/azure/defender-for-cloud/alerts-ai-workloads)
- [End-user context in alerts](https://learn.microsoft.com/azure/defender-for-cloud/gain-end-user-context-ai)
