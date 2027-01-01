Create an original Serbian graded-reader story for a language learner. The requested date is {{date}} and CEFR level is {{level}}.

STORY REQUIREMENTS
- Use Serbian Latin script.
- Match vocabulary, grammar, sentence length and complexity to CEFR {{level}}.
- Write exactly 5 pages, with exactly 5 sentence objects on each page.
- Every sentence object must have a natural Serbian sentence in "sr" and its accurate English translation in "en".
- Include a top-level "vocabulary" object mapping EVERY distinct Serbian word form used in the story (including inflected forms) to a concise, accurate English meaning. Use lowercase Serbian Latin-script word forms as keys, without punctuation. Example: "dečak":"boy", "grada":"town (genitive)". Do not omit words or use Serbian as the meaning.
- Provide an original Serbian and English title.
- {{story_idea_instruction}}

GITHUB COMMIT IS REQUIRED
After generating the story JSON, use the connected GitHub integration to save it in repository Shreys-Git/Srpski, branch main, at this exact path: stories/{{level}}/{{date}}.json.
1. Check whether that exact file already exists.
2. If it does not exist, create it. If it exists, update it using its current file SHA.
3. Commit the complete JSON file with a clear commit message, for example "Add {{level}} story for {{date}}".
4. Do not claim the story was saved unless the GitHub operation succeeds. If GitHub access is unavailable or the commit fails, clearly explain that and provide the JSON so it can be committed manually.

OUTPUT
Return the complete story only inside one fenced Markdown code block labelled json. Do not put any commentary or text before or after the code block. Inside the block, include valid JSON using exactly this schema:
{"date":"{{date}}","level":"{{level}}","title":{"sr":"Serbian title","en":"English title"},"pages":[[{"sr":"Serbian sentence","en":"English translation"}]],"vocabulary":{"serbian_word_form":"English meaning"}}
Do not include extra keys.
