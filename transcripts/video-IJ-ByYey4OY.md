# [Conference Report] Cutting-Edge Vision Trends from CVPR 2026 (Part 1: Trend Analysis)

- Kind: Unspecified

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

I am Ono from Sony Group Corporation. In this video, I will explain the trends in papers accepted at CVPR 2026.

I have shown the table of contents for this video here. After a brief overview of the conference, I will introduce the trend analysis of this year's accepted papers.

In this video, I will focus on the following topics: multimodal AI, 3D vision, embodied and agentic AI, and trends related to generative AI.

I will analyze each topic from three perspectives. I will introduce highly cited accepted papers from each perspective and explain the overall trends of CVPR in a way that delves into them.

First is an overview of the conference. As you know, CVPR is a top conference in the field of computer vision, and it is a famous conference alongside ICCV and ECCV.

This year, it was held in Denver, Colorado.

Both the number of participants and the number of papers have reached record highs, and in particular, the number of submissions has increased by 23.7% compared to last year, with over 4,000 papers accepted.

The increase in the number of papers has been a problem for conference management, as it places a heavy burden on reviewers.

Therefore, a new initiative, the Findings track, was introduced this year.

Although this did not lead to acceptance in the main conference, it is a framework that provides an opportunity for presentation for papers that are recognized as having sufficient technical contribution.

Accepted papers are often resubmitted to the next conference, and this framework is intended to reduce the burden of re-review.

This has been introduced in NLP conferences for some time, and it has been experimentally introduced in the vision field as a workshop at last year's ICCV.

In this year's CVPR, it is being held concurrently during the main conference period.

The list of best paper awards is as follows.

In this video, I will focus on the top three: D4RT, Nitrogen, and SAM 3D.

Next, I will explain the trends in CVPR papers.

I compared the ranking of the number of papers by category from the Call for Papers for 2026 and 2025.

Overall, the trend is similar to last year, with generative AI maintaining the top category.

The second is the Vision, Language, and Reasoning category, which has jumped in ranking from 6th place last year.

As will be seen in the subsequent analysis, reasoning was a major keyword this year.

Other categories that have grown include the medical field in 5th place, and data sets and evaluation systems in 6th place.

The medical field is considered to be following the flow of AI for Science in recent years.

As for data sets, the increase in benchmark-related papers is a major factor.

Conversely, low-level vision, human-related, and recognition-related categories are declining in ranking, and it can be seen that the research focus is shifting from perception to reasoning due to the development of multimodal technology.

Next, I have summarized the trends of keywords that have been prominent in the last three years.

Each graph shows the ratio of the number of papers containing related keywords in the title or abstract to the total number of accepted papers for that year.

From the top left, in the multimodal-related keywords, papers on MLLM and VLM, which represent vision and language, are growing.

Although LLM was surpassed as of last year, the gap has widened further this year.

Also, although the ratio is small, VLA models, which represent vision, language, and action, are growing significantly, centered on the robotics field.

The biggest feature of this year is that reasoning-related keywords, such as chain of thought, which make AI think, and post-training and reinforcement learning-related keywords have shown more than three times the growth compared to last year.

As I will mention in the later explanation, the spread of technologies such as test-time scaling, represented by OpenAI's O-series, and GRPO, which is known for DeepSeek-R1, is considered a factor.

Due to the progress of multimodalization and reasoning technology, the tasks have become more complex, and the trend of creating benchmarks to measure the performance of each paper has strengthened, and benchmark-related papers have also surged.

Regarding the 3D vision field, NeRF continues to be in a downward trend, and 3D Gaussian Splatting, which made a great leap last year, is already in a saturation trend.

Behind that, research on the reconstruction and analysis of 4D and dynamic scenes, including the time axis, is growing.

Regarding generative AI, diffusion itself continues to be strong as a category, and specific technologies such as DiT and flow matching are growing.

As for the generation target, images are no longer the hottest research target, and instead, areas such as video and any-to-any are growing.

Embodied and agentic AI, which I will cover for the first time this time, have also been growing steadily over the past three years, and agent-related keywords have become popular as buzzwords.

Finally, foundation models have become established as a general term, but world models and physics-aware AI, which have been newly focused on since last year, are also growing steadily.

This is a graph showing the change in the number of papers containing words in the title, compared to last year.

As shown in the previous slide, words such as reasoning, multimodal, and reinforcement learning have increased significantly, while words such as diffusion and 3D have decreased.

Regarding the latter, I analyze that it is not that the field has been abandoned, but that it has permeated sufficiently as a technical field, so it is no longer an attractive word to include in the title.

The table I usually release shows the ranking of how much accepted papers are cited as of the time of the conference.

The number of non-citations was calculated based on the Semantic Scholar.

It can be seen that major foundation models such as SAM 3D and LLaDAV are attracting attention.

Also, until last year, there was an impression that generative models were numerous, but this year, papers related to video understanding, such as VLM and VLA, are relatively high in the ranking.

To evaluate from a more diverse perspective, I have ranked them by taking into account the selection of award candidates using AI, the number of stars on GitHub, and the handling on curation sites.

This table includes award-winning papers for which the publication on arXiv was relatively slow, such as VGG Omega, and papers that became a hot topic on SNS.

I have shown the ranking of citations within the CVPR 2026 accepted papers for past papers here.

From this table, you can see what kind of existing research the accepted papers are based on.

Note that this time, I have excluded papers from before 2023 from the count to focus on recent research activities.

In this conference, there are many papers that use GPT-4O and Gemini 2.5 as benchmarks, and it can be seen that closed models of that time and open large-scale models such as the Qwen series are cited in many papers.

In recent years, there are few papers that learn from scratch, and research that adds novelty based on existing large-scale models has become mainstream.

My impression of this conference is that Qwen 2.5 VL and VL are used in the video understanding field, and DINO V2 is still widely used in the 3D vision field.

I have newly developed a mechanism to extract the affiliation period of the author from the paper using LLM.

Based on this, I have summarized the accepted paper ranking by affiliation period for all CVPR papers from 2016 to 2026 in the form of a bar chart race, so please take a look.

Note that for the count, I have adopted a method of counting unique affiliations per paper.

The 2010s were a time when the United States was still strong, and Europe and China were entering the field, but you can see that China is gradually rising and monopolizing the top.

Even within China, the turnover between companies and universities is intense, and in recent years, Tsinghua University and Zhejiang University have been dominating the top in terms of the number of accepted papers.

In 2024, Google was in the top 10, but you can see that the top 10 in 2025 and the top 15 in 2026 are all occupied by Asian groups, led by China.

I have summarized the country-based acceptance rate by affiliation on the left side.

As per the recent trend, the structure where China accounts for about half and the United States accounts for about 15% does not change.

Japan is ranked 9th, accounting for 1.6% of the total.

On the right side, I have listed the top research institutions in Japan by the number of accepted papers.

Sony has had 16 papers accepted at this year's main conference.

This is 2nd in Japan, and 1st if limited to Japanese companies.

For the past few years, Sony has been sponsoring AI-related conferences such as CVPR, and in this conference, it has been participating as a platinum sponsor, exhibiting at Expo.
