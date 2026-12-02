# Lighting in Motion: Spatiotemporal HDR Lighting Estimation

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37561

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We present lighting in motion, spatiotemporal HDR lighting estimation. Given an input image, lighting estimation consists of extracting a 360 lighting representation of the scene. We identify five properties of light a complete lighting estimation method must take into account. Lighting varies in space. A good prediction should be spatially grounded.
Lighting varies in time. Lighting estimation should be temporal. Lighting has a high dynamic range. The prediction should capture this wide range without saturating. Lighting can be both near, as is the case for indoor sources, or far, as for outdoor scenes. Lighting has high details. A prediction should reproduce plausible high frequencies of the environment.
Our method focuses on all those properties simultaneously. From a single input image or a video, we predict spatially varying HDR lighting in a temporally consistent manner. Here's how it works. From the input, we first predict depth and field of view using off-the-shelf networks. They are then combined to a point cloud where we place a sphere.
We compute condition maps that are fed to our trained diffusion transformer to paint a sphere, mirror, or diffuse at different exposure values. Those predictions are used to optimize an HDRI map using a differentiable renderer. The HDRI can then be used to relight objects.
Our network is trained on a specially designed synthetic data set containing virtual light probes. Please refer to the paper for additional details. We present results on our sequences test data set. Notice how 4D lighting's prediction barely changes, whereas ours change as expected. Further, the video model produces smoother temporal outputs.
Our method also beats state-of -the-art methods quantitatively on absolute luminance, textures, and colors. More metrics in our paper. Here are additional in-the-wild results. See how the bear is lit as the light is turned on.
how the scooter moves from light to shadow. Our method can deal with moving cameras, as well as eye frequency reflections.
It can deal with fastly changing lighting environments and predict spatially grounded lighting estimations. Our novel geometric maps are essential for spatial grounding. Here we show a sphere moving back and forth while keeping a constant screen size.
When using only depth as conditioning to the model, the output sphere cannot distinguish between farther in light or closer in shadow, it averages both. However, when introducing the distance and direction to the sphere as input maps to the network, the model can now smoothly transition between shade and light getting closer to the ground truth. A direct application of our method is in virtual production.
The background image or sequence, in this case an AI generated image, can be paired with our method to obtain an HDRI that is used as lighting environment in a light stage. Actors can then perform on the realistic illumination corresponding to the background. Here is another example.
Our paper and code are available on our web page. Thank you.
