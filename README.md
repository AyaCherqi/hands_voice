# HandsVoice: Sign Language to Emotion-Aware Speech System

## Problem Statement
Sign language translators often stop at sign-to-text or sign-to-speech conversion. However, traditional speech synthesis is flat and emotionless, which can cause misunderstandings or fail to capture the intent and feeling of the signer.
For example:
- Saying “I need help” in a sad tone vs. angry tone conveys different urgency.
- Saying “I’m fine” in a cheerful tone vs. tired tone changes the meaning entirely.
Thus, there is a **gap** in current solutions: how to preserve emotions when converting sign language to speech.

## Why Multimodality?
Human communication is inherently multimodal: we use gestures, text, voice, and emotions together. In assistive technologies, however, most systems rely only on one modality (e.g., just text or just speech). This creates limitations, especially for accessibility solutions aimed at the deaf and hard-of-hearing community.
### Our project explores multimodality by combining:
- Vision (sign language input)
- Text (intermediate representation)
- Prompt-based emotion control (using Gemini for flexible conditioning)
- Audio (emotion-aware text-to-speech output)
This allows not only translating sign language into text and speech, but also ensuring the spoken output carries the correct emotional tone.

## Proposed Methodology
<img width="6088" height="1952" alt="Image" src="https://github.com/user-attachments/assets/d6adb543-18d1-42fe-81c1-0ea6a8010670" />
We propose a multimodal pipeline that connects sign recognition with emotion-conditioned text-to-speech.
Steps:

1. Sign Language Recognition
   - Capture video input of sign language gestures.  
   - Recognize gestures using a trained model.  
   - Convert gestures into text output.
   
2. Emotion Selection via Prompt (Gemini)
   - The user now inputs an emotion as a text prompt (e.g., “sad tone”, “angry tone”, “excited tone”).
   - Gemini processes the prompt to extract stylistic features (tone descriptors, intensity, speaking style). 

3. Text-to-Speech (Gemini + TTS Model)
   - The recognized text + emotion prompt is passed into Gemini again to generate an emotion-conditioned instruction.
   - This instruction is fed into a TTS model (e.g., Google Cloud TTS), which adapts pitch, energy, and rhythm according to Gemini’s conditioning.

4. Emotion-Aware Speech Output
   - The final speech is natural, expressive, and consistent with the signer’s intended meaning.
   - The pipeline ensures both linguistic content (from sign) and emotional intent (from prompt) are preserved.


## Proposed Models & Tools
- Sign Recognition (Video → Text): Gemini processes video frames to recognize sign language gestures and directly converts them into text. Due to Gemini’s current processing limitation of 24 FPS, we decided to slow down videos with higher frame rates to ensure accurate gesture recognition and alignment with the TTS module. 
- Prompt-based Emotion Conditioning: Gemini interprets natural language prompts (e.g., “sad tone”, “excited tone”) to control the emotion and style of the generated speech. To achieve more precise and consistent emotion rendering in speech, we also decrease Gemini’s temperature parameter from 0.1 to 0.001, minimizing randomness in the generated audio output. These adjustments help us preserve both the linguistic content and the emotional expression in the final speech. 
- Text-to-Speech (Text → Audio with Tone): Gemini generates expressive speech where pitch, rhythm, and energy are adapted to match the chosen emotion or style.
- Multi-language Capability: Gemini supports multilingual input and output, enabling both sign-to-text and text-to-speech across multiple languages.
- Unified Framework: Using Gemini for all steps ensures a single, integrated pipeline instead of relying on multiple separate models.
- Deployment & Integration: A lightweight Flask interface connects video input and text prompts with Gemini’s outputs for real-time accessibility. 

## Related Work

HandsVoice builds on prior advances in sign language translation (SLT) and expressive speech synthesis. Foundational projects like the [MyVoice model](https://www.ischool.berkeley.edu/projects/2022/myvoice-machine-translation-american-sign-language) and the [Kinect Sign Language Translator](https://www.microsoft.com/en-us/research/blog/kinect-sign-language-translator-part-1/) converted gestures into text or basic speech. More recent work, such as [sign.mt](https://sign.mt/?lang=en), focused on modular translation pipelines and visual avatars.  

While these projects improved accessibility, they largely ignored emotional expression. HandsVoice fills this gap by generating speech that preserves both linguistic content and the intended emotional tone, moving toward truly expressive assistive communication.


## Project Comparison

| Project | Primary Functionality | Core Methodology | Emotion Handling | Key Strength |
|---------|---------------------|-----------------|-----------------|-------------|
| HandsVoice | Sign-to-Emotion-Aware Speech | Multimodal Pipeline (Gemini) | Explicit user prompting | Preserves emotional intent |
| sign.mt | Bi-directional Sign-to-Avatar | Modular Pipeline (open-source models) | None | Multilingual/offline capability |
| MyVoice | Sign-to-Text Captioning | End-to-End Vision Model | None | Generates captions for paragraphs |
| Kinect Sign Translator | Reciprocal Sign-to-Speech/Text | 3D Motion Sensor | Tracked but not used for speech | Enables reciprocal communication |

## Repository Structure
<pre> 
├── data/ # Sign language datasets or collected samples 
├── models/ # Trained sign recognition models 
├── app.py # Main application 
├── static/ # Assets (emojis, icons, voice references) 
├── requirements.txt # Dependencies 
└── README.md # Project documentation 
</pre>
