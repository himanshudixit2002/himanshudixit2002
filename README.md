<a href="https://himanshu-portfolio-eight-flame.vercel.app">
  <img src="assets/header.svg" width="100%" alt="Himanshu Dixit. Software engineer in Bengaluru. Java and Spring Boot backends, full-stack products, and AI tools that answer from real data.">
</a>

<p align="center">
  <a href="https://himanshu-portfolio-eight-flame.vercel.app"><img src="https://img.shields.io/badge/Portfolio-5ca4ff?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://himanshu-portfolio-eight-flame.vercel.app/open-source"><img src="https://img.shields.io/badge/Open%20source-08090b?style=for-the-badge&logo=github&logoColor=white" alt="Open source"></a>
  <a href="https://www.linkedin.com/in/himanshudixit2406/"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:himanshudixit2406@gmail.com"><img src="https://img.shields.io/badge/Email-ea4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I fix bugs in large open source projects. My fixes are merged into **Istio**, **Netty** and **Quarkus**, and more are in review at Home Assistant, Storybook, TiDB, gRPC Java, Flutter and PyTorch Lightning, each with tests.

I also build whole products: the interface people touch, the services underneath it, and the tests that keep it honest.

<p align="center">
  <a href="https://github.com/search?q=author%3Ahimanshudixit2002+is%3Apr+-user%3Ahimanshudixit2002&amp;type=pullrequests"><img src="https://img.shields.io/badge/See%20all%20my%20open%20source%20PRs-8957e5?style=for-the-badge&logo=github&logoColor=white" alt="See all my open source pull requests on GitHub"></a>
</p>

## Open source

| Project | What I changed | Status |
| :-- | :-- | :-- |
| **[Istio](https://github.com/istio/istio)** <br> ![Istio stars](https://img.shields.io/github/stars/istio/istio?style=flat-square&label=stars&color=466bb0) | [Let the sidecar injector accept a named metrics port](https://github.com/istio/istio/pull/63586), so pods with `prometheus.io/port: http-metrics` are no longer rejected | ![PR 63586](https://img.shields.io/github/pulls/detail/state/istio/istio/63586?style=flat-square&label=%2363586) |
| **[Netty](https://github.com/netty/netty)** <br> ![Netty stars](https://img.shields.io/github/stars/netty/netty?style=flat-square&label=stars&color=506070) | [Let `GlobalEventExecutor` recover](https://github.com/netty/netty/pull/18986) after its thread fails to start, so queued tasks run instead of waiting forever | ![PR 18986](https://img.shields.io/github/pulls/detail/state/netty/netty/18986?style=flat-square&label=%2318986) |
| **[Quarkus](https://github.com/quarkusio/quarkus)** <br> ![Quarkus stars](https://img.shields.io/github/stars/quarkusio/quarkus?style=flat-square&label=stars&color=4695eb) | [Fixed a build crash in class indexing](https://github.com/quarkusio/quarkus/pull/59429) when a jar ships a text file ending in `.class` | ![PR 59429](https://img.shields.io/github/pulls/detail/state/quarkusio/quarkus/59429?style=flat-square&label=%2359429) |
| **[TiDB](https://github.com/pingcap/tidb)** <br> ![TiDB stars](https://img.shields.io/github/stars/pingcap/tidb?style=flat-square&label=stars&color=dc150b) | [Fixed silent data loss in Parquet imports](https://github.com/pingcap/tidb/pull/75655), where every row after an empty row group was dropped | ![PR 75655](https://img.shields.io/github/pulls/detail/state/pingcap/tidb/75655?style=flat-square&label=%2375655) |
| **[Storybook](https://github.com/storybookjs/storybook)** <br> ![Storybook stars](https://img.shields.io/github/stars/storybookjs/storybook?style=flat-square&label=stars&color=ff4785) | [Made the story index read shared settings](https://github.com/storybookjs/storybook/pull/38522), so titles and tags from a shared object are no longer ignored | ![PR 38522](https://img.shields.io/github/pulls/detail/state/storybookjs/storybook/38522?style=flat-square&label=%2338522) |
| **[Home Assistant](https://github.com/home-assistant/core)** <br> ![Home Assistant stars](https://img.shields.io/github/stars/home-assistant/core?style=flat-square&label=stars&color=18bcf2) | [Stopped backups from breaking history](https://github.com/home-assistant/core/pull/199940) by writing the archive in a separate process, so SQLite keeps its locks | ![PR 199940](https://img.shields.io/github/pulls/detail/state/home-assistant/core/199940?style=flat-square&label=%23199940) |
| **[Istio](https://github.com/istio/istio)** <br> ![Istio stars](https://img.shields.io/github/stars/istio/istio?style=flat-square&label=stars&color=466bb0) | [Fixed a stale endpoint after a label change](https://github.com/istio/istio/pull/63590), so a Service drops a `WorkloadEntry`, such as a VM, that it no longer selects | ![PR 63590](https://img.shields.io/github/pulls/detail/state/istio/istio/63590?style=flat-square&label=%2363590) |
| **[gRPC Java](https://github.com/grpc/grpc-java)** <br> ![gRPC Java stars](https://img.shields.io/github/stars/grpc/grpc-java?style=flat-square&label=stars&color=379c9c) | [Fixed a call that could hang](https://github.com/grpc/grpc-java/pull/13257) when config selection fails and an interceptor uses the call inside `onClose()` | ![PR 13257](https://img.shields.io/github/pulls/detail/state/grpc/grpc-java/13257?style=flat-square&label=%2313257) |
| **[Quarkus](https://github.com/quarkusio/quarkus)** <br> ![Quarkus stars](https://img.shields.io/github/stars/quarkusio/quarkus?style=flat-square&label=stars&color=4695eb) | [Stopped logging client disconnects as errors](https://github.com/quarkusio/quarkus/pull/59573) when Jackson writes the response | ![PR 59573](https://img.shields.io/github/pulls/detail/state/quarkusio/quarkus/59573?style=flat-square&label=%2359573) |
| **[Quarkus](https://github.com/quarkusio/quarkus)** <br> ![Quarkus stars](https://img.shields.io/github/stars/quarkusio/quarkus?style=flat-square&label=stars&color=4695eb) | [Fixed a race in the REST Client](https://github.com/quarkusio/quarkus/pull/59557) that crashed reading a response as its request context closed | ![PR 59557](https://img.shields.io/github/pulls/detail/state/quarkusio/quarkus/59557?style=flat-square&label=%2359557) |
| **[Quarkus](https://github.com/quarkusio/quarkus)** <br> ![Quarkus stars](https://img.shields.io/github/stars/quarkusio/quarkus?style=flat-square&label=stars&color=4695eb) | [Fixed a dev mode memory leak](https://github.com/quarkusio/quarkus/pull/59554) that kept one more class loader on every live reload | ![PR 59554](https://img.shields.io/github/pulls/detail/state/quarkusio/quarkus/59554?style=flat-square&label=%2359554) |
| **[Flutter Packages](https://github.com/flutter/packages)** <br> ![Flutter stars](https://img.shields.io/github/stars/flutter/packages?style=flat-square&label=stars&color=02569b) | [Fixed a `CupertinoContextMenu` crash](https://github.com/flutter/packages/pull/14101) when it is removed in the middle of a long press | ![PR 14101](https://img.shields.io/github/pulls/detail/state/flutter/packages/14101?style=flat-square&label=%2314101) |
| **[PyTorch Lightning](https://github.com/Lightning-AI/pytorch-lightning)** <br> ![Lightning stars](https://img.shields.io/github/stars/Lightning-AI/pytorch-lightning?style=flat-square&label=stars&color=792ee5) | [Let `LightningCLI` link subcommand arguments such as `ckpt_path`](https://github.com/Lightning-AI/pytorch-lightning/pull/22375) | ![PR 22375](https://img.shields.io/github/pulls/detail/state/Lightning-AI/pytorch-lightning/22375?style=flat-square&label=%2322375) |
| **[Quarkus](https://github.com/quarkusio/quarkus)** <br> ![Quarkus stars](https://img.shields.io/github/stars/quarkusio/quarkus?style=flat-square&label=stars&color=4695eb) | [Added `--key-algorithm` to the Let's Encrypt CLI](https://github.com/quarkusio/quarkus/pull/59456): RSA 2048 to 4096, or EC 256 and 384 | ![PR 59456](https://img.shields.io/github/pulls/detail/state/quarkusio/quarkus/59456?style=flat-square&label=%2359456) |
| **[Python Optimal Transport](https://github.com/PythonOT/POT)** <br> ![POT stars](https://img.shields.io/github/stars/PythonOT/POT?style=flat-square&label=stars&color=f5b942) | [Made `ot.solve` run the unbalanced solver you ask for](https://github.com/PythonOT/POT/pull/957), plus a new log-domain Sinkhorn | ![PR 957](https://img.shields.io/github/pulls/detail/state/PythonOT/POT/957?style=flat-square&label=%23957) |

## Experience

**Product Solution Engineer, Cleartrip** (via Teamlease) · hotel and flight booking

- Served clustered prices on the hotel search map in under a second, with Elasticsearch geospatial queries and H3 hexagons.
- Kept displayed prices fresh at peak with a Redis cache invalidated from Kafka events.
- Automated regression suites across hotel and air booking, for 30% fewer production tickets.

## Featured work

<p align="center">
  <a href="https://github.com/himanshudixit2002/compliancewatch"><img src="assets/cards/compliancewatch.svg" width="49%" alt="ComplianceWatch: works out which GST rule changes apply to one business, with WhatsApp reminders in Hindi or English."></a>
  <a href="https://smartshelfkart.com"><img src="assets/cards/smartshelfkart.svg" width="49%" alt="SmartShelfKart: a multi-tenant inventory platform with an assistant that answers from the ledger."></a>
  <a href="https://www.elepeia.com"><img src="assets/cards/elepeia.svg" width="49%" alt="Elepeia: the production storefront and admin console for a luxury menswear label."></a>
  <a href="https://cueandcoffee.com"><img src="assets/cards/cue-and-coffee.svg" width="49%" alt="Cue and Coffee: point of sale and back office for a snooker club and café."></a>
  <a href="https://github.com/himanshudixit2002/self-healing-distributed-cache"><img src="assets/cards/self-healing-cache.svg" width="49%" alt="Self-Healing Cache: a distributed in-memory cache in Go that repairs itself after node failures."></a>
  <a href="https://github.com/himanshudixit2002/kv_store"><img src="assets/cards/kvstore.svg" width="49%" alt="KVStore: a Redis-style key-value store written from scratch in C++20."></a>
</p>

<p align="center">
  More: <a href="https://github.com/himanshudixit2002/ai-api-gateway">Anomaly Gateway</a> · <a href="https://github.com/himanshudixit2002/fraud-ring-engine">Fraud Ring Engine</a> · <a href="https://github.com/himanshudixit2002/ScopeForge">ScopeForge</a> · <a href="https://github.com/himanshudixit2002/url-shortener">URL Shortener</a> · <a href="https://himanshu-portfolio-eight-flame.vercel.app/work">all 14 with case studies</a>
</p>

## Tech stack

<img src="assets/stack.svg" width="100%" alt="Java, Spring Boot, Kafka, Redis, PostgreSQL, Elasticsearch, TypeScript, React, Next.js, Tailwind, Flutter, Firebase, Python, FastAPI, LangGraph, PyTorch, Flink, Go, C++, Swift, Docker, GitHub Actions, Google Cloud">

<p align="center">
  B.Tech in Computer Science, specialising in Data Science, VIT · AWS Certified Cloud Practitioner · Google Cloud Digital Leader · 600+ DSA problems solved
</p>
