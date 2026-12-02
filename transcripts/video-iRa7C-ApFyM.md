# CGHair: Compact Gaussian Hair Reconstruction with Card Clustering

- Kind: Poster
- Talk page and recording: https://cvpr.thecvf.com/virtual/2026/poster/38164

> Transcript of the talk's recording (asr_fallback), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

We present compact Gaussian hair, termed C G hair, a novel hierarchical clustering and encoding framework for compact human hair modeling. Given monocular video frames, we first reconstruct hair strands with our efficient strand generator. The strands are grouped by hair cards, which are further clustered into card groups. Each card group is assigned to a shared Gaussian texture for compact appearance modeling.
A specialized global M_L_P_ is used to compute spherical harmonics (S_H_ from the Gaussian textures. The 3D Gaussian splatting rendering is then adopted to perform free view rendering. Here we introduce our efficient image based strands generation pipeline. We use perm decoders to generate a guide map and a style map from guide code and style code.
The resulting maps are concatenated into a geometric hair texture and then decoded into three d strands by a p c a decoder. We then attach cylindrical Gaussian primitives to the strands and optimize them from images using the three D g s. We cluster the hair strands and use a guide strand to represent each cluster. We then calculate a local frame for each segment of the guide strand.
The hair card mesh geometry is then constructed following the strand, with a card width to ensure all strands fit within the card. With the card and strand we then generate the hair card geometry texture. The strand's points are projected onto the hair card, then represented by the barycentric coordinates and a delta offset along the mesh surface normal.
On the u v plane, the projected points are connected and fitted by a two d spline curve to form a two d strand texture. For our compact hair representation, we further group hair cards into clusters, using the generated geometry textures. A lodget is assigned to each strand, and then processed by a Gumbel softmax operation to generate a soft index.
The index is then used to fetch a strand appearance feature from a Gaussian appearance texture, which is shared by all the cards in the cluster. Then a lightweight globally shared MLP decoder is then used to decode the feature into s h coefficients for rendering. In this way it achieves over two hundred seventy fold per a meter compression.
Here we present the results of cg hair, including reconstructed hair strand geometry, Gaussian hair rendering, and dynamic simulation.
