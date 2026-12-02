# Structured Presenter Script (NotebookLM two-host, engaging draft)

### [SLIDE 1] sl_01_3d-reconstruction-geometry-and-spatial-int
**DIALOGUE:**
- **Iapetus:** Okay, before we dive in — what does it actually mean to reconstruct the 3D world from a picture? Because a photo is already 'the world,' right?
- **Erinome:** That's the exact question this whole deck is built around. A photo is a flat shadow of a 3D scene. Getting the real shape back is genuinely hard, and that's the field we're touring: 3D reconstruction, geometry, and spatial intelligence.
- **Iapetus:** So it's the inverse — going from the flat picture back to depth and shape.
- **Erinome:** And three big ideas will keep recurring: why going from cameras to 3D is so hard, how new models predict pose and geometry in a single pass, and this uncomfortable truth that a pretty render is not the same as an accurate surface.
- **Iapetus:** And everything's tied to actual named work?
- **Erinome:** Every claim. Real papers, real people. Our first anchor is a depth paper called Iris. Let's set the map first.

### [SLIDE 2] s-events
**DIALOGUE:**
- **Iapetus:** So give me the lay of the land. What are the headline talks?
- **Erinome:** A few really vivid ones. There's Smoke SVD — reconstructing full 3D volumetric smoke from a single view. Think about that: smoke, from one photo.
- **Iapetus:** That sounds almost impossible. Smoke doesn't even have a surface.
- **Erinome:** Right, that's why it's a great stress test. There's also D4RT, which rebuilds dynamic 4D scenes — moving scenes — in a single pass, and Energy GS from Tianji Jiang on aligning camera pose in Gaussian splatting. Plus the Multimodal Learning and Applications workshop.
- **Iapetus:** And the papers people keep citing?
- **Erinome:** Iris on language-guided depth, From Pairs to Sequences on keypoint tracking, CUPID on joint object-and-pose reconstruction, a Hermite radial basis function surface method, and GeoGuide on 3D semantic segmentation. That's our itinerary.
- **Iapetus:** Great — let's start with why any of this is hard.

### [SLIDE 3] sl_02_the-3d-reconstruction-problem-recovering-p
**DIALOGUE:**
- **Iapetus:** So why is one photo not enough? Naively it feels like plenty of information.
- **Erinome:** Here's the intuition. A photo is a flat projection of a 3D world, which means infinitely many different scenes could have produced that exact image. You're trying to invert something that threw away information.
- **Iapetus:** And what exactly are you trying to recover?
- **Erinome:** Three coupled unknowns. Camera pose — where the camera sat and how it was tilted. Depth — how far each point is. And geometry — the underlying shape. And they're tangled: get the pose wrong, and depth and shape warp right along with it.
- **Iapetus:** Like trying to guess a room's size from a doorway photo — a tiny nearby chair and a huge far one can look identical.
- **Erinome:** That's precisely scale ambiguity, and the Iris team — Ziyao Zeng, Jingcheng Ni and colleagues — tackle it in monocular depth by feeding in language as an extra cue that shrinks the space of possible answers.
- **Iapetus:** So words literally narrow down the geometry.
- **Erinome:** Exactly — proof that from images alone, the problem is genuinely ambiguous and needs extra information to pin down.

### [SLIDE 4] sl_03_why-correspondence-makes-pose-and-geometry
**DIALOGUE:**
- **Iapetus:** Okay, but with multiple photos you can triangulate, right? Like how two eyes give depth.
- **Erinome:** Yes — but only if you first solve the correspondence problem: recognizing that the same real-world corner or texture patch shows up in different images. That matching is the fragile foundation everything sits on.
- **Iapetus:** Why so fragile? Give me a number.
- **Erinome:** Think of it this way: if a point can only be tracked across two frames instead of twenty, its 3D position is barely constrained. Two pipelines depend on this — SLAM, which builds a map while tracking the camera, and Structure-from-Motion, which recovers cameras and 3D points from a pile of images.
- **Iapetus:** And bad matches mean the whole thing drifts.
- **Erinome:** Pose drift accumulates, yes. So Yepeng Liu, Hao Li and colleagues — in From Pairs to Sequences — retrain keypoint detectors with sequence-aware reinforcement learning, rewarding points that survive across a whole sequence.
- **Iapetus:** So longer tracks, cleaner geometry.
- **Erinome:** Exactly — durable tracks feed better SLAM and SfM. Reconstruction difficulty often traces straight back to this matching front end.

