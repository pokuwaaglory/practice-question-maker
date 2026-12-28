# Practice Question Maker

A Python notebook that turns a short lesson note into 5 multiple-choice questions with an answer key, using Google's Gemini API. It is for tutors and teachers who need quick practice material.

## How it works
1. Paste a lesson note into the notebook.
2. The code asks the AI model for exactly 5 questions in JSON format.
3. It prints the questions with options A to D and an answer key.
4. If the model is busy, the code retries automatically.

## Example
**Lesson note:** Photosynthesis is how plants make food. Plants take in sunlight, water and carbon dioxide...

**Output:** 
1. What do plants use to make food?
   A. Sunlight, water, and carbon dioxide
   B. Sugar, oxygen, and soil
   C. Chlorophyll and oxygen
   D. Water and leaves only

2. What is the food that plants make called?
   A. Oxygen
   B. Glucose
   C. Carbon dioxide
   D. Soil

3. Where does photosynthesis mainly happen in plants?
   A. In the roots
   B. In the soil
   C. In the leaves
   D. In the sunlight

4. What is the green substance found in plants called?
   A. Glucose
   B. Oxygen
   C. Water
   D. Chlorophyll

5. What gas do plants release during photosynthesis?
   A. Carbon dioxide
   B. Oxygen
   C. Sunlight
   D. Glucose

Answer key: 1. A, 2. B, 3. C, 4. D, 5. B

## Testing and limitations
I tested the tool on 4 lesson notes (photosynthesis, fractions, the water cycle and nouns), 20 questions in total. I checked every question against its note, and I found no factual errors in the final version. Initially so options gave partially true answers so I had to rework or revisit the instruction and got it right on second try.

AI output can contain mistakes, so a teacher must review every question before using it.

## Privacy
Never enter real pupils' names or data. The API key is stored in Colab Secrets and is not in the code.

## Next steps
[One or two ideas in your own words, for example difficulty levels or exporting a worksheet.]
