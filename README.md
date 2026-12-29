# Infrastructure security with Defender for AI

> **Disclaimer:** This is a personal sample, not official Microsoft guidance or a supported Microsoft product. It's provided as is, without warranty or support. You're responsible for its use, any costs and any alerts it generates.

Trigger two AI threats in your own Azure subscription and see how Microsoft Defender for Cloud reports them:

| Scenario | OWASP LLM risk | Expected result |
|---|---|---|
| Jailbreak | LLM01 Prompt Injection | Request blocked (HTTP 400) and an alert: `AI.Azure_Jailbreak.ContentFiltering.BlockedAttempt` |
| Wallet abuse | LLM10 Unbounded Consumption | Possible alert: `AI.Azure_DOWDuplicateRequests` |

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
./demo.sh wallet       # 500 identical requests
./demo.sh alerts       # AI alerts in the subscription
```

The script signs in with Microsoft Entra ID, so no API keys are needed. It assumes the endpoint is `https://<ACCOUNT>.openai.azure.com`.

## See the alerts

Go to Defender for Cloud > **Security alerts** and filter to your AI resource. Alerts can also be investigated in the Microsoft Defender portal.

The jailbreak alert usually takes a few minutes. With prompt evidence on, it can show the prompt, caller IP and identity, user agent and application name.

The script sends a `user_security_context` with placeholder values: end-user IP `203.0.113.10` and an all-zero end-user ID (override with `END_USER_ID`). In a real application, your code passes the real values.

## About wallet abuse

The detection threshold isn't published and the detection isn't immediate, so **an alert isn't guaranteed**. Run it well ahead of any demo and check again several hours later. You can raise the volume with `COUNT` (up to 5000) and `PARALLEL`:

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