### [SLIDE 5] sl_04_what-representation-should-hold-the-recove
**DIALOGUE:**
- **Iapetus:** Say we've recovered pose, depth, geometry. Where do we actually put all that? What's the container?
- **Erinome:** Great question, and keep it in mind all talk. One natural container is a point cloud — just an unordered set of 3D points floating in space. Direct, but messy: it has no grid, no order, so standard neural networks struggle to consume it.
- **Iapetus:** So people bolt on a special 3D encoder first?
- **Erinome:** Usually, yes — a pre-trained 3D encoder before any reasoning. But the Sage system skips that entirely. It builds a 3D multimodal large language model that reads raw point clouds directly, no pre-trained 3D encoder at all.
- **Iapetus:** How does a language model read a cloud of points?
- **Erinome:** Vector quantization — VQ — turns continuous points into a discrete vocabulary. The point cloud becomes literally a foreign language the model learns to read.
- **Iapetus:** So the geometry we sweated to recover gets handed straight to reasoning.
- **Erinome:** Right — blurring the old line between reconstructing a scene and understanding it.

### [SLIDE 6] sl_05_one-pass-to-pose-and-geometry-the-feed-for
**DIALOGUE:**
- **Iapetus:** Quick aside — this reminds me of how early photographers had to develop each plate by hand in a darkroom, one careful chemical step after another, and one slip ruined the whole thing.
- **Erinome:** That's a perfect picture of classical reconstruction. It's a staged pipeline: match features across image pairs, estimate cameras, triangulate, then recover surface — and every pairwise match adds quadratic cost.
- **Iapetus:** Quadratic meaning it blows up fast as you add images.
- **Erinome:** Right. The feed-forward multiview registration transformers summarized at the conference flip that: they predict global metric camera poses in a single pass. No staged darkroom — the quadratic pairwise cost vanishes and calibration stops being separate preprocessing.
- **Iapetus:** Does this hold for moving scenes too?
- **Erinome:** That's the striking part. D4RT reconstructs dynamic 4D scenes — geometry changing over time — in a single feed-forward pass, no per-scene optimization.
- **Iapetus:** So geometry's becoming something you predict, not something you solve each time.
- **Erinome:** Exactly — a learned prior rather than a bespoke solve.

### [SLIDE 7] sl_06_cupid-modeling-object-and-camera-pose-as-c
**DIALOGUE:**
- **Iapetus:** Here's what bugs me: most methods assume you already know the camera. What if you don't?
- **Erinome:** That's precisely the question CUPID asks. Binbin Huang, Yi Ma, Shenghua Gao and colleagues build a generative 3D reconstruction framework that models the full distribution over both the object and the camera pose jointly.
- **Iapetus:** Generative meaning it imagines shapes, not just measures them?
- **Erinome:** Right — it uses a flow-based model, which transforms random noise into structure through a learned flow. Two stages: first it generates a coarse 3D shape plus 2D-to-3D correspondences and solves pose from them; then a second stage, conditioned on that pose, injects pixel-aligned image features to refine the object.
- **Iapetus:** So coarse shape comes first, pose falls out of it, and the pose then steers the refinement.
- **Erinome:** And the conceptual point beats the architecture: shape and viewpoint are coupled latent variables. Pose uncertainty gets folded into the generative process.
- **Iapetus:** Instead of pretending calibration is already done.
- **Erinome:** Exactly — that's what it means to make camera pose part of reconstruction, not a solved preprocessing stage.

### [SLIDE 8] sl_07_decoupling-gaussian-prediction-from-pixels
**DIALOGUE:**
- **Iapetus:** I keep hearing 'Gaussians.' Give me the plain version before we go deeper.
- **Erinome:** Think of the scene as built from thousands of tiny fuzzy blobs. In feed-forward splatting, the standard move is to glue one blob to one pixel of the input image.
- **Iapetus:** So the blobs inherit the image's grid, not the scene's actual structure.
- **Erinome:** Exactly the problem. Jiawei Ren, Jiahui Huang, Zan Gojcic and colleagues propose TokenGS, which decouples blobs from pixels using learnable tokens — flexible carriers that hold the Gaussians. Now you can regularize at the level of real scene structure, not image resolution.
- **Iapetus:** It's like organizing by what's actually in the room instead of by the camera's pixel grid.
- **Erinome:** Nice. And a complementary problem: standard 3D Gaussian splatting needs slow iterative optimization. Can Wang, Lei Liu, Wei Jiang and Dong Xu's Z-Order Transformer uses a space-filling Z-order curve to give the transformer spatial locality and predict Gaussians directly.
- **Iapetus:** So photorealism, but no per-scene optimization loop.
- **Erinome:** Right — real-time, single-pass, still photorealistic.

