---
layout: folio
title: "Experience"
permalink: /experience/
excerpt: "Yang Wang’s work at Microsoft on Fairwater, multipath RDMA, KV cache transfer and GPU cluster diagnostics."
author_profile: false
---

<div markdown="0">
  <div class="section-title page-heading">
    <h1>{{ page.title }}</h1>
    <a href="{{ '/files/Yang-Wang-Inference-RDMA.pdf' | relative_url }}">CV (PDF)</a>
  </div>
  <article class="entry">
    <div class="entry-head">
      <img src="/images/logos/microsoft.svg" alt="" width="36" height="36">
      <div><h2>Microsoft · Azure AI/HPC</h2><p>Software Engineer II</p></div>
      <span>Nov 2024 – Present</span>
    </div>
    <p><strong>Multipath RDMA.</strong> I led MRC software bring-up from the lab to production on multi-plane GB200 clusters. With OpenAI, NVIDIA, AMD and Broadcom, I evaluated load balancing, bandwidth fairness and queue pair scalability, and measured throughput recovery after link and switch failures. I co-authored the papers on <a href="https://arxiv.org/abs/2606.18170">the transport</a> and <a href="https://arxiv.org/abs/2605.04333">its deployment with SRv6</a>.</p>
    <p><strong>Distributed inference.</strong> For Microsoft AI’s reinforcement learning rollouts, I built the C++ MRC backend for <a href="https://github.com/RyoYang/Mooncake/tree/yangwang1/support-mrc-transport/mooncake-transfer-engine/src/transport/mrc_transport">Mooncake Transfer Engine</a> and integrated Mooncake Store for cross-worker KV cache reuse. My work covered CUDA memory registration, GPU–NIC selection for GPUDirect RDMA and recovery after worker restarts. MRC has no native read operation, so I implemented reads using RDMA writes.</p>
    <p><strong>Cluster diagnostics.</strong> I worked with OpenAI on topology-aware NCCL and MPI benchmarks that pinpoint slow NICs, links and switches on GB200 and GB300 clusters. I use SRv6 probes alongside latency and packet loss measurements to distinguish congestion from a failing path.</p>
    <p>I also work on cluster readiness and the use of LLM agents to automate infrastructure evaluation.</p>
    <details>
      <summary>Industry perspectives on MRC</summary>
      <p><a href="https://techcommunity.microsoft.com/blog/azurehighperformancecomputingblog/building-resilient-networks-for-ai-supercomputers/4516919">Microsoft</a>, <a href="https://openai.com/index/mrc-supercomputer-networking">OpenAI</a>, <a href="https://www.amd.com/en/blogs/2026/amd-advances-ai-networking-at-scale-with-mrc.html">AMD</a>, <a href="https://www.broadcom.com/blog/enabling-ai-networking-scale-with-multi-path-reliable-connections-mrc-">Broadcom</a>, and <a href="https://blogs.nvidia.com/blog/spectrum-x-ethernet-mrc">NVIDIA</a>.</p>
    </details>
  </article>
  <article class="entry">
    <div class="entry-head">
      <img src="/images/logos/microsoft.svg" alt="" width="36" height="36">
      <div><h2>Microsoft · Azure HPC</h2><p>Software Engineer · Beijing, China</p></div>
      <span>Jul 2022 – Oct 2024</span>
    </div>
    <p>I built topology-aware RDMA and NCCL tests in <a href="https://github.com/microsoft/superbenchmark">SuperBench</a> to catch degraded links before training jobs start. For <a href="https://github.com/Azure/Moneo">Moneo</a>, I added custom metrics and integrated Azure Monitor and Managed Prometheus for GPU and InfiniBand monitoring. Our <a href="https://www.usenix.org/conference/atc24/presentation/xiong">SuperBench paper</a> received a Best Paper Award at USENIX ATC 2024.</p>
    <p>I was promoted to Software Engineer II in September 2024.</p>
  </article>
  <article class="entry">
    <div class="entry-head">
      <img src="/images/logos/microsoft.svg" alt="" width="36" height="36">
      <div><h2>Microsoft · Azure Networking</h2><p>Software Engineer · Beijing, China</p></div>
      <span>Oct 2021 – Jun 2022</span>
    </div>
    <p>I built automated qualification tests for <a href="https://github.com/opencomputeproject/SAI">SAI</a> on SONiC switches across multiple hardware vendors.</p>
  </article>
  <div class="section-title"><h2 id="education">Education</h2></div>
  <article class="entry">
    <div class="entry-head">
      <img src="/images/logos/nagoya-university.jpg" alt="" width="36" height="36">
      <div><h3><a href="https://www.nagoya-u.ac.jp/">Nagoya University</a></h3><p>Nagoya, Japan</p></div>
      <span>Oct. 2019 – Sept. 2021</span>
    </div>
    <p>M.Eng. in Electrical Engineering · GPA 3.91/4.0</p>
    <p><a href="https://ieeexplore.ieee.org/document/9273621">Best Student Paper Award</a> · OECC 2020 · First author</p>
    <p>Thesis: Resource Allocation in Elastic Optical Networks via Reinforcement Learning</p>
    <p>Supervisor: <a href="https://www.nuee.nagoya-u.ac.jp/labs/satolab/people/index.html">Prof. Hiroshi Hasegawa</a></p>
  </article>
  <article class="entry">
    <div class="entry-head">
      <img src="/images/logos/xaut-favicon.png" alt="" width="36" height="36">
      <div><h3><a href="https://www.xaut.edu.cn/">Xi'an University of Technology</a></h3><p>Xi'an, China</p></div>
      <span>Sept. 2015 – July 2019</span>
    </div>
    <p>B.Sc. in Electrical Information Engineering</p>
  </article>
  <div class="section-title"><h2 id="skills">Skills</h2></div>
  <dl class="skills">
    <dt>RDMA networking</dt>
    <dd>Multipath transport (MRC), GPUDirect RDMA, RoCEv2, InfiniBand and libibverbs</dd>
    <dt>Distributed inference</dt>
    <dd>Mooncake Transfer Engine and Store, prefill/decode disaggregation, KV cache transfer and SGLang</dd>
    <dt>Benchmarking</dt>
    <dd>Topology-aware benchmarks for GPU communication with NCCL and MPI</dd>
    <dt>Observability</dt>
    <dd>SRv6 path probing, GPU and network telemetry, fault localization, Prometheus, Grafana and Kusto</dd>
    <dt>ML infrastructure</dt>
    <dd>PyTorch, Megatron-LM, Linux, Slurm and Kubernetes</dd>
    <dt>Programming</dt>
    <dd>C/C++, Python, Go, Rust and Shell</dd>
  </dl>
</div>
