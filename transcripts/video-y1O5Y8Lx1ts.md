# Beyond Matching to Tiles: Bridging Unaligned Aerial and Satellite Views for Vision-Only UAV Navigation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37918

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. Today I will introduce our project, a U-A-V autonomous navigation method based on cross-field orientation regression network. In recent years, cross-field geo-localization has shown great potential for U-A-V navigation in environments where GPS signals are unavailable.
However, existing motion to tiles paradigm has limitations such as localization accuracy bottleneck, ignores heading, sensitive to tile misalignment and so on. Our motivation is directly requests a precise position and heading of a UAV view patch from four neighboring satellite tile features while improving localization under cross-view misalignment.
This is the pipeline of our method in training mode. The model takes four adjacent satellite image tiles with relative coordinates and one UAV view patch as input. The parameter sharing glove module is used to extract features from the input image patches. The R_C_E_ module encodes the relative coordinates. The cross attention module captures crucial cross view features.
The PSG module aggregates similarities to obtain a weighted position vector. Finally, two separate branches jointly regress the position and heading. Existing data sets rarely consider unaligned scenarios. Our data sets focuses on arbitrary rotations and misalignment between cross-view patches, and provides heading-aware annotations.
Here are our experimental results. We have detailed analysis on localization and navigation performance, showing our method outperforms baselines in all matrix. Moreover, we study the impact of dataset scale, multi-city diversity, weather augmentation on performance, and we also report model efficiency.
To comprehensively analyze influencing factors, we conduct multi-granularity analysis at three levels: city level, remote sensing block level and sample level. Furthermore, we construct a purely vision-driven navigation scheme and compare it with baseline methods. Three navigation videos are selected for qualitative visualization.
In conclusion, we go beyond standard CVGL by jointly estimating geo-localisation and heading in a vision-only manner. Extensive experiments show our single-state regression network is robust to parallax, misalignment and sparse features. Thank you, and for more interesting works please visit our homepage.