### [SLIDE 9] sl_08_where-feed-forward-falls-short-scale-detai
**DIALOGUE:**
- **Iapetus:** This all sounds like feed-forward wins. Where does it actually break?
- **Erinome:** Three places, in our reading: high-frequency detail gets lost, outliers slip through, and big unbounded scenes lose global consistency. CARVE, from the critical-factors work on 3D visual geometry estimation, targets the detail and consistency side with new losses and architecture.
- **Iapetus:** Give me a concrete case of the scale one.
- **Erinome:** Picture reconstructing a whole city block — the pairwise cost explodes as N squared. Leo Kaixuan Cheng, Ruofan Liang, Nandita Vijaykumar and colleagues' MERG3R uses divide-and-conquer: partition the problem and merge, cutting cost from N-squared down to N-squared over K.
- **Iapetus:** Split it, solve the pieces, stitch them back.
- **Erinome:** And optimization hasn't vanished either. Yu Gao, Tianji Jiang, Yufeng Yue and colleagues' Energy GS shows RGB-only Gaussian reconstruction still needs image-energy-guided pose alignment to kill artifacts.
- **Iapetus:** So the honest system is a hybrid, not transformer-instead-of-geometry.
- **Erinome:** Right — transformer for priors and init, then selective geometric refinement.

### [SLIDE 10] sl_09_geometry-as-a-learned-prior-transformer-fr
**DIALOGUE:**
- **Iapetus:** Let's tie this thread off. What's the one sentence to remember?
- **Erinome:** The transformer has become the new front end to geometry — not a replacement for it. Think of it as a very good sketch artist who roughs in the scene fast, then a careful surveyor cleans up the measurements.
- **Iapetus:** So which works are the sketch artist?
- **Erinome:** CUPID from Huang, Ma and Gao does joint object-and-pose generative modeling, while TokenGS from Ren, Huang and Gojcic and the Z-Order Transformer from Wang, Liu, Jiang and Xu make feed-forward Gaussian prediction stable and real-time. Geometry really is being learned as a prior.
- **Iapetus:** And the surveyor?
- **Erinome:** The critical-factors study, Cheng and Vijaykumar's MERG3R, and the Energy GS pose alignment. They warn: high-frequency detail, outliers, and scale still need explicit machinery.
- **Iapetus:** So the strongest systems pair single-pass priors with partitioned compute and alignment.
- **Erinome:** That's the synthesis — don't overclaim, but don't dismiss the shift.

### [SLIDE 11] sl_10_3d-gaussian-splatting-photorealism-in-real
**DIALOGUE:**
- **Iapetus:** We've circled 3D Gaussian splatting a lot. Can we just pin down what it is?
- **Erinome:** 3DGS represents a scene not as a mesh or a signed-distance field, but as thousands of tiny translucent ellipsoids — squished blobs — each a local basis function carrying its own color and opacity.
- **Iapetus:** Local basis function meaning each blob only cares about its little patch of space?
- **Erinome:** Blanc, Deschaud and Paljic, in their Hermite radial basis function work, note that 3DGS and a method called RayGauss both use these local basis functions to represent radiance — and because the rendering step is differentiable, you can optimize the blobs directly against the input photos.
- **Iapetus:** So you tune the blobs until the render matches the pictures.
- **Erinome:** Right. And as Sharafeldin, Mikaeili and colleagues stress in Semantic Foam, the payoff is photo-realistic novel view synthesis at real-time speed.
- **Iapetus:** Differentiable, fast, image-supervised. No wonder it's everywhere.
- **Erinome:** It's become the field's main experimental substrate — the base almost every new idea builds on.

