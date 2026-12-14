# Accident Detection Using Machine Learning

 - This project implements an accident detection system using a machine learning model trained on image data. The system can process video feeds or images to classify frames as either "Accident" or "Non-Accident."
 - Here I have uploaded the model in this repository.So enjoy!!
 - The accuracy of the model is around 82%.
 - Trained the model for 10 epochs.
 - The epochs are less since the higher number of epochs was leading to the  overfitting
 - The trained model is inside the folder saved_model.

## Email alerts (optional)
 - The app emails screenshots after 4 accident frames in a row (confidence ≥ 0.85, at most 2 emails per video).
 - Settings come from environment variables, never from the code. Copy `.env.example` to `.env` and fill it in.
 - `EMAIL_PASSWORD` is a Gmail App Password. Without these settings the app still runs and just skips the email.

## Input size
 - The saved model takes 720 × 1280 frames (height × width); `app.py` resizes every frame to that, and `train.py` uses the same size.

## How it works, layer by layer
 - **The model:** 6 layers. One video frame goes in and 2 probabilities (Accident, Non-Accident) come out. Almost all the weights sit in the last Dense layer.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/accident-fig-001-dark.svg">
  <img src="docs/figures/accident-fig-001-light.svg" alt="The model's 6 layers, from a 720 by 1280 frame to 2 probabilities, with the size and weight count of each layer">
</picture>

 - **The alert rule:** 4 confident accident frames in a row (confidence ≥ 0.85) send one email, at most 2 per video.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/accident-fig-002-dark.svg">
  <img src="docs/figures/accident-fig-002-light.svg" alt="The alert rule in app.py: each frame is resized and classified; 4 confident accident frames in a row trigger an email">
</picture>

 - **Honest limits:** 729 training images for about 7.3 million weights, so it can memorise instead of learn.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/accident-fig-003-dark.svg">
  <img src="docs/figures/accident-fig-003-light.svg" alt="Limits: 729 images in train/, about 10,000 weights per image, and what has not been measured yet">
</picture>
