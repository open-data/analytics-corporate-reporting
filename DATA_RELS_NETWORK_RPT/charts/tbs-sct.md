# tbs-sct Relationship Network

```mermaid
flowchart LR
  N1(["📦 tbs-sct package<br/>Completed Access to Information Request Summaries datas…<br/><code>0797e893-751e-4695-8229-a5066e4fe43c</code>"])
  N2(["📦 tbs-sct package<br/>Horizontal Initiative Database for 2009-10<br/><code>0a78c770-f8e2-47f0-ba06-761f53500a45</code>"])
  N3(["📦 tbs-sct package<br/>Open Government Analytics<br/><code>2916fad5-ebcc-4c86-b0f3-4f619b29f412</code>"])
  N4(["📦 ? package<br/>933c7f9d-deb0-4367-940d-06c38f494153<br/><code>933c7f9d-deb0-4367-940d-06c38f494153</code>"])
  N5[["📄 ? resource <br/>04cbec5c-5a3d-4d34-927d-e41c9e6e3736<br/><code>04cbec5c-5a3d-4d34-927d-e41c9e6e3736</code>"]]
  N6[["📄 tbs-sct resource CSV<br/>User Ratings<br/><code>8353523a-8e4e-4cd0-a91e-b42abe2e6ee5</code>"]]
  N7[["📄 tbs-sct resource CSV<br/>ATI informal requests per summary<br/><code>e664cf3d-6cb7-4aaa-adfa-e459c2552e3e</code>"]]
  N8{"🔗 www.canada.ca<br/>https://www.canada.ca/en/government/sys…"}
  N3 -. contains .-> N6
  N3 -. contains .-> N7
  N2 -- "supersedes" --> N8
  N6 -- "references" --> N5
  N7 -- "references" --> N1
  class N1 seed
  class N2 seed
  class N3 seed
  class N4 url
  class N5 url
  class N6 seed
  class N7 seed
  class N8 url
  classDef seed fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#111827
  classDef other fill:#ecfccb,stroke:#4d7c0f,stroke-width:1px,color:#111827
  classDef url fill:#f3f4f6,stroke:#6b7280,stroke-dasharray: 4 3,color:#111827
```
