Update the learning progress files in the GitHub repository Shreys-Git/Srpski, branch main.

This is a Finish & Save request from the Serbian story reader. The story has been completed:
{{story_json}}

Calendar tracking start date:
{{calendar_start_date}}

New vocabulary to add:
{{new_words_json}}

REQUIRED CHANGES
1. Update vocabulary/saved-words.json. If it does not exist, create it with schema {"words":{}}. Merge every submitted word into the existing "words" object. Use the Serbian word (lowercase) as the key. Store each entry with "meaning", "sentence_sr", "sentence_en", and "dates_saved" (an array of YYYY-MM-DD strings). Preserve all existing words and dates. Never delete or overwrite an existing saved word; if a word already exists, preserve its existing entry and only add a missing date if appropriate.
2. Update calendar/completed-stories.json. If it does not exist, create it with schema {"start_date":"YYYY-MM-DD","completed":{}}. If "start_date" is missing, set it to the submitted calendar_start_date; otherwise preserve the existing start_date. Add or update the entry for {{date}} under "completed", recording "level", "title_sr", and "title_en". Preserve every other calendar entry. Completing the same date again must not create a duplicate.
3. Commit BOTH file changes to main. Prefer one Git commit containing both files. For each existing file, fetch its current SHA before updating; create missing files. If a SHA conflict occurs, fetch the latest file, merge again, and retry.
4. Do not delete vocabulary entries. Only add vocabulary and record this completed story.
5. Confirm success only after GitHub reports the commit succeeded. Return the commit link and list the files changed. If a write fails, explain that no successful save is confirmed and do not claim the session was saved.

The reader will keep pending words locally until they are found in the GitHub vocabulary file on a later load.
