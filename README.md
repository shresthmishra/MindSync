# MindSync: An AI-Enhanced Mindfulness Journal

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)

## Description

MindSync is a private journaling app for Android. Your entries and the AI both stay on your phone: a TensorFlow Lite model labels each entry with one of 28 emotions, and Gemma 2B writes a brief reflection.

## Screenshots

<img width="200" height="425" alt="MindSync_Home" src="https://github.com/user-attachments/assets/5a5dbd63-2d2c-409a-8646-bb4f321614a2" />
<img width="200" height="425" alt="MindSync_EmptyJournal" src="https://github.com/user-attachments/assets/2397cd70-55e7-4895-8fc1-1fc068c7c280" />
<img width="200" height="425" alt="MindSync_Journal" src="https://github.com/user-attachments/assets/8c899476-fb37-4e4f-8453-d75155063205" />



## Key Features

  * **Two-Tier AI Insight System:**
      * **Tier 1 (Sentiment Mapping):** Uses a TensorFlow Lite model trained on the GoEmotions dataset to categorize entries into 28 emotional states and provide immediate, context-aware mindfulness tips.
      * **Tier 2 (Deep Reflection):** Powered by **Gemma 2b** via MediaPipe GenAI. This tier generates unique, empathetic, and deep coaching reflections based on the raw text of your entries.
  * **Local-First Privacy:** Every byte of your journal, from the raw text to the generative AI reflections, is stored and processed locally using Room Database.
  * **Premium UX Details:**
      * Subtle copy-to-clipboard buttons for entries and AI reflections.
      * Dynamic "Jump to Today" navigation for easy access.
      * Calming, gradient-based UI built entirely with Jetpack Compose.

## Tech Stack

  * **Language:** Kotlin
  * **UI Toolkit:** Jetpack Compose
  * **Generative AI:** Gemma 2b (Quantized 4-bit)
  * **Inference Engine:** MediaPipe LLM Inference API & TensorFlow Lite (LiteRT)
  * **Architecture:** MVVM (Model-View-ViewModel)
  * **Database:** Room Persistence Library
  * **Background Tasks:** WorkManager for daily mindfulness reminders

## Getting Started

1. Clone the repo, open it in Android Studio and let Gradle sync.
2. Tier 1 works out of the box: the emotion classifier (`emotion_classifier.tflite`) is in `app/src/main/assets/`.
3. Tier 2 needs the Gemma 2B model, which is too large for GitHub. Download `gemma-2b-it-cpu-int4.bin` from Kaggle (you'll need to accept Google's Gemma terms), then:
   - Run the app once from Android Studio on your device so its files folder exists.
   - Open **Device Explorer** in Android Studio, go to `/data/data/com.sevenlabs.mindsync/files/`, right-click the `files` folder and choose **Upload**, then select the model file.
4. Run on a physical device. Tested on: Samsung Galaxy S24 (Snapdragon), 8 GB RAM, Android 17.

 Without the model file, the app still runs but skips the Gemma reflections.

---
<i>Thanks for reading, have a good one!</i>
