# Visual Personalization Turing Test

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37807

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Today's AI can put your face anywhere. But here's the real question: forget your face. Could a model make something you would actually post? Something that feels like you? Visual personalization in 2026 basically means one thing: identity replication.
Train Dream Booth on your face, render it into new scenes. Fine, but that's surface. The way you see the world, your aesthetic, your culture, your eye, that's the real thing. So we flip the question, not does this look like me, but would I have made this? We call this the visual personalization touring test. A model passes if its output is indistinguishable to a human or a calibrated AI judge from content you might actually post.
Three things have to come together: a benchmark, a method, and a metric. Here's how we built each. Real user data is locked behind privacy, so we built our own. 10,000 synthetic personas, 174 countries, over 5,000 occupations. The trick is deferred rendering.
Each persona stored as structured text, lighting objects the way they shoot, like G buffers and graphics, fully reversible. Real users can plug in without exposing anything. Our method is VP rag. The headline, no fine tuning, no retraining. Runs in 100 milliseconds. Plugs into any image model. Five steps. We pull a user's most relevant pass posts. Tune how many based on prompt specificity.
Allocate budget across visual categories (foreground, lighting, background), rank the actual elements, then stitch it all into one enriched prompt. That's the whole loop. To evaluate its scale we need a metric, so we built v p t t score: four signals how well the prompt matches the persona, whether it lives in their visual subspace, how thematically consistent it is, and whether it's actually novel.
Correlation with humans, zero point seven eight, as good as a v l m judge at a fraction of the cost. Here's what falls out.
Six thousand human ratings, v p Rag wins sixty two percent of head to heads, naive retrieval gets high alignment by copy pasting captions, terrible novelty, we balance both. At scale, ten thousand personas, four tasks, one hundred and twenty thousand evaluations. v p Rag holds the lead with every back end we tried: Quen, g p t four o, Gemini, consistent everywhere. Now the expensive baselines: Dream Booth Laura.
DRUM (Flux Context) GPT-Image 1. We win 80 % against Dream Booth, 76% against Drum and Flux, and in Context approaches don't scale. Cost grows linearly with gallery size. Serving a million users on GPT-Image 1 would burn through millions of dollars. VP-RAG runs in milliseconds. Same quality, effectively free. That's the pitch.
Visual personalization reframed. Privacy safe data, no retraining. Validated metric, beats fine-tuning at a fraction of the cost. Paper, project page, all at snap-research.github.io slash vptt. Thank you.
