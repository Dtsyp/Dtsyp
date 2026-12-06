# Daniil Tsypliakov

**I design and build complex services for demanding workloads.**

Full-stack engineering · Software architecture · Data science · ML system design

I helped build a company-wide platform for more than 20 teams. I designed its frontend and backend architecture and part of its ML system.

## Tech stack

<p>
  <strong>Frontend</strong><br>
  <img src="./assets/stack/react.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;React &emsp;
  <img src="./assets/stack/typescript.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;TypeScript
</p>

<p>
  <strong>Backend</strong><br>
  <img src="./assets/stack/python.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Python &emsp;
  <img src="./assets/stack/fastapi.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;FastAPI &emsp;
  <img src="./assets/stack/go.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Go &emsp;
  <img src="./assets/stack/nodejs.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Node.js
</p>

<p>
  <strong>Databases &amp; caching</strong><br>
  <img src="./assets/stack/sql.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;SQL &emsp;
  <img src="./assets/stack/postgresql.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;PostgreSQL &emsp;
  <img src="./assets/stack/redis.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Redis
</p>

<p>
  <strong>Data Science &amp; ML</strong><br>
  <img src="./assets/stack/numpy.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;NumPy &emsp;
  <img src="./assets/stack/pandas.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;pandas &emsp;
  <img src="./assets/stack/scikitlearn.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;scikit-learn &emsp;
  <img src="./assets/stack/pytorch.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;PyTorch &emsp;
  <img src="./assets/stack/tensorflow.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;TensorFlow
</p>

<p>
  <strong>Infrastructure &amp; tooling</strong><br>
  <img src="./assets/stack/docker.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Docker &emsp;
  <img src="./assets/stack/kubernetes.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Kubernetes &emsp;
  <img src="./assets/stack/linux.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Linux &emsp;
  <img src="./assets/stack/git.svg" width="26" height="26" align="absmiddle" alt="">&nbsp;Git
</p>

## System design

### A request under load

<picture>
  <source media="(max-width: 850px) and (prefers-reduced-motion: reduce)" srcset="./assets/flow/compact-static.svg" />
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/flow/wide-static.svg" />
  <source media="(max-width: 850px)" srcset="./assets/flow/compact.svg" />
  <img src="./assets/flow/wide.svg" width="100%" alt="The API places accepted jobs in a bounded queue. Inference workers process them and write the results. When the queue is full, the API asks the caller to retry later.">
</picture>

In this example, the API acknowledges a job once it enters the queue. A short backlog absorbs a burst at the cost of longer waits. When the queue fills up, new callers are asked to retry later.

Under load, I look at the **age of the oldest queued job** alongside **p99 time from submission to result**. Before adding workers, I check whether the result store can keep up with more writes.

Latency is measurable as soon as a result is ready. Model quality can take longer to assess. Keeping the model version with each prediction lets me evaluate the right release when labels arrive.

## Research interests

I’m interested in applied mathematics and statistics, and in how machine learning can be used in scientific research.

<details>
<summary><strong>How can a trend go up in both groups and down overall?</strong></summary>

These 28 synthetic observations illustrate **Simpson’s paradox**. The fitted slope is **+0.50** in each group and **−0.31** when the groups are pooled. Group B has a higher mean *x* and a lower mean *y*, which pulls the pooled line down.

<img src="./assets/research/simpson.svg" width="540" alt="Scatter plot with circles for group A and squares for group B. The two solid group lines slope upward. The dashed line fitted to all 28 observations slopes downward.">

When comparing model releases, I’d also calculate accuracy using the same cohort weights for both releases. A shift in the mix of easy and hard cases can move overall accuracy even when accuracy within each cohort stays the same.

[View the 28 observations (CSV)](./assets/research/simpson.csv)

</details>
