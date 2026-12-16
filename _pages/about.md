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
    <p class="lead">I work on <em>multipath RDMA</em> for AI training and KV cache transfer for <em>distributed inference</em>.</p>
    <p id="mrc">I’m a core member of Microsoft’s team behind <a href="https://www.opencompute.org/documents/ocp-mrc-1-0-pdf">Multipath Reliable Connection</a> (MRC), a joint effort with OpenAI, NVIDIA, AMD, Broadcom and Intel. I drove software bring-up on multi-plane GB200 clusters and co-authored the papers on MRC’s design<a class="cite" href="#transport" aria-label="Paper 1, MRC transport">[1]</a> and deployment<a class="cite" href="#deployment" aria-label="Paper 2, MRC and SRv6">[2]</a>.</p>
    <p>Rocket uses the <a href="https://github.com/RyoYang/Mooncake/tree/yangwang1/support-mrc-transport/mooncake-transfer-engine/src/transport/mrc_transport">MRC backend I built for Mooncake</a> to transfer KV caches between GPUs during MAI model post-training. In prefill/decode disaggregation (PDD), I’m interested in when it’s faster to wait for a worker with a cached prefix than to move those KV blocks to an idle GPU.</p>
    <p id="validation">I also contributed to <a href="https://github.com/microsoft/superbenchmark">SuperBench</a><a class="cite" href="#superbench" aria-label="Paper 3, SuperBench">[3]</a> for AI infrastructure benchmarking and <a href="https://github.com/Azure/Moneo">Moneo</a> for GPU and network observability.</p>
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
    <p>I joined Microsoft in Beijing in 2021 and moved to Vancouver in 2024.</p>
    <p>Before Microsoft, I studied <a href="https://opg.optica.org/abstract.cfm?uri=PSC-2021-W1B.3">routing and spectrum allocation in optical networks</a> at Nagoya University (M.Eng., 2021). I received my B.Sc. from Xi’an University of Technology in 2019.</p>
  </section>
</div>
