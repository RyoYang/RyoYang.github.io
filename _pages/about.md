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

<div class="page" markdown="0">
  <header>
    <div class="portrait-frame">
      <img class="portrait" width="512" height="512" src="{{ '/images/yangwang-2026.jpg' | relative_url }}" alt="Yang Wang">
      <svg class="seal" aria-hidden="true" viewBox="0 0 48 48">
        <rect width="48" height="48" fill="currentColor" rx="3"/>
        <g stroke="#fff8e9" stroke-width="2.5" stroke-linecap="square" fill="none">
          <path d="M10 8 24 20 38 8M24 20v9"/>
          <path d="M9 17 14 39 24 29 34 39 39 17"/>
        </g>
      </svg>
    </div>
    <div>
      <h1>Yang Wang</h1>
      <p class="role">Software Engineer II</p>
      <a href="https://azure.microsoft.com/en-us/solutions/high-performance-computing">Microsoft Azure AI/HPC</a>
      <p class="city">Vancouver, Canada</p>
    </div>
    <nav aria-label="Contact and profiles">
      <a class="contact" href="mailto:ryoyukiyang@outlook.com">ryoyukiyang@outlook.com</a>
      <a class="cv" href="{{ '/files/Yang-Wang-Inference-RDMA.pdf' | relative_url }}" download="Yang-Wang-Inference-RDMA.pdf">CV (PDF)</a>
      <a href="https://github.com/RyoYang">GitHub</a>
      <a href="https://www.linkedin.com/in/yang-wang-9668aa186">LinkedIn</a>
      <a href="https://scholar.google.com/citations?hl=en&amp;user=yti-3McAAAAJ">Google Scholar</a>
    </nav>
    <button class="theme" type="button" aria-label="Dark mode" aria-pressed="false" hidden>
      <svg class="moon" viewBox="0 0 24 24" aria-hidden="true"><path d="M20.8 13.1A9 9 0 0 1 11 3.2a9 9 0 1 0 9.8 9.9Z"/></svg>
      <svg class="sun" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="4"/><path d="M12 2v2m0 16v2M2 12h2m16 0h2M5 5l1.5 1.5m11 11L19 19M5 19l1.5-1.5m11-11L19 5"/></svg>
    </button>
  </header>
  <main>
    <section class="bio" aria-label="Research and engineering">
      <p class="lead">I work on <em>multipath RDMA</em> for AI training and KV cache transfer for <em>distributed inference</em>.</p>
      <p id="mrc">I’m a core member of Microsoft’s team behind <a href="https://www.opencompute.org/documents/ocp-mrc-1-0-pdf">Multipath Reliable Connection</a> (MRC), a joint effort with OpenAI, NVIDIA, AMD, Broadcom and Intel. I drove software bring-up on multi-plane GB200 clusters and co-authored the papers on MRC’s design<a class="cite" href="#transport" aria-label="Paper 1, MRC transport">[1]</a> and deployment<a class="cite" href="#deployment" aria-label="Paper 2, MRC and SRv6">[2]</a>.</p>
      <p>Rocket uses the <a href="https://github.com/RyoYang/Mooncake/tree/yangwang1/support-mrc-transport/mooncake-transfer-engine/src/transport/mrc_transport">MRC backend I built for Mooncake</a> to transfer KV caches between GPUs during MAI model post-training. In prefill/decode disaggregation (PDD), I’m interested in when it’s faster to wait for a worker with a cached prefix than to move those KV blocks to an idle GPU.</p>
      <p id="validation">After building all-pairs NIC tests for SuperBench<a class="cite" href="#superbench" aria-label="Paper 3, SuperBench">[3]</a>, I worked with OpenAI on topology-aware NCCL and MPI benchmarks to isolate faulty links and switches. I’ve run NCCL workloads on 60,000 GB200 GPUs and validated over 100,000 GB200 and GB300 GPUs across clusters.</p>
    </section>
    <section id="publications" aria-labelledby="papers">
      <div class="section-title">
        <h2 id="papers">Selected papers</h2>
        <a href="{{ '/publications/' | relative_url }}">All publications &rarr;</a>
      </div>
      <article id="transport" class="paper">
        <div class="reference">
          <div class="links"><a class="index" href="#mrc" aria-label="Back to the MRC transport citation">[1]</a><span>IEEE HotI 2026</span><a href="https://www.opencompute.org/documents/ocp-mrc-1-0-pdf">OCP specification</a></div>
          <h3><a href="https://arxiv.org/abs/2606.18170">The Multipath Reliable Connection (MRC) Transport</a></h3>
          <p>A single queue pair can send packets over many paths. A negotiated sequence window bounds how much state each NIC needs to track packets that arrive out of order.</p>
          <details>
          <summary>39 authors from Microsoft, OpenAI, NVIDIA, AMD, Broadcom and Intel</summary>
          <p>Rip Sohan, Eric Spada, Eric Davis, Mark Handley, Idan Burstein, Tony Hurson, Jithin Jose, Vivek Kashyap, Rong Pan, Sayantan Sur, Sreevatsa Anantharamu, Aviv Barnea, Adrian Caulfield, Elazar Cohen, Elliot Edmunds, Yamin Friedman, Mahdieh Ghazi, Murali Garimella, Torsten Hoefler, Vipin Jain, Abdul Kabbani, Noam Katz, Yanfang Le, Charlie Mbariky, Guglielmo Morandin, Masoud Moshref, Shane O’Neil, Michael Papamichael, Jonas Pfefferle, Siva Santosh Pyla, Costin Raiciu, David Riddoch, Karen Schramm, Yuval Shpigelman, Shahaf Shuler, Shy Shyman, Raghava Sivaramu, Amin Tootoonchian, <strong>Yang Wang</strong></p>
        </details>
        </div>
        <div class="figure" aria-hidden="true">
          <svg viewBox="0 0 150 114" stroke-linejoin="round">
            <g class="fine">
              <path d="M9 57C43 -6 107 -6 141 57 M9 57C43 4 107 4 141 57 M9 57C43 14 107 14 141 57 M9 57C43 24 107 24 141 57 M9 57C43 34 107 34 141 57 M9 57C43 44 107 44 141 57 M9 57C43 54 107 54 141 57 M9 57C43 64 107 64 141 57 M9 57C43 74 107 74 141 57 M9 57C43 84 107 84 141 57 M9 57C43 94 107 94 141 57 M9 57C43 104 107 104 141 57 M9 57C43 114 107 114 141 57"/>
            </g>
            <path class="route" d="M9 57C43 24 107 24 141 57 M9 57C43 94 107 94 141 57"/>
            <g class="nodes"><circle cx="9" cy="57" r="5"/><circle cx="141" cy="57" r="5"/></g>
            <g class="point"><circle cx="48" cy="35.4" r="4.1"/><circle cx="100" cy="81.5" r="4.1"/></g>
          </svg>
        </div>
      </article>
      <article id="deployment" class="paper">
        <div class="reference">
          <div class="links"><a class="index" href="#mrc" aria-label="Back to the deployment citation">[2]</a><span>arXiv 2026</span><a href="https://arxiv.org/pdf/2605.04333#page=8">Figure 8</a><a href="https://openai.com/index/mrc-supercomputer-networking/">OpenAI write-up</a></div>
          <h3><a href="https://arxiv.org/abs/2605.04333">Resilient AI Supercomputer Networking using MRC and SRv6</a></h3>
          <p>During a 75,000-GPU pretraining run, throughput dipped when a switch stopped forwarding packets. By the time the switch rebooted, MRC had already routed around it. There was no second dip.</p>
          <details>
          <summary>50 authors from OpenAI, Microsoft, AMD, Broadcom and NVIDIA</summary>
          <p><b>OpenAI:</b> Joao Araujo, Alex Chow, Mark Handley, Ryder Lewis, Christoph Paasch, Jitendra Padhye, Michael Papamichael, Greg Steinbrecher, Amin Tootoonchian, Lihua Yuan</p>
          <p><b>Microsoft:</b> S. Anantharamu, Abhishek Dosi, Mohit Garg, Mahdieh Ghazi, Torsten Hoefler, Deepal Jayasinghe, Jithin Jose, Abdul Kabbani, Guohan Lu, <strong>Yang Wang</strong></p>
          <p><b>AMD:</b> K. Doddapaneni, Murali Garimella, Vipin Jain, Yanfang Le, H. Nagulapalli, S. Narayanan, Rong Pan, Rathina Sabesan, Raghava Sivaramu, Rip Sohan</p>
          <p><b>Broadcom:</b> Eric Davis, Dragos Dumitrescu, Mohan Kalkunte, Bhaswar Mitra, Guglielmo Morandin, Adrian Popa, Costin Raiciu, Eric Spada, John Spillane, Niranjan Vaidya</p>
          <p><b>NVIDIA:</b> Aviv Barnea, Idan Burstein, Elazar Cohen, Yamin Friedman, Noam Katz, Masoud Moshref, Yuval Shpigelman, Shahaf Shuler, Shy Shyman, Sayantan Sur</p>
        </details>
        </div>
        <div class="figure" aria-hidden="true">
          <svg viewBox="0 0 150 114" stroke-linejoin="round">
            <path class="fine" d="M12 88 37 19 54 88 75 19 96 88 113 19 138 88 M12 88 75 19 138 88 37 19 96 88 M12 88 113 19 54 88 M54 88 75 19 M96 88 75 19"/>
            <path class="route" d="M12 88 37 19 138 88"/>
            <g class="nodes">
              <rect x="28" y="14" width="18" height="10" rx="1"/><rect x="104" y="14" width="18" height="10" rx="1"/>
              <rect x="3" y="83" width="18" height="10" rx="1"/><rect x="45" y="83" width="18" height="10" rx="1"/><rect x="87" y="83" width="18" height="10" rx="1"/><rect x="129" y="83" width="18" height="10" rx="1"/>
              <path d="M12 94v10M54 94v10M96 94v10M138 94v10"/>
            </g>
            <g class="point"><circle cx="12" cy="104" r="4"/><circle cx="138" cy="104" r="4"/></g>
            <path class="route" d="m70 14 10 10m-10 0 10-10"/>
          </svg>
        </div>
      </article>
      <article id="superbench" class="paper">
        <div class="reference">
          <div class="links"><a class="index" href="#validation" aria-label="Back to the SuperBench citation">[3]</a><span>USENIX ATC 2024</span><span class="prize">Best Paper Award</span><a href="https://github.com/microsoft/superbenchmark">Code</a><a href="https://dl.acm.org/doi/10.1145/3767334">ACM TOCS 2026</a></div>
          <h3><a href="https://www.usenix.org/conference/atc24/presentation/xiong">SuperBench: Improving Cloud AI Infrastructure Reliability with Proactive Validation</a></h3>
          <p>Redundant links can keep a machine online while a training job slows down. SuperBench uses targeted benchmarks to catch this degradation before deployment.</p>
          <details>
          <summary>20 authors from Microsoft and Microsoft Research</summary>
          <p>Yifan Xiong, Yuting Jiang, Ziyue Yang, Lei Qu, Guoshuai Zhao, Shuguang Liu, Dong Zhong, Boris Pinzur, Jie Zhang, <strong>Yang Wang</strong>, Jithin Jose, Hossein Pourreza, Jeff Baxter, Kushal Datta, Prabhat Ram, Luke Melton, Joe Chau, Peng Cheng, Yongqiang Xiong, Lidong Zhou</p>
        </details>
        </div>
        <div class="figure" aria-hidden="true">
          <svg viewBox="0 0 150 114" stroke-linejoin="round">
            <g class="fine">
              <path d="M75 7 104 17 123 42 123 72 104 97 75 107 46 97 27 72 27 42 46 17Z"/>
              <path id="chords" d="M75 7 123 42M75 7 123 72M75 7 104 97M75 7 75 107"/>
              <use href="#chords" transform="rotate(36 75 57)"/><use href="#chords" transform="rotate(72 75 57)"/>
              <use href="#chords" transform="rotate(108 75 57)"/><use href="#chords" transform="rotate(144 75 57)"/>
              <use href="#chords" transform="rotate(180 75 57)"/><use href="#chords" transform="rotate(216 75 57)"/>
              <use href="#chords" transform="rotate(252 75 57)"/><use href="#chords" transform="rotate(288 75 57)"/><use href="#chords" transform="rotate(324 75 57)"/>
            </g>
            <path class="route" d="M75 7 123 72M46 17 104 97M27 42 75 107M104 17 123 42M27 72 46 97"/>
            <g class="point">
              <circle cx="75" cy="7" r="4.1"/><circle cx="104" cy="17" r="4.1"/><circle cx="123" cy="42" r="4.1"/><circle cx="123" cy="72" r="4.1"/><circle cx="104" cy="97" r="4.1"/>
              <circle cx="75" cy="107" r="4.1"/><circle cx="46" cy="97" r="4.1"/><circle cx="27" cy="72" r="4.1"/><circle cx="27" cy="42" r="4.1"/><circle cx="46" cy="17" r="4.1"/>
            </g>
          </svg>
        </div>
      </article>
    </section>
    <section class="background" id="experience">
      <div class="section-title"><h2>Background</h2><a href="{{ '/experience/' | relative_url }}">Experience &rarr;</a></div>
      <p>I joined Microsoft in Beijing in 2021 and moved to Vancouver in 2024. In Beijing I worked on switch qualification and built GPU and InfiniBand telemetry for <a href="https://github.com/Azure/Moneo">Moneo</a>.</p>
      <p>Before Microsoft, I studied <a href="https://opg.optica.org/abstract.cfm?uri=PSC-2021-W1B.3">routing and spectrum allocation in optical networks</a> at Nagoya University (M.Eng., 2021). I received my B.Sc. from Xi’an University of Technology in 2019.</p>
    </section>
    <footer><a href="mailto:ryoyukiyang@outlook.com">ryoyukiyang@outlook.com</a><a href="#top">Back to top &uarr;</a></footer>
  </main>
</div>
