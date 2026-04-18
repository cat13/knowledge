# concepts

## Project

## task

  

Only 'survey_answers' and 'processing_errors' may contain customer data. We can use the 'trace_id' column to determine the 'program_user_id' or 'hospital' since it's the 'to_dos' id from Gambit. However, I don't believe we need RLS, as assessments function as temporary storage. The survey answer is regularly copied to the Phoenix database by a job. Our UI reads data from the Gambit database, not from the Assessment database.

## plugin