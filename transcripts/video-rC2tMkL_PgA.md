# Leveraging Multispectral Sensors for Color Correction in Mobile Cameras

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/37341

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We are excited to present our work Leveraging Multispectral Sensors for Color Correction in Mobile Cameras. Color correction is a fundamental step in the camera ISP that usually involves three steps: an illuminant estimation part, a diagonal white balancing to remove the illuminant color cast and a color space transform using a 3x3 matrix. The final output is a white balanced and device independent image.
This approach, though, has room for improvement. First, each step in the pipeline is subject to errors that are passed to the subsequent steps and get amplified. Second, using multispectral data carries additional information useful for both illuminant estimation and color manipulations.
In our work, we go beyond the use of an RGB sensor alone and we consider the additional information coming from a multispectral sensor to enhance the color correction pipeline. To do this, we use an end-to-end color correction model that jointly performs the three steps described before. We adapt two image-to-image architectures by adding a spectral encoder and merging the features coming from the RGB sensor and the multispectral sensor.
Both architectures are lightweight and suitable for mobile deployment. To train and evaluate our approach we generate a dataset by repurposing two spectral reflectance datasets by rendering them under a variety of natural and artificial illuminants and with multiple cameras.
In practice for each reflectance hypercube and illuminant spectral power distribution we use the RGB sensitivities to obtain the input RAW RGB image and then we use the multispectral sensitivities to get a multispectral image. Additionally we generate the ground truth image by rendering the scene under a neutral light in the XYZ color space and we generate the image metadata in order to compare with other literal approaches.
To simulate real-world geometric misalignments, for each multispectral image we sample a warping transform from a dedicated database and apply it. Here are some visual results of our approach. We obtain up to 50% improvement over illuminant estimation methods that use only RGB or only multispectral information.
Please scan the QR code to visit our project page with links to our source code, dataset and models. Also feel free to visit us at our poster at session two on Friday June the 5th at 4 p.m.
