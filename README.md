# Daniil Tsypliakov

**I design and build complex services for demanding workloads.**

Full-stack engineering · Software architecture · Data science · ML system design

I helped build a company-wide platform for more than 20 teams. I designed its frontend and backend architecture and part of its ML system.

## Tech stack

<p>
  <strong>Frontend</strong><br>
  <img src="./assets/stack/react.svg" width="26" height="26" align="middle" alt="">&nbsp;React &emsp;
  <img src="./assets/stack/typescript.svg" width="26" height="26" align="middle" alt="">&nbsp;TypeScript
</p>

<p>
  <strong>Backend</strong><br>
  <img src="./assets/stack/python.svg" width="26" height="26" align="middle" alt="">&nbsp;Python &emsp;
  <img src="./assets/stack/fastapi.svg" width="26" height="26" align="middle" alt="">&nbsp;FastAPI &emsp;
  <img src="./assets/stack/go.svg" width="26" height="26" align="middle" alt="">&nbsp;Go
</p>

<p>
  <strong>Databases &amp; caching</strong><br>
  <img src="./assets/stack/sql.svg" width="26" height="26" align="middle" alt="">&nbsp;SQL &emsp;
  <img src="./assets/stack/postgresql.svg" width="26" height="26" align="middle" alt="">&nbsp;PostgreSQL &emsp;
  <img src="./assets/stack/redis.svg" width="26" height="26" align="middle" alt="">&nbsp;Redis
</p>

<p>
  <strong>Data Science &amp; ML</strong><br>
  <img src="./assets/stack/numpy.svg" width="26" height="26" align="middle" alt="">&nbsp;NumPy &emsp;
  <img src="./assets/stack/pandas.svg" width="26" height="26" align="middle" alt="">&nbsp;pandas &emsp;
  <img src="./assets/stack/scikitlearn.svg" width="26" height="26" align="middle" alt="">&nbsp;scikit-learn &emsp;
  <img src="./assets/stack/pytorch.svg" width="26" height="26" align="middle" alt="">&nbsp;PyTorch &emsp;
  <img src="./assets/stack/tensorflow.svg" width="26" height="26" align="middle" alt="">&nbsp;TensorFlow
</p>

<p>
  <strong>Infrastructure &amp; tooling</strong><br>
  <img src="./assets/stack/docker.svg" width="26" height="26" align="middle" alt="">&nbsp;Docker &emsp;
  <img src="./assets/stack/kubernetes.svg" width="26" height="26" align="middle" alt="">&nbsp;Kubernetes &emsp;
  <img src="./assets/stack/linux.svg" width="26" height="26" align="middle" alt="">&nbsp;Linux &emsp;
  <img src="./assets/stack/git.svg" width="26" height="26" align="middle" alt="">&nbsp;Git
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
