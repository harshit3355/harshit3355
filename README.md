<div align="center">

<a href="#-pick-your-path"><img src="assets/hero.svg" alt="Harshit Nagila: DevOps, Cloud, SRE, DevSecOps. Runs production AI infrastructure on Azure and AWS and builds Kubernetes tooling in the open." width="100%" /></a>

[![Portfolio](https://img.shields.io/badge/Portfolio-0b1f3a?style=for-the-badge&logo=netlify&logoColor=white)](https://harshit-portfolio-3355.netlify.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/harshit555)
[![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@harshitnagila555)
[![DEV](https://img.shields.io/badge/DEV-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/harshit3355)
[![Hashnode](https://img.shields.io/badge/Hashnode-2962FF?style=for-the-badge&logo=hashnode&logoColor=white)](https://harshitnagila.hashnode.dev)
[![Email](https://img.shields.io/badge/Email-1f2937?style=for-the-badge&logo=gmail&logoColor=white)](mailto:harshitnagila3355@gmail.com)

<img src="https://komarev.com/ghpvc/?username=harshit3355&label=Profile%20views&color=7c3aed&style=flat-square" alt="Profile views" />

</div>

## 👋 About me

<img src="assets/glance.svg" alt="At a glance: 3 years of DevOps in production; 29 container apps across 3 environments; 10k+ requests a day; 10 DevOps tools I built; 18 benchmarked prototypes; 100+ pull requests merged upstream" width="100%" />

I'm a DevOps engineer with **3 years** in cloud infrastructure. In my current role I'm the sole DevOps
engineer on **ciATHENA**, an agentic AI analytics platform for life-sciences clients. I took it from its
first environment to launch:

- **29 container apps × 3 environments** on Azure Container Apps, **85+ Terraform resources** per environment
- **10k+ requests a day** from **250+ users**
- Approval-gated releases on GitHub Actions and Azure DevOps, with revision-based **auto-rollback**
- GitHub OIDC instead of static cloud keys, Entra SSO, ISO 27001 evidence and SOC 2 preparation
- **Azure OpenAI and AWS Bedrock in production**, on regulated life-sciences data

Outside work I build open-source prototypes for problems I run into on cloud and AI platforms, write about
them on Medium, and contribute fixes upstream.

---

## 🧭 Pick your path

<details>
<summary><b>👔 Hiring? The 30-second version</b></summary>
<br/>

- **3 years** in DevOps and cloud. Sole DevOps engineer on a production agentic AI platform, from first environment to launch.
- **Azure + AWS in production**: Container Apps, ECS Fargate, Terraform, GitHub Actions / Azure DevOps, OIDC, Entra SSO.
- **AI infrastructure on regulated data**: Azure OpenAI and AWS Bedrock, ISO 27001 evidence, SOC 2 preparation.
- **Certified**: AWS CloudOps Engineer – Associate, HashiCorp Terraform Associate (004).
- **Proof beyond the day job**: two installable Kubernetes tools in Go (an Argo Rollouts canary plugin and a Vertical Pod Autoscaler memory recommender), eight more DevOps tools with public source (Argo CD, KEDA, HPA, image-signature admission, Azure what-if, KQL migration, LLM gateway budgets, Private Link DNS), 18 benchmarked open-source prototypes, 100+ PRs merged upstream, 28 technical articles.

📬 [harshitnagila3355@gmail.com](mailto:harshitnagila3355@gmail.com) · [LinkedIn](https://linkedin.com/in/harshit555)

</details>

<details>
<summary><b>🛠️ Engineer? Start with these three repos</b></summary>
<br/>

1. [**kql-cutover**](https://github.com/harshit3355/kql-cutover): moves KQL off the legacy Azure Container Apps log tables and proves each rewrite on the Kusto emulator. 1 wrong rewrite in 956 public queries, against 163 for the migration guide applied as find-and-replace.
2. [**sigverify-conformance**](https://github.com/harshit3355/sigverify-conformance): do Kyverno and policy-controller admit exactly what `cosign verify` accepts? 108 of 112 verdicts right; the 4 wrong ones reproduce open upstream issues.
3. [**argocd-crd-health**](https://github.com/harshit3355/argocd-crd-health): Argo CD shows custom resources it has no health check for as fine. One generic check per kind surfaces 131 of 218 hidden failures on kinds it never saw.

Each README has the method, the benchmark and the limits.

</details>

<details>
<summary><b>📖 Prefer reading? Start with these articles</b></summary>
<br/>

- [Your Image Is Signed. Is Your AI Deployment?](https://medium.com/@harshitnagila555/your-image-is-signed-is-your-ai-deployment-01c2dbaa572a)
- [When Terraform and the Cloud Disagree, Which One Is Right?](https://medium.com/@harshitnagila555/when-terraform-and-the-cloud-disagree-which-one-is-right-3324a1553c4d)
- [Your Chaos Test Passed. Which Guarantee Did It Actually Check?](https://medium.com/@harshitnagila555/your-chaos-test-passed-which-guarantee-did-it-actually-check-b34b55fc8353)

</details>

---

## 🧰 Tools I built

Nine tools for Kubernetes, Argo CD, KEDA, Azure and LLM gateways. Each README gives the method, the
measured result and the limits.

### Tools you can install

Apache-2.0, released with binaries, SHA-256 sums and SLSA build provenance.

<a href="https://github.com/harshit3355/rollouts-plugin-metric-sequential"><img src="assets/tool-rollouts.svg" alt="rollouts-plugin-metric-sequential: Argo Rollouts metric plugin in Go. Worst false-rollback rate 1.7%, against 30.6% for a z-test checked every interval and 99.2% for a 2x threshold rule." width="100%" /></a>

<a href="https://github.com/harshit3355/vpa-recommender-oom-budget"><img src="assets/tool-vpa.svg" alt="vpa-recommender-oom-budget: VPA recommender in Go. Asked for 0.01 OOM kills per container-day, got 0.0101; asked 0.003, got 0.0030." width="100%" /></a>

<details>
<summary><b>Details, releases and limits</b></summary>
<br/>

| Project | What it does |
| --- | --- |
| [**rollouts-plugin-metric-sequential**](https://github.com/harshit3355/rollouts-plugin-metric-sequential) | Argo Rollouts metric plugin in Go. Aborts a canary when Prometheus error counts show a real regression, using a sequential test that stays valid however often Argo checks it. **Worst false rollback 1.7%, against 30.6% for a z-test checked every interval; a 2x regression is caught in about 7 intervals.** A kind end-to-end test in CI runs it inside the real Argo Rollouts controller. [v0.1.0](https://github.com/harshit3355/rollouts-plugin-metric-sequential/releases/tag/v0.1.0) ships with SHA-256 sums and SLSA build provenance. |
| [**vpa-recommender-oom-budget**](https://github.com/harshit3355/vpa-recommender-oom-budget) | Alternative Vertical Pod Autoscaler recommender in Go. You set an OOM-kill budget and it sizes each container's memory to meet it, with one margin calibrated on the whole fleet's history. On a held-out sample of Google's public Borg trace (3,179 tasks), **asked for 0.01 OOM kills per container-day, got 0.0101; asked 0.003, got 0.0030.** It does not save memory: at the same OOM rate it needs within 2 to 4% of what VPA's and KRR's defaults need. A kind end-to-end test in CI runs it with the real VPA 1.8.1 updater and admission controller. [v0.1.0](https://github.com/harshit3355/vpa-recommender-oom-budget/releases/tag/v0.1.0) ships binaries, a container image, SHA-256 sums and SLSA build provenance. [Read the write-up](https://medium.com/@harshitnagila555/ask-for-0-01-oom-kills-a-day-get-0-0101-a-vpa-recommender-b00cf9451067). |

</details>

### Tools I built (source public)

The code is published for reading; all rights reserved.

<p align="center">
  <a href="https://github.com/harshit3355/kql-cutover"><img src="assets/tool-kql-cutover.svg" alt="kql-cutover: wrong rewrites in 956 public queries, 1 against 32 for a naive sed and 163 for the migration guide applied as find-and-replace. Synthetic rows on the local Kusto emulator." width="49%" /></a>
  <a href="https://github.com/harshit3355/sigverify-conformance"><img src="assets/tool-sigverify-conformance.svg" alt="sigverify-conformance: 108 of 112 admission verdicts correct, 2 false accepts and 2 false rejects. kind cluster, local test CA." width="49%" /></a>
  <a href="https://github.com/harshit3355/budgetproof"><img src="assets/tool-budgetproof.svg" alt="budgetproof: 30-request burst at a 10-request cap on LiteLLM v1.111.0. Reservation on: 10 served, cap held in 5 of 5. Reservation off: 30 served, 3x the cap in 5 of 5." width="49%" /></a>
  <a href="https://github.com/harshit3355/argocd-crd-health"><img src="assets/tool-argocd-crd-health.svg" alt="argocd-crd-health: on 152 unseen kinds, surfaces 131 of 218 failures and 183 of 240 in-progress objects that Argo CD shows as fine today; 27 false alarms in 217 healthy objects." width="49%" /></a>
  <a href="https://github.com/harshit3355/keda-scaler-wait-slo"><img src="assets/tool-keda-scaler-wait-slo.svg" alt="keda-scaler-wait-slo: replica-hours at the same lateness, 98,531 against 106,856 for KEDA queue-length scaling and 150,784 for an HPA CPU target. Simulated HPA loop." width="49%" /></a>
  <a href="https://github.com/harshit3355/kubectl-hpa-tune"><img src="assets/tool-kubectl-hpa-tune.svg" alt="kubectl-hpa-tune: scale events per hour on 722 held-out services, 3.431 for the Kubernetes default, 2.567 for a fixed common setting, 2.378 tuned per service." width="49%" /></a>
  <a href="https://github.com/harshit3355/azure-whatif-filter"><img src="assets/tool-azure-whatif-filter.svg" alt="azure-whatif-filter: on public what-if recordings and docs examples, 23 of 23 real property changes kept and 2 of 7 noise lines removed. No live Azure." width="49%" /></a>
  <a href="https://github.com/harshit3355/privatelink-dns-lint"><img src="assets/tool-privatelink-dns-lint.svg" alt="privatelink-dns-lint: of 623 fully checked private endpoints in public Terraform and Bicep, 151 broken as written and 472 ok, proved in CoreDNS. With the fix, all 754 names resolve privately. No live Azure." width="49%" /></a>
</p>

<details>
<summary><b>What each one does, with its numbers and limits</b></summary>
<br/>

| Tool | What it does |
| --- | --- |
| [**kql-cutover**](https://github.com/harshit3355/kql-cutover) | Moves KQL alert rules, workbooks and saved searches off the legacy Azure Container Apps log tables. It rewrites each query on Kusto's semantic model, refuses what it can't move safely, and proves each rewrite row by row on the local Kusto emulator. **On 956 public queries: 1 wrong rewrite (a tie in `arg_max`, checked by hand), against 163 for Microsoft's migration guide applied as find-and-replace and 32 for a naive sed; 212 refused with the reason.** Synthetic rows on the emulator, not a live Log Analytics workspace. [Read the write-up](https://medium.com/@harshitnagila555/163-broken-vs-1-moving-kql-off-legacy-container-apps-tables-08ba9b70ccc6). |
| [**sigverify-conformance**](https://github.com/harshit3355/sigverify-conformance) | Checks whether Kubernetes admission controllers admit exactly the images `cosign verify` accepts, in every format cosign v2 and v3 sign in, on registries with and without the OCI referrers API. **108 of 112 verdicts correct. 2 false accepts: Kyverno v1.20.0 admits another team's image when the keyless identity is pinned only by `subjectExpression`. 2 false rejects: policy-controller v0.15.1 refuses cosign v3's default key-signed bundle.** Both reproduce open upstream issues. kind cluster with a local test CA, no public Sigstore. [Read the write-up](https://medium.com/@harshitnagila555/108-of-112-do-kubernetes-admission-controllers-agree-with-cosign-e23da87a488b). |
| [**budgetproof**](https://github.com/harshit3355/budgetproof) | Test harness for LiteLLM budget caps. It replays concurrent bursts, evicted Redis counters and a stalled database against a pinned LiteLLM image and config, and checks spend against what a local fake provider served. **LiteLLM v1.111.0 with the default config held all four invariants in 25 of 25 repeats. With budget reservation off, a 30-request burst at a 10-request cap spent 3x the cap in 5 of 5 repeats.** One replica, laptop scale. [Read the write-up](https://medium.com/@harshitnagila555/30-requests-a-cap-of-10-do-litellm-budgets-hold-under-load-65bc7484adc8). |
| [**argocd-crd-health**](https://github.com/harshit3355/argocd-crd-health) | Finds the custom resource kinds Argo CD has no health check for and generates one generic, conventions-based check per kind, so the app stops showing Healthy over a failed resource and sync waves wait. **On 152 kinds it never saw (734 objects from Argo CD v3.6.2's own test fixtures), it surfaces 131 of 218 failures and 183 of 240 in-progress objects that Argo CD shows as fine today: 57.9% agreement with the hand-written checks, against 16.9% for kstatus.** The cost: 27 false alarms in 217 healthy objects. [Read the write-up](https://medium.com/@harshitnagila555/57-9-vs-0-health-checks-for-the-crds-argo-cd-doesnt-know-2e2ccd165ca2). |
| [**keda-scaler-wait-slo**](https://github.com/harshit3355/keda-scaler-wait-slo) | KEDA external scaler that takes a wait-time target ("at most 1% of messages wait longer than 30 s") instead of messages per replica. **On 225 million messages from 306 held-out queue-triggered functions, it matched KEDA queue-length scaling's lateness (1.56%) with 98,531 replica-hours against 106,856 (+8.4%); an HPA CPU target needed 150,784 (+53%).** Asked for 1% late, it got 1.56%. A simulated HPA loop over a public Azure Functions trace; it loses when the wait target is no longer than pod start-up. [Read the write-up](https://medium.com/@harshitnagila555/8-fewer-replica-hours-scaling-queue-workers-to-a-wait-target-d460f2bc885e). |
| [**kubectl-hpa-tune**](https://github.com/harshit3355/kubectl-hpa-tune) | kubectl plugin that recommends an HPA `spec.behavior` (stabilization windows and rate policies) by replaying a workload's own CPU history through a simulator of the HPA controller. **On 722 held-out services from Alibaba's 2022 trace, scale events per hour fell 30.7% against the Kubernetes default. A fixed common-practice setting did about as well (25.2%, with less under-provisioning).** On a real HPA in kind: 12 scale events with the default, 3 with the recommendation (one workload, one run each). [Read the write-up](https://medium.com/@harshitnagila555/31-fewer-hpa-scale-events-and-a-fixed-setting-did-about-as-well-7de96bcb80cf). |
| [**azure-whatif-filter**](https://github.com/harshit3355/azure-whatif-filter) | Filters noise out of `az deployment what-if` output. A line is dropped only when a rule backed by a cited issue allows it, every line no rule matches is kept, and the exit code is 2 when real changes remain. **On public what-if recordings and documentation examples, it hid 0 of 23 real property changes and removed 2 of 7 noise lines.** An earlier rule set hid 1 real change on held-out issues and was narrowed since. No live Azure subscription was used. [Read the write-up](https://medium.com/@harshitnagila555/5-5-recall-1-real-change-hidden-filtering-azure-what-if-noise-d10904c1a71d). |
| [**privatelink-dns-lint**](https://github.com/harshit3355/privatelink-dns-lint) | Checks before deploy that Azure private endpoints in Terraform and Bicep resolve to their private IP: the right private DNS zone, linked to the network that does the lookup (hub-and-spoke included), not shadowed, with a record written. It proves each answer in real CoreDNS servers built from the configuration, as written and with the fix. **On 2,998 public Terraform and Bicep units, 151 of the 623 endpoints it could fully decide are broken as written, in 85 repos: 149 names resolve to the public address and 25 to nothing. With the suggested fix, all 754 names resolve privately.** 3,343 endpoints come back "can't tell", mostly modules whose inputs are set elsewhere. No live Azure subscription was used. [Read the write-up](https://medium.com/@harshitnagila555/151-of-623-do-your-azure-private-endpoints-actually-resolve-privately-7865b9bd0b51). |

</details>

---

## 🔬 Open-source research prototypes

18 projects. Each one takes a single failure mode, builds a working prototype, and measures it against a
baseline on a synthetic or simulated benchmark. Every README states the method, the numbers and the limits.

<p align="center">
  <a href="https://github.com/harshit3355/policy-synapse"><img src="assets/proj-policy-synapse.svg" alt="policy-synapse: injected policy bugs caught, boundary suite 708/708 against 403/708 for example tests" width="49%" /></a>
  <a href="https://github.com/harshit3355/hephaestus-ledger"><img src="assets/proj-hephaestus-ledger.svg" alt="hephaestus-ledger: constructed provenance breaks flagged, provenance graph 19/19 against 1/19 for image signatures only" width="49%" /></a>
  <a href="https://github.com/harshit3355/aegis-nexus"><img src="assets/proj-aegis-nexus.svg" alt="aegis-nexus: leakage after compromise, 7 weight-hours against 242,782 for token exchange without attenuation" width="49%" /></a>
  <a href="https://github.com/harshit3355/chaos-witness"><img src="assets/proj-chaos-witness.svg" alt="chaos-witness: planted weaknesses found, 7/7 against 4/7 for a manual chaos checklist" width="49%" /></a>
  <a href="https://github.com/harshit3355/faultweaver"><img src="assets/proj-faultweaver.svg" alt="faultweaver: unsafe automated actions across 240 incidents, 11 against 29 for the same agent without the gate" width="49%" /></a>
  <a href="https://github.com/harshit3355/terracog"><img src="assets/proj-terracog.svg" alt="terracog: decision regret 0.59 against 2.75 for always reverting" width="49%" /></a>
</p>

<details>
<summary><b>All 18 prototypes, by area</b></summary>
<br/>

**Security, supply chain and compliance**

| Project | What it does |
| --- | --- |
| [**policy-synapse**](https://github.com/harshit3355/policy-synapse) | Tests one policy across CI, Kubernetes admission, Terraform plan and runtime Rego. **Caught 100% of 708 injected bugs; example tests caught 56.9%.** |
| [**hephaestus-ledger**](https://github.com/harshit3355/hephaestus-ledger) | Checks that every live AI deployment part (image, SBOM, Terraform state, model config, policy, identity) came from the approved release. **Flags all 19 constructed provenance breaks; image signatures alone flag 1/19.** |
| [**aegis-nexus**](https://github.com/harshit3355/aegis-nexus) | Narrows credentials at every hop when AI agents delegate to each other across clouds. **Leakage after compromise: 242,782 → 7 weight-hours.** |
| [**janus-gate**](https://github.com/harshit3355/janus-gate) | Finds which GitHub Actions identities a cloud OIDC trust policy really accepts (AWS, Entra ID, GCP) and fails CI on the extras. |
| [**chronos-keys**](https://github.com/harshit3355/chronos-keys) | Plans secret rotation in a safe order across caches, restarts and scheduled jobs. |
| [**argus-evidence**](https://github.com/harshit3355/argus-evidence) | Builds ISO 27001 / SOC 2 control evidence continuously from cloud config and logs, in a hash-chained bundle. |
| [**ariadne-thread**](https://github.com/harshit3355/ariadne-thread) | Traces sensitive fields through OpenTelemetry Collector pipelines to the backend that stores them. |
| [**penelope-loom**](https://github.com/harshit3355/penelope-loom) | Gates AI-agent tool calls by side effect, and undoes them when a plan fails. |
| [**cassandra-upgrade**](https://github.com/harshit3355/cassandra-upgrade) | Scores dependency updates by whether your code reaches the changed functions and your tests cover them. |

**Reliability and SRE**

| Project | What it does |
| --- | --- |
| [**chaos-witness**](https://github.com/harshit3355/chaos-witness) | Chaos testing aimed at explicit guarantees, not random faults. **Found 7/7 planted weaknesses; a manual checklist found 4/7.** |
| [**faultweaver**](https://github.com/harshit3355/faultweaver) | Lets an automated fix run only when independent telemetry backs the root cause. **Unsafe actions: 29 → 11 across 240 incidents.** |
| [**burn-sentry**](https://github.com/harshit3355/burn-sentry) | SLO burn-rate alerts that stay trustworthy on low-traffic services. |
| [**orpheus-rollback**](https://github.com/harshit3355/orpheus-rollback) | Decides if a release can really be rolled back across code, schema, config and feature flags. |
| [**canary-tribunal**](https://github.com/harshit3355/canary-tribunal) | Statistically valid promote / rollback calls for LLM features scored by noisy LLM judges. |

**Platform, IaC and cost**

| Project | What it does |
| --- | --- |
| [**terracog**](https://github.com/harshit3355/terracog) | Terraform drift triage: revert, codify, quarantine or escalate. **Regret 0.59, against 2.75 for always-revert.** |
| [**titan-fleet**](https://github.com/harshit3355/titan-fleet) | One controller for LLM API routing and GPU autoscaling under SLO budgets. **Beat the baseline in 23 of 25 scenarios.** |
| [**midas-lens**](https://github.com/harshit3355/midas-lens) | Explains AI cost spikes by the deploy, prompt or config change that caused them. |
| [**carbon-oracle**](https://github.com/harshit3355/carbon-oracle) | Carbon-aware scheduling of AI jobs across regions, with a bound on missed deadlines. |

Also: [gh-oidc-trust-fixtures](https://github.com/harshit3355/gh-oidc-trust-fixtures) (labelled Terraform fixtures for OIDC trust-policy scanners) ·
[llm-gateway-quota-overshoot](https://github.com/harshit3355/llm-gateway-quota-overshoot) (reproducible harness for a LiteLLM budget-overshoot bug)

</details>

---

## 🗺️ Architecture diagrams

The installable tools and the prototypes ship their architecture as a diagram. Click one to open it, then drag to pan and scroll to zoom.

<details>
<summary><b>rollouts-plugin-metric-sequential</b>: anytime-valid canary analysis inside Argo Rollouts</summary>

```mermaid
flowchart LR
  P[Prometheus] -->|bad and total events,<br/>canary and baseline,<br/>since last measurement| R[Plugin Run]
  S[Previous measurement metadata:<br/>test state + window end] --> R
  R --> T[Sequential test<br/>mixture likelihood ratio<br/>H0: canary rate <= 1.1 x baseline]
  T -->|e-value >= 1/alpha| F[Failed: Rollout aborts]
  T -->|otherwise| OK[Successful: Rollout continues]
  T --> S2[New measurement metadata:<br/>state, e-value, window counts]
```

</details>

<details>
<summary><b>vpa-recommender-oom-budget</b>: VPA memory sized for an OOM-kill budget</summary>

```mermaid
flowchart LR
  P["Prometheus<br/>cAdvisor working set"] -->|"hourly peaks, 14 days"| R["oom-budget recommender"]
  K["Pods<br/>lastState OOMKilled"] -->|"OOM kills"| C[("ConfigMap<br/>OOM history")]
  C --> R
  R --> Q["One fleet-wide margin q<br/>from pooled surprises:<br/>P(next-hour peak over limit) = budget / 24"]
  Q --> V["VPA status.recommendation<br/>memory = 14-day peak x (1 + q)"]
  V --> U["VPA updater and admission controller<br/>resize the pods"]
```

</details>

<details>
<summary><b>aws-ecs-platform-blueprint</b>: Terraform + ECS Fargate platform on AWS</summary>

```mermaid
flowchart TB
    user([Client])

    subgraph aws["AWS Region - ap-south-1"]
        subgraph vpc["VPC 10.20.0.0/16"]
            subgraph public["Public subnets - 2 AZs"]
                alb["Application Load Balancer<br/>access logs to S3"]
                nat["NAT Gateway"]
            end
            subgraph private["Private subnets - 2 AZs"]
                task1["ECS Fargate task<br/>ARM64 - non-root"]
                task2["ECS Fargate task"]
            end
            subgraph dbsub["Database subnets - 2 AZs, no internet route"]
                rds[("RDS PostgreSQL 18.6<br/>encrypted - PITR")]
            end
        end

        ecr[["ECR<br/>immutable tags"]]
        secrets[["Secrets Manager<br/>RDS-managed password"]]
        cw[["CloudWatch<br/>logs - metrics - alarms - dashboard"]]
        sns[["SNS to email / Slack"]]
    end

    user -->|"80 / 443"| alb
    alb -->|"8000"| task1
    alb -->|"8000"| task2
    task1 -->|"5432 TLS"| rds
    task2 -->|"5432 TLS"| rds
    task1 -.->|egress| nat
    ecr -.->|image pull| task1
    secrets -.->|"DB_USER / DB_PASSWORD"| task1
    task1 -.->|"JSON logs + metrics"| cw
    alb -.-> cw
    rds -.-> cw
    cw --> sns
```

</details>

<details>
<summary><b>policy-synapse</b>: one policy intent, tested across four enforcement points</summary>

```mermaid
flowchart LR
  I[intents.json<br/>governance intent IR] --> C[compiler]
  C --> CI[CI Rego<br/>K8s manifest]
  C --> AD[Gatekeeper<br/>AdmissionReview]
  C --> TF[Terraform plan Rego<br/>plan JSON]
  C --> RT[runtime Rego<br/>deploy request]
  H[hand-written policies] -.-> D
  I --> S[PSF boundary suite]
  CI & AD & TF & RT --> D[differential engine<br/>OPA]
  S --> D
  D --> R[fingerprints, GCS,<br/>minimal counterexamples]
```

</details>

<details>
<summary><b>hephaestus-ledger</b>: release provenance for AI deployments</summary>

```mermaid
flowchart LR
  AR[Release root<br/>approver-signed:<br/>env, sequence, run, commit] --> RUN[CI run<br/>OIDC identity + commit]
  RUN -->|SLSA provenance| I[Image digest]
  RUN -->|CycloneDX claim| S[SBOM]
  RUN -->|plan claim| TF[Terraform plan]
  RUN -->|model claim| M[Model manifest + config hash]
  RUN -->|policy claim| PB[Policy bundle + version]
  TF -. pins digest .-> I
  TF -. declares .-> WI[Workload identity + roles]
  TF -. declares endpoint .-> M
  TF -. must equal .-> ST[Applied state]
  L[Live assembly<br/>from runtime observer] --> V{Reachable from<br/>the active root?}
  AR --> V
  V -->|every component| OK[exit 0, RGS 0]
  V -->|gaps| GAP[per-component reasons, RGS, exit 1]
```

</details>

<details>
<summary><b>aegis-nexus</b>: attenuating delegation chains for AI agents</summary>

```mermaid
flowchart LR
  U[user consent] --> G[delegation gateway<br/>policy decision]
  I1[aws.sim issuer] --> WP[WIT planner]
  I2[azure.sim issuer] --> WR[WIT researcher]
  I3[gcp.sim issuer] --> WC[WIT coder / linter]
  WP --> G
  G -->|hop 0: user entitlement, 1 h| P[planner]
  P -->|hop 1: task caps, 10 min| R[researcher]
  P -->|hop 1: task caps, 15 min| C[coder]
  C -->|hop 2: narrower, 5 min| L[linter]
  WR -.bound.-> R
  WC -.bound.-> C
  R & C & L -->|chain + PoP| T{tool verifier<br/>offline}
  T -->|allow + audit path| X[search / docs / repo / mail / model / storage]
  T -->|deny| D[reason]
```

</details>

<details>
<summary><b>janus-gate</b>: who a CI-to-cloud OIDC trust policy really lets in</summary>

```mermaid
flowchart LR
  TP[Trust configuration<br/>AWS trust policy / Entra FIC / GCP provider + bindings] --> E[Evaluator<br/>per-cloud condition semantics]
  TP --> W
  I[Declared intent<br/>repos, refs, environments, PRs] --> W[Witness claim space<br/>intent + policy constants +<br/>look-alikes + wildcard members]
  CS[GitHub Actions claim model<br/>sub format, precedence, immutable IDs] --> W
  W --> E
  E --> S[Accepted tokens]
  I --> D{Diff}
  S --> D
  D --> X[Excess identity classes<br/>+ witness subject + TES]
  D --> G[Gated findings<br/>depend on GitHub environment rules]
  D --> U[Locked-out intent]
  X --> C[CI gate: exit 1]
```

</details>

<details>
<summary><b>chronos-keys</b>: dependency-aware secret rotation</summary>

```mermaid
flowchart LR
  INV[Declared consumer inventory<br/>refresh kind, TTL, delay bound,<br/>restart time, job schedule] --> G[Rotation Dependency Graph]
  ST[Store bounds<br/>add propagation] --> G
  G --> P[Staged planner<br/>add, promote, restart, wait, revoke]
  P --> PLAN[Ordered plan + safe-by times]
  PLAN --> GATE[Human approval / runbook]
  P --> SIM[Rotation simulator<br/>versions, caches, restarts, jobs]
  LOG[Access log<br/>usage guard, optional] -.-> P
  FLEET[Synthetic fleets<br/>incl. shadow + stale consumers] --> SIM
  SIM --> M[RBE + time-to-revoke<br/>failure taxonomy]
```

</details>

<details>
<summary><b>argus-evidence</b>: continuous ISO 27001 / SOC 2 evidence</summary>

```mermaid
flowchart LR
  CFG[Config history<br/>changes, snapshots,<br/>recorder heartbeats] --> TL[Control Operation Timeline<br/>hourly: verified / violated / unknown]
  LOG[Activity log<br/>API calls, sign-ins,<br/>hourly delivery digests] --> TL
  TIX[Ticket export] --> TL
  CTL[Control specs<br/>Python properties] --> TL
  TL --> ESS[Evidence Sufficiency Score]
  TL --> GAP[Gap report]
  TL --> BUN[Hash-chained bundle<br/>events + intervals]
  BUN --> VER[verify: chain + recompute<br/>+ optional anchored head]
  VER --> AUD[Auditor review]
```

</details>

<details>
<summary><b>ariadne-thread</b>: sensitive-data lineage through telemetry pipelines</summary>

```mermaid
flowchart LR
  SRC[Source declarations<br/>fields + labels per service] --> G[Collector graph<br/>receivers, pipelines,<br/>processors, connectors, exporters]
  CFG[Collector config<br/>JSON-encoded] --> G
  G --> TEP[TEP analyser<br/>label propagation on<br/>symbolic field templates]
  TEP --> P[Exposure paths<br/>source, label, form,<br/>backend, region, retention, field]
  CAN[Canary values<br/>3 formats per label] --> EMU[Pipeline emulator<br/>concrete values]
  G --> EMU
  EMU --> ST[Backend storage]
  ST --> GT[Ground truth<br/>canary search: raw and SHA-1]
  GT --> CMP{compare}
  P --> CMP
```

</details>

<details>
<summary><b>penelope-loom</b>: compensation-gated tool execution for AI agents</summary>

```mermaid
flowchart LR
  AG[Scripted agent plan<br/>+ one injected fault] --> GATE{Effect gate}
  REG[Tool registry<br/>effect class + compensation contract] --> GATE
  GATE -->|read / reversible| EXE[Execute with<br/>idempotency key]
  GATE -->|compensable + contract| EXE
  GATE -->|compensable, no contract| BLK[Block]
  GATE -->|irreversible| ESC[Escrow in ledger]
  EXE --> LED[(Effect ledger)]
  ESC --> LED
  LED --> OK{Plan commits?}
  OK -->|yes| APP[Human approves each<br/>held effect, then release]
  OK -->|no / crash| UNW[Discard escrow,<br/>unwind in reverse,<br/>guarded compensations]
  UNW --> HUM[Escalate what<br/>could not be undone]
```

</details>

<details>
<summary><b>cassandra-upgrade</b>: break risk for dependency updates</summary>

```mermaid
flowchart LR
  OLD[library vN<br/>parsed, never imported] --> DIFF[API diff<br/>removed, signature, default,<br/>body, transitive, changelog flag]
  NEW[library vN+1<br/>parsed, never imported] --> DIFF
  APP[client source] --> CG[call graph from the entry point<br/>+ argument shape of each call]
  TEST[client tests on vN<br/>line tracer] --> COV[covered call sites]
  DIFF --> R[reachable changed call sites<br/>+ call-site binding check]
  CG --> R
  R --> S[Break Risk Score<br/>noisy-OR over evidence]
  COV --> S
  CI[client tests on vN+1] --> D{red build, or<br/>score >= 0.5?}
  S --> D
  D -->|yes| B[block, with the call sites that explain why]
  D -->|no| M[merge]
  GT[ground truth: run the client workload<br/>on vN and on vN+1] -. evaluation only .-> E[benchmark]
```

</details>

<details>
<summary><b>chaos-witness</b>: chaos campaigns aimed at explicit obligations</summary>

```mermaid
flowchart LR
  C[contract.json<br/>10 obligations] --> G[campaign generator<br/>failure class -> proxy faults]
  G --> P1[LLM proxy] & P2[tool proxy] & P3[identity proxy] & P4[store proxy]
  W[client workload<br/>3 runs, 2 tenants] --> O[orchestrator under test]
  O --> P1 & P2 & P3 & P4
  P1 & P2 & P3 & P4 --> M[mock LLM / tool / IdP / store]
  P1 & P2 & P3 & P4 -. request log .-> V[obligation checks]
  M -. ledger, store, issued tokens .-> V
  W -. status, latency .-> V
  V --> A[verdicts, counterexamples, ACC]
```

</details>

<details>
<summary><b>faultweaver</b>: evidence-bounded remediation</summary>

```mermaid
flowchart LR
  S[Simulator: 17 services + 1 third-party API<br/>fault injection, blind spots,<br/>shared and faulty exporters] --> O[Observed telemetry<br/>metrics, logs, traces, change events]
  O --> G[Hypothesis generator<br/>graph-constrained, deterministic]
  G --> W[Diagnostic Witness Graph<br/>cause + propagation path + witnesses]
  W --> C{DWC >= tau?}
  C -->|no| P[Falsifying probe<br/>read-only, budget 3]
  P --> O
  C -->|yes| A[Remediation proposal]
  C -->|no probe left| E[Escalate to human]
```

</details>

<details>
<summary><b>burn-sentry</b>: uncertainty-aware SLO burn-rate alerting</summary>

```mermaid
flowchart LR
  REQ[Request outcomes<br/>per minute] --> W[Workbook long windows 1 h / 6 h<br/>+ traffic-aware short window]
  W --> POST[Beta-Binomial posterior<br/>per window]
  POST --> D{P burn > k x budget<br/>>= c ?}
  D -->|yes, short window agrees| PAGE[Page]
  D -->|no, but P >= 0.2<br/>and posterior wide| PROBE[Synthetic probe session<br/>6 req/min for 10 min]
  PROBE --> REQ
  D -->|no| OK[No action]
```

</details>

<details>
<summary><b>orpheus-rollback</b>: release reversibility analysis</summary>

```mermaid
flowchart LR
  REL[Release manifest<br/>changes + declared inverses<br/>+ declared code reads/writes] --> C[Change classifier<br/>reversibility type]
  C --> G[Release Reversibility Graph<br/>nodes: changes, old/new code<br/>edges: couplings]
  G --> V{Verdict}
  V -->|safe / safe with steps| PLAN[Ordered rollback plan]
  V -->|unsafe| REF[Refuse: roll forward<br/>or escalate]
  PLAN --> SIM[SQLite simulator<br/>traffic after every step]
  ORA[Oracle: execute every<br/>plan from the catalogue] --> GT[Ground truth]
  SIM --> EV[Errors / data-loss evidence]
  GT --> EV
```

</details>

<details>
<summary><b>canary-tribunal</b>: anytime-valid canary decisions for LLM features</summary>

```mermaid
flowchart LR
  T[Paired traffic:<br/>each sampled request<br/>replayed on both versions] --> B[Baseline outputs]
  T --> C[Canary outputs]
  B --> J[LLM judge scores<br/>simulated: noise, position bias,<br/>verbosity bias]
  C --> J
  H[Human-labelled<br/>calibration set] --> N[Judge-bias interval<br/>E judge diff - human diff]
  J --> CS[Anytime-valid confidence<br/>sequence on the paired difference]
  N --> Q[Quality interval:<br/>CS shifted and widened]
  CS --> Q
  GR[Latency / cost / refusal<br/>confidence sequences] --> D{Deterministic rule}
  Q --> D
  D --> P[Promote / rollback / continue]
```

</details>

<details>
<summary><b>terracog</b>: intent-aware Terraform drift triage</summary>

```mermaid
flowchart LR
  TF[terraform show -json<br/>resource_drift] --> G[Intent Delta Graph]
  EV[CloudTrail records<br/>principal, session, ticket] --> G
  IT[ITSM export<br/>incident / change status] --> G
  W[world.json<br/>service graph, SLO burn,<br/>policies, directory] --> G
  G --> I[intent + confidence]
  G --> R[REVERT end state:<br/>policy on IaC value,<br/>capacity or traffic lost]
  G --> C[CODIFY end state:<br/>policy on live value,<br/>capacity cut kept]
  I --> S[expected harm<br/>per action]
  R --> S
  C --> S
  S --> O[REVERT / CODIFY /<br/>QUARANTINE / HUMAN_REVIEW<br/>+ Markdown evidence]
```

</details>

<details>
<summary><b>titan-fleet</b>: LLM API routing + GPU autoscaling under SLO budgets</summary>

```mermaid
flowchart LR
  R[requests<br/>interactive / batch / background] --> P[slow planner<br/>Holt forecast, one cold start ahead]
  R --> Q[fast router<br/>marginal $ + budget-priced P miss]
  B[error-budget tracker<br/>per class] --> Q
  P -->|replicas| S[self-hosted pool<br/>queue, cold start, $/GPU-h]
  H[health: 5xx / 429 cooldowns,<br/>metered quota, queue depth] --> Q
  Q --> A[apiA-east / apiA-west<br/>Azure-OpenAI-like]
  Q --> BB[apiB-east<br/>Bedrock-like]
  Q --> S
  Q --> M[Prometheus-style counters]
```

</details>

<details>
<summary><b>midas-lens</b>: change-attributed cost anomalies for AI workloads</summary>

```mermaid
flowchart LR
  USE[Usage logs<br/>requests, tokens<br/>per route x tenant x model] --> SER[Factor series<br/>volume, mix,<br/>tokens in/out, price]
  PRICE[Price table] --> SER
  SER --> CP[CUSUM change points<br/>per factor x scope]
  CP --> MAT[Materiality check<br/>LMDI cost contribution]
  EVT[Change log<br/>deploy, prompt, config,<br/>routing, tenant, price] --> ATT[Alignment<br/>scope + type + time]
  MAT --> ATT
  ATT --> REP[Ranked causes<br/>USD/h each, or UNLOGGED]
```

</details>

<details>
<summary><b>carbon-oracle</b>: risk-bounded carbon-aware job scheduling</summary>

```mermaid
flowchart LR
  J[synthetic AI jobs<br/>class, runtime, deadline,<br/>residency zone] --> F[feasible windows<br/>allowed regions x start slots]
  C[GB regional carbon<br/>forecast] --> O[RGW optimizer<br/>min carbon + cost]
  H[history of queue-wait and<br/>runtime errors] --> B[chance constraint<br/>P miss <= eps]
  F --> O
  B --> O
  O --> P[placement: region, submit time]
  P --> S[simulator: realised carbon,<br/>queue wait, runtime]
  S --> R[Green Regret vs<br/>hindsight oracle]
```

</details>

---

## 🤝 Upstream open-source contributions

<a href="https://github.com/search?q=author%3Aharshit3355+is%3Apr+is%3Amerged+-user%3Aharshit3355&type=pullrequests"><img src="assets/merged.svg" alt="Merged upstream into: Argo CD, tflint, Prefect, Docker official images, docker-mailserver, reviewdog, helm-dashboard, kubecolor, cdk-from-cfn, ScyllaDB python-driver, redis_exporter, vfox, kor, docker-minecraft-server, Kavita, Consolonia, sops, Dozzle, k8sgpt, Glances, Woodpecker CI" width="100%" /></a>

**100+ pull requests merged** into other people's projects.
[See every merged PR →](https://github.com/search?q=author%3Aharshit3355+is%3Apr+is%3Amerged+-user%3Aharshit3355&type=pullrequests)

<details>
<summary><b>What each one changed</b></summary>
<br/>

| Project | Contribution |
| --- | --- |
| [terraform-linters/tflint](https://github.com/terraform-linters/tflint/pull/2702) | Terraform linting: `tflint --recursive` no longer inspects nothing and exits 0 when the `--chdir` base directory starts with a dot, for example `--chdir=..`, plus [load `terraform.tfvars.json` automatically, as Terraform does](https://github.com/terraform-linters/tflint/pull/2768) |
| [gruntwork-io/terratest](https://github.com/gruntwork-io/terratest/pull/2011) | Terraform testing: the folder-copy and Terraform-file search helpers no longer skip every file when the folder sits under a hidden directory such as `~/.cache/project` |
| [pyinfra-dev/pyinfra](https://github.com/pyinfra-dev/pyinfra/pull/2299) | Server automation in Python: `files.block` quotes its input, so a line in the text it writes can no longer end the shell command and run as one |
| [getsops/sops](https://github.com/getsops/sops/pull/2499) | Secrets in Git: `sops encrypt` and `sops edit` no longer drop `--encryption-context` when the AWS KMS key comes from `.sops.yaml`, plus [`updatekeys` no longer saves a file that nobody can decrypt when the rule has no keys](https://github.com/getsops/sops/pull/2494), [`updatekeys` and `groups` follow the decryption order](https://github.com/getsops/sops/pull/2498), [`publish --recursive` keeps the name of a single file](https://github.com/getsops/sops/pull/2495) and [`exec-env` warns when it ignores the other documents of a file](https://github.com/getsops/sops/pull/2500) |
| [argoproj/argo-cd](https://github.com/argoproj/argo-cd/pull/31306) | GitOps CLI: `argocd login` rejects a server address that has a URL scheme and says to remove it, instead of failing later with "too many colons in address", plus [accept a comma-separated list of field managers for the client-side to server-side apply migration](https://github.com/argoproj/argo-cd/pull/29993) |
| [databus23/helm-diff](https://github.com/databus23/helm-diff/pull/1122) | Helm upgrades: `helm diff upgrade` warns when a change touches an immutable field such as a Deployment's `spec.selector`, instead of `helm upgrade` failing later with "field is immutable" |
| [kubeshark/kubeshark](https://github.com/kubeshark/kubeshark/pull/1983) | Kubernetes traffic observability: syncing scripts updates an existing script in place instead of sometimes adding a duplicate, which depended on Go's random map order |
| [k8sgpt-ai/k8sgpt](https://github.com/k8sgpt-ai/k8sgpt/pull/2107) | Kubernetes diagnosis with AI: the Log analyzer also reads the logs of sidecar containers, plus [`auth update` keeps the saved temperature](https://github.com/k8sgpt-ai/k8sgpt/pull/2106) and [no false report of missing scrape configurations when Prometheus uses `scrape_config_files`](https://github.com/k8sgpt-ai/k8sgpt/pull/2108) |
| [stakater/Reloader](https://github.com/stakater/Reloader/pull/1288) | Kubernetes config reloads: a Webex alert sink (`ALERT_SINK=webex`), so reload alerts reach Webex without a translating proxy |
| [stern/stern](https://github.com/stern/stern/pull/423) | Kubernetes log tailing: expand `~` in the `--template-file` path |
| [logdyhq/logdy-core](https://github.com/logdyhq/logdy-core/pull/177) | Web log viewer: a host named in `--cors-origin` can open Logdy by name instead of getting `host not allowed`, while every other name is still refused to stop DNS rebinding, plus [follow the systemd journal instead of showing nothing](https://github.com/logdyhq/logdy-core/pull/178), [load the last line of a file that does not end with a newline](https://github.com/logdyhq/logdy-core/pull/179) and [do not read a rotated file again when its new name matches too](https://github.com/logdyhq/logdy-core/pull/180) |
| [amir20/dozzle](https://github.com/amir20/dozzle/pull/6018) | Docker log viewer: an alert to a webhook that has moved is reported as failed, instead of being lost and shown as sent, plus [keep the rules of a deleted destination off new ones](https://github.com/amir20/dozzle/pull/6017), [show the new limits after `docker update`](https://github.com/amir20/dozzle/pull/6019), [only list the hosts a filtered user can see over MCP](https://github.com/amir20/dozzle/pull/6022), [keep the stats of a container that is paused when Dozzle starts](https://github.com/amir20/dozzle/pull/6029), [report a failed log stream instead of a stopped container](https://github.com/amir20/dozzle/pull/6030) and [let a custom header set the content type of a webhook](https://github.com/amir20/dozzle/pull/6032) |
| [nicolargo/glances](https://github.com/nicolargo/glances/pull/4094) | System monitoring: the cloud plugin shows EC2 instances that require IMDSv2, plus [report every engine core of a multi-core Rockchip SoC](https://github.com/nicolargo/glances/pull/4096) |
| [woodpecker-ci/woodpecker](https://github.com/woodpecker-ci/woodpecker/pull/7838) | CI engine: `woodpecker-cli exec` uses `--repo` and the two previous-deployment flags instead of ignoring them |
| [getsotto/sotto](https://github.com/getsotto/sotto/pull/862) | Secret manager CLI: test that `sotto run` injects secret values literally and warns about an overridden variable without leaking its value |
| [version-fox/vfox](https://github.com/version-fox/vfox/pull/1281) | Version manager: a `vfox latest` command that shows the version `install` would pick, without installing it, plus [`vfox current --long` names the file that selects each version](https://github.com/version-fox/vfox/pull/1278), [the release job fails when a package upload to Gemfury fails](https://github.com/version-fox/vfox/pull/1277) and [a formatting check for the Go, Lua and Bash scripts](https://github.com/version-fox/vfox/pull/819) |
| [cdklabs/cdk-from-cfn](https://github.com/cdklabs/cdk-from-cfn/pull/1379) | Emit `Fn::FindInMap` for mapping lookups whose keys are only known at deploy time |
| [itzg/docker-minecraft-server](https://github.com/itzg/docker-minecraft-server/pull/4416) | Docs: say `LEVEL` maps to `level-name`, plus [fix the first note on the Raspberry Pi page](https://github.com/itzg/docker-minecraft-server/pull/4415) |
| [docker-library/official-images](https://github.com/docker-library/official-images/pull/22825) | `java-ca-certificates` test: ignore the HTTP status of the google.com request |
| [docker-mailserver/docker-mailserver](https://github.com/docker-mailserver/docker-mailserver/pull/4868) | Apply `setup email restrict add send` on all ports, plus [re-apply `custom-commands.conf` when rspamd overrides change](https://github.com/docker-mailserver/docker-mailserver/pull/4869) |
| [oliver006/redis_exporter](https://github.com/oliver006/redis_exporter/pull/1252) | Redis metrics: one failing Lua script no longer stops the others, plus [one search index that fails `FT.INFO` no longer hides the ones after it](https://github.com/oliver006/redis_exporter/pull/1253) and [keep the Redis address out of the scrape error when it can't be parsed](https://github.com/oliver006/redis_exporter/pull/1223) |
| [MustacheCase/zanadir](https://github.com/MustacheCase/zanadir/pull/709) | Grade FOSSA as enforcing only when it runs `fossa test` |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect/pull/24035) | Reject `--param` and `--job-variable` values without `=` in `prefect deployment run` |
| [reviewdog/reviewdog](https://github.com/reviewdog/reviewdog/pull/3003) | Keep parsing after an errorformat line longer than 64 KiB |
| [komodorio/helm-dashboard](https://github.com/komodorio/helm-dashboard/pull/797) | Helm web UI: an install whose hook never finishes ends after 5 minutes and no longer blocks the list of releases until a restart, plus [show the logs of a failed Helm test](https://github.com/komodorio/helm-dashboard/pull/798), [save the index of a new repository in the configured cache](https://github.com/komodorio/helm-dashboard/pull/795) and [report health for Pods that are Running, Succeeded or Failed](https://github.com/komodorio/helm-dashboard/pull/775) |
| [kubecolor/kubecolor](https://github.com/kubecolor/kubecolor/pull/406) | Stop coloring table rows of only numbers as headers |
| [yonahd/kor](https://github.com/yonahd/kor/pull/706) | Unused Kubernetes resources: a Job that was suspended and then resumed is no longer reported as unused, or deleted with `--delete`, while it runs, plus [tell Roles and ClusterRoles with the same name apart](https://github.com/yonahd/kor/pull/738), [no longer report CRDs whose instances can't be listed](https://github.com/yonahd/kor/pull/709), [no longer report VolumeAttachments that are in use](https://github.com/yonahd/kor/pull/726), [look at the RoleBindings of other namespaces for a ServiceAccount](https://github.com/yonahd/kor/pull/710), [look at all EndpointSlices of a Service before calling it unused](https://github.com/yonahd/kor/pull/707), [follow aggregation through several ClusterRoles](https://github.com/yonahd/kor/pull/711) and [look up RoleBinding ServiceAccount subjects in their own namespace](https://github.com/yonahd/kor/pull/652) |
| [provlift/provlift](https://github.com/provlift/provlift/pull/119) | CI: golangci-lint with a pinned version, plus [unit tests on Windows and macOS](https://github.com/provlift/provlift/pull/120) and a [Conventional Commits check for PR titles](https://github.com/provlift/provlift/pull/121) |
| [emreocell/Praxi-Bot](https://github.com/emreocell/Praxi-Bot/pull/540) | Winget manifest templates for the Windows installer, plus a [CI check for unlinked guide pages](https://github.com/emreocell/Praxi-Bot/pull/434), [safe display of control characters in names](https://github.com/emreocell/Praxi-Bot/pull/604) and [UI tests](https://github.com/emreocell/Praxi-Bot/pull/523) |
| [daniel-b92/bruno-vs-code-extension](https://github.com/daniel-b92/bruno-vs-code-extension/pull/413) | Recursive, configurable sequence normalization in the collection explorer |
| [PreethamNoelP/checkride](https://github.com/PreethamNoelP/checkride/pull/22) | Document every detected sink, checked against the source |
| [RakTikoo/ci-command-truth](https://github.com/RakTikoo/ci-command-truth/pull/6) | Test fixtures for Python tooling commands in CI |
| [dlealvilla/local-ai-stack](https://github.com/dlealvilla/local-ai-stack/pull/43) | Document the runtime override environment variables |
| [kamranzafar/flipjack](https://github.com/kamranzafar/flipjack/pull/27) | Runnable Spring Boot example app, built and tested in CI |
| [gdt050579/AppCUI-rs](https://github.com/gdt050579/AppCUI-rs/pull/296) | Window guide with real terminal screenshots and an example app |
| [GoDiao/dreamcoder](https://github.com/GoDiao/dreamcoder/pull/260) | Provider-preset tutorial in English and Chinese |
| [kathennn/stream-clip-maker](https://github.com/kathennn/stream-clip-maker/pull/6) | Side-effect-free preview mode and numbered moment selection |
| [scylladb/python-driver](https://github.com/scylladb/python-driver/pull/1273) | Set the Python 3 language level for the Cython build |
| [Consolonia/Consolonia](https://github.com/Consolonia/Consolonia/pull/735) | CI: NativeAOT smoke test |
| [Kareadita/Kavita](https://github.com/Kareadita/Kavita/pull/4972) | Fix seams between images in the webtoon reader |
| [traceopt-ai/traceml](https://github.com/traceopt-ai/traceml/pull/650) | Hide the empty step-memory card on CPU-only runs |
| [Soneso/stellar-agent-wallet](https://github.com/Soneso/stellar-agent-wallet/pull/308) | Silence intentional ShellCheck warnings on macro metavariables |
| [Stellar-Developer-Observatory](https://github.com/The-Big-Danny/Stellar-Developer-Observatory/pull/43) | CI: dependency and license audit |
| [flisk-sh/citable](https://github.com/flisk-sh/citable/pull/46) | Return 404 for static-file paths |
| [repo-engineering-skills](https://github.com/basitalisandhu/repo-engineering-skills/pull/10) | Verify environment defaults in docs ([+1 follow-up](https://github.com/basitalisandhu/repo-engineering-skills/pull/13)) |
| [hettiger/clg](https://github.com/hettiger/clg/pull/24) | Configurable release timezone |
| [adjective-rob/snap](https://github.com/adjective-rob/snap/pull/5) | Windows setup script |

</details>

---

## 🏗️ Infrastructure reference builds

| Project | What it is |
| --- | --- |
| [**aws-ecs-platform-blueprint**](https://github.com/harshit3355/aws-ecs-platform-blueprint) | Terraform + ECS Fargate on AWS: 3-tier VPC, RDS PostgreSQL, gated GitHub Actions delivery, Prometheus/Grafana and CloudWatch |
| [**aws-ecs-terraform**](https://github.com/harshit3355/aws-ecs-terraform) | `Internet → ALB → ECS Fargate → RDS`, plus local Postgres with migrations, seed data and self-verifying backup/restore |
| [**ansible-linux-lab**](https://github.com/harshit3355/ansible-linux-lab) | Ansible done properly: inventory as code, idempotent roles, validated handlers, staged rollouts, health checks |
| [**wisecow-kubernetes-tls**](https://github.com/harshit3355/wisecow-kubernetes-tls) | A legacy Bash service containerised and run on Kubernetes behind NGINX Ingress with cert-manager TLS |
| [**flask-counter-ecr-pipeline**](https://github.com/harshit3355/flask-counter-ecr-pipeline) | Source to resource-capped container: Docker, SonarQube, GitHub Actions to Amazon ECR |
| [**strapi-ephemeral-ec2-environments**](https://github.com/harshit3355/strapi-ephemeral-ec2-environments) | Disposable environments on EC2: Terraform plus on-demand deploy and destroy workflows |
| [**azure-vm-health-check**](https://github.com/harshit3355/azure-vm-health-check) | Bash sweep of VMs across Azure subscriptions, CPU/memory/disk as CSV with threshold alerts |
| [**selfhosting-reference-library**](https://github.com/harshit3355/selfhosting-reference-library) | Compose stacks, Ansible playbooks and reverse-proxy configs for ~90 self-hosted services |

---

## ✍️ Writing

I write up each project on [Medium](https://medium.com/@harshitnagila555): the problem, what I built, the numbers and the limits.

- [151 of 623: Do Your Azure Private Endpoints Actually Resolve Privately?](https://medium.com/@harshitnagila555/151-of-623-do-your-azure-private-endpoints-actually-resolve-privately-7865b9bd0b51)
- [Green Build, Broken App: Scoring Dependency Updates by What Your Code Actually Calls](https://medium.com/@harshitnagila555/green-build-broken-app-scoring-dependency-updates-by-what-your-code-actually-calls-8dabe187efb1)
- [Green on Day 1, Green on Day 90: Did the Control Actually Operate?](https://medium.com/@harshitnagila555/green-on-day-1-green-on-day-90-did-the-control-actually-operate-2f2b8b642881)
- [Which Change Made the AI Bill Jump?](https://medium.com/@harshitnagila555/which-change-made-the-ai-bill-jump-f4b11b59d454)
- [Canarying an LLM Feature When the Judge Is Biased](https://medium.com/@harshitnagila555/canarying-an-llm-feature-when-the-judge-is-biased-11caad5606d8)
- [5.5% Recall, 1 Real Change Hidden: Filtering Azure What-If Noise](https://medium.com/@harshitnagila555/5-5-recall-1-real-change-hidden-filtering-azure-what-if-noise-d10904c1a71d)
- [Ask for 0.01 OOM Kills a Day, Get 0.0101: A VPA Recommender](https://medium.com/@harshitnagila555/ask-for-0-01-oom-kills-a-day-get-0-0101-a-vpa-recommender-b00cf9451067)
- [31% Fewer HPA Scale Events, and a Fixed Setting Did About as Well](https://medium.com/@harshitnagila555/31-fewer-hpa-scale-events-and-a-fixed-setting-did-about-as-well-7de96bcb80cf)
- [Your AI Agent Can Send the Refund. Can It Unsend It?](https://medium.com/@harshitnagila555/your-ai-agent-can-send-the-refund-can-it-unsend-it-c6c72514aa99)
- [8% Fewer Replica-Hours: Scaling Queue Workers to a Wait Target](https://medium.com/@harshitnagila555/8-fewer-replica-hours-scaling-queue-workers-to-a-wait-target-d460f2bc885e)
- [57.9% vs 0%: Health Checks for the CRDs Argo CD Doesn't Know](https://medium.com/@harshitnagila555/57-9-vs-0-health-checks-for-the-crds-argo-cd-doesnt-know-2e2ccd165ca2)
- [30 Requests, a Cap of 10: Do LiteLLM Budgets Hold Under Load?](https://medium.com/@harshitnagila555/30-requests-a-cap-of-10-do-litellm-budgets-hold-under-load-65bc7484adc8)
- [108 of 112: Do Kubernetes Admission Controllers Agree With Cosign?](https://medium.com/@harshitnagila555/108-of-112-do-kubernetes-admission-controllers-agree-with-cosign-e23da87a488b)
- [163 Broken vs 1: Moving KQL Off Legacy Container Apps Tables](https://medium.com/@harshitnagila555/163-broken-vs-1-moving-kql-off-legacy-container-apps-tables-08ba9b70ccc6)
- [The Key Nobody Wants to Rotate](https://medium.com/@harshitnagila555/the-key-nobody-wants-to-rotate-090ed2b7163f)
- [Who Can Actually Assume Your CI Role?](https://medium.com/@harshitnagila555/who-can-actually-assume-your-ci-role-8921adea4ffd)
- [The Last Clean Window: Why Carbon-Aware Schedulers Miss Deadlines](https://medium.com/@harshitnagila555/the-last-clean-window-why-carbon-aware-schedulers-miss-deadlines-eba9a8b7bcbc)
- [Your Canary Analysis Checks Every Minute. Its Statistics Assume You Check Once.](https://medium.com/@harshitnagila555/your-canary-analysis-checks-every-minute-its-statistics-assume-you-check-once-c747072e73b3)
- [Your Chaos Test Passed. Which Guarantee Did It Actually Check?](https://medium.com/@harshitnagila555/your-chaos-test-passed-which-guarantee-did-it-actually-check-b34b55fc8353)
- [The Linter Should Not Hold the Keys to the Kingdom](https://medium.com/@harshitnagila555/the-linter-should-not-hold-the-keys-to-the-kingdom-6a7d0e97580d)
- [Right Service, Wrong Fix](https://medium.com/@harshitnagila555/right-service-wrong-fix-adc57294a60e)
- [When Terraform and the Cloud Disagree, Which One Is Right?](https://medium.com/@harshitnagila555/when-terraform-and-the-cloud-disagree-which-one-is-right-3324a1553c4d)
- [Your LLM Gateway and Your GPU Autoscaler Don't Share a Budget](https://medium.com/@harshitnagila555/your-llm-gateway-and-your-gpu-autoscaler-dont-share-a-budget-31f0278bc1aa)
- [Your Image Is Signed. Is Your AI Deployment?](https://medium.com/@harshitnagila555/your-image-is-signed-is-your-ai-deployment-01c2dbaa572a)
- [One Rule, Four Policies: Testing Policy-as-Code Across Enforcement Surfaces](https://medium.com/@harshitnagila555/one-rule-four-policies-testing-policy-as-code-across-enforcement-surfaces-38fa87a24ced)
- [AI Agents Are Writing Your Infrastructure Code. Is Anyone Governing It?](https://medium.com/@harshitnagila555/ai-agents-are-writing-your-infrastructure-code-is-anyone-governing-it-2a2db17750f7)
- [Forty Minutes Was Enough](https://medium.com/@harshitnagila555/forty-minutes-was-enough-19709bc59072)
- [Deploy Without Fear](https://medium.com/@harshitnagila555/deploy-without-fear-5992ac7dbca6)

---

## 🧰 Tech

<p>
  <img src="https://skillicons.dev/icons?i=azure,aws,gcp,terraform,docker,kubernetes,ansible,githubactions,jenkins,grafana,prometheus,python,bash,linux,postgres,redis&theme=dark&perline=8" alt="Azure, AWS, GCP, Terraform, Docker, Kubernetes, Ansible, GitHub Actions, Jenkins, Grafana, Prometheus, Python, Bash, Linux, PostgreSQL, Redis" />
</p>

**Cloud**: Azure (Container Apps, App Service, Front Door, APIM, Key Vault, Logic Apps, Azure OpenAI, Cosmos DB) · AWS (ECS Fargate, EKS, ECR, Lambda, EventBridge, S3, RDS, CloudFront, Bedrock) · GCP

**Infrastructure as code and containers**: Terraform (modular, multi-environment) · Ansible · Docker · Kubernetes · Helm · NGINX Ingress · cert-manager

**CI/CD and GitOps**: GitHub Actions · Azure DevOps · GitLab CI · Jenkins · Argo CD · GitHub OIDC

**DevSecOps**: Trivy · SonarQube · Gitleaks · Bandit · Safety · Snyk · OPA / Rego · Checkov

**Observability**: Prometheus · Grafana · Log Analytics · CloudWatch · CloudTrail · Datadog · ELK

**Languages**: Python · Bash · SQL · JavaScript

---

## 🎖️ Certifications

<img src="assets/certs.svg" alt="Certifications: AWS CloudOps Engineer – Associate; HashiCorp Terraform Associate (004); AWS Cloud Practitioner; Microsoft Azure Fundamentals (AZ-900); Oracle OCI Foundations; Google Cybersecurity Professional; IBM DevOps for Enterprise Agility" width="100%" />

---

## 📊 GitHub activity

<div align="center">
  <img src="https://www.gitskins.com/api/premium-card?username=harshit3355&theme=midnight" alt="GitSkins profile card" width="80%" />
  <br/><br/>
  <img src="https://raw.githubusercontent.com/harshit3355/harshit3355/output/stats.svg" alt="GitHub stats" width="49%" />
  <img src="https://raw.githubusercontent.com/harshit3355/harshit3355/output/top-langs.svg" alt="Top languages" width="49%" />
  <br/><br/>
  <img src="https://raw.githubusercontent.com/harshit3355/harshit3355/output/3d-contrib.svg" alt="3D contribution calendar, regenerated daily" width="100%" />
  <br/><br/>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/harshit3355/harshit3355/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/harshit3355/harshit3355/output/github-snake.svg" />
    <img src="https://raw.githubusercontent.com/harshit3355/harshit3355/output/github-snake-dark.svg" alt="A snake eating my GitHub contribution graph, regenerated daily" width="100%" />
  </picture>
</div>

---

<div align="center">

<sub>MCA, Manipal University Jaipur (CGPA 8.84) · BCA, Chandigarh University · Employee of the Quarter, Q1 2025<br/>
Former GDSC Cloud Lead: taught cloud to 500+ students through hands-on workshops</sub>

<img src="assets/footer.svg" alt="" width="100%" />

<sub>Hero, cards and tiles are hand-built SVGs (`scripts/build_assets.py`) · Widgets: [GitSkins](https://www.gitskins.com) (Midnight) · [github-readme-stats](https://github.com/stats-organization/github-readme-stats-action) · [github-profile-3d-contrib](https://github.com/yoshi389111/github-profile-3d-contrib) · [Platane/snk](https://github.com/Platane/snk)</sub>

</div>
