There are two types of surveys: **Audio Surveys** (a.k.a. voice recording surveys) and **Tracking Surveys** (questionnaires).

Researchers can edit surveys in the Beiwe web interface, and those surveys are saved as JSON survey specification files which the phones then download.  Here are example JSON survey specifications:

### Example Audio Survey JSON

This specifies an audio survey with the prompt *"Please read this voice recording prompt out loud.  When you're done, press the Save button."*  It records raw/uncompressed audio, at a sample rate of 22,050 Hz.  The survey appears on Sundays at 8:00am; on Mondays at 5:00pm; on Tuesdays at 8:00am, 5:00pm, and 10:30pm; and not at all on other days.

    {'_id': ObjectId('5aa1db2b2797c12c72095d7c'),
     'survey_type': 'audio_survey',
     'timings': [[28800],
                 [61200],
                 [28800, 61200, 81000],
                 [],
                 [],
                 [],
                 []],
     'content': [{'prompt': "Please read this voice recording prompt out loud.  When you're done, press the Save button."}],
     'settings': {'audio_survey_type': 'raw',
                  'sample_rate': 22050,
                  'trigger_on_first_download': False}}