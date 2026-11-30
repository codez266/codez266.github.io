---
layout: page
title: Adaptive skill assessments with AI and expert judgment
description: Combining structured student models with LLMs to help experts run fair, informative oral skill assessments.
img:
importance: 1
category: work
related_publications: true
github:
---

> 📘 **This post is an accessible summary of two manuscripts (under review):**
>
> 1. *Designing Human-AI Collaborative Assessment Workflows: A Sociotechnical Study of Prerequisite Skill Evaluation in Graduate Entrance Assessments.* [[PDF]](/assets/pdf/pre_requisite_skill_assessment_faccct_2026.pdf)
> 2. *Supporting Expert Judgment Under Uncertainty: A Decision-Theoretic Approach to High-Stakes Interactive Assessment.* [[PDF]](/assets/pdf/_IUI2027__Pre_requisite_skill_assessment.pdf)

# How do you know if someone is ready?

Graduate data science programs admit people from all kinds of backgrounds: chemists, psychologists, aerospace engineers, IT consultants with twenty years of experience. Before admitting them, programs need to know whether each applicant has the **prerequisite skills** (Python, statistics, problem-solving) to succeed.

That turns out to be hard to measure well. The two options most programs use are:

- **Cheap, scalable signals** like prior degrees, MOOC certificates and multiple-choice tests. They are easy to run but say little about whether someone can actually *apply* what they know.
- **Authentic assessments** like work samples and oral exams, where an expert talks through a person's own solution. These show real reasoning, but they are expensive to design, run and grade, and they depend on scarce expert time.

Generative AI looks like a way to get the depth of the second option at the scale of the first. This project asked two questions: **what would responsible AI support look like here**, and **how do we build an AI system that actually helps an expert assess someone?**

## Part 1: What goes wrong with current assessments

We reviewed entrance assessments across six U.S. data science master's programs and interviewed admissions staff, instructors and students at one large online program.

Most programs sat at one of two ends of a trade-off: either scalable but shallow knowledge tests, or rich but resource-heavy holistic review. None combined scalable screening with performance-based evaluation.

The interviews made the costs of the current approach concrete:

- **Waivers and certificates miss real gaps.** Engineering degrees vary widely in how much programming they teach, and students could finish a MOOC without really learning the material. Instructors saw waived students struggle in courses.
- **Multiple-choice tests can't see applied skills.** They don't capture debugging, writing end-to-end code, or reasoning about when a method applies.
- **Autograders penalize partial understanding.** Output-matching graders failed students over formatting or minor syntax issues even when the logic was right. This hit non-CS applicants hardest.
- **Proctored tests burden working applicants.** Scheduling, studying and camera-based proctoring were stressful for people with jobs and families.

Students consistently preferred an **interactive check**, where they could explain their own solution, and said they trusted it more than a proctored exam. Stakeholders saw a clear role for AI here: generating follow-up questions about an applicant's own work and surfacing their reasoning.

They were also clear about limits. Admissions has to treat applicants comparably, so AI-generated questions cannot vary freely in difficulty from one person to the next. Participants were wary of using AI to judge soft skills like communication. And legal and fairness obligations require **explicit rubrics, grade audits and logged decisions** so that outcomes can be explained and contested.

The resulting design: applicants complete a take-home work sample, then have a short (5–10 minute) oral conversation with an instructor, who is supported by AI-suggested follow-up questions. **The expert stays in charge and the AI supports them.**

## Part 2: Building AI that supports the expert

A good oral examiner is juggling several things at once: which question will tell me the most, have I covered the fundamentals, is this too hard or too long for the student, and have I already learned this from their code?

Existing tools don't model this well:

- **Classical adaptive testing** picks the most informative next question, but only from a fixed bank of pre-written items. It doesn't fit open-ended conversations about someone's code.
- **LLMs used out of the box** can generate fluent follow-ups, but they don't explicitly track what is known about the student. In practice their questions are often redundant or poorly targeted.

We framed oral assessment as a **sequential decision problem**. Each question is a choice about how to spend a small interview budget to reduce uncertainty about the student's skills, while balancing coverage of fundamentals against student burden. The system separates *what to assess* from *how to ask it*:

1. **A student knowledge profile.** A Bayesian network over 58 Python and data science concepts, learned from the program's own course materials. It holds an explicit, inspectable belief about which concepts the student has mastered, and evidence about one concept updates beliefs about related ones.
2. **A decision-theoretic planner.** It scores candidate (concept, difficulty level) targets by how much they would reduce uncertainty and how much burden they add. It then surfaces a few options representing different trade-offs, rather than a single answer.
3. **An LLM that only phrases the question.** It turns the chosen target into a concise, non-leading, code-grounded question.
4. **The expert decides.** They accept, edit or ignore the suggestion, judge the answer, and the profile updates.

### Does it work?

**In simulation** (400 oral assessments with simulated beginner, intermediate and expert students, five questions each), the decision-theoretic system beat an LLM-only baseline with the same budget:

- It recovered students' true concept mastery **more accurately** (0.48 vs. 0.39), and the gap widened with each question.
- It covered **more concepts** (about 11.7 vs. 8.2).
- It **reduced uncertainty faster** about what the student knows.

The gains were largest for intermediate and advanced students. For beginners the two were tied, because there was little uncertainty left to resolve.

**With 15 data science experts** (instructors and practitioners) running think-aloud assessments, AI suggestions helped them **broaden their inquiry** when a line of questioning had run dry, and helped them keep track of what was left to cover. This effect was stronger with the decision-theoretic system.

The experts also showed what both AI systems still miss:

- **The student's code is evidence too.** Experts used the submitted code to decide what was still unknown. The AI sometimes asked about things the code had already settled.
- **Difficulty should progress.** Experts avoided going back to easy questions once competence was established, even when those questions were technically informative.
- **Framing matters.** When students got stuck, experts reframed questions at a higher level ("do you understand the math, even if not the code?") instead of repeatedly exposing the same gap. They also preferred open-ended, deliberately ambiguous prompts that reveal how someone reasons.

## Takeaways

- **Assessment is a judgment process, not just a score.** AI is most useful when it supports the expert's decisions about what to ask, rather than replacing them with an automated grade.
- **Structure plus language works better than language alone.** An explicit model of what we know about a student, paired with an LLM for phrasing, yields more informative and auditable assessments than an LLM alone.
- **Fairness has to be designed in.** That means constrained question generation, explicit rubrics, audits and logged decisions.
- **Next step:** make "informativeness" context-aware by conditioning on the student's code, keeping difficulty progressing smoothly, and adapting how questions are framed, not just what they target.