### [SLIDE 12] sl_11_making-3dgs-practical-faster-training-and
**DIALOGUE:**
- **Iapetus:** If it's everywhere, is it actually practical yet, or still a research demo?
- **Erinome:** Getting there fast. Standard 3DGS trains by iteratively growing and splitting blobs, which is slow. EDGS replaces that with a dense, geometry-based initialization and hits standard quality in about fifteen percent of the training time.
- **Iapetus:** Fifteen percent — so where you start really matters.
- **Erinome:** That's the whole lesson. Seed the blobs from geometry instead of growing them blindly, and you recover most of the quality for a fraction of the compute.
- **Iapetus:** And what about running it, not just training it?
- **Erinome:** That's SEELE — a unified acceleration framework for real-time Gaussian splatting on mobile devices. Up to a 6.3-times speedup and a 39.1 percent cut in model size.
- **Iapetus:** So it fits on a phone now.
- **Erinome:** Right — together these turn 3DGS from a demo into a real systems layer, with training cost and mobile footprint as first-class engineering targets.

### [SLIDE 13] sl_12_photorealism-is-not-a-usable-surface
**DIALOGUE:**
- **Iapetus:** Okay, provocative one: if the render looks perfect, isn't the geometry basically solved?
- **Erinome:** That's the trap of this whole section, and the answer is no. A cloud of translucent blobs can match every training photo and still not describe a single coherent surface.
- **Iapetus:** Wait — how can it look right but not be a surface?
- **Erinome:** Because there's no watertight boundary, no reliable distance you could measure or collide against. For flying a camera around, fine. For robotics, simulation, measurement, editing — decisive failure. You need geometry you can trust, not a picture that merely looks right.
- **Iapetus:** So where does it break worst?
- **Erinome:** Thin structures, sharp edges, discontinuities. Blanc, Deschaud and Paljic answer this in their Hermite radial basis function surface work: use the same differentiable-rendering machinery, but reconstruct an explicit implicit surface.
- **Iapetus:** So add a surface-aware goal on top of just matching pixels.
- **Erinome:** Exactly — photometric loss alone won't pin down an edge.

### [SLIDE 14] sl_13_from-blobs-to-editable-analytic-primitives
**DIALOGUE:**
- **Iapetus:** So if fuzzy blobs give you looks but no structure, what's the opposite extreme?
- **Erinome:** Fit a small number of clean, analytic shape primitives. Think LEGO instead of clay — a few well-defined pieces you can name and edit, not an infinite mush of blobs.
- **Iapetus:** What kind of pieces?
- **Erinome:** Ganeshan, Gadelha, Groueix, Chen, Chaudhuri and Kim introduce super frustums in their Residual Primitive Fitting work — basically a generalized truncated cone, expressive but still editable, fit residually so each new piece explains what the last ones missed.
- **Iapetus:** Residual meaning it patches the leftover error each round.
- **Erinome:** Right. And DualPrim from Meng, Chen, Yang, Chen, Liu and Gao goes further with add-and-subtract: positive superquadrics add material, negative ones carve it away — so a handful of shapes captures holes and concavities.
- **Iapetus:** So where splats optimize for pixels, these optimize for something a human can grab and edit.
- **Erinome:** Exactly — a compact geometric description you actually want when a scene must be measured or hand-modified.

### [SLIDE 15] sl_14_from-static-splats-to-motion-aware-4d-reco
**DIALOGUE:**
- **Iapetus:** Everything so far is a frozen scene. But the world moves — people walk, doors open.
- **Erinome:** Right, and adding time turns 3D into 4D: every blob now has to be placed not just in space but across the whole sequence. The hard part is camera motion and object motion get tangled together.
- **Iapetus:** And naive methods just... blur?
- **Erinome:** They smear everything into a soft mush, because temporal samples are sparse. Chenguo Lin, Yuchen Lin, Panwang Pan and colleagues attack the speed of it in MoVieS — Motion-Aware 4D Dynamic View Synthesis — predicting pixel-aligned dynamic Gaussians in a single feed-forward pass. The title says 'in one second.'
- **Iapetus:** One second? For a whole moving reconstruction?
- **Erinome:** Treat that as a directional latency claim, not a guarantee across all hardware. The complementary trick, coming up next, is separating the static background from the moving foreground so long sequences stay coherent.
- **Iapetus:** So don't move what isn't moving.
- **Erinome:** Exactly — that idea carries the next few slides.

