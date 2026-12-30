---
permalink: /
layout: folio
title: ""
excerpt: "Yang Wang, Microsoft Azure AI/HPC. Multipath RDMA for large-scale training, KV cache transfer for distributed inference, and GPU cluster validation."
header:
  image: yangwang-2026.jpg
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<div markdown="0">
  <section class="bio" aria-label="Research and engineering">
    <p class="lead">I build <em>RDMA software</em> for large-scale training and <em>distributed inference</em> at Microsoft.</p>
    <p id="mrc">I led the software bring-up of <a href="https://www.opencompute.org/documents/ocp-mrc-1-0-pdf">Multipath Reliable Connection</a> (MRC) on Microsoft’s Fairwater AI clusters. We developed MRC with OpenAI, NVIDIA, AMD, Broadcom and Intel. MRC spreads packets from a single connection across multiple Ethernet paths. I co-authored the papers on its design<a class="cite" href="#transport" aria-label="Paper 1, MRC transport">[1]</a> and deployment<a class="cite" href="#deployment" aria-label="Paper 2, MRC and SRv6">[2]</a>.</p>
    <p>At Microsoft AI, Rocket uses the <a href="https://github.com/RyoYang/Mooncake/tree/yangwang1/support-mrc-transport/mooncake-transfer-engine/src/transport/mrc_transport">MRC backend I built for Mooncake</a> to move KV caches from prefill to decode GPUs during model post-training. One question I keep coming back to: when is it faster to wait for a worker with a cached prefix than to move those blocks to an idle GPU?</p>
    <p id="validation">I’ve validated networking across Azure clusters totaling <strong>100,000+ GPUs</strong>, including a single NCCL run on <strong>60,000 GB200 GPUs</strong>. With OpenAI, I built benchmarks to trace slow GPU communication to an individual NIC, link or switch. I also co-authored the <a href="https://github.com/microsoft/superbenchmark">SuperBench</a> paper<a class="cite" href="#superbench" aria-label="Paper 3, SuperBench">[3]</a>, which received a Best Paper Award at USENIX ATC 2024.</p>
  </section>
  <section id="publications" aria-labelledby="papers">
    <div class="section-title">
      <h2 id="papers">Selected papers</h2>
      <a href="{{ '/publications/' | relative_url }}">All publications &rarr;</a>
    </div>
    {% include folio-papers.html %}
  </section>
  <section class="background" id="experience">
    <div class="section-title"><h2>Background</h2><a href="{{ '/experience/' | relative_url }}">Experience &rarr;</a></div>
    <p>I joined Microsoft in Beijing in 2021. I started out testing SONiC switches across hardware vendors, then worked on GPU cluster benchmarking and <a href="https://github.com/Azure/Moneo">InfiniBand monitoring</a> in Azure HPC.</p>
    <p>Before Microsoft, I studied <a href="https://opg.optica.org/abstract.cfm?uri=PSC-2021-W1B.3">routing and spectrum allocation in optical networks</a> at Nagoya University (M.Eng., 2021). I received my B.Sc. from Xi’an University of Technology in 2019.</p>
  </section>
</div>
