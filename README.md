# Transformer-for-Text-Generation
Demonstrates text generation using Google's FLAN-T5-Large model via Hugging Face transformers.

**What's Inside**
1. Load google/flan-t5-large and its tokenizer
2. Manual pipeline: tokenize → model.generate() → decode
3. Reusable generate_response() function
4. Prompt experiments: instructions, Q&A, summarization, translation, and explaining transformer "attention"
5.  Observations on how adding context improves output quality on technical prompts
  
**Key Takeaway**

Output quality depends heavily on how much relevant context is in the prompt — vague or under-specified prompts on niche topics yield weaker answers.
