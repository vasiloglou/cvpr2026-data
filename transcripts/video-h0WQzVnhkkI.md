# Soft Modality-Guided Expert Specialization in MoE-VLMs

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36972

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, I am Zihao Bo from Beauto. In this short video, I will introduce our CVPR work, Soft Modality Guided Expert Specialization in MOE-VOMs or S-M-O-E -S SMOS. The motivation is simple.
MOE relamps have many experts, but the router usually treats modality structure too crudely. We showed that if routing follows a soft layer-wise vision text signal, we can improve both model accuracy and expert parallel efficiency. The three headline numbers are shown here, plus 0.9% on multimodal tasks.
plus 4 .2% on language only tasks and 56 .1% less EP communication overhead. Let us start with the routing problem. Existing MOUVOMs usually fall into two extremes. Hard routing manually separates vision and text experts.
This is easy to interpret, but it is too rigid. Soft routing lets every token go to any expert, which is flexible, but the experts are not explicitly guided to specialize. The figure on the right shows why this matters.
across lava 1.5 and the deep sea camo-based VOM. The token distribution and GS divergence change from early to deeper layers. Some tokens stay in modality specific while others become cross-modal. So the routine signal should also be soft and layer dependent.
Small begins with the soft modality score. Instead of asking whether a token is vision or text, we ask how vision-like or text -like is a token at the current layer. The score can be estimated in two ways. The attention-based version propagates modality at entity through attention.
The Gaussian statistics version scores tokens by their proximity to vision and text feature distributions. These scores then guide expert binning and the inter-bin mutual information loss, so experts groups learn modality preference without losing their flexibility of soft routing. Here we visualized
What this specialization looks like in the routing distribution shows creates clear correspondence between expert bins and modality patterns, especially in earlier layers where modality identity is stronger. The training curves show a similar story and their specialization experts tend to drift towards mixed model behavior.
With smalls, expert groups become more differentiated, while deeper layers remain more fusion-aware. This is exactly what we want: learned specialization, not hard-coded separation.
Now let us look at the main result table. The table is dense, so the most important columns are the mounting model average, the language only average, and the overall average. Hard routing and hybrid routing can create specializations, but usually hurt performance. SMAR improves this specialization signal, but these language results are still weak in this setting.
Small partition soft gives the best overall results here, plus 1.8% on multimodal tasks, plus 6.2% on language-only tasks, and plus 3.5 % overall on the deep-sea gamma in backbone. This slide summarizes the message from the table.
The important point is not just to make experts different. Forcing specialization can actually reduce accuracy, as shown by hard routing. SMOTS learns useful specialization from the soft modality structure, so it improves both multi -modal and language-only averages. Because full...
MOE backbones and 16 benchmarks. We get plus 0.9 % down multimodal tasks and plus 4.2% down language only tasks over the soft routing baseline. The same idea also helps deployment. Under expert parallelism, tokens are often sent across CPUs.
to reach their selected experts. This communication is expensive, especially in pre-field where revision tokens dominate the sequence. Because small learners modality preferred expert groups, we can place related experts together and keep more tokens local.
On two NVIDIA RM GPUs connected by 10Gb Ethernet, this reduces EP communication by 56 .1% on average and improves throughput by 12.3%. To wrap up.
Smoltz argues that modality specialization in MOU VOMs should be soft learned and deployment aware. We introduce soft modality scores, expert binning and an interbin mutual information objective. Together they align routing with how vision and text actually fuse inside the model.
This gives better accuracy and lower communication cost for MLE-based vision language models. Thank you for watching.
