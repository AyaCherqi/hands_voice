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
- Emotion/Tone (voice style transfer)
- Audio (text-to-toned speech)
This allows not only translating sign language into text and speech, but also ensuring the spoken output carries the correct emotional tone.

## Proposed Methodology
<img width="6088" height="2136" alt="Image" src="https://github.com/user-attachments/assets/628102fc-1d52-4fca-9a23-666315e317c5" />
We propose a multimodal pipeline that connects sign recognition with emotion-conditioned text-to-speech.
Steps:

1. Sign Language Recognition
   - Capture video input of sign language gestures.  
   - Recognize gestures using a trained model.  
   - Convert gestures into text output.
   
2. Emotion Selection with Voice Reference  
   - The user selects an emoji representing an emotion (e.g., happy, sad, scared).  
   - Each emoji is linked to a short voice reference that carries the tone.  
   - The system extracts tone features (pitch, energy, rhythm).
   
3. Text-to-Speech (Conditioned on Emotion)
   - The recognized text is passed into a TTS model.  
   - The text-to-speech is conditioned by the emotion reference voice sample, ensuring the output is consistent with the chosen tone.
     
4. Speech Output with Emotion
   - The final speech sounds natural and expressive, reflecting both the signer’s words and intended emotion.  


## Proposed Models & Tools
...................................

## Repository Structure
<pre> 
├── data/ # Sign language datasets or collected samples 
├── models/ # Trained sign recognition models 
├── app.py # Main application 
├── static/ # Assets (emojis, icons, voice references) 
├── requirements.txt # Dependencies 
└── README.md # Project documentation 
</pre>
