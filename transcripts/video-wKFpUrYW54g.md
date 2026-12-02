# REL-SF4PASS: Panoramic Semantic Segmentation with REL Depth Representation and Spherical Fusion

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39420

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

This paper proposes I_L_S_F_ for paths to address a goal challenger in paranomic semantic segmentation. Existing depth methods and multi-model fusion fail to exposit the intrinsic geometric properties of paranomic images. We will introduce our methods in six parts.
Panoramic images capture a 360 degree views and are widely used in automobile driving and AR VR. Spherical data are projected onto 2D images using ERP projection. However, ERP cases suffer distortion, breaking continuous structure on the sphere. There are three main limitations for the previous works.
The first is the depth representation. H_H_A_ was designed for 2-D images and fail to capture panoramic cylindrico geometry. It requires intrinsics and only encodes four degree of freedom, leaving the second surface norm degree unrepresented. The second is the multi-model fusion. Existing strategies are suboptimal.
Sewing is heavily distorted with low information, central region is detailed rich, yet current methods apply uniform fusion. The last one is 3D robustiness. Models trained on fixed ERP inputs memorize projection patterns. Small camera rotation causes sharp performance drops.
For the overall architecture, we use a too strong structure. The first is the RGB one and the other one is the IEL depth one. The four-stage encoder inserts SMMF each with a lightweight gating network for region adaptive fusion weight.
HHA use 2D considerates while ERP projects onto a cylindrical surface, casing mismatch and requiring intrinsics, as shown on the right. A full 3D point needs 5 degree of freedom. HHA capture only 4, leaving lateral orientation unrepresented.
IEL is modeled in cylindrically considerate to match ERP. Pixel row and column convert direct to spherical angle, eliminating intrinsic. Each ERP channel have clear meaning. Rectified depth is the distance from the pixel to camera in 2D.
Lateral orientation angle is the angle between surface norm and the latitude tangent. Capture missing lateral orientation for 2D structure like wall and door. EG-VIA is a combination for pixel height and surface norm angle to gravity. We use a 45 degree threshold to fuse them.
Paranomic images have extremely regional difference. Existing methods use global decision. M_M_F_ refines fusion to regional level for optimal per region RGB_D_ strategy. M_M_F_ have three key detail. The first is sample on cylinder literal surface.
The second is light weight gating output property vector power region for expert fusion, forming MOE. The last one is soft to hard training. For the experiment on Stanford 2D 3D, we over take the strongest baseline by 2.35 MIOU. On SGA validation.
We reduce variance by 70%. For the visualization result, IEL reduce noise and sharpen boundaries, which is thanks to the L_A_ On the right, we have the poor class performance. We also do the ablation to show each IEL channel gains.
On the other hand, SMMF has gained more improvements. Thank you.
