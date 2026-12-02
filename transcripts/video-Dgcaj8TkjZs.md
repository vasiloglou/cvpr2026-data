# MoVieS: Motion-Aware 4D Dynamic View Synthesis in One Second

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39496

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We introduce MOVIES, motion-aware 4D dynamic view synthesis in one second. In one sentence, MOVIES is a feed-forward framework that jointly reconstructs appearance, geometry, and motion for 4D scene perception from monocular videos in one second. It's initialized from a geometrically pre-trained transformer, DGGT, and two additional heads, splatter head and motion head are learned for 4D dynamic view synthesis. Pixel-wise dense 3D motion maps are learned from novel view rendering and sparse point tracking supervision. Eight large-scale datasets for static and dynamic scenes from different sources with complementary annotations are mixed as our training dataset. The flexible framework design and diverse supervisions make MOVIES naturally supports various applications, such as novel view synthesis, 3D point tracking, scene flow estimation, and moving object segmentation. Next, we will show some visualization results of MOVIES. Thanks for watching. For more demos, please visit our project page. Code is also provided in GitHub.