### [SLIDE 16] sl_15_separating-what-moves-lifespans-and-flow-s
**DIALOGUE:**
- **Iapetus:** So the key insight is most of the scene isn't even moving?
- **Erinome:** Right — and forcing every blob to exist at every single timestamp smears the motion and destabilizes the geometry. Think of a long-exposure photo where a walking person becomes a ghostly streak.
- **Iapetus:** So how do you keep the moving parts sharp?
- **Erinome:** Zhanfeng Liao, Jiajun Zhang, Hongwen Zhang and colleagues' SharpTimeGS uses lifespan modulation: each Gaussian gets a controlled window of time when it's active. Short-lived moving detail stays crisp instead of being averaged away.
- **Iapetus:** So a blob for a passing car only 'lives' while the car's there.
- **Erinome:** And Wonjoon Lee, Sungmin Woo, Sangyoun Lee and colleagues' MoRGS takes the complementary route — flow-guided supervision, using how pixels move between frames to split dynamic blobs from static ones.
- **Iapetus:** And the payoff?
- **Erinome:** Killing the background flicker — the static structure sits still while only the genuinely moving parts get re-estimated.

### [SLIDE 17] sl_16_from-deformation-to-parts-articulation-rea
**DIALOGUE:**
- **Iapetus:** Here's a gap that gets me: a video can render a drawer opening without ever knowing there's a drawer.
- **Erinome:** That's the exact problem. A smooth deformation field can make the pixels slide correctly and still have zero concept of a part, a hinge, or a joint. Pretty motion isn't a usable model.
- **Iapetus:** So how do you get from 'what changed' to 'which parts move how'?
- **Erinome:** Tianjiao Yu, Vedant Shah, Ismini Lourentzou and colleagues make parts first-class in Part2GS — a Gaussian splatting framework that models an articulated object's parts explicitly, not as one entangled blob.
- **Iapetus:** And can you infer the joints automatically?
- **Erinome:** Ruining Li, Chuanxia Zheng, Christian Rupprecht, Shangzhe Wu and colleagues' Particulate does exactly that — a feed-forward transformer takes a static mesh and, in one pass, infers the parts, their kinematic tree, and the joint types.
- **Iapetus:** Like a hinge versus a sliding drawer.
- **Erinome:** Revolute versus prismatic, yes — that's the manipulation-ready output robotics and simulation actually need.

### [SLIDE 18] sl_17_fast-dynamics-under-hard-sensing-event-onl
**DIALOGUE:**
- **Iapetus:** All these dynamic methods assume clean frames. But the fastest motion is where cameras blur, right?
- **Erinome:** Precisely — and fast motion is exactly the regime where grasping and interaction matter. Normal cameras smear and drop information there. Event cameras solve it differently: each pixel independently reports brightness changes with microsecond timing.
- **Iapetus:** Microsecond — so it's a sparse but blisteringly fast signal.
- **Erinome:** Right, no full frames at all, just a stream of changes. Zijia Dai, Nico Messikommer, Davide Scaramuzza, Laurent Kneip and colleagues introduce FastEventDGS — described as the first event-only deformable Gaussian splatting for fast dynamic scenes.
- **Iapetus:** Deformable and event-only — unpack those.
- **Erinome:** Deformable means the Gaussians move and reshape over time; event-only means it reconstructs from the event stream alone, no RGB frames. They report higher PSNR — peak signal-to-noise ratio, a standard image-quality measure — than baselines.
- **Iapetus:** So the 4D story reaches into genuinely hard sensing.
- **Erinome:** Exactly — not just ideal capture.

### [SLIDE 19] sl_18_lifting-2d-semantics-into-3d-the-geometry
**DIALOGUE:**
- **Iapetus:** New thread: I want the 3D scene to know what things are, not just their shape. How?
- **Erinome:** Open-vocabulary 3D segmentation — labeling any object category you describe in words, even ones never in training. Most methods distill knowledge from powerful 2D vision-language models, which already know 'chair,' 'lamp,' anything.
- **Iapetus:** So project the 2D labels into 3D. Sounds easy?
- **Erinome:** It isn't — 2D features aren't consistent across viewpoints or along a surface, so labels smear or fragment in 3D. Like a decal that wrinkles when you wrap it around a curved object.
- **Iapetus:** How do you un-wrinkle it?
- **Erinome:** Tao, Wang and colleagues' GeoGuide adds hierarchical geometric guidance — using the scene's own spatial structure to fix those 2D-to-3D inconsistencies.
- **Iapetus:** And is there another angle on it?
- **Erinome:** Ding, Liu and colleagues' ExtrinSplat decouples geometry from semantics, because crisp boundaries and fuzzy language features optimize differently — bind them too tight and you blur one or the other.

