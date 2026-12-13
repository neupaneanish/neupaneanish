# [Anish Neupane](https://neupaneanish.com)

A Senior Backend Engineer (MSCS) in Los Angeles with 7+ years of experience building high-throughput Go microservices,
gRPC/Protobuf APIs, PostgreSQL databases, and Redpanda/Kafka event pipelines on Kubernetes. Focused on low-latency
systems, distributed consistency, and clean observability with Linkerd and OpenTelemetry.

> **Public Code & Open Source:** Active public repositories and open-source projects are hosted
> on [Codeberg](https://codeberg.org/neupaneanish).

---

## Tech Stack

### Languages

<p>
  <img src="https://thesvg.org/icons/go/default.svg" width="24" alt="Go" title="Go" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/python/default.svg" width="24" alt="Python" title="Python" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/typescript/default.svg" width="24" alt="TypeScript" title="TypeScript" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/bash/default.svg" width="24" alt="Bash" title="Bash" />
</p>

### Backend, APIs & Frameworks

<p>
  <img src="https://thesvg.org/icons/grpc/default.svg" width="24" alt="gRPC" title="gRPC" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/swagger/default.svg" width="24" alt="OpenAPI / Swagger" title="OpenAPI / Swagger" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/django/default.svg" width="24" alt="Django" title="Django" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/fastapi/default.svg" width="24" alt="FastAPI" title="FastAPI" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/angular/default.svg" width="24" alt="Angular" title="Angular" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/solid/default.svg" width="24" alt="SolidJS" title="SolidJS" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/svelte/default.svg" width="24" alt="Svelte / SvelteKit" title="Svelte / SvelteKit" />
</p>

### Databases, Caching & Streaming

<p>
  <img src="https://thesvg.org/icons/postgresql/default.svg" width="24" alt="PostgreSQL" title="PostgreSQL" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/valkey/default.svg" width="24" alt="Valkey" title="Valkey" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/redis/default.svg" width="24" alt="Redis" title="Redis" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/kafka/default.svg" width="24" alt="Apache Kafka" title="Apache Kafka" />
</p>

### Infrastructure, Mesh & Observability

<p>
  <img src="https://thesvg.org/icons/kubernetes/default.svg" width="24" alt="Kubernetes" title="Kubernetes" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/linkerd/default.svg" width="24" alt="Linkerd" title="Linkerd" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/docker/default.svg" width="24" alt="Docker" title="Docker" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/helm/default.svg" width="24" alt="Helm" title="Helm" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/nginx/default.svg" width="24" alt="Nginx" title="Nginx" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/envoy/default.svg" width="24" alt="Envoy" title="Envoy" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/opentelemetry/default.svg" width="24" alt="OpenTelemetry" title="OpenTelemetry" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/prometheus/default.svg" width="24" alt="Prometheus" title="Prometheus" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/grafana/default.svg" width="24" alt="Grafana" title="Grafana" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/openobserve/default.svg" width="24" alt="OpenObserve" title="OpenObserve" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/aws/default.svg" width="24" alt="AWS" title="AWS" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/googlecloud/default.svg" width="24" alt="GCP" title="GCP" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/github-actions/default.svg" width="24" alt="GitHub Actions" title="GitHub Actions" /> &nbsp;&nbsp;
  <img src="https://thesvg.org/icons/linux/default.svg" width="24" alt="Linux" title="Linux" />
</p>

## Engineering Highlights

- **Microservices & RPC:** Migrated 24 legacy services to 12+ Go microservices using gRPC, Connect RPC, and Buf-managed
  Protobufs over HTTP/2, cutting p99 inter-service latency by 58% (115ms to 48ms) and tripling single-pod throughput.
- **Event-Driven Streaming:** Architected fault-tolerant Redpanda and Kafka pipelines handling 65,000+ msg/sec at under
  8ms broker latency, eliminating dual-write inconsistencies via the Transactional Outbox pattern.
- **Database & Caching Performance:** Partitioned multi-hundred-million-row PostgreSQL tables (-71% p95 slow query time)
  and built a Valkey read-through/write-invalidation cache with GCRA rate limiting that offloaded 55% of repetitive
  reads.
- **Service Mesh & Observability:** Deployed Linkerd for zero-config pod-to-pod mTLS and L7 gRPC load balancing, while
  unifying logs, metrics, and traces in OpenTelemetry and OpenObserve to reduce observability costs by 44% and cut MTTR
  from 45m to 20m.

---

## Projects

- [**Authentication**](https://codeberg.org/neupaneanish/authentication)
- [**Profile**](https://codeberg.org/neupaneanish/profile)
- [**Database**](https://codeberg.org/neupaneanish/database)
- [**Protobuf**](https://codeberg.org/neupaneanish/protobuf)
- [**Dashboard**](https://codeberg.org/neupaneanish/dashboard)

---

## Connect

### Code, AI & Technical

<p>
  <a href="https://codeberg.org/neupaneanish" rel="me"><img src="https://thesvg.org/icons/codeberg/default.svg" width="24" alt="Anish Neupane on Codeberg" title="Codeberg" /></a> &nbsp;&nbsp;
  <a href="https://github.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/github/default.svg" width="24" alt="Anish Neupane on GitHub" title="GitHub" /></a> &nbsp;&nbsp;
  <a href="https://gitlab.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/gitlab/default.svg" width="24" alt="Anish Neupane on GitLab" title="GitLab" /></a> &nbsp;&nbsp;
  <a href="https://hub.docker.com/u/neupaneanish" rel="me"><img src="https://thesvg.org/icons/docker/default.svg" width="24" alt="Anish Neupane on Docker Hub" title="Docker Hub" /></a> &nbsp;&nbsp;
  <a href="https://huggingface.co/neupaneanish" rel="me"><img src="https://thesvg.org/icons/huggingface/default.svg" width="24" alt="Anish Neupane on Hugging Face" title="Hugging Face" /></a> &nbsp;&nbsp;
  <a href="https://stackoverflow.com/users/10495050/neupaneanish" rel="me"><img src="https://thesvg.org/icons/stack-overflow/default.svg" width="24" alt="Anish Neupane on Stack Overflow" title="Stack Overflow" /></a> &nbsp;&nbsp;
  <a href="https://codepen.io/neupaneanish" rel="me"><img src="https://thesvg.org/icons/codepen/default.svg" width="24" alt="Anish Neupane on CodePen" title="CodePen" /></a> &nbsp;&nbsp;
  <a href="https://codesandbox.io/u/neupaneanish" rel="me"><img src="https://thesvg.org/icons/codesandbox/default.svg" width="24" alt="Anish Neupane on CodeSandbox" title="CodeSandbox" /></a> &nbsp;&nbsp;
  <a href="https://pypi.org/user/neupaneanish" rel="me"><img src="https://thesvg.org/icons/pypi/default.svg" width="24" alt="Anish Neupane on PyPI" title="PyPI" /></a> &nbsp;&nbsp;
  <a href="https://npmjs.com/~neupaneanish" rel="me"><img src="https://thesvg.org/icons/npm/default.svg" width="24" alt="Anish Neupane on npm" title="npm" /></a> &nbsp;&nbsp;
  <a href="https://kaggle.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/kaggle/default.svg" width="24" alt="Anish Neupane on Kaggle" title="Kaggle" /></a>
</p>

### Professional & Profile

<p>
  <a href="https://linkedin.com/in/neupaneanish" rel="me"><img src="https://thesvg.org/icons/linkedin/default.svg" width="24" alt="Anish Neupane on LinkedIn" title="LinkedIn" /></a> &nbsp;&nbsp;
  <a href="https://linktr.ee/neupaneanish" rel="me"><img src="https://thesvg.org/icons/linktree/default.svg" width="24" alt="Anish Neupane on Linktree" title="Linktree" /></a>
  <a href="https://gravatar.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/gravatar/default.svg" width="24" alt="Anish Neupane on Gravatar" title="Linktree" /></a> &nbsp;&nbsp;
  <a href="https://about.me/neupaneanish" rel="me"><img src="https://thesvg.org/icons/aboutdotme/default.svg" width="24" alt="Anish Neupane on About.me" title="About.me" /></a>
</p>

### Writing & Publishing

<p>
  <a href="https://medium.com/@neupaneanish" rel="me"><img src="https://thesvg.org/icons/medium/default.svg" width="24" alt="Anish Neupane on Medium" title="Medium" /></a> &nbsp;&nbsp;
  <a href="https://dev.to/neupaneanish" rel="me"><img src="https://thesvg.org/icons/devdotto/default.svg" width="24" alt="Anish Neupane on DEV Community" title="DEV Community" /></a> &nbsp;&nbsp;
  <a href="https://neupaneanish.blogspot.com" rel="me"><img src="https://thesvg.org/icons/blogger/default.svg" width="24" alt="Anish Neupane on Blogger" title="Blogger" /></a> &nbsp;&nbsp;
  <a href="https://neupaneanish.wordpress.com" rel="me"><img src="https://thesvg.org/icons/wordpress/default.svg" width="24" alt="Anish Neupane on WordPress" title="WordPress" /></a> &nbsp;&nbsp;
  <a href="https://tumblr.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/tumblr/default.svg" width="24" alt="Anish Neupane on Tumblr" title="Tumblr" /></a>
</p>

### Social & Microblogging

<p>
  <a href="https://twitter.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/twitter/default.svg" width="24" alt="Anish Neupane on X / Twitter" title="X / Twitter" /></a> &nbsp;&nbsp;
  <a href="https://bsky.app/profile/neupaneanish.bsky.social" rel="me"><img src="https://thesvg.org/icons/bluesky/default.svg" width="24" alt="Anish Neupane on Bluesky" title="Bluesky" /></a> &nbsp;&nbsp;
  <a href="https://threads.com/@neupaneanish" rel="me"><img src="https://thesvg.org/icons/threads/default.svg" width="24" alt="Anish Neupane on Threads" title="Threads" /></a> &nbsp;&nbsp;
  <a href="https://facebook.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/facebook/default.svg" width="24" alt="Anish Neupane on Facebook" title="Facebook" /></a> &nbsp;&nbsp;
  <a href="https://instagram.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/instagram/default.svg" width="24" alt="Anish Neupane on Instagram" title="Instagram" /></a> &nbsp;&nbsp;
  <a href="https://pinterest.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/pinterest/default.svg" width="24" alt="Anish Neupane on Pinterest" title="Pinterest" /></a> &nbsp;&nbsp;
  <a href="https://snapchat.com/@neupaneanish" rel="me"><img src="https://thesvg.org/icons/snapchat/default.svg" width="24" alt="Anish Neupane on Snapchat" title="Snapchat" /></a> &nbsp;&nbsp;
  <a href="https://reddit.com/user/neupaneanish" rel="me"><img src="https://thesvg.org/icons/reddit/default.svg" width="24" alt="Anish Neupane on Reddit" title="Reddit" /></a> &nbsp;&nbsp;  
  <a href="https://mastodon.social/@neupaneanish" rel="me"><img src="https://thesvg.org/icons/mastodon/default.svg" width="24" alt="Anish Neupane on Mastodon" title="Reddit" /></a> &nbsp;&nbsp;
  <a href="https://bere.al/neupaneanish" rel="me"><img src="https://thesvg.org/icons/bereal/default.svg" width="24" alt="Anish Neupane on BeReal" title="BeReal" /></a>
</p>

### Chat & Communities

<p>
  <a href="https://discord.com/users/neupaneanish" rel="me"><img src="https://thesvg.org/icons/discord/default.svg" width="24" alt="Anish Neupane on Discord" title="Discord" /></a> &nbsp;&nbsp;
  <a href="https://t.me/neupaneanish" rel="me"><img src="https://thesvg.org/icons/telegram/default.svg" width="24" alt="Anish Neupane on Telegram" title="Telegram" /></a> &nbsp;&nbsp;
  <a href="https://wa.me/@neupaneanish" rel="me"><img src="https://thesvg.org/icons/whatsapp/default.svg" width="24" alt="Anish Neupane on WhatsApp" title="WhatsApp" /></a>
</p>

### Video, Media & Design

<p>
  <a href="https://youtube.com/@neupaneanish" rel="me"><img src="https://thesvg.org/icons/youtube/default.svg" width="24" alt="Anish Neupane on YouTube" title="YouTube" /></a> &nbsp;&nbsp;
  <a href="https://twitch.tv/neupaneanish" rel="me"><img src="https://thesvg.org/icons/twitch/default.svg" width="24" alt="Anish Neupane on Twitch" title="Twitch" /></a> &nbsp;&nbsp;
  <a href="https://tiktok.com/@neupane.anish" rel="me"><img src="https://thesvg.org/icons/tiktok/default.svg" width="24" alt="Anish Neupane on TikTok" title="TikTok" /></a> &nbsp;&nbsp;
  <a href="https://vimeo.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/vimeo/default.svg" width="24" alt="Anish Neupane on Vimeo" title="Vimeo" /></a> &nbsp;&nbsp;
  <a href="https://unsplash.com/@neupaneanish" rel="me"><img src="https://thesvg.org/icons/unsplash/default.svg" width="24" alt="Anish Neupane on Unsplash" title="Unsplash" /></a> &nbsp;&nbsp;
  <a href="https://behance.net/neupaneanish" rel="me"><img src="https://thesvg.org/icons/behance/default.svg" width="24" alt="Anish Neupane on Behance" title="Behance" /></a> &nbsp;&nbsp;
  <a href="https://figma.com/@neupaneanish" rel="me"><img src="https://thesvg.org/icons/figma/default.svg" width="24" alt="Anish Neupane on Figma" title="Figma" /></a> &nbsp;&nbsp;
  <a href="https://dribbble.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/dribbble/default.svg" width="24" alt="Anish Neupane on Dribbble" title="Dribbble" /></a>
</p>

### Freelance, Support & Gaming

<p>
  <a href="https://fiverr.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/fiverr/default.svg" width="24" alt="Anish Neupane on Fiverr" title="Fiverr" /></a> &nbsp;&nbsp;
  <a href="https://freelancer.com/u/neupaneanish" rel="me"><img src="https://thesvg.org/icons/freelancer/default.svg" width="24" alt="Anish Neupane on Freelancer" title="Freelancer" /></a> &nbsp;&nbsp;
  <a href="https://buymeacoffee.com/neupaneanish" rel="me"><img src="https://thesvg.org/icons/buy-me-a-coffee/default.svg" width="24" alt="Anish Neupane on Buy Me a Coffee" title="Buy Me a Coffee" /></a> &nbsp;&nbsp;
  <a href="https://www.paypal.com/paypalme/neupaneanish" rel="me"><img src="https://thesvg.org/icons/paypal/default.svg" width="24" alt="Anish Neupane on PayPal" title="PayPal" /></a> &nbsp;&nbsp;
  <a href="https://chess.com/member/neupaneanish" rel="me"><img src="https://thesvg.org/icons/chessdotcom/default.svg" width="24" alt="Anish Neupane on Chess.com" title="Chess.com" /></a>
</p>

---

&copy; Anish Neupane 2026