---
permalink: /
title: ""
description: "Yi Liu is a Lecturer (Assistant Professor) at Griffith University (Ph.D., NTU Singapore) working on LLM security, AI agent security, and software testing."
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

I am a Lecturer (Assistant Professor) at the [School of Information and Communication Technology (ICT)](https://www.griffith.edu.au/griffith-sciences/school-information-communication-technology), [Griffith University](https://www.griffith.edu.au/), Australia.

I received my Ph.D. from the [School of Computer Science and Engineering](https://www.ntu.edu.sg/computing) at [Nanyang Technological University (NTU)](https://www.ntu.edu.sg/), Singapore, advised by [Prof. Yang Liu](https://personal.ntu.edu.sg/yangliu/) and working closely with [Prof. Tianwei Zhang](https://personal.ntu.edu.sg/tianwei.zhang/). I obtained my Bachelor's degree from [Southern University of Science and Technology (SUSTech)](https://www.sustech.edu.cn/en/) with **Summa Cum Laude** (Top 10 in ~1000), advised by [Prof. Yepang Liu](https://yepangliu.github.io/).

My research focuses on **LLM Security**, **AI Agent Security**, and **Software Engineering/Testing**. I have published various papers at top venues including IEEE S&P, ACM CCS, USENIX Security, NDSS, ICSE, FSE, ACL, OOPSLA, and ASE. My work has been cited by [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/), [OWASP Agentic Skills Top 10](https://owasp.org/www-project-agentic-skills-top-10/), [NIST](https://www.nist.gov/), [Google DeepMind](https://deepmind.google/), [OpenAI](https://openai.com/), and [NVIDIA](https://www.nvidia.com/), and in policy documents including the UK Government's [International Scientific Report on the Safety of Advanced AI](https://www.gov.uk/government/publications/international-scientific-report-on-the-safety-of-advanced-ai) (chaired by Turing Award winner Yoshua Bengio) and reports by [RAND](https://www.rand.org/pubs/research_reports/RRA4983-1.html), [CSET](https://cset.georgetown.edu/publication/controlling-large-language-models-a-primer/), and [CSIS](https://www.csis.org/analysis/defense-priorities-open-source-ai-debate). I am a core contributor to [PentestGPT](https://github.com/GreyDGL/PentestGPT) (16k+ stars) and have discovered security vulnerabilities in major AI coding agents including OpenHands, Claude Code, Codex, and Gemini CLI. My work has been featured by [ABC News](https://www.abc.net.au/news/2026-12-13/ai-cyber-attacks-sweep-australia/107490210) and [other media](#media-coverage).

**I am actively recruiting self-motivated PhD students and research interns. If you are interested in AI Security or Software Engineering research, please feel free to [email me](mailto:yi.liu@griffith.edu.au)!**

*For prospective students: you are encouraged to get in touch with students I supervise to learn more about my team before/after contacting me.*

# News

{% for item in site.data.news limit:10 -%}
- *{{ item.date }}*: {{ item.text }}
{% endfor %}
*[More news →](/news/)*
{: .text-right}

# Selected Publications

For a full list, see the [Publications](/publications/) page.

{% for p in site.data.selected_publications -%}
- **{{ p.title }}**
  {{ p.authors }}.
  {% if p.venue %}*{{ p.venue }}*.{% else %}*arXiv preprint [arXiv:{{ p.arxiv }}](https://arxiv.org/abs/{{ p.arxiv }})*, {{ p.year }}.{% endif %}
  {%- if p.note %}
  <br>{{ p.note }}
  {%- endif %}

{% endfor -%}
# Media Coverage

{% for m in site.data.media %}[{{ m.outlet }}]({{ m.url }}){% if m.country %} ({{ m.country }}){% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}.

# Awards & Honors

- *2026*: Bug Bounty (Codex), OpenAI
- *2025*: Anthropic Safety Bug Bounty x2, Anthropic
- *2025*: Most Innovation Paper Award, HMISA
- *2024*: DALL-E Detection Classifier Access Program, OpenAI
- *2024*: Distinguish Artifact Award, ACM USENIX Security
- *2024*: Chinese Government Award for Outstanding Self-financed Students Abroad, CSC
- *2024*: Distinguished Reviewer Award (Forge), Distinguished Paper Award (AISCC), Student Travel Grant (NDSS)
- *2023*: SDSC Dissertation Fellowship, Global Skills Strategy Reception (University of Alberta)
- *2022*: ACM Student Research Competition Second Place, ASE 2022 / FSE 2022
- *2020*: Summa Cum Laude (Highest Honor, Top 10 in ~1000), SUSTech
- *2019*: National Scholarship (0.2%, 8 quotas in 4000), Ministry of Education, China
- *2019*: Testing Competition **Champion** x3 (ISSTA, QRS, ICST)
- *2019*: Tencent Rhino-Bird Elite Training Program, SIGSOFT CAPS
- *2018*: National Student Contest of Software Testing Grand Prize (**Champion**, 1/3243), IEEE Reliability Society
- *2017-2018*: National Engagement Scholarship, ASC Student Supercomputer Challenge Second Class Prize, SUSTech First Class Scholarship

# Education

- *Jan 2021 - Sept 2024*: **Ph.D.**, School of Computer Science and Engineering, Nanyang Technological University (NTU), Singapore.
  - Advisor: [Prof. Yang Liu](https://personal.ntu.edu.sg/yangliu/); worked closely with [Prof. Tianwei Zhang](https://personal.ntu.edu.sg/tianwei.zhang/)
- *2016 - 2020*: **B.Eng.**, Department of Computer Science and Engineering, Southern University of Science and Technology (SUSTech), China.
  - **Summa Cum Laude** (Top 10 in ~1000)

# Work Experience

- *Oct 2024 - 2026*: **AI Research Engineer**, Quantstamp.
  - Built the next-generation AI firewall. Implemented full pipeline for code auditing, project scoping, and fuzzing by AI agents. Various 0-day vulnerabilities detected.
- *May 2023 - Sept 2023*: **Research Intern**, University of Alberta (Momentum Lab, Advisor: Lei Ma).
  - LLM testing and LLM security.
- *Jul 2019 - Jul 2020*: **Application Research Intern**, Tencent (Rhino-Bird Elite Program).
  - WeChat Mini Program Crash Analysis & Dynamic Analysis Framework.
- *Sept 2018 - Nov 2018*: **Web Developer Intern**, Baidu, Inc.
- *Mar 2018 - Aug 2018*: **Software Developer**, Amber AI.

# Professional Service

**PC Member / Reviewer:**
- USENIX Security 2027, ICSE 2027, ISSTA 2027, WSDM 2027, AAAI 2027, WWW 2025 & 2026, SIGIR 2025, CIKM 2026, ASE 2024 & 2027, EASE 2024 & 2025, FORGE 2024, TDSC, TIFS, TOSEM, MSR 2024

# Student Supervision

- **Zhihao Chen** (Griffith University)
- **Yujiang Li** (Griffith University)
- **Ruoqi Guo** (Griffith University)
- **Zihao Xu** (UNSW Sydney)
- **Yuxi Li** (HUST)
- **Ziqi Ding** (UNSW Sydney)
- **Kexin Chen** (ZJU)
- **Haonan Zhang** (ZJU)
- **Yue Wang** (NJU)
- **Zihan Liu** (ZJU)
- **Geng Li** (WFU)

# Open Source Contributions & Vulnerability Discoveries

- [**PentestGPT**](https://github.com/GreyDGL/PentestGPT) (GitHub Stars: 16k+) — Core contributor to the LLM-empowered penetration testing tool.
- Discovered security vulnerabilities in major AI coding agents: **OpenHands**, **Claude Code**, **Gemini CLI**, and others.
