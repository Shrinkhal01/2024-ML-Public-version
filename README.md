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
