# Diffusion-Based Image Inpainting

**2024 Capstone Design Project · Yonsei University, School of Electrical and Electronic Engineering**

How can a diffusion model replace a background while preserving the original foreground object? This project takes an input image and a text prompt and generates a new background around the selected object. It combines object segmentation, edge conditioning, and latent blending to preserve the object's shape and texture as the background changes.

The project received the **Most Popular Award** at the 2024 EE-Festival Capstone Design Session.

[Final report (PDF)](Image-Inpainting-Capstone-Final-Report.pdf) · [Award certificate (PDF)](EE-Festival-2024-Most-Popular-Award.pdf)

## Approach

1. **Segment the foreground.** SAM-HQ produces a mask of the object to preserve.
2. **Generate and blend.** A Canny-conditioned ControlNet guides the diffusion model using object contours. Blended Latent Diffusion combines the original foreground with the prompt-driven background during denoising.
3. **Refine the background.** Self-Attention Guidance uses the model's attention maps to add detail in regions that would otherwise appear blurry.

The report includes qualitative comparisons with DALL-E 3 and Stable Diffusion inpainting, along with ablations that show how edge conditioning affects object boundaries and how attention guidance affects background detail.

## Team

Jinseong Kim, Eunyeob Yeo, and Haechan Shin. Project advisor was JongYoo Kim.
