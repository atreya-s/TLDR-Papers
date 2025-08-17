# Native Segmentation Vision Transformers (NVIDIA)

## Overview
- Segmentation-centric backbone architecture built around a spatial grouping layer for better feature extraction at the embedding stage.
- Dynamically learn to group spatial pixels into tokens based on semantic similarity (replacing strided downsampling)
## Method
- Alternating Grouping Layers and Transformer Blocks
- Grouping Layers: Alternating Grouping Layers and Transformer Blocks
- This process dynamically groups input tokens into adaptive “centroids” (Xout), refining both the assignments and features iteratively to achieve content-aware, semantic downsampling that preserves meaningful image regions.
## Interesting Takeaways
- I liked the idea, there is merit to sorting similar pixels at the embedding stage; however, computationally it is very expensive, especially for non-natural images
## Adatability
- The only way it would scale for Medical Images (MRI/CT/etc..) is if, rather than passing a whole image, we passed a cropped ROI image/probability map
- Would be interesting to see this adapted with Unsupervised Learning Techniques 
