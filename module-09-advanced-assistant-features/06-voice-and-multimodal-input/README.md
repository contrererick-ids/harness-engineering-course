# Voice and Multimodal Input

## Learning Objectives

- Use voice modes for learning and hands-free work.
- Provide images, screenshots, documents, and video effectively.
- Understand the limitations of multimodal understanding.

## Theory

### Voice Modes

Assistants offer real-time voice conversations (e.g., ChatGPT Voice, Gemini Live, Claude voice mode), some with **native speech-to-speech** models (low latency, prosody) and others with a pipeline of speech-to-text → LLM → text-to-speech (Module 19). Some support live camera or screen sharing.

Good uses: practicing explanations aloud (the Feynman technique), language practice, interview rehearsal, brainstorming while walking.

### Image and Screenshot Input

- **Screenshots** of errors, UIs, diagrams, and whiteboards are extremely effective for debugging and studying.
- **Photos** of handwritten math or notes can be transcribed and checked.
- Tips: crop to the relevant region, use high resolution for text, and describe what you want ("Explain the bug shown in this stack trace").

### Documents and Video

- PDFs (text + images), slides, spreadsheets.
- Some models accept video or YouTube links (e.g., Gemini) and can summarize or answer questions with timestamps.

### Limitations (Module 5.09 Recap)

Counting, fine-grained spatial reasoning, small text, dense charts, and hallucinated details. Verify critical readings.

## Practice

### 🧪 Lab 1: Explain It Back

Use a voice mode to explain backpropagation for 5 minutes, with the assistant acting as a skeptical professor who interrupts with questions. Afterward, ask it for a list of your misconceptions.

### 🧪 Lab 2: Screenshot Debugging

Take screenshots of three real errors from your Module 3–4 labs (stack traces, shape mismatches). Compare the help you get from a screenshot vs. pasted text.

### 🧪 Lab 3: Lecture Video Summary

Using a model that accepts video (e.g., Gemini with a YouTube link), summarize one lecture from Karpathy's *Zero to Hero* with timestamps. Verify five timestamps.

## Key Takeaways

- Voice is excellent for active recall and rehearsal.
- Screenshots and photos accelerate debugging and studying.
- Verify the details of multimodal readings.

## References

- OpenAI Help: *Voice mode FAQ*.
- Gemini Help: *Gemini Live*.
- Claude Help Center: *Using voice mode*.
