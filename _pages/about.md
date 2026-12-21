---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Hi, nice to meet you!

I am Botao Yu (余博涛), a fourth-year PhD student at [The Ohio State University](https://www.osu.edu/) and a member of the [OSU NLP Group](https://github.com/OSU-NLP-Group), fortunately advised by Prof. [Huan Sun](http://web.cse.ohio-state.edu/~sun.397/).

My research interest is **building reliable and generalizable LLM agents**, especially on agentic frameworks, task and synthetic data construction, and systematic evaluation. I use challenging domains, such as chemistry, scientific discovery, and web browsing, to identify agents' failure modes and develop solutions that transfer across applications.

I also have experience in natural language processing, information extraction, and music understanding and generation, which provides me with diverse perspectives and transferable skills for tackling new research challenges.

🚀 Actively seeking a **research internship for summer 2027** on LLM agents: frameworks, data, training, evaluation, and applications to scientific discovery. Feel free to reach out via email!


# 🌟 Featured Projects

<div id="highlight-projects">
  <div class="project-card">
    <div class="project-image">
      <img src="/images/projects/saga.png" alt="SAGA" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
      <div class="project-placeholder">SAGA</div>
    </div>
    <div class="project-content">
      <h3>SAGA</h3>
      <div class="project-description">
        SAGA, a generalist agentic framework that automates objective planning for scientific discovery. SAGA employs a bi-level architecture where an outer loop of LLM agents proposes new objectives and analyzes optimization outcomes, while an inner loop performs solution optimization. Applied across antibiotic design, material design, DNA sequence design, and chemical process design, demonstrating how agents can systematically explore objective spaces.
      </div>
      <div class="project-links">
        <a href="#pub-saga" class="project-btn">Publication</a>
        <a href="https://arxiv.org/abs/2512.21782" class="project-btn">Paper</a>
      </div>
    </div>
  </div>

  <div class="project-card">
    <div class="project-image">
      <img src="/images/projects/chemtoolagent.png" alt="ChemToolAgent" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
      <div class="project-placeholder">ChemToolAgent</div>
    </div>
    <div class="project-content">
      <h3>ChemToolAgent</h3>
      <div class="project-description">
        A systematic investigation into tool-augmented language agents. Using chemistry as a testbed, ChemToolAgent reveals fundamental insights about when and how tools help agents: tools don't always improve performance and can introduce new error modes; whether tools help depends on specific tasks. We also release ChemMCP, an MCP-compatible toolkit for easily building chemistry co-scientists.
      </div>
      <div class="project-links">
        <a href="#pub-chemtoolagent" class="project-btn">Publication</a>
        <a href="https://arxiv.org/abs/2411.07228" class="project-btn">Paper</a>
        <a href="https://osu-nlp-group.github.io/ChemToolAgent/" class="project-btn">Page</a>
        <a href="https://github.com/OSU-NLP-Group/ChemToolAgent" class="project-btn">Code</a>
        <a href="https://osu-nlp-group.github.io/ChemMCP/" class="project-btn">ChemMCP (MCP toolkit)</a>
      </div>
    </div>
  </div>

  <div class="project-card">
    <div class="project-image">
      <img src="/images/projects/m2w2.png" alt="Mind2Web 2" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
      <div class="project-placeholder">Mind2Web 2</div>
    </div>
    <div class="project-content">
      <h3>Mind2Web 2</h3>
      <div class="project-description">
        A benchmark for evaluating agents on realistic, long-horizon agentic search tasks with agent-as-a-judge methodology. Comprises 130 high-quality tasks requiring real-time web browsing and extensive information synthesis, advancing rigorous evaluation of complex agentic systems beyond simple task completion metrics.
      </div>
      <div class="project-links">
        <a href="#pub-m2w2" class="project-btn">Publication</a>
        <a href="https://arxiv.org/abs/2506.21506" class="project-btn">Paper</a>
        <a href="https://osu-nlp-group.github.io/Mind2Web-2/" class="project-btn">Page</a>
        <a href="https://huggingface.co/datasets/osunlp/Mind2Web-2" class="project-btn">Dataset</a>
        <a href="https://osu-nlp-group.github.io/Mind2Web-2/#leaderboard" class="project-btn">Leaderboard</a>
        <a href="https://github.com/OSU-NLP-Group/Mind2Web-2" class="project-btn">Code</a>
      </div>
    </div>
  </div>

  <div class="project-card">
    <div class="project-image">
      <img src="/images/projects/llasmol.png" alt="LlaSMol" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
      <div class="project-placeholder">LlaSMol</div>
    </div>
    <div class="project-content">
      <h3>LlaSMol</h3>
      <div class="project-description">
        Investigating how to adapt LLMs to specialized domains through high-quality instruction tuning. LlaSMol demonstrates that careful data curation and task diversity matter more than scale—insights that generalize beyond chemistry to other domain adaptation challenges in building capable language agents.
      </div>
      <div class="project-links">
        <a href="#pub-llasmol" class="project-btn">Publication</a>
        <a href="https://arxiv.org/abs/2402.09391" class="project-btn">Paper</a>
        <a href="https://osu-nlp-group.github.io/LLM4Chem/" class="project-btn">Page</a>
        <a href="https://huggingface.co/datasets/osunlp/SMolInstruct" class="project-btn">Dataset</a>
        <a href="https://huggingface.co/osunlp/LlaSMol-Mistral-7B" class="project-btn">Model</a>
        <a href="https://github.com/OSU-NLP-Group/LLM4Chem" class="project-btn">Code</a>
        <a href="https://github.com/btyu/btyu.github.io/blob/main/static/poster/llasmol_poster.pdf" class="project-btn">Poster</a>
      </div>
    </div>
  </div>
</div>

# 🔥 News
<div id="news-list" markdown="1">

- 2026.12: Our paper [FREA](#pub-frea), a multi-source expert benchmark for reaction feasibility verification, is accepted to ICLR 2027 🎉.
- 2026.12: Our paper [Hygieia](#pub-hygieia), a multi-modal agent for rare disease diagnosis and risk gene prioritization, is accepted to npj Digital Medicine 🎉.
- 2026.10: Check out our new preprint [MoLRSI](#pub-molrsi), a recursive self-improving AI agent for molecular discovery.
- 2026.09: Our paper [PhenoAIR](#pub-phenoair) on agentic mechanism of action prediction from Cell Painting profiles is accepted to NeurIPS 2026 🎉.
- 2026.09: Our paper [SAGA](#pub-saga) is accepted to Nature Machine Intelligence 🎉.
- 2026.01: Our paper [Holistic Agent Leaderboard (HAL)](#pub-hal) is accepted to ICLR 2026 🎉.
- 2025.12: Check out our new preprint [SAGA](#pub-saga), an autonomous agent framework that automates objective function design for scientific discovery through a bi-level architecture.
- 2025.12: Check out our new preprint [Scientific Discovery Evaluation (SDE)](#pub-sde), a scenario-grounded benchmark for evaluating LLMs in scientific discovery across biology, chemistry, materials, and physics.
- 2025.10: Check out our new preprint [Holistic Agent Leaderboard (HAL)](#pub-hal), addressing key challenges in AI agent evaluation through standardized evaluation harness and three-dimensional analysis across models, scaffolds, and benchmarks.
- 2025.10: Our paper [AutoSDT](#pub-autosdt) got the best paper award at the LLM for Scientific Discovery workshop @ COLM 2025 🎉🏆.
- 2025.09: Our paper [Mind2Web 2](#pub-m2w2) is accepted to NeurIPS 2025 🎉.
- 2025.09: Our paper [LARC](#pub-larc) is accepted to AIAS 2025 and selected as the best paper award 🎉🏆.
- 2025.09: Check out our new preprint [LARC](#pub-larc), an agentic framework for constrained retrosynthesis planning.
- 2025.08: Our paper [AutoSDT](#pub-autosdt) is accepted to EMNLP 2025 🎉.
- 2025.06: Check out our new preprint [Mind2Web 2](#pub-m2w2), a benchmark for evaluating agentic search with agent-as-a-judge.
- 2025.06: Check out our new preprint [AutoSDT](#pub-autosdt), an automated pipeline for generating high-quality scientific coding tasks.
- 2025.06: Check out 🛠️[ChemMCP](https://osu-nlp-group.github.io/ChemMCP/), our newly released, MCP-compatible chemistry toolkit for LLMs and AI assistants. Let's build it together!
- 2025.05: Check out our new preprint [Topic Association Analysis](#pub-taa), where we investigated why LLMs misclassify benign comments as toxic from the topic association bias perspective.
- 2025.05: Our paper [MMMU-Pro](#pub-mmmupro) is accepted to ACL 2025.
- 2025.03: Our ChemAgent is now renamed to [ChemToolAgent](#pub-chemtoolagent). Check out our new version with more experimental results at [arXiv](https://arxiv.org/abs/2411.07228).
- 2025.01: Our paper [ChemAgent](#pub-chemtoolagent) is accepted to NAACL 2025 Findings.
- 2025.01: Our paper [ScienceAgentBench](#pub-scienceagentbench) is accepted to ICLR 2025.
- 2024.11: Please check out our new preprint [ChemAgent](#pub-chemtoolagent), an enhanced chemistry agent and its performance on various chemistry problems.
- 2024.10: Please check out our new preprint [ScienceAgentBench](#pub-scienceagentbench), a benchmark to assess language models in scientific tasks.
- 2024.09: Check out our new preprint [MMMU-Pro](#pub-mmmupro), an enhanced version of [MMMU](#pub-mmmu) featuring full-vision evaluation.
- 2024.07: Our paper [LlaSMol](#pub-llasmol) is accepted to COLM 2024 🎉!
- 2024.05: Our paper [MMMU](#pub-mmmu) is selected as Oral (0.8%) and nominated for best paper (24 in total) at CVPR 2024 🎊!
- 2024.02: Please check out our preprint [LlaSMol](#pub-llasmol), where we propose an awesome chemistry task instruction tuning dataset and a series of chemistry LLMs.
- 2023.08: Arrived at Columbus. My PhD journey officially starts 😋!
- 2023.05: Please check out our preprint [MuseCoco](#pub-musecoco), a text-to-music generation system.
- 2022.09: Our paper [Museformer](#pub-museformer) is accepted to NeurIPS 2022 🎉!

</div>

<button id="news-toggle" class="news-toggle-btn">Show all news ▼</button>

<h1 id="-publications">📝 <span id="publications-title">Selected Publications</span></h1>

<div class="keyword-buttons">
  <button class="keyword-btn" data-keyword="all">All</button>
  <button class="keyword-btn" data-keyword="agent">Agent</button>
  <button class="keyword-btn" data-keyword="evaluation">Evaluation</button>
  <button class="keyword-btn" data-keyword="ai-science">AI for Science</button>
  <button class="keyword-btn" data-keyword="multimodal">Multimodal</button>
  <button class="keyword-btn" data-keyword="ai-music">AI Music</button>
  <label class="selected-toggle-label">
    <span id="toggle-selected-text" class="toggle-text active">Selected</span>
    <span class="switch">
      <input type="checkbox" id="showAllToggle">
      <span class="slider"></span>
    </span>
    <span id="toggle-all-text" class="toggle-text">All</span>
  </label>
</div>

<div id="no-publications-message">There is no such publication.</div>

<div id="publications">
  <ul>

    <span class='anchor' id='pub-molrsi'></span>
    <li class="publication" data-keywords="agent ai-science">
      <h3>[Preprint 2026] MoLRSI: A Recursive Self-Improving AI agent for Molecular Discovery</h3>
      <div class="authors">Yikun Zhang, Xiwei Cheng, Mingze Yuan, Yu Zhang, Brian Shim, Aarti Krishnan, Daniel Rosen, Kunyang Sun, Yingze Wang, Zhenfeng Deng, <strong>Botao Yu</strong>, Bingxu Liu, David Liu, Tianyu Liu, Yuanqi Du, Nir Hacohen, James J. Collins, Wengong Jin</div>
      <div class="description">MoLRSI, an AI agent for molecular discovery that optimizes workflows and model architectures with persistent cross-task memory, recursively improving its own search policy. It improves the experimental hit rate in antibiotic discovery and yields experimentally validated binders in peptide-MHC design.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2610.39714">Paper</a>
      </div>
    </li>

    <span class='anchor' id='pub-frea'></span>
    <li class="publication" data-selected="true" data-keywords="evaluation ai-science">
      <h3>[ICLR 2027] FREA: A Multi-Source Expert Benchmark for Reaction Feasibility Verification</h3>
      <div class="authors"><strong>Botao Yu</strong>, Bo Zhou*, Daniel Adu-Ampratwum*, Frazier N. Baker, Ziru Chen, Reza Averly, Ye Liu, Wenhao Gao, Xia Ning, Huan Sun (* equal contribution)</div>
      <div class="description">FREA, an expert-labeled benchmark that tests whether reaction feasibility verifiers, including LLMs and forward models, agree with chemists across different candidate sources.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2610.06614">Paper</a>
      </div>
    </li>

    <span class='anchor' id='pub-phenoair'></span>
    <li class="publication" data-keywords="agent ai-science">
      <h3>[NeurIPS 2026] From Retrieval to Reasoning: Agentic Mechanism Prediction from Cell Painting Profiles</h3>
      <div class="authors">Jiayuan Chen, <strong>Botao Yu</strong>, Tianyu Liu, Thai-Hoang Pham, Meng Wu, Ping Zhang</div>
      <div class="description">A multi-agent framework that predicts mechanism of action from Cell Painting profiles by reasoning over retrieved neighbors as uncertain evidence, instead of directly trusting nearest-neighbor matches.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2609.36406">Paper</a>
      </div>
    </li>

    <span class='anchor' id='pub-sciagentarena'></span>
    <li class="publication" data-keywords="agent evaluation ai-science">
      <h3>[Preprint 2026] Benchmarking AI Agents for Addressing Scientific Challenges Across Scales</h3>
      <div class="authors">Tianyu Liu, Allen Xin Wang, Antonia Panescu, Lisa Xinyi Chen, Wenxin Long, Xinyu Wei, Yueqian Jing, Ziyao Zeng, Jihang Chen, Sihan Jiang, Ziqing Wang, Siyi Gu, Siyu Chen, Xinyang Hu, Haoran Shao, Leqi Xu, Wangjie Zheng, Zhiyuan Cao, Ada Fang, <strong>Botao Yu</strong>, Kunyang Sun, Rex Ying, Arman Cohan, Qingyu Chen, Lingzhou Xue, Kaize Ding, Yuanqi Du, Wengong Jin, Zhuoran Yang, Marinka Zitnik, James Zou, Hua Xu, Hongyu Zhao</div>
      <div class="description">SciAgentArena, an interactive benchmark of ~200 real-world research tasks across scientific domains. Current agents handle well-specified data analysis but struggle with novel insights and open-ended exploration.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2606.12736">Paper</a>
        <a href="https://sciagentarena.github.io/">Page</a>
      </div>
    </li>

    <span class='anchor' id='pub-armor'></span>
    <li class="publication" data-keywords="agent ai-science">
      <h3>[Preprint 2026] ARMOR: An Agentic Framework for Reaction Feasibility Prediction via Adaptive Utility-aware Multi-tool Reasoning</h3>
      <div class="authors">Ye Liu, <strong>Botao Yu</strong>, Xinyi Ling, Daniel Adu-Ampratwum, Xia Ning</div>
      <div class="description">An agentic framework that combines multiple chemistry tools for reaction feasibility prediction by modeling each tool's utility and resolving conflicts between their predictions.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2605.07103">Paper</a>
      </div>
    </li>

    <span class='anchor' id='pub-hygieia'></span>
    <li class="publication" data-keywords="agent ai-science">
      <h3>[npj Digital Medicine 2026] A Versatile AI Agent for Rare Disease Diagnosis and Risk Gene Prioritization</h3>
      <div class="authors">Tianyu Liu, Wangjie Zheng, Rui Yang, Benny Kai Guo Loo, Hui Zhang, Jeffries Lauran, Jianlei Gu, <strong>Botao Yu</strong>, Weihao Xuan, Kexin Huang, Nan Liu, James Zou, Yonghui Jiang, Hua Xu, Hongyu Zhao</div>
      <div class="description">Hygieia, a multi-modal agent that integrates phenotypes, genetics, and clinical records for rare disease diagnosis and risk gene prioritization, outperforming physicians in expert-validated studies.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2605.06226">Paper</a>
      </div>
    </li>

    <span class='anchor' id='pub-mmorf'></span>
    <li class="publication" data-keywords="agent ai-science">
      <h3>[Preprint 2026] MMORF: A Multi-agent Framework for Designing Multi-objective Retrosynthesis Planning Systems</h3>
      <div class="authors">Frazier N. Baker, Trieu Nguyen, Reza Averly, <strong>Botao Yu</strong>, Daniel Adu-Ampratwum, Huan Sun, Xia Ning</div>
      <div class="description">A modular framework for building and comparing multi-agent systems for multi-objective retrosynthesis planning that balances quality, safety, and cost.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2604.05075">Paper</a>
      </div>
    </li>

    <span class='anchor' id='pub-saga'></span>
    <li class="publication" data-selected="true" data-keywords="agent ai-science">
      <h3>[Nature Machine Intelligence 2026] Accelerating Scientific Discovery with Autonomous Goal-evolving Agents</h3>
      <div class="authors">Yuanqi Du*, <strong>Botao Yu</strong>*, Tianyu Liu*, Tony Shen*, Junwu Chen*, Jan G. Rittig*, Kunyang Sun*, Yikun Zhang*, Zhangde Song, Bo Zhou, Cassandra Masschelein, Yingze Wang, Haorui Wang, Haojun Jia, Chao Zhang, Hongyu Zhao, Martin Ester, Teresa Head-Gordon, Carla P. Gomes, Huan Sun, Chenru Duan, Philippe Schwaller, Wengong Jin (* equal contribution)</div>
      <div class="description">SAGA, an agentic framework that automates objective design for scientific discovery: LLM agents iteratively propose and refine objectives while an inner loop optimizes solutions against them.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2512.21782">Paper</a>
      </div>
    </li>

    <span class='anchor' id='pub-sde'></span>
    <li class="publication" data-selected="true" data-keywords="agent evaluation ai-science">
      <h3>[Preprint 2025] Evaluating Large Language Models in Scientific Discovery</h3>
      <div class="authors">Zhangde Song*, Jieyu Lu*, Yuanqi Du*, <strong>Botao Yu</strong>*, Thomas M. Pruyn*, Yue Huang*, Kehan Guo*, Xiuzhe Luo*, Yuanhao Qu*, Yi Qu, Yinkai Wang, Haorui Wang, Jeff Guo, Jingru Gan, Parshin Shojaee, Di Luo, Andres M Bran, Gen Li, Qiyuan Zhao, Shao-Xiong Lennon Luo, Yuxuan Zhang, Xiang Zou, Wanru Zhao, Yifan F. Zhang, Wucheng Zhang, Shunan Zheng, Saiyang Zhang, Sartaaj Takrim Khan, Mahyar Rajabi-Kochi, Samantha Paradi-Maropakis, Tony Baltoiu, Fengyu Xie, Tianyang Chen, Kexin Huang, Weiliang Luo, Meijing Fang, Xin Yang, Lixue Cheng, Jiajun He, Soha Hassoun, Xiangliang Zhang, Wei Wang, Chandan K. Reddy, Chao Zhang, Zhiling Zheng, Mengdi Wang, Le Cong, Carla P. Gomes, Chang-Yu Hsieh, Aditya Nandy, Philippe Schwaller, Heather J. Kulik, Haojun Jia, Huan Sun, Seyed Mohamad Moosavi, Chenru Duan (* equal contribution)</div>
      <div class="description">A scenario-grounded benchmark that evaluates LLMs on scientific discovery across biology, chemistry, materials, and physics, at both the question level and the research-project level.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2512.15567">Paper</a>
        <a href="https://github.com/HowieHwong/sde-harness">SDE Evaluation Framework</a>
      </div>
    </li>

    <span class='anchor' id='pub-hal'></span>
    <li class="publication" data-keywords="agent evaluation">
      <h3>[ICLR 2026] Holistic Agent Leaderboard: The Missing Infrastructure for AI Agent Evaluation</h3>
      <div class="authors">Sayash Kapoor, Benedikt Stroebl, Peter Kirgis, Nitya Nadgir, Zachary S Siegel, Boyi Wei, Tianci Xue, Ziru Chen, Felix Chen, Saiteja Utpala, Franck Ndzomga, Dheeraj Oruganty, Sophie Luskin, Kangheng Liu, <strong>Botao Yu</strong>, Amit Arora, Dongyoon Hahm, Harsh Trivedi, Huan Sun, Juyong Lee, Tengjun Jin, Yifan Mai, Yifei Zhou, Yuxuan Zhu, Rishi Bommasani, Daniel Kang, Dawn Song, Peter Henderson, Yu Su, Percy Liang, Arvind Narayanan</div>
      <div class="description">A standardized infrastructure for AI agent evaluation, with a parallel evaluation harness and three-dimensional analysis across models, scaffolds, and benchmarks.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2510.11977">Paper</a>
        <a href="https://hal.cs.princeton.edu/">Page</a>
        <a href="https://github.com/princeton-pli/hal-harness">Code</a>
      </div>
    </li>

    <span class='anchor' id='pub-larc'></span>
    <li class="publication" data-selected="true" data-keywords="agent ai-science">
      <h3>[AIAS 2025] LARC: Towards Human-level Constrained Retrosynthesis Planning through an Agentic Framework</h3>
      <div class="award">🏆 Best Paper Award at AIAS 2025</div>
      <div class="authors">Frazier N. Baker, Daniel Adu-Ampratwum, Reza Averly, <strong>Botao Yu</strong>, Huan Sun, Xia Ning</div>
      <div class="description">The first LLM-based agentic framework for constrained retrosynthesis planning, which uses tool-grounded agentic feedback to evaluate constraints during route generation.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2508.11860">Paper</a>
        <a href="https://github.com/ninglab/LARC">Code</a>
      </div>
    </li>

    <span class='anchor' id='pub-m2w2'></span>
    <li class="publication" data-selected="true" data-keywords="agent evaluation multimodal">
      <h3>[NeurIPS 2025] Mind2Web 2: Evaluating Agentic Search with Agent-as-a-Judge</h3>
      <div class="authors">Boyu Gou*, Zanming Huang*, Yuting Ning*, Yu Gu, Michael Lin, Weijian Qi, Andrei Kopanev, <strong>Botao Yu</strong>, Bernal Jiménez Gutiérrez, Yiheng Shu, Chan Hee Song, Jiaman Wu, Shijie Chen, Hanane Nour Moussa, Tianshu Zhang, Jian Xie, Yifei Li, Tianci Xue, Zeyi Liao, Kai Zhang, Boyuan Zheng, Zhaowei Cai, Viktor Rozgic, Morteza Ziyadi, Huan Sun, Yu Su (* equal contribution)</div>
      <div class="description">A benchmark of 130 realistic, long-horizon agentic search tasks that require real-time web browsing and information synthesis, evaluated with agent-as-a-judge.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2506.21506">Paper</a>
        <a href="https://osu-nlp-group.github.io/Mind2Web-2/">Page</a>
        <a href="https://huggingface.co/datasets/osunlp/Mind2Web-2">Dataset</a>
        <a href="https://osu-nlp-group.github.io/Mind2Web-2/#leaderboard">Leaderboard</a>
        <a href="https://github.com/OSU-NLP-Group/Mind2Web-2">Code</a>
      </div>
    </li>
    
    <span class='anchor' id='pub-autosdt'></span>
    <li class="publication" data-selected="true" data-keywords="agent ai-science">
      <h3>[EMNLP 2025] AutoSDT: Scaling Data-Driven Discovery Tasks Toward Open Co-Scientists</h3>
      <div class="award">🏆 Best Paper Award at the LLM for Scientific Discovery workshop @ COLM 2025</div>
      <div class="authors">Yifei Li*, Hanane Nour Moussa*, Ziru Chen, Shijie Chen, <strong>Botao Yu</strong>, Mingyi Xue, Benjamin Burns, Tzu-Yao Chiu, Vishal Dey, Zitong Lu, Chen Wei, Qianheng Zhang, Tianyu Zhang, Song Gao, Xuhui Huang, Xia Ning, Nesreen K. Ahmed, Ali Payani, Huan Sun (* equal contribution)</div>
      <div class="description">An automated pipeline that collects scientific coding tasks from real-world data-driven workflows, yielding AutoSDT-5K, the largest open dataset of its kind for training AI co-scientists.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2506.08140">Paper</a>
        <a href="https://osu-nlp-group.github.io/AutoSDT/">Page</a>
        <a href="https://huggingface.co/datasets/osunlp/AutoSDT-5K">Dataset</a>
        <a href="https://github.com/OSU-NLP-Group/AutoSDT">Code</a>
      </div>
    </li>

    <span class='anchor' id='pub-taa'></span>
    <li class="publication" data-keywords="">
      <h3>[Preprint 2025] Probing Association Biases in LLM Moderation Over-Sensitivity</h3>
      <div class="authors">Yuxin Wang, <strong>Botao Yu</strong>, Ivory Yang, Saeed Hassanpour, Soroush Vosoughi</div>
      <div class="description">Shows that LLMs over-flag benign comments as toxic partly due to topic-level association biases, not just offensive keywords.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2505.23914">Paper</a>
      </div>
    </li>

    <span class='anchor' id='pub-chemtoolagent'></span>
    <li class="publication" data-selected="true" data-keywords="agent ai-science">
      <h3>[NAACL 2025 Findings] ChemToolAgent: The Impact of Tools on Language Agents for Chemistry Problem Solving</h3>
      <div class="authors"><strong>Botao Yu</strong>, Frazier N. Baker*, Ziru Chen*, Garrett Herb, Boyu Gou, Daniel Adu-Ampratwum, Xia Ning, Huan Sun (* equal contribution)</div>
      <div class="description">A systematic study of when tools help language agents, using chemistry as a testbed: tools do not always help and can introduce new error modes. We also release ChemMCP, an MCP-compatible chemistry toolkit.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2411.07228">Paper</a>
        <a href="https://osu-nlp-group.github.io/ChemToolAgent/">Page</a>
        <a href="https://github.com/OSU-NLP-Group/ChemToolAgent">Code</a>
        <a href="https://osu-nlp-group.github.io/ChemMCP/" class="project-btn">ChemMCP (MCP toolkit)</a>
      </div>
    </li>

    <span class='anchor' id='pub-scienceagentbench'></span>
    <li class="publication" data-selected="true" data-keywords="agent evaluation ai-science">
      <h3>[ICLR 2025] ScienceAgentBench: Toward Rigorous Assessment of Language Agents for Data-Driven Scientific Discovery</h3>
      <div class="authors">Ziru Chen, Shijie Chen, Yuting Ning, Qianheng Zhang, Boshi Wang, <strong>Botao Yu</strong>, Yifei Li, Zeyi Liao, Chen Wei, Zitong Lu, Vishal Dey, Mingyi Xue, Frazier N. Baker, Benjamin Burns, Daniel Adu-Ampratwum, Xuhui Huang, Xia Ning, Song Gao, Yu Su, Huan Sun</div>
      <div class="description">A benchmark of 102 expert-validated tasks extracted from peer-reviewed publications for rigorously assessing language agents in data-driven scientific discovery.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2410.05080">Paper</a>
        <a href="https://osu-nlp-group.github.io/ScienceAgentBench/">Page</a>
        <a href="https://huggingface.co/datasets/osunlp/ScienceAgentBench">Benchmark</a>
        <a href="https://github.com/OSU-NLP-Group/ScienceAgentBench">Code</a>
      </div>
    </li>

    <span class='anchor' id='pub-mmmupro'></span>
    <li class="publication" data-selected="true" data-keywords="evaluation multimodal">
      <h3>[ACL 2025] MMMU-Pro: A More Robust Multi-discipline Multimodal Understanding Benchmark</h3>
      <div class="authors">Xiang Yue*, Tianyu Zheng*, Yuansheng Ni*, Yubo Wang, Kai Zhang, Shengbang Tong, Yuxuan Sun, Ming Yin, <strong>Botao Yu</strong>, Ge Zhang, Huan Sun, Yu Su, Wenhu Chen, Graham Neubig (* equal contribution)</div>
      <div class="description">A more robust version of MMMU featuring full-vision evaluation for multi-discipline multimodal understanding.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2409.02813">Paper</a>
        <a href="https://mmmu-benchmark.github.io/#leaderboard">Page</a>
        <a href="https://huggingface.co/datasets/MMMU/MMMU_Pro">Dataset</a>
      </div>
    </li>

    <span class='anchor' id='pub-llasmol'></span>
    <li class="publication" data-selected="true" data-keywords="evaluation ai-science">
      <h3>[COLM 2024] LlaSMol: Advancing Large Language Models for Chemistry with a Large-Scale, Comprehensive, High-Quality Instruction Tuning Dataset</h3>
      <div class="authors"><strong>Botao Yu</strong>, Frazier N. Baker*, Ziqi Chen*, Xia Ning, Huan Sun (* equal contribution)</div>
      <div class="description">SMolInstruct, a large-scale, high-quality instruction tuning dataset for chemistry, and LlaSMol models trained on it that significantly outperform GPT-4 and Claude-3-Opus on chemistry tasks.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2402.09391">Paper</a>
        <a href="https://osu-nlp-group.github.io/LLM4Chem/">Page</a>
        <a href="https://huggingface.co/datasets/osunlp/SMolInstruct">Dataset</a>
        <a href="https://huggingface.co/osunlp/LlaSMol-Mistral-7B">Model</a>
        <a href="https://github.com/OSU-NLP-Group/LLM4Chem">Code</a>
        <a href="https://github.com/btyu/btyu.github.io/blob/main/static/poster/llasmol_poster.pdf">Poster</a>
      </div>
    </li>

    <span class='anchor' id='pub-mmmu'></span>
    <li class="publication" data-selected="true" data-keywords="evaluation multimodal">
      <h3>[CVPR 2024 Oral] MMMU: A Massive Multi-discipline Multimodal Understanding and Reasoning Benchmark for Expert AGI</h3>
      <div class="authors">Xiang Yue*, Yuansheng Ni*, Kai Zhang*, Tianyu Zheng*, Ruoqi Liu, Ge Zhang, Samuel Stevens, Dongfu Jiang, Weiming Ren, Yuxuan Sun, Cong Wei, <strong>Botao Yu</strong>, Ruibin Yuan, Renliang Sun, Ming Yin, Boyuan Zheng, Zhenzhu Yang, Yibo Liu, Wenhao Huang, Huan Sun*, Yu Su*, Wenhu Chen* (* core contributors)</div>
      <div class="description">A massive multi-discipline multimodal understanding and reasoning benchmark for expert AGI.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2311.16502">Paper</a>
        <a href="https://mmmu-benchmark.github.io">Page</a>
        <a href="https://huggingface.co/datasets/MMMU/MMMU">Dataset</a>
        <a href="https://github.com/MMMU-Benchmark/MMMU">Code</a>
      </div>
    </li>

    <span class='anchor' id='pub-musecoco'></span>
    <li class="publication" data-selected="true" data-keywords="ai-music">
      <h3>[Preprint 2023] MuseCoco: Generating Symbolic Music from Text</h3>
      <div class="authors">Peiling Lu*, Xin Xu*, Chenfei Kang*, <strong>Botao Yu</strong>*, Chengyi Xing*, Xu Tan, Jiang Bian (* equal contribution)</div>
      <div class="description">A two-stage text-to-music generation system for creating symbolic music from textual descriptions.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2306.00110">Paper</a>
        <a href="https://ai-muzic.github.io/musecoco">Page</a>
        <a href="https://github.com/microsoft/muzic/tree/main/musecoco">Code</a>
      </div>
    </li>

    <li class="publication" data-keywords="ai-music">
      <h3>[Preprint 2023] EmoGen: Eliminating Subjective Bias in Emotional Music Generation</h3>
      <div class="authors">Chenfei Kang, Peiling Lu, <strong>Botao Yu</strong>, Xu Tan, Wei Ye, Shikun Zhang, Jiang Bian</div>
      <div class="description">A method for generating emotional music while eliminating subjective bias in emotion labels.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2307.01229">Paper</a>
        <a href="https://ai-muzic.github.io/emogen">Page</a>
        <a href="https://github.com/microsoft/muzic/tree/main/emogen">Code</a>
      </div>
    </li>

    <span class='anchor' id='pub-museformer'></span>
    <li class="publication" data-selected="true" data-keywords="ai-music">
      <h3>[NeurIPS 2022] Museformer: Transformer with Fine- and Coarse-Grained Attention for Music Generation</h3>
      <div class="authors"><strong>Botao Yu</strong>, Peiling Lu, Rui Wang, Wei Hu, Xu Tan, Wei Ye, Shikun Zhang, Tao Qin, Tie-Yan Liu</div>
      <div class="description">A Transformer with fine- and coarse-grained attention for modeling the structures of long music sequences.</div>
      <div class="links">
        <a href="https://openreview.net/forum?id=GFiqdZOm-Ei">Paper</a>
        <a href="https://ai-muzic.github.io/museformer">Page</a>
        <a href="https://github.com/microsoft/muzic/tree/main/museformer">Code</a>
        <a href="https://github.com/btyu/btyu.github.io/blob/main/static/poster/museformer_poster.pdf">Poster</a>
      </div>
    </li>

    <li class="publication" data-keywords="ai-music">
      <h3>[ISMIR 2022] MeloForm: Generating Melody with Musical Form Based on Expert Systems and Neural Networks</h3>
      <div class="authors">Peiling Lu, Xu Tan, <strong>Botao Yu</strong>, Tao Qin, Sheng Zhao, Tie-Yan Liu</div>
      <div class="description">A melody generation system that combines expert systems and neural networks to follow given musical forms.</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2208.14345">Paper</a>
        <a href="https://ai-muzic.github.io/meloform">Page</a>
        <a href="https://github.com/microsoft/muzic/tree/main/meloform">Code</a>
      </div>
    </li>

    <li class="publication" data-keywords="">
      <h3>[EMNLP 2021] Knowing False Negatives: An Adversarial Training Method for Distantly Supervised Relation Extraction</h3>
      <div class="authors">Kailong Hao, <strong>Botao Yu</strong>, Wei Hu</div>
      <div class="description">An adversarial training method that improves distantly supervised relation extraction by addressing false negatives.</div>
      <div class="links">
        <a href="https://aclanthology.org/2021.emnlp-main.761">Paper</a>
        <a href="https://github.com/nju-websoft/fan">Code</a>
      </div>
    </li>

    <li class="publication" data-keywords="">
      <h3>[APWeb-WAIM 2020] Joint Reasoning of Events, Participants and Locations for Plot Relation Recognition</h3>
      <div class="authors">Shengguang Qiu, <strong>Botao Yu</strong>, Lei Qian, Qiang Guo, Wei Hu</div>
      <div class="description">A method for recognizing plot relations by jointly reasoning about events, participants, and locations in narratives.</div>
      <div class="links">
        <a href="https://link.springer.com/chapter/10.1007/978-3-030-60259-8_51">Paper</a>
      </div>
    </li>
  </ul>
</div>


# 👨🏻‍💻 Internship
- Research intern @ Microsoft Research New England

  2026.05 - 2026.08 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Cambridge, Massachusetts, USA

  Worked with [Yuanqi Du](https://yuanqidu.github.io/) on AI scientist agents.

- Research intern @ Microsoft Research Asia (微软亚洲研究院)
  
  2021.04 - 2022.03 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Beijing, China

  Worked with [Xu Tan](https://tan-xu.github.io/), Peiling Lu, and Rui Wang on music generation in the [Muzic](https://github.com/microsoft/muzic) project.


# 💻 Service

- 2026: Student helper for [AI Scientist Summer Workshop](https://ai-scientist-workshop.github.io/); Reviewer for COLM 2026, COLM 2026 LM4Sci Workshop, ARR 2026 (Oct.), ICLR 2027
- 2025: Reviewer for ARR 2025 (Feb., May, July, Oct.), COLM 2025, NeurIPS 2025 SEA Workshop, ICLR 2026
- 2024: Reviewer for ICLR 2025, ARR 2024 (Dec.), AAAI 2025 AI4Research Workshop


<div id="education-section" markdown="1">

<h1 id="-education">📖 Education</h1>

- PhD student in Computer Science and Engineering @ The Ohio State University

  2023.08 - Now &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Columbus, Ohio, USA

  Member of [OSU NLP Group](https://github.com/OSU-NLP-Group), advised by Prof. [Huan Sun](http://web.cse.ohio-state.edu/~sun.397/).

- Master's student in Computer Science @ Nanjing University (南京大学)

  2019.09 - 2023.06 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Nanjing, Jiangsu, China

  Member of [NJU Websoft Group](http://ws.nju.edu.cn/wiki/), advised by Prof. [Wei Hu](http://ws.nju.edu.cn/~whu).

- Undergraduate student in Software Engineering @ Dalian University of Technology (大连理工大学)

  2015.09 - 2019.06 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Dalian, Liaoning, China

- High school student @ The High School Attached To Hunan Normal University (湖南师大附中)

  2012.09 - 2015.06 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Changsha, Hunan, China

</div>

<div class="micro-text">Psst! 🔍 Kudos on your keen eye! Didn't expect anyone to notice this microscopic text. Since you've ventured this far, fancy embarking on a friendship adventure?</div>

*Last updated: December 20, 2026*

<style>
  #publications ul {
    list-style-type: none;
    padding: 0;
  }

  #publications li {
    background-color: #f8f9fa;
    border: 1px solid #e9ecef;
    border-radius: 8px;
    padding: 15px;
    margin-bottom: 15px;
    transition: box-shadow 0.3s ease;
  }

  #publications li:hover {
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  }

  #publications h3 {
    margin-top: 0;
    margin-bottom: 5px;
    color: #333;
  }

  .authors {
    margin-bottom: 5px;
    font-style: italic;
    color: #555;
  }

  .description {
    margin-bottom: 15px;
  }

  .links {
    margin-top: 10px;
  }

  .links a {
    display: inline-block;
    margin-right: 10px;
    margin-bottom: 5px;
    padding: 5px 10px;
    background-color: #e0e0e0;
    color: #333;
    text-decoration: none !important;
    border-radius: 4px;
    transition: background-color 0.3s ease;
    border: none;
    cursor: pointer;
    font-size: 14px;
    line-height: 1.5;
  }

  .links a:hover {
    background-color: #c0c0c0;
    text-decoration: none !important;
  }

  #no-publications-message {
    display: none;
    margin-top: 20px;
    font-style: italic;
    color: #666;
  }

  .keyword-buttons {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 20px;
  }

  .keyword-btn {
    display: inline-block;
    margin-right: 10px;
    margin-bottom: 5px;
    padding: 5px 10px;
    background-color: #e0e0e0;
    color: #333;
    text-decoration: none;
    border-radius: 4px;
    transition: background-color 0.3s ease;
    border: none;
    cursor: pointer;
    font-size: 14px;
    line-height: 1.5;
  }

  .keyword-btn:hover {
    background-color: #c0c0c0;
  }

  .keyword-btn.active {
    background-color: #0366d6;
    color: white;
  }

  .selected-toggle-label {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-left: 15px;
    font-size: 14px;
    color: #333;
    cursor: pointer;
  }

  .toggle-text {
    color: #888;
  }

  .toggle-text.active {
    color: #333;
    font-weight: bold;
  }

  .switch {
    position: relative;
    display: inline-block;
    width: 50px;
    height: 24px;
  }

  .switch input {
    opacity: 0;
    width: 0;
    height: 0;
  }

  .slider {
    position: absolute;
    cursor: pointer;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: #ccc;
    transition: .4s;
    border-radius: 24px;
  }

  .slider:before {
    position: absolute;
    content: "";
    height: 18px;
    width: 18px;
    left: 3px;
    bottom: 3px;
    background-color: white;
    transition: .4s;
    border-radius: 50%;
  }

  input:checked + .slider {
    background-color: #0366d6;
  }

  input:checked + .slider:before {
    transform: translateX(26px);
  }

  /* Last section: at least one screen tall so the nav link can scroll its title to the top */
  #education-section {
    min-height: 100vh;
  }

  /* News: show only the first 10 items until expanded */
  #news-list:not(.expanded) li:nth-child(n+11) {
    display: none;
  }

  .news-toggle-btn {
    display: inline-block;
    margin-bottom: 20px;
    padding: 5px 10px;
    background-color: #e0e0e0;
    color: #333;
    border-radius: 4px;
    transition: background-color 0.3s ease;
    border: none;
    cursor: pointer;
    font-size: 14px;
    line-height: 1.5;
  }

  .news-toggle-btn:hover {
    background-color: #c0c0c0;
  }

  .micro-text {
    font-size: 2px;
    color: #999;
    margin-bottom: 5px;
  }

  /* Project Cards Styling */
  #highlight-projects {
    margin-bottom: 30px;
  }

  .project-card {
    display: flex;
    background-color: #f8f9fa;
    border: 1px solid #e9ecef;
    border-radius: 8px;
    padding: 15px;
    margin-bottom: 20px;
    transition: box-shadow 0.3s ease;
    gap: 20px;
  }

  .project-card:hover {
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  }

  .project-image {
    flex-shrink: 0;
    width: 160px;
    height: 120px;
    position: relative;
    border-radius: 6px;
    overflow: hidden;
    background-color: #e9ecef;
  }

  .project-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;
  }

  .project-placeholder {
    display: none;
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    font-weight: bold;
    font-size: 16px;
    align-items: center;
    justify-content: center;
    text-align: center;
  }

  .project-content {
    flex: 1;
    display: flex;
    flex-direction: column;
  }

  .project-content h3 {
    margin-top: 0;
    margin-bottom: 8px;
    color: #333;
    font-size: 1.1em;
  }

  .project-description {
    margin-bottom: 15px;
    color: #555;
    line-height: 1.4;
    flex: 1;
  }

  .project-links {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
  }

  .project-btn {
    display: inline-block;
    padding: 6px 12px;
    background-color: #e0e0e0;
    color: #333;
    text-decoration: none !important;
    border-radius: 4px;
    transition: background-color 0.3s ease;
    border: none;
    cursor: pointer;
    font-size: 14px;
    line-height: 1.5;
  }

  .project-btn:hover {
    background-color: #c0c0c0;
    text-decoration: none !important;
  }

  /* Responsive design for project cards */
  @media (max-width: 768px) {
    .project-card {
      flex-direction: column;
      gap: 15px;
    }

    .project-image {
      width: 100%;
      height: 200px;
      align-self: center;
      max-width: 300px;
    }
  }
</style>

<script>
document.addEventListener('DOMContentLoaded', function() {
  const newsList = document.getElementById('news-list');
  const newsToggle = document.getElementById('news-toggle');
  if (newsList.querySelectorAll('li').length <= 10) {
    newsToggle.style.display = 'none';
  }
  newsToggle.addEventListener('click', function() {
    const expanded = newsList.classList.toggle('expanded');
    this.textContent = expanded ? 'Show less ▲' : 'Show all news ▼';
    if (!expanded) {
      this.scrollIntoView({ block: 'nearest' });
    }
  });

  const keywordButtons = document.querySelectorAll('.keyword-btn');
  const publications = document.querySelectorAll('.publication');
  const allButton = document.querySelector('.keyword-btn[data-keyword="all"]');
  const noPublicationsMessage = document.getElementById('no-publications-message');
  const showAllToggle = document.getElementById('showAllToggle');
  const selectedText = document.getElementById('toggle-selected-text');
  const allText = document.getElementById('toggle-all-text');
  const publicationsTitle = document.getElementById('publications-title');

  keywordButtons.forEach(button => {
    button.addEventListener('click', function() {
      if (this.dataset.keyword === 'all') {
        keywordButtons.forEach(btn => btn.classList.remove('active'));
        this.classList.add('active');
      } else {
        allButton.classList.remove('active');
        this.classList.toggle('active');
        
        // Check if no keyword buttons are active
        const activeKeywords = document.querySelectorAll('.keyword-btn.active:not([data-keyword="all"])');
        if (activeKeywords.length === 0) {
          allButton.classList.add('active');
        }
      }
      updatePublications();
    });
  });

  showAllToggle.addEventListener('change', updatePublications);

  // Jumping to a publication that is currently hidden (e.g. from News): switch to "All" first
  function revealPublication(id) {
    const anchor = document.getElementById(id);
    const pub = anchor && anchor.nextElementSibling;
    if (pub && pub.classList.contains('publication') && pub.style.display === 'none') {
      showAllToggle.checked = true;
      keywordButtons.forEach(btn => btn.classList.toggle('active', btn === allButton));
      updatePublications();
    }
  }

  // Capture phase, so this runs before the smooth-scroll handler measures the target position
  document.addEventListener('click', function(e) {
    const link = e.target.closest && e.target.closest('a[href^="#pub-"]');
    if (link) {
      revealPublication(link.getAttribute('href').slice(1));
    }
  }, true);

  function updatePublications() {
    const activeKeywords = Array.from(document.querySelectorAll('.keyword-btn.active'))
      .map(btn => btn.dataset.keyword);
    const selectedOnly = !showAllToggle.checked;
    selectedText.classList.toggle('active', selectedOnly);
    allText.classList.toggle('active', !selectedOnly);
    publicationsTitle.textContent = selectedOnly ? 'Selected Publications' : 'Publications';

    let visibleCount = 0;

    publications.forEach(pub => {
      const pubKeywords = pub.dataset.keywords.split(' ');
      const isSelected = pub.dataset.selected === 'true';
      if ((activeKeywords.includes('all') || activeKeywords.some(k => pubKeywords.includes(k))) &&
          (!selectedOnly || isSelected)) {
        pub.style.display = 'list-item';
        visibleCount++;
      } else {
        pub.style.display = 'none';
      }
    });

    if (visibleCount === 0) {
      noPublicationsMessage.style.display = 'block';
    } else {
      noPublicationsMessage.style.display = 'none';
    }
  }

  // Set 'All' as active by default
  allButton.classList.add('active');
  updatePublications();
});
</script>

