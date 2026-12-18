# CS 371: Operating Sys/Architecture

> [!TIP]
> Brief description of this course and how this project fits in.

## Introduction

> [!TIP]
> Why this matters (tschmidt, aseriy)

## Objective

Design and develop a self-hosted private cloud infrastructure using commodity hardware, capable of supporting distributed computing, containerized applications, and shared data services across multiple networked nodes. The objective is to create an integrated, secure, and resilient computing environment through automated provisioning, distributed workload management, and replicated storage and database services.

## Stack research

We started with two requirements:

1. Utilize six Lenovo ThinkCentre M715q boxes (NEED TO verify and provide a URL)
2. Deploy CockroachDB, a distributed SQL database, and make it available to host univerisity applications. https://www.cockroachlabs.com/product/enterprise/



> [!TIP]
> Diagram



## Research

### Why Organizations Build Private Data Centers (Outside AWS, Azure, GCP)

Industry analyses and enterprise surveys identify five primary drivers for building private data centers or moving workloads off public hyperscalers (known as cloud repatriation): [Cloud repatriation](https://www.hpe.com/us/en/what-is/cloud-repatriation.html)

- Cost Predictability and Optimization: Public cloud pricing often becomes expensive at scale for steady-state, predictable workloads. Organizations cite unpredictable billing, high data egress/transfer fees (which can account for 15–20% of cloud bills), and high GPU/compute costs for AI and data-intensive workloads. In Flexera’s 2026 State of the Cloud survey, 85% of respondents named managing cloud spend a top challenge, with estimated wasted cloud spend at 29%. [Nine in Ten Enterprises Plan Cloud Data Repatriation amid Rising Cloud Costs and Data Sovereignty Mandates](https://cloudian.com/press/cloud-data-repatriation-survey/)

- Security and Control: Running private hardware allows direct oversight of physical security, network topology, and bespoke security architectures (such as air-gapped systems) without relying on shared multi-tenant infrastructure. In Broadcom's Private Cloud Outlook 2026 survey (n=1,800) and a Foundry survey, security concerns ranked as the #1 driver for moving workloads out of public cloud (cited by 51% and 60% of respondents, respectively). https://www.broadcom.com/company/news/articles/cloud/as-ai-workloads-grow-83-of-enterprises-look-to-private-cloud-repatriation

- Data Sovereignty and Regulatory Compliance: Industries such as finance, healthcare, and defense face strict data residency laws (e.g., GDPR, HIPAA, DORA, NIS2). Keeping data on-premises or in sovereign private clouds guarantees physical jurisdiction and prevents cross-border data exposure. https://zpesystems.com/cloud-repatriation-why-companies-are-moving-back-to-on-prem/

- Performance and Low Latency: Workloads requiring consistent high I/O (such as high-frequency transactional databases), real-time processing, edge computing, and AI inference often perform better on dedicated local hardware where network distance and shared-resource contention are eliminated. https://tdwi.org/articles/2024/01/18/dwt-all-why-enterprises-are-repatriating-data-from-the-cloud.aspx

- Avoiding Vendor Lock-In: Relying on proprietary hyperscaler APIs and managed services makes migration costly and exposes businesses to unilateral vendor pricing changes or service outages. https://www.techtarget.com/news/5-cloud-trends-to-watch-for-in-2026/857332/



### Are Small / Private Clouds Becoming a Trend Lately?

Yes—specifically as selective, hybrid, and edge deployments rather than a total abandonment of public cloud. https://www.27virtual.com/private-cloud-repatriation/

Recent 2025–2026 industry data shows measurable momentum toward private and smaller on-premises/edge clouds, though with important caveats regarding scale: https://www.cio.com/article/4245967/cloud-repatriation-on-the-rise-but-tricky-questions-remain.html

- Selective Workload Repatriation (Hybrid Dominance): Most organizations are not shutting down public cloud accounts entirely. According to IDC data, only 8% to 9% of companies plan full repatriation, and Flexera's 2026 research reports that 73% of organizations run hybrid environments (combining public and private clouds). Instead, companies selectively move specific steady-state workloads—like databases, backups, and AI inference—back to private infrastructure.

- Survey Adoption Figures:
	1. In Broadcom's 2026 survey of 1,800 large enterprises (1,000+ employees), 50% reported having already repatriated workloads to private environments (up from 35% in 2025), and 83% were considering it (up from 69% in 2025). (Note: Broadcom owns VMware and sells private cloud software.)
	2. A Foundry survey reported that organizations moved an average of 22% of their workloads back from public cloud and planned to move another 24% within 12 months.

- AI and Open-Source Catalysts: Two specific technical shifts are accelerating smaller, self-hosted private cloud setups:
	1. Local AI Inference: Organizations increasingly use public clouds for initial AI experimentation, then move steady-state production inference and retrieval (RAG/vector databases) onto private hardware to control costs and keep proprietary data in-house.
	2. Open-Source Infrastructure Shifts: Following Broadcom's acquisition of VMware and subsequent licensing changes, industry analysts note a surge in organizations evaluating and adopting lightweight, open-source private cloud stacks (such as KVM, CloudStack, OpenStack, and Kubernetes-based platforms). https://www.rackspace.com/en-gb/blogs/seven-trends-shaping-private-cloud-ai-in-2026/

