# YOLO-ULM: Ultra-Lightweight Models for Real-Time Object Detection

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36363

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I'm excited to present our work, YOLO-World, for real-time object detection. Let me start with the background. The YOLO series is renowned for its balance of accuracy and speed in object detection. However, whether based on convolutional neural networks or attention mechanisms, existing architectures generally suffer from parameter redundancy and low computational efficiency. In particular, current methods are inefficient in modeling high-dimensional channel features, making it difficult to achieve true lightweightness while maintaining high accuracy. Therefore, our goal is to design an ultra-lightweight, real-time detection model that achieves a better balance between accuracy and speed.

To achieve this goal, we propose the YOLO-World architecture, which incorporates three innovative modules, D3C2F, RepDown, and FoCIoU, to meet strict real-time requirements. An accelerated version called YOLO-World-Turbo is developed by adjusting the parameters of the backbone network and model. We use YOLOv12 as the baseline.

First, in terms of feature aggregation, we propose the D3C2F module and compare its structure with the commonly used C2F and C3K2 modules that rely on standard convolutions or bottleneck designs, which either have too many parameters or a limited receptive field. D3C2F adopts a slice computation strategy. The intermediate feature map is divided into two parts. One part is directly connected to the concatenation block, while the other part is processed through multiple D3 modules, thereby reducing peak memory usage. D3 uses cascaded 7x7 depthwise convolutions to enhance high-level semantic information capture while significantly lowering computational cost.

Second, in terms of downsampling, we propose the RepDown module. Traditional downsampling modules, such as Conv-down, often cause significant loss of spatial information. The RepDown module employs dual-path parameter sharing, reducing the computational complexity from quadratic to linear. During inference, the two branches used in training are re-parameterized into an equivalent 7x7 depthwise convolution by aligning weights and biases with zero padding. This achieves efficient single-branch inference while preserving multi-scale feature extraction capability.

To address the issues of training instability and the neglect of hard/easy sample distribution in the CIoU loss function, the FoCIoU loss function is proposed. It reconstructs the IoU loss through non-linear interval mapping and introduces parameters beta and lambda to control difficulty perception and boundary regression. Through dynamic gradient modulation, this loss function drives the gradient toward zero for easy samples while amplifying the gradient for hard samples, thereby effectively alleviating the sample imbalance problem and improving regression accuracy.

YOLO-World includes five variants, all trained from scratch on the COCO dataset. The SGD optimizer is used with an initial learning rate of 0.01, linearly decaying to 0.0001. Data augmentation employs mosaic mixup and copy-paste. Inference speed is measured on an A100 GPU with TensorRT FP16.

We compare YOLO-World with state-of-the-art detectors. YOLO-World comprehensively surpasses existing real-time detectors such as YOLOv11, v12, v13, and RT-DETR. The Turbo version achieves comparable or even better performance than YOLOv12-Turbo with lower computational cost.

We conducted ablation studies on each of our design modules. The results show that our proposed D3C2F module, RepDown module, and FoCIoU loss function each contribute significantly to the final performance. Meanwhile, we also analyze the impact of various factors on performance, such as the behavior under different kernel sizes, padding choices, and group numbers.

We evaluated the performance of YOLO-World on different devices. On an RTX 4090 GPU, its inference speed outperforms YOLOv12, v13, and the Turbo version achieves the lowest CPU latency. With only 300 epochs of short training, YOLO-World still converges faster.

Through the comparison of heatmaps, it can be seen that YOLO-World focuses on target regions more intensively and accurately. In the visualization results under complex scenarios, YOLO-World is able to detect challenging samples, such as dense small objects, occluded objects, and transparent objects more accurately.

Finally, we summarize our work. We propose a novel efficient real-time object detection architecture that achieves the best balance between accuracy and speed. Through the innovative design of an efficient feature aggregation module and a parallel downsampling module, it effectively captures high-level semantic information and reduces computational cost. The improved loss function alleviates the model's limitation in distinguishing between hard and easy samples. Extensive ablation studies on the COCO dataset validate the effectiveness of these innovations, laying a foundation for building more efficient and powerful YOLO systems. That is all for my
