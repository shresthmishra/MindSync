# MindSync: An AI-Enhanced Mindfulness Journal

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)

## Description

MindSync is a private journaling app for Android. Your entries and the AI both stay on your phone: a TensorFlow Lite model labels each entry with one of 28 emotions, and Gemma 2B writes a brief reflection.

## Screenshots

<img width="255" height="557" alt="image" src="https://github.com/user-attachments/assets/c5518ea9-8d44-4d43-955f-40ffe3b44675" />
<img width="252" height="541" alt="image" src="https://github.com/user-attachments/assets/c6cfd6a3-023a-48d9-b3b8-0395fc5a5125" />
<img width="215" height="469" alt="image" src="https://github.com/user-attachments/assets/38c68c6a-cddf-4106-bed6-ecdc34b626c9" />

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


---
<i>Thanks for reading, have a good one!</i>
