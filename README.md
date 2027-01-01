# Daniil Tsypliakov

**Full Stack Engineer & Software Architect** · TypeScript, React, Node.js and Python

I build platforms that help engineering teams ship changes independently. I work across the stack, from React applications and backend services to retrieval systems and AI tools for developers.

Based in Serbia · Working remotely in CET/CEST · [Contact me on LinkedIn](https://www.linkedin.com/in/daniil-tsypliakov/)

## Engineering work

- **Shared architecture.** For a platform used by **20+ engineering teams**, I designed the frontend and backend architecture and part of the ML system.
- **Independent releases.** At M2, I designed a micro-frontend architecture for about **30 applications**. Ten teams can now release independently. Deployment time fell from **50 minutes to 5–10 minutes**.
- **Backend integration.** I built a Node.js backend for frontend (BFF) that connects **10 backend domains** through GraphQL and gRPC.
- **Developer tools.** I lead an internal AI platform used by **50+ engineers** for code review, test generation and documentation search. Engineers now get initial automated feedback on merge requests in minutes instead of hours.

## Selected public projects

**[Engineering Agent Pipeline](https://github.com/Dtsyp/engineering-agent-pipeline)** · Python, developer tooling  
How do you know a review still applies after the code changes? The CLI tracks the exact inputs seen by two independent reviewers and selects tests for affected components and their downstream consumers. [How checks and reviews work](https://github.com/Dtsyp/engineering-agent-pipeline/blob/main/docs/TESTS.md)

**[FTTC Professional Development Hub](https://github.com/Dtsyp/FTTC-PROF-DEV-HUB)** · React, TypeScript, FastAPI, PostgreSQL  
Teachers plan their year and record progress. Managers can compare plans with outcomes. The [TypeScript client types](https://github.com/Dtsyp/FTTC-PROF-DEV-HUB/blob/main/app/generate_types.py) come from the FastAPI schema. A [standalone preview](https://github.com/Dtsyp/FTTC-PROF-DEV-HUB/blob/main/frontend/prototype/build.mjs) lets reviewers try both roles with synthetic data.

**[Support Article Ranking](https://github.com/Dtsyp/support-article-ranking)** · Python, information retrieval  
On the calibration set, BM25 scored **0.31 MAP@10**. Combining it with latent semantic analysis and neural embeddings reached **0.44 MAP@10** in five-fold cross-validation. [Ranking methods](https://github.com/Dtsyp/support-article-ranking/blob/main/src/retrieval.py) · [Evaluation code](https://github.com/Dtsyp/support-article-ranking/blob/main/src/solution.py#L92-L116)

**[MOEX Strategy Agent](https://github.com/Dtsyp/moex-strategy-agent)** · React, FastAPI, LLMs  
A backtesting app that turns Russian-language requests into rules the user can check before running them. The [calculation workflow](https://github.com/Dtsyp/moex-strategy-agent/blob/main/moex_agent/workflow.py) compares the strategy with a buy-and-hold baseline. A [separate verifier](https://github.com/Dtsyp/moex-strategy-agent/blob/main/moex_agent/verify.py) recomputes the results.

## System design · What happens when inference requests pile up?

<picture>
  <source media="(max-width: 850px) and (prefers-reduced-motion: reduce)" srcset="./assets/flow/compact-static.svg" />
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/flow/wide-static.svg" />
  <source media="(max-width: 850px)" srcset="./assets/flow/compact.svg" />
  <img src="./assets/flow/wide.svg" width="100%" alt="The API places accepted jobs in a bounded queue. Inference workers process them and write the results. When the queue is full, the API asks the caller to retry later.">
</picture>

In this example, the API acknowledges a job once it enters a bounded queue. A short backlog absorbs a burst at the cost of longer waits. Once the queue fills up, new callers have to retry later.

I track the **age of the oldest queued job** alongside **p99 time from submission to result**. Before adding workers, I check whether the result store can handle more writes.

Latency is measurable as soon as a result is ready. Labels may arrive much later. Recording the model version with each prediction lets me evaluate the right release when they do.

## Languages, frameworks and infrastructure

<p>
  <strong>Frontend</strong> &nbsp;·&nbsp; Micro-frontends, server-side rendering (SSR) and Storybook<br>
  <img src="./assets/stack/react.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;React &emsp;
  <img src="./assets/stack/typescript.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;TypeScript
</p>

<p>
  <strong>Backend &amp; APIs</strong> &nbsp;·&nbsp; REST, GraphQL and gRPC<br>
  <img src="./assets/stack/python.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Python &emsp;
  <img src="./assets/stack/fastapi.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;FastAPI &emsp;
  <img src="./assets/stack/go.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Go &emsp;
  <img src="./assets/stack/nodejs.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Node.js
</p>

<p>
  <strong>Machine learning &amp; AI</strong> &nbsp;·&nbsp; Hybrid search, RAG, AI agents and LLM evaluation<br>
  <img src="./assets/stack/numpy.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;NumPy &emsp;
  <img src="./assets/stack/pandas.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;pandas &emsp;
  <img src="./assets/stack/scikitlearn.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;scikit-learn &emsp;
  <img src="./assets/stack/pytorch.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;PyTorch &emsp;
  <img src="./assets/stack/tensorflow.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;TensorFlow
</p>

<p>
  <strong>Databases &amp; caching</strong> &nbsp;·&nbsp; SQLAlchemy and Alembic<br>
  <img src="./assets/stack/sql.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;SQL &emsp;
  <img src="./assets/stack/postgresql.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;PostgreSQL &emsp;
  <img src="./assets/stack/redis.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Redis
</p>

<p>
  <strong>Infrastructure &amp; tooling</strong> &nbsp;·&nbsp; CI/CD and monorepos with Turborepo<br>
  <img src="./assets/stack/docker.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Docker &emsp;
  <img src="./assets/stack/kubernetes.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Kubernetes &emsp;
  <img src="./assets/stack/linux.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Linux &emsp;
  <img src="./assets/stack/git.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Git
</p>

## Research

I’m pursuing doctoral research in AI at ITMO University. I’m particularly interested in how statistical assumptions affect the way we evaluate ML systems.

<details>
<summary><strong>How can a trend go up in both groups and down overall?</strong></summary>

These 28 synthetic observations illustrate **Simpson’s paradox**. The fitted slope is **+0.50** in each group and **−0.31** when the groups are pooled. Group B has a higher mean *x* and a lower mean *y*, which pulls the pooled line down.

<img src="./assets/research/simpson.svg" width="540" alt="Scatter plot with circles for group A and squares for group B. The two solid group lines slope upward. The dashed line fitted to all 28 observations slopes downward.">

When comparing model releases, I’d also calculate accuracy using the same cohort weights for both releases. A shift in the mix of easy and hard cases can move overall accuracy even when accuracy within each cohort stays the same.

[View the 28 observations (CSV)](./assets/research/simpson.csv)

</details>