### [SLIDE 20] sl_19_recognition-improves-detection-even-in-the
**DIALOGUE:**
- **Iapetus:** Let's ground this in driving. Can you do 3D detection with just cameras, no expensive LiDAR?
- **Erinome:** That's exactly camera-only 3D detection — placing 3D bounding boxes in the real world using only cameras. Way cheaper and more scalable than LiDAR, the laser-ranging sensor.
- **Iapetus:** So what's the catch?
- **Erinome:** The long tail. Vo, Phan and colleagues' SemLT3D point out that existing methods chase overall accuracy while ignoring severe imbalance — cars are everywhere in the data, but construction vehicles are starved of examples.
- **Iapetus:** And a self-driving car really needs to spot the rare construction truck.
- **Erinome:** Exactly the safety point. SemLT3D uses semantic-guided expert distillation plus explicit 2D-to-3D alignment — borrowing rich semantic signal from image features to rescue the rare categories.
- **Iapetus:** So the theme linking this with GeoGuide and ExtrinSplat?
- **Erinome:** Foundation-model semantics genuinely help 3D perception — but only once geometry keeps the labels spatially grounded.

### [SLIDE 21] sl_20_naming-an-object-is-not-knowing-where-it-i
**DIALOGUE:**
- **Iapetus:** Provocative question: if a model can perfectly name a 'chair,' does it know where the chair is?
- **Erinome:** That's the whole crux — and the unsettling answer is no. A vision-language model can confidently say 'chair' and have no reliable idea how far away it sits or how it'd look from another angle.
- **Iapetus:** How do you even prove that?
- **Erinome:** A diagnostic benchmark presented at the Multimodal Learning and Applications Workshop makes it concrete. It finds spatial VLMs have what the authors call 'consistent evidence insensitivity' — stable but wrong distance predictions even as the visual evidence changes.
- **Iapetus:** So it gives the same distance from two totally different views.
- **Erinome:** Same number, changed evidence — that's the tell. Semantic breadth and metric spatial reasoning are diverging, and aggregate scores overstate spatial skill.
- **Iapetus:** So the real test is whether the answer moves when the viewpoint moves.
- **Erinome:** Exactly — reserve 'spatial intelligence' for models with genuine geometric evidence sensitivity.

### [SLIDE 22] sl_21_two-tracks-diverging-vocabulary-vs-metric
**DIALOGUE:**
- **Iapetus:** So paint me the two tracks side by side.
- **Erinome:** Picture two runners. One track is clearly maturing: GeoGuide repairs distillation geometry, ExtrinSplat decouples semantics from structure, SemLT3D rescues the long tail. We can reliably attach arbitrary vocabulary to points and Gaussians while keeping geometric organization.
- **Iapetus:** And the other runner?
- **Erinome:** Flat on the ground. As that workshop benchmark shows, a model can name the chair and still give stable but wrong distances to it.
- **Iapetus:** So naming is racing ahead while metric reasoning barely moves.
- **Erinome:** That's the divergence. And the actionable ask for the community: require controlled viewpoint interventions, counterfactual scene changes, and metric-relation tests before calling any system spatially intelligent.
- **Iapetus:** Treat open-vocab labeling as semantics, not proof of 3D reasoning.
- **Erinome:** Exactly — don't let a good vocabulary score smuggle in a claim about geometry.

### [SLIDE 23] sl_22_when-rgb-fails-radar-and-adverse-condition
**DIALOGUE:**
- **Iapetus:** Most of these systems assume an RGB camera, nice lighting and clean color. What happens in fog, at night, on a shiny hood?
- **Erinome:** They inherit those assumptions from curated image datasets, and they break. Jiarui Zhang, Zhihao Li, Chong Wang and Bihan Wen challenge the RGB-only sensing one with RF4D — Neural Radar Fields.
- **Iapetus:** Neural field — remind me what that is?
- **Erinome:** A coordinate-based model that predicts scene properties at any 3D point. RF4D drives it from millimeter-wave radar instead of RGB or LiDAR, precisely because optical sensors degrade in bad weather while radar keeps returning signal.
- **Iapetus:** And the appearance failures?
- **Erinome:** A whole family. Ashish Kumar and Rajagopalan's Disco-GS handles colored, changing illumination, and their L2DGS handles low light; Derui Shan, Qian Qiao and colleagues' PolarGuide-GSDR uses polarization and deferred reflection so shiny specular surfaces stop confusing the geometry.
- **Iapetus:** Each fixes a different broken assumption.
- **Erinome:** Right — so benchmark each against its own perturbation, not against each other.

