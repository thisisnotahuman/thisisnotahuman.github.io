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


I'm currently working on end-to-end driving policy learning at Bosch, and I am a Research Assistant at the Agentic Learning AI Lab at NYU.

I am interested in how multimodal and embodied agents can build stable, grounded representations from continuous, temporally structured experience.

I like climbing 🧗‍♂️, badminton 🏸 and hiking 🏔️ ！

And I have Frosty.


<!-- I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->

<!-- # 🔥 News
- *2023.10.27*: &nbsp;🎉🎉 The paper *"[Saliency-Guided Hidden Associative Replay for Continual Learning](https://arxiv.org/abs/2310.04334)"* has been accepted by the NeurlPS workshop.
- *2023.10.15*: &nbsp;🎉🎉 The code for *"[Fully Spiking Neural Network for Legged Robots](https://arxiv.org/abs/2310.05022)"* is now open source at <https://github.com/thisisnotahuman/FullySNNforLeggedRobots> ~ -->
  
# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026 · NeurIPS 2026 BabyVLM Oral</div><img src='images/babycl_main.png' alt="BabyCL overview" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Continual Visual and Verbal Learning Through a Child’s Egocentric Input**](https://drive.google.com/file/d/1LzVTqP1FEBXMi36XvIyWp4CjYr1R9E78/view?usp=share_link)

**Xiaoyang Jiang**, Yanlai Yang, Kenneth A. Norman, Brenden Lake, Mengye Ren

- We introduce BabyCL, a continual multimodal framework that learns word-referent mappings from one chronological pass through a child's egocentric video and speech. It combines streaming visual self-supervision, temporal event segmentation, and separate replay histories for visual and utterance-frame pairs. Frozen visual features give higher linear-probe accuracy than a replay-matched streaming baseline, including on another child-headcam corpus, and word-referent accuracy also improves over that baseline.
- Accepted at the CVPR 2026 Workshop on Computer Vision for Children, and for an oral presentation at the NeurIPS 2026 BabyVLM Workshop.
</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2025</div><img src='images/fsnn.png' alt="Fully spiking neural network for legged robots" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Fully Spiking Neural Network for Legged Robots**](https://arxiv.org/abs/2310.05022)

**Xiaoyang Jiang**, **Qiang Zhang**, Jingkai Sun, Jiahang Cao, Jingtong Ma, Renjing Xu

[**Project**](https://github.com/thisisnotahuman/FullySNNforLeggedRobots) <!-- <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong> -->

- In this paper, we successfully apply a lightweight population coded Spiking Neural Network (SNN) to process legged robots, achieving outstanding results across a range of simulated terrains. This study presents a highly efficient SNN for legged robots that can be seamlessly integrated into other learning models.
- Published at ICASSP 2025 and selected for an oral presentation.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICRA 2024</div><img src='images/overview.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Prompt, Plan, Perform: LLM-based Humanoid Control via Quantized Imitation Learning**](https://arxiv.org/abs/2309.11359)

**Jingkai Sun**, **Qiang Zhang**, Yiqun Duan, Xiaoyang Jiang, Chong Cheng, Renjing Xu

<!-- [**Project**](https://github.com/thisisnotahuman/FullySNNforLeggedRobots) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong> -->

- We present a novel approach that combines adversarial imitation learning with large language models (LLMs). This innovative method enables the agent to learn reusable skills with a single policy and solve zero-shot tasks under the guidance of LLMs. To the best of our knowledge, this is the first framework that controls humanoid robots using a single learning policy network and LLM as a planner.
- Published at ICRA 2024.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2023 Workshop</div><img src='images/sharc_overall_00.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Saliency-Guided Hidden Associative Replay for Continual Learning**](https://arxiv.org/abs/2310.04334)

**Guangji Bai**, Qilong Zhao, Xiaoyang Jiang, Yifei Zhang, Liang Zhao

<!-- [**Project**](https://github.com/thisisnotahuman/FullySNNforLeggedRobots) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong> -->

- This paper presents the Saliency Guided Hidden Associative Replay for Continual Learning. SHARC primarily archives salient data segments via sparse memory encoding. Importantly, by harnessing associative memory paradigms, it introduces a content focused memory retrieval mechanism, promising swift and near-perfect recall, bringing CL a step closer to authentic human memory processes.
- Accepted at the NeurIPS 2023 Workshop on Associative Memory & Hopfield Networks.
</div>
</div>


# Projects

<div class='paper-box'><div class='paper-box-image'><div><a href='https://egolearn.org'><img src='images/egolearn.png' alt="EgoLearn: learn from first-person video" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[**EgoLearn**](https://egolearn.org)

- An open-source toolkit for training and evaluating models on first-person video, built with the Agentic Learning AI Lab.
- It trains BabyCL, V-JEPA 2, and MAE on one chronological pass through egocentric video, and compares streaming learning with offline training under the same evaluation protocol.
- Datasets include SAYCam, BabyView, KrishnaCam, and Walking Tours. Probes cover word learning, visual recognition, shape bias, and spatial relations.
</div>
</div>


<!-- - [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020** -->

# 🎖 Honors and Awards
- *2020 - 2024* Excellent Student Scholarship granted by Northeastern University 
- *2022.06* Silver Prize in Liaoning in China College Students' Internet Plus Innovation and Entrepreneurship Competition held by the Ministry of Education
- *2022.04* National Third Prize in the Underwater Operations Program in China Robot Contest co-held by China Association of Automation and Chinese RoboCup Committee
- *2020.08* First Prize in the RoboMaster University Championship and First Prize in the RoboMaster Infantry Racing and Intelligent Shooting programs, funded and organized by DJI

# 📖 Education
- *2024.09 - 2026.05*, M.S. in Data Science, Center for Data Science, New York University.
- *2020.09 - 2024.06*, B.Eng. in Robotics Engineering, Faculty of Robot Science and Engineering, Northeastern University. 

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->

# 💻 Professional Experience
- *2026.09 - now*, End-to-end driving policy learning, Bosch
- *2026.08 - now*, Research Assistant, Agentic Learning AI Lab, NYU
- *2024.09 - 2026.06*, CILVR / Agentic Learning AI Lab, NYU
- *2022.09 - 2024.07*, Microelectronics Thrust, Function Hub, The Hong Kong University of Science and Technology (Guangzhou)
- *2023.06 - 2023.10*, Incremental Learning Group, Emory University
- *2020.08 - 2021.08*, T-DT Innovation Laboratory, Northeastern University
