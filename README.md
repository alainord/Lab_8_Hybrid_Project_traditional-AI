# Hybrid Traditional + AI Pipeline

This lab combines a traditional image processing step (color segmentation) with an AI classification stage.

## Steps
1. **Load Image:** Used the standard `peppers.png` image.
2. **Traditional Step:** K-Means color segmentation isolates the main object.
3. **AI Step:** The isolated region is classified using a pre-trained CNN (SqueezeNet).
4. **Analysis:** Demonstrates how combining traditional preprocessing and AI can improve focus and accuracy.

| Step | Description |
|------|--------------|
| 1 | Original Image |
| 2 | K-Means Mask |
| 3 | Isolated Object |
| 4 | Resized Input to AI + Classification Result |
