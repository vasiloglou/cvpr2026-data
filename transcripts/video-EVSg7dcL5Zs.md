# Event6D: Event-based Novel Object 6D Pose Tracking

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/36325

> Transcript of the talk's recording (gemini_youtube_url_transcription), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello everyone. I'm Jaehong Kang from the Visual Intelligence Lab at KAIST. Today, I'll present our work, Event6D, the first event-based framework for novel object 6D pose tracking. This is joint work with my collaborators at KAIST and NVIDIA.

Let me first define our task. 6D pose tracking estimates how an object's pose changes from the previous frame to the current one, given a CAD model and live sensor inputs. The key constraint here is novel objects. The test objects are never seen during training. This is a strict generalization setting that matches real-world deployment.

Existing trackers like FoundationPose use RGB and depth cameras, which run at only about 30 frames per second. Under fast motion, this causes severe motion blur and the tracker fails, as shown on the left. Event cameras solve this. They capture brightness changes asynchronously with microsecond latency. By using events during the blind interval between depth frames, we can track at sub-frame rates, much denser than the original 30 Hz.

Most 6D pose trackers, including FoundationPose, follow a render-and-compare paradigm. They take the previous pose, render the CAD model at that pose, and compare the rendered image to the sensor input to refine the pose. Bringing events into this pipeline raises two key challenges. First, a modality gap. The rendered CAD image is RGB-depth, but the sensor stream is sparse events. You cannot directly compare them. Second, missing depths. Between two depth frames, depth simply doesn't exist, but reliable 6D tracking depends on depth. So we need a way to estimate depth during the blind interval. Our method can address both problems.

Our solution is image-depth dual reconstruction from events. On the left, an events-to-image network reconstructs an intensity image from the event stream. This bridges the modality gap so we can compare against the rendered CAD view. On the right, a depth extrapolation network takes the last known depth and the intervening events to predict depth at the current time step, filling the blind interval. Together, at any time, we now have both an intensity image and a depth map derived purely from the initial depth and events. This is the core enabler for dense tracking.

Here's how it plugs into tracking. At tau equals zero, we have real depths. For every sub-frame moment up to tau equals T, we use the dual-modal reconstruction module to produce a synthetic intensity and depth pair. We then feed these pair into the pose head to estimate the current pose. The process repeats recurrently, giving us pose estimates at event rates.

To train this, we build the first large-scale synthetic event dataset for 6D pose tracking. Over a thousand objects in dynamic scenes, which is essential for tracking. Each sample provides an RGB frame, the corresponding event frame, and depth ground truths, exactly the supervision our dual-modal reconstruction module needs.

For evaluation, we go from synthetic to real. Since no real-world event dataset exists for 6D pose tracking, we built our own, using OptiTrack for pose ground truths, an event camera, and RealSense for depths. We captured 14 novel objects at 120 FPS. Crucially, the test objects don't overlap with training, so what you will see next is a true sim-to-real novel object evaluation.

Here are the results on the real-world test set, evaluated at a 120 Hz pose query rate. EventTrack6D achieves the best accuracy across all metrics while running in real-time. In particular, it remains robust under the fast and dynamic motion where existing trackers tend to fail.

A qualitative comparison under rapid motion. FoundationPose drifts due to RGB motion blur, while EventTrack6D continues to track the object accurately. EventTrack6D is the first event-based framework for novel object 6D pose tracking, achieving state-of-the-art accuracy in real-time. Thank you for watching.
