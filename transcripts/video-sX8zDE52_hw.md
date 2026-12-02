# DirectFisheye-GS: Enabling Native Fisheye Input in Gaussian Splatting with Cross-View Joint Optimization

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/39384

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

3D Gaussian spotting has enabled efficient 3D scene reconstruction from everyday images with real-time, high -fidelity rendering, greatly advancing VR and AR applications. However, since 3DGS relies on rasterization, most subsequent works involving fisheye inputs first undistort the images before training.
This leads to information loss from cropped edges and causes 3DGS overfitting in low-frequency zones, where it suffers from pixel stretching and interpolation, resulting in blur and floating artifacts. Moreover,
Even when the fisheye camera is correctly modeled, 3D GIS original per iteration random view selection training strategy ignores the cross-view correlations of a Gaussian, leading to insufficient and ambiguous optimization that degrade reconstruction quality, particularly at the edges of fisheye images, where distortion is most severe.
In this work, we propose direct fisheye GS, a method enabling native fisheye inputs and 3DGS training without pre-processing. Our main contributions lead. 1. A fisheye compatible 3DGS. 2. Cross-view joint optimization strategy addresses optimization ambiguity and enhances reconstruction quality. 3.
Soda performance in both indoor and outdoor, small and large scale scenes. Traditional fisheye camera models are computationally simple, but struggle to accurately describe the nonlinear distortions. We use a Taylor expansion for polynomial approximation, introducing four distortion parameters for a universal fisheye projection model.
We implemented the forward rendering and backward gradient propagation process based on this polynomial model in 3DGS. The detailed derivation steps and algorithm flow can be found in the paper. We further propose a cross-view joint optimization strategy to address the second problems mentioned above.
By establishing relationships between training views, we effectively constrain the shape, color and other attributes of the same Gaussian point across views during training, thus significantly improving cross -view geometric and photometric consistency. See the paper for details. Here we show the quantitative results on three public fisheye datasets.
Our method consistently outperforms all others, whether evaluated on training or testing views, small scale or large scale scenes, and indoor or outdoor cases. Here shows the qualitative comparisons on fisheye NERF dataset.
This is the qualitative comparison on den soft dataset. Our results are closer to the ground truth, exhibiting clearer details and better lighting effects. Here are more visual comparison in the original 3dgs_sibr viewer. 3dgt is not supported.
Here we show the CVO's effect under fisheye inputs. CVO markedly reduces oversized Gaussians at the edges of fisheye images, yielding much less floaters and clearer details.
We also integrate the results with fisheye inputs to Unity and realize a six DOF viewing experience on VR devices, which fully demonstrates the correctness and practicality of our method.
To summarize, we introduced direct fisheye GS, an extension of 3D Gaussian splatting that directly ingests fisheye images without undistortion. The fisheye camera modeling is more accurate, the proposed cross-view joint optimization strategy enhanced the reconstruction quality, and also applies equally to pinhole camera pipelines. Our results is compatible with existing 3D GS viewers and commercial tools.
Future work will focus on transferred pinhole camera-based techniques to further boost the shiree construction performance. Thanks for watching and listening.
