---
layout: folio
title: "Experience"
permalink: /experience/
excerpt: "Yang Wang’s experience at Microsoft Azure AI/HPC and Azure Networking, and education in electrical engineering."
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
      <div><h2>Microsoft · Azure AI/HPC</h2><p>Software Engineer II · Vancouver, Canada</p></div>
      <span>Nov 2024 – Present</span>
    </div>
    <p>I work on multipath RDMA for large-scale training and KV cache transfer for distributed inference. I co-authored papers on <a href="https://arxiv.org/abs/2606.18170">the MRC transport</a> and <a href="https://arxiv.org/abs/2605.04333">its deployment with SRv6</a>.</p>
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
    <p>I worked on network benchmarking in <a href="https://github.com/microsoft/superbenchmark">SuperBench</a> and GPU and InfiniBand observability in <a href="https://github.com/Azure/Moneo">Moneo</a>. Our <a href="https://www.usenix.org/conference/atc24/presentation/xiong">SuperBench paper</a> received a Best Paper Award at USENIX ATC 2024.</p>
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
    <p>Thesis: Resource Allocation in Elastic Optical Networks via Reinforcement Learning</p>
    <p>Supervisor: <a href="https://www.nuee.nagoya-u.ac.jp/labs/satolab/people/index.html">Prof. Hiroshi Hasegawa</a></p>
  </article>
  <article class="entry">
    <div class="entry-head">
      <img src="/images/logos/xaut-favicon.png" alt="" width="36" height="36">
      <div><h3><a href="https://www.xaut.edu.cn/">Xi'an University of Technology</a></h3><p>Xi'an, China</p></div>
      <span>Sept. 2015 – July 2019</span>
    </div>
    <p>B.Sc. in Electrical Information and Engineering</p>
  </article>
  <div class="section-title"><h2 id="skills">Skills</h2></div>
  <dl class="skills">
    <dt>RDMA networking</dt>
    <dd>Multipath transport (MRC), GPUDirect RDMA, RoCEv2, InfiniBand and libibverbs</dd>
    <dt>Distributed inference</dt>
    <dd>Prefill/decode disaggregation, KV cache transfer and LLM serving with SGLang</dd>
    <dt>Benchmarking</dt>
    <dd>Topology-aware benchmarks for GPU communication with NCCL and MPI</dd>
    <dt>Observability</dt>
    <dd>GPU and network telemetry, fault localization, Prometheus, Grafana and Kusto</dd>
    <dt>ML infrastructure</dt>
    <dd>PyTorch, Megatron-LM, Linux, Slurm and Kubernetes</dd>
    <dt>Programming</dt>
    <dd>C/C++, Python, Go, Rust and Shell</dd>
  </dl>
</div>
