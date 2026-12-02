# ProgTrack: A Multi-Object Tracking Algorithm with Progressive Matching Strategy

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39945

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone, my name is Chenghui Zhang from City University. Today I will present our work, Project on Multi-Object Tracking Algorithm with Progressive Matching Strategy. This work is done in collaboration with Guoqin Dong from Northwestern Polytechnical University and Wenjie Peng from City University. You can find our paper at this link show here.
First, let's talk about a task and challenges. Our task is multi-target tracking from a UAV perspective, focusing on vehicles and pedestrians. UAV tracking faces four main challenges. First, multi-scale targets with weak feature for small objects.
The second complex background and occlusions cause future corruption. Third, U_A_V_ lens shake leads to free misalignment. Fourth, high target appearance similarity result in poor discriminability. These challenges make U_A_V_ multi-object tracking very difficult.
Next, we introduce our motivation and core approach. Motivation, we imitate human eye tracking logic, which is easy first and progressive matching. Core idea, our proposed proptag adopts a three-stage matching framework, combined with an improved Carman filter, PKF.
The pipelines drive forward. We first match large targets, then small targets, and then finally handle reminding targets. After matching, we use the improved Kalman filter for post processing. Stage one is L_M_I_ matching for large targets.
We use I_O_U_ based matching which is simple and efficient. It's farce and accurate. It's especially suitable for large scale targets. As even here, I_O_U_ measures the overlap between two bounding boxes. Large target has high I_O_U_ and can be matched reliably.
Stage two is C_E_ re-ID for SMART targets. We design S_C_A_ and C_D_S_P_C_ and the Fusion module. We integrate a contact's information to enhance SMART targets future. SMART targets lacks details, so we use a spark shield and a channel attention.
plus contextual convolution to strengthen features. In R_O_C comparison, C_E_ re-identify the past A_U_C_ of ninety five percent, outperforming other methods. Stage three is tree RNA-D for reminding targets.
We exploit the invariance of relative positions among targets. Even with rotation, translation or scaling, the relative distances between targets remain stable. G_R_N_E_D_ is robust to length, streak and occlusion. The similarity maps clearly showing that.
G_R_N_E_D_ captures more reliable relat correlations than I_O_U_ especially under shake. We also provide the procedural code for G_R_N_E_D_ matching here. Post-processing is our pure common filter, P_K_F_ We continue tracking for thirty frames after track target lost.
Instead of dropping checks immediately, we keep predicting for certain friends. This strategy reduces I_D_ switches and the improves channeling continuity. As seen in the floor chart, only when a target is undetected for over thirty friends do we abandon it.
Now we show the experimental results. Data set We evaluate on this joint and N_D_M_T_ two standard U_V_V tracking benchmarks. The mo-tap M_O_T_P_ i_d_f_ one skek pilots show that our methods, ours, achieves the best overall performance.
The conclusion is that ROCCHAC achieves similar performance and strong robustness to length, shake and occlusion. Finally, we summarise our conclusion and main contributions. We propose ROCCHAC, a multi-object tracking algorithm with progressive matching strategy.
First, a progressive matching framework inspired by human eye tracking logic. Second, CE re-ID for context-enhanced small target features. Third, G_r and E_D_ for global relative position matching under lens shaker and occlusions. Fourth, is
pure common filter to reduce R_D_ switch and the improve jewellery continuity. Fifth, state of the art performance on this joint and and the M_T_ database. Thank you for listening.
