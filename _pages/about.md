---
layout: about
title: about
permalink: /
subtitle: <a href='#'>PhD candidate, University of Michigan</a>. Go Blue!

profile:
  align: right
  image: self.jpeg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p></p>
    <p>
    <a href="https://github.com/codez266"><i class="fa-brands fa-github"></i>&nbsp;<span>GitHub</span></a> •
    <a href="assets/pdf/Sumit_CV.pdf"><i class="fa-solid fa-file-pdf"></i>&nbsp;<span>CV</span></a> •
    <a href="https://www.linkedin.com/in/sumitasthana26/"><i class="fa-brands fa-linkedin"></i>&nbsp;<span>LinkedIn</span></a> •
    <a href="https://scholar.google.com/citations?user=een-10MAAAAJ&hl=en&oi=ao"><i class="ai ai-google-scholar"></i>&nbsp;<span>Google Scholar</span></a></p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

Thank you dear visitor for stopping by! I work in Applied Sciences at Microsoft. I finished my PhD in Human-centered AI from the University of Michigan, Ann Arbor. My research focus and interests are at the intersection of Machine Learning and Human-Computer Interaction (HCI).

My research focuses on developing methods to integrate AI into organizational work in a <span style="color:deeppink;">safe, effective and trustworthy</span> manner, and how we can measure and evaluate AI-assisted expert decision-making in real organizational contexts. To achieve this, I develop 1) computational methods that can help us understand how people collaborate and work in heterogeneous, uncertain organizational decision contexts, 2) synthetic training data generation techniques that closely reflect the messy, underspecified nature of real organizational work, 3) systems that enable people to reason under risk and uncertainty in complex decision-making scenarios by modeling their underlying decision processes, not just their observable behaviors.

Across these threads, I borrow from <span style="color: deeppink">cognitive science, organizational decision-making, and probabilistic machine learning</span> to model both people's latent cognitive states and how <span style="color: deeppink">individual decisions aggregate into and give rise to collaborative work behaviors</span>. This enables AI systems to <span style="color: deeppink">reason beyond observed behaviors</span>, both for individuals and for the teams they work in. For example, in education, inferring students' conceptual gaps requires reconstructing their mental models from their learning trajectories, not just identifying surface-level mistakes. Modeling these latent states improves both the efficiency and accuracy of learning. Similarly, in my work on synthetic data generation, I develop techniques that integrate people's heterogeneous work contexts into AI training data, so that models learn from how organizational work actually happens.

I combine strong computational and model-building skills from my industry experience with training in HCI, which allows me to conduct large-scale evaluations in people's real work contexts. I also have strong Reinforcement Learning (RL) foundations that I have applied to modeling human behavior. For instance, I developed a <a href="{{ site.baseurl }}/projects/project_modeling_indoor_behaviors" target="_blank">deep RL system <i class="fa-solid fa-link"></i></a> from scratch to simulate indoor human behavior and COVID-19 transmission dynamics, demonstrating how RL can capture and reason about complex behavioral patterns. This positions me well to explore <b>RL-based fine-tuning of LLMs</b>.

The following three directions describe my research vision:

1. <b>Designing computational models that understand and improve expert decision-making</b> <span style="color:deeppink;">(AI to critique, not obey)</span>: Building models that <span style="color:deeppink;">reason about how experts make decisions and balance competing principles</span> in organizational contexts, rather than replacing their judgment with a single score. Experts rarely optimize one objective. Wikipedia reviewers make [time-consuming judgment calls]({{ site.baseurl }}/projects/project_drafttopic) about whether a new article belongs in the encyclopedia, and editors' everyday cleanup work [implicitly labels low-quality content]({{ site.baseurl }}/projects/project_wikipedia_quality) that AI can learn from. Similarly, an examiner in an oral assessment weighs how informative a question is against topic coverage and the burden on the student, and AI can [model these trade-offs explicitly to support the examiner]({{ site.baseurl }}/projects/project_personalized_adaptive_qa_assessment) instead of automating the decision. Supporting such judgment also means understanding how people [perceive and act on AI's uncertainty](https://doi.org/10.1145/3581641.3584033).

2. <b>Designing Human-AI interaction that continuously improves through use:</b> Designing interfaces and interactions that naturally support and augment people's work practices, and that enable AI to <span style="color:deeppink;">unambiguously understand users' goals and mental processes</span>, so that AI systems improve during use. Users' everyday interactions carry rich signals: how people add to, edit and delete from an [AI-generated meeting recap](https://arxiv.org/abs/2307.15793) reveals what they needed from it, and a few survey answers let an agent [infer users' unstated preferences]({{ site.baseurl }}/projects/project_learning_user_preferences_personalization), which it should [use only with their consent]({{ site.baseurl }}/projects/project_agent_personalization). The same holds for tools embedded in expert workflows, from [automated reviewer suggestions](https://doi.org/10.1145/3338906.3340449) to [developer bots](https://doi.org/10.1145/3611643.3616248), whose value depends on how well they fit the way people already work.

3. <b>Advancing the responsible use of AI to help people become experts:</b> <span style="color:deeppink;">Studying the decision processes of educators and designing technologies grounded in established pedagogical principles</span> to augment their expertise. Educators deciding whether a student is ready weigh fairness, integrity and burden, as we saw in [prerequisite assessments for graduate admissions]({{ site.baseurl }}/projects/project_personalized_adaptive_qa_assessment), so AI-assisted assessment, for example in [simulated coding interviews]({{ site.baseurl }}/publications/), has to build on those practices. Grounding AI in pedagogy also shapes how we produce learning materials, from [generating assessment questions from lecture videos](https://doi.org/10.1145/3657604.3664714) and [lecture metadata]({{ site.baseurl }}/publications/) to [simplifying unfamiliar concepts](https://aclanthology.org/2024.emnlp-main.357/) for each reader, and how we [model students' learning and forgetting over time]({{ site.baseurl }}/projects/project_das3h).

I have strong connections with the Wikipedia open-source community. In 2014-18, I extensively contributed to the codebase that powers the mobile version of Wikipedia and was a prominent code reviewer for mobile Wikipedia. I had also administered Wikimedia Foundation's Google Summer of Code internship program in 2016,17. For my services I was nominated by the Wikimedia Foundation to attend the Google summer of code mentor summit in 2017, and invited to present my research at the monthly Wikimedia research showcase in 2021. Currently, I contribute to the Wikipedia research community, such as serving on the program committee of Wiki Workshop, Wikipedia's annual research workshop.