+++
author = "Dixi Yao"
title = "A Metaphor for Good Research: GTA or Crimson Desert?"
date = "2026-11-16"
+++

There has been plenty of discussion lately about what constitutes research taste; Yoonho Lee's essay ["What Is Taste?"](https://yoonholee.com/blog/2026/taste/) is one example. Before sharing my thoughts, I would like to point to our recent work, [TIGER: Learning from Researcher Taste to Generate Tailored Research Ideas](https://arxiv.org/abs/2611.02234). In TIGER, we propose a pipeline for generating research ideas tailored to individual researchers' tastes, without deciding whether those tastes are "good" or "bad." Defining good research taste, or even good research, is much harder than it first appears.

Today, hype and AI slop can surround almost anything. I have read some [ICLR 2027 submissions](https://openreview.net/group?id=ICLR.cc/2027/Conference) with pre-rebuttal scores of 3, 3, 3, or even 4, 4, 4, on its four-point rating scale. Honestly, many of them did not give me a particularly interesting idea or a fresh way of thinking. They are not necessarily bad papers, but they do not fit my research taste. I did not feel the excitement I felt when reading [ResNet](https://arxiv.org/abs/1512.03385), [Diffusion Transformers (DiT)](https://arxiv.org/abs/2212.09748), or work on [joint-embedding predictive architectures (JEPA)](https://arxiv.org/abs/2301.08243). Some people dismiss DiT as simply combining diffusion models with Transformers, but a careful reading reveals valuable insights. I also find JEPA fascinating, even though enthusiasm for it is far from universal. Among the highly rated ICLR 2027 papers I have read so far, I have not found that same spark.

Meanwhile, it seems increasingly easy to find reasons to reject a paper if you already dislike it. AI can produce reviews filled with vague objections, nonexistent baselines, or impressive-sounding terminology that says very little. Even after authors provide a clear rebuttal, a reviewer can generate another round of objections and keep the score low, or lower it further. What worries me most is the willingness to accept AI-generated judgments without independently examining whether they make sense.

To me, this makes acceptance at venues such as [NeurIPS](https://neurips.cc/) and [ICLR](https://iclr.cc/) feel increasingly like a lottery. Reading papers solely because they appeared at a prestigious conference can become a poor use of time. Conference acceptance alone cannot tell us what good research is, help us develop good taste, or reliably identify work that matches our interests. Those judgments require our own understanding, experience, and subjective sense of what matters.

With that in mind, I want to describe two kinds of research I admire through a metaphor from video games: GTA/RDR2-style research and Crimson Desert-style research.

## GTA and Crimson Desert

### GTA-Style Research

By GTA, I mean Rockstar Games' *Grand Theft Auto* series, especially [*Grand Theft Auto V*](https://www.rockstargames.com/gta-v). I would put [*Red Dead Redemption*](https://www.rockstargames.com/reddeadredemption) and [*Red Dead Redemption 2*](https://www.rockstargames.com/reddeadredemption2) in the same category. These are ambitious games built over many years. For me, their appeal lies in how well everything comes together: graphics, music, gameplay, storytelling, and countless small details. Years after release, they remain benchmarks against which I judge other games, often finding that newer titles still fall short.

<div class="blog-figure-pair">
<figure class="blog-figure">
  <img class="blog-figure-image" src="/assests/images/blog/gtaorcrimson/gta-v.jpg" alt="A busy Los Santos street at night in Grand Theft Auto V, with pedestrians, traffic, and illuminated theaters." width="1920" height="1080" loading="lazy" decoding="async">
  <figcaption class="blog-figure-caption">Image © <a href="https://www.rockstargames.com/gta-v">Rockstar Games</a>.</figcaption>
</figure>
<figure class="blog-figure">
  <img class="blog-figure-image" src="/assests/images/blog/gtaorcrimson/rdr2.jpg" alt="Two people paddle a canoe through a moonlit bayou toward a warmly lit settlement in Red Dead Redemption 2." width="1920" height="1080" loading="lazy" decoding="async">
  <figcaption class="blog-figure-caption">Image © <a href="https://www.rockstargames.com/reddeadredemption2">Rockstar Games</a>.</figcaption>
</figure>
</div>

The research equivalent is the kind of work we associate with a test-of-time award. It establishes a direction that an entire community or industry builds upon. [*Attention Is All You Need*](https://arxiv.org/abs/1706.03762) and ResNet are examples. Such work combines a powerful central idea with careful execution, leaving people with something to revisit, think through, and compare against for years.

I suspect that even work of this caliber could struggle under today's review system. I would not be surprised if an AI reviewer, including a model such as GPT-6-Astra, found enough objections to recommend a weak rejection. A paper's lasting contribution is not always captured by a checklist of missing experiments or comparisons.

Nor does work need to appear at a major conference to deserve serious attention. Examples I find compelling include Anthropic's research on [J-space and a global workspace in language models](https://www.anthropic.com/research/global-workspace), [DeepSeek Harness](https://www.deepseek.com/harness/en/), and Thinking Machines Lab's [*Modular Manifolds*](https://thinkingmachines.ai/blog/modular-manifolds/). These projects remind me that exceptional work can bring prestige to a venue, rather than depending on that venue for recognition.

Here is a deliberately exaggerated analogy. Imagine [The Game Awards](https://thegameawards.com/) adjusting its eligibility window specifically to accommodate a major GTA release. The research equivalent would be ICLR receiving an outstanding paper with scores of 2, 2, 3, or even 2, 2, 2, and raising its acceptance rate to 40% or 50% to ensure that the paper made it in. This is a hypothetical, but it captures the reversal I have in mind: the venue recognizes how much it would gain by including the work.

<figure class="blog-figure">
  <img class="blog-figure-image" src="/assests/images/blog/gtaorcrimson/gta-vi.jpg" alt="Official Grand Theft Auto VI promotional artwork featuring its protagonists, vehicles, and scenes from Leonida around the GTA VI logo." width="1200" height="630" loading="lazy" decoding="async">
  <figcaption class="blog-figure-caption">Image © <a href="https://www.rockstargames.com/VI">Rockstar Games</a>.</figcaption>
</figure>

### Crimson Desert-Style Research

[*Crimson Desert*](https://crimsondesert.pearlabyss.com/en-US/Main), developed by Pearl Abyss, won [PC Game of the Year at the 2026 Golden Joystick Awards](https://www.pcgamer.com/games/crimson-desert-wins-pc-game-of-the-year-at-the-2026-golden-joystick-awards/). To me, its appeal comes from its extraordinary breadth. It brings to mind elements of *Red Dead Redemption 2*, [*Stardew Valley*](https://www.stardewvalley.net/), [*Assassin's Creed*](https://www.ubisoft.com/en-us/game/assassins-creed), [*The Witcher 3*](https://www.thewitcher.com/us/en/witcher3), and the [*Kingdom Come: Deliverance* series](https://www.kingdomcomerpg.com/). It feels as though the developers tried to fit almost everything players could want into a single game. The result can be both comprehensive and overwhelming.

<figure class="blog-figure">
  <img class="blog-figure-image" src="/assests/images/blog/gtaorcrimson/crimson-desert.jpg" alt="A warrior rides a dragon above a vast landscape of forests, cliffs, and distant mountains in Crimson Desert." width="1920" height="1080" loading="lazy" decoding="async">
  <figcaption class="blog-figure-caption">Image © <a href="https://crimsondesert.pearlabyss.com/">Pearl Abyss</a>.</figcaption>
</figure>

That ambition also came with rough edges. At launch, the game faced criticism over bugs, limited guidance, and weaknesses in its storytelling. Pearl Abyss [acknowledged player feedback early on](https://crimsondesert.pearlabyss.com/en-us/News/Notice/Detail?_boardNo=71), including complaints about the controls, and continued to release [updates with new content, quality-of-life improvements, and technical refinements](https://crimsondesert.pearlabyss.com/en-US/News/Notice/Detail?_boardNo=118). What interests me is that process: listening, revising, and gradually turning an ambitious project into a more polished experience.

In research, the obvious parallel is a paper with a strong rebuttal that thoughtfully addresses reviewers' concerns, or a journal article that improves substantially through major revisions. But I mean something broader than satisfying reviewers. This kind of research examines a problem comprehensively. It considers the relevant dimensions, takes both positive and negative results seriously, and builds a coherent argument whose parts fit together. The methods, experiments, and conclusions support one another.

Equally important is the willingness to improve. The authors engage with feedback, identify what is useful, and refine the work across successive versions. Its strength comes from the combination of breadth, internal consistency, and sustained attention to the details that make the whole project convincing.

## A Final Thought

Both GTA-style and Crimson Desert-style research fit my idea of good research. Unfortunately, I worry that both will face growing difficulties in an era of AI-assisted reviewing. GTA-style work may be vulnerable to arbitrary objections, hallucinated baselines, or accusations of overclaiming that overlook the value of its central idea. Crimson Desert-style work may face an even greater risk of being dismissed as incremental, criticized for insufficient performance gains, or buried under an endless list of minor demands.

What I value in the first is a lasting contribution that changes how we think. What I value in the second is a comprehensive, coherent piece of work that becomes stronger through thoughtful revision. Neither quality is easy to reduce to a review score, and both deserve our attention when we decide what research is worth reading and pursuing.
