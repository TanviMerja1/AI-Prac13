# AI-Prac13
Text Completion using Transformer-Based Models



# Install required libraries
!pip install transformers torch -q

# Import pipeline
from transformers import pipeline

# Create text generation model
generator = pipeline(
    "text-generation",
    model="gpt2"
)

# Take prompt from user
prompt = input("Enter your prompt: ")

# Generate text
result = generator(
    prompt,
    max_length=66,
    num_return_sequences=1
)

# Display generated text
print("\nGenerated Text:")
print(result[0]["generated_text"])