### [SLIDE 24] sl_23_uncertainty-as-a-first-class-output-not-an
**DIALOGUE:**
- **Iapetus:** This reminds me of the old engineering saying — a measurement without an error bar isn't really a measurement, it's just a guess in a nice font.
- **Erinome:** That's exactly the spirit here. A neural radiance field, or NeRF, learns a scene as a continuous function of position and viewing direction you can render from new angles. Ruxiao Duan and Alex Wong argue in Evidential Neural Radiance Fields that stunning rendering accuracy just isn't enough.
- **Iapetus:** Because it doesn't tell you what it doesn't know.
- **Erinome:** Right — they separate two kinds: aleatoric, the noise baked into the observations, and epistemic, the gaps in what the model has seen.
- **Iapetus:** Why does the kind of uncertainty matter?
- **Erinome:** Our reading: they call for different responses. Epistemic doubt shrinks if the robot goes and looks again; aleatoric noise doesn't, so you discount it instead of re-scanning forever.
- **Iapetus:** So calibrated uncertainty tells the system where to gather more evidence.
- **Erinome:** Or when to simply refuse to act.

### [SLIDE 25] sl_24_from-rendering-for-display-to-reconstructi
**DIALOGUE:**
- **Iapetus:** Big question to end the arc on: is a gorgeous render actually good enough to test a robot in?
- **Erinome:** That's exactly what Wanderland asks. Xinhao Liu, Jiaqi Li, Youming Deng, Ruxin Chen and colleagues ask directly: does turning captured video into 3D Gaussian Splats produce geometry grounded and photorealistic enough for open-world embodied simulation?
- **Iapetus:** And the answer's not automatically yes.
- **Erinome:** Right — because an agent that walks into a wall the map got slightly wrong fails no matter how pretty the render is. View-synthesis quality stops being a proxy for a usable simulator.
- **Iapetus:** And beyond just navigating — what about touching things?
- **Erinome:** That's Dexterous World Models from Byungjun Kim, Taeksoo Kim, Junyoung Lee and Hanbyul Joo. Today's digital twins are easy to build but static — good for looking, not for interacting.
- **Iapetus:** A world model being a predictor of how the scene changes when you act.
- **Erinome:** Exactly — twins you can grasp, which demands correct contact geometry and dynamics, not just surface looks.

### [SLIDE 26] sl_25_the-trustworthy-spatial-stack-sensing-unce
**DIALOGUE:**
- **Iapetus:** Let's stack the whole section up. What's the mental model?
- **Erinome:** Three layers, like a building. The foundation is robust sensing. RF4D from Jiarui Zhang and colleagues reconstructs outdoor dynamics with radar when weather beats cameras; the appearance-side methods we just met handle colored light, low light and reflections.
- **Iapetus:** And no single one is the winner.
- **Erinome:** Right — each relaxes a different physical assumption, so a real system needs several, plus a budget for cross-modal calibration. That's the ground floor.
- **Iapetus:** And the middle floor?
- **Erinome:** Honesty about the unknown — Duan and Wong's Evidential NeRF makes uncertainty a source-separated output that drives where to look next or when to abstain.
- **Iapetus:** And the top floor is action.
- **Erinome:** Wanderland and Dexterous World Models — so the real progress metric becomes embodied task success, with photorealism demoted to a proxy.

### [SLIDE 27] s-resources
**DIALOGUE:**
- **Iapetus:** So if I had to carry one thing out of the room?
- **Erinome:** The transformer is the new front end to geometry, but a pretty render still isn't a usable surface — and it certainly isn't spatial intelligence.
- **Iapetus:** From cameras to 3D, through feed-forward priors, all the way to robots that can trust what they see.
- **Erinome:** And the most-cited papers and talks are up on screen — Iris, CUPID, TokenGS, MERG3R, GeoGuide, and more.
- **Iapetus:** And everything else we mentioned?
- **Erinome:** It's in the linked analysis report — the complete set, links and all, so go chase whichever thread grabbed you.
- **Iapetus:** Thanks for wandering the whole stack with us.
- **Erinome:** Go build something you can actually measure.
