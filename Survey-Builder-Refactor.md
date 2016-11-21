This page is a specification for refactoring the survey builder to support survey skip logic.

# Current state of the code

### Jinja templates

All the templates are in the directory `frontend/templates/`.

* **`edit_survey.html`** is the main template.  It shows the questions in the survey.  There are two survey types: `audio_survey`s and `tracking_survey`s.  We're not changing anything about audio surveys; those surveys just have a "prompt" (something telling the respondent what to say).  We're only concerned with tracking surveys; those are surveys with questions that you answer on a screen.  The template `edit_survey.html` also includes three other templates:

  * **`survey_schedule.html`**: you can mostly ignore this.  This is the box at the top of the screen that gives options about what times of the week the survey gets asked.

  * **`question_summary.html`**:  This is written in Handlebars; it provides the text representation of a question in the main `edit_survey.html` page, and the four buttons attached to each question: Edit, Delete, Move Up, and Move Down.  It should be rewritten in AngularJS.

  * **`randomize_questions.html`**: This shows some checkboxes at the bottom of the screen about whether to randomize the questions in a survey.  We need two changes to this:
    1. Rewrite it to work in AngularJS instead of in Handlebars
    2. A survey can have *either* skip logic *or* randomized questions, but not both.  This interface should reflect that.  One way of doing this is to create an additional checkbox (somewhere in `edit_survey.html`) for whether the survey uses skip logic, and if that checkbox is checked, then disable the Randomize Questions checkboxes using `<input disabled>`.

* **`edit_question.html`** is the template for the create/edit question popup/modal form.

### JavaScript files

All the relevant JS files are in `frontend/static/javascript/survey-editor/`:

* **`handlebars-question-rendering.js`**  This file has helper functions for turning a question data object into a text representation of the question on the main survey page.

* **`question-from-modal.js`**  You edit questions in a modal/popup (there's no inline editing).  `questions-from-modal.js` has functions to take the input from the modal form and turn that into a question data object.

* **`radiobutton-checkbox-questions.js`**  This file has functions for creating/editing radio button and checkbox questions in the modal/popup form.  Radio button and checkbox questions are similar in that they have an arbitrary number of answers, so these functions are for increasing or decreasing the number of answer fields in the create/edit question modal.  AngularJS could easily replace this functionality.

* **`schedule.js`**  You can probably ignore this file; it's all linked to the survey scheduling functionality in the `survey_schedule.html` template.

* **`set-up-modal.js`**  Most of this file is for parsing a question data object and populating the fields in the edit question modal form.  This is functionality that would probably be much cleaner to write in AngularJS.

* **`survey-editor.js`**  This file has most of the functionality for the main survey editor page (i.e., not the edit question modal/popup).  It has functions to add new questions, edit questions, re-order questions, and delete questions.  It also has functions to read in an entire survey when you load the page, and to export the whole survey when you click "Save and Deploy."  This file references functions defined in some of the other files (for example, lines 171-172 call functions `clearModal()` and `populateEditQuestionModal()` which are defined in `set-up-modal.js`); I think it's the only JS file in this directory that references other files, but I'm not totally sure.

### Current JSON survey spec

A survey is represented as JSON and currently stored as a string in MongoDB.  Its top-level attributes are:

* **`_id`**: a randomly-generated, unique MongoDB ID

* **`content`**: the list of questions.  Each question has several attributes:
  * **`question_id`**: a randomly-generated ID (currently it's generated in JavaScript in `question-from-modal.js`'s `generateUUID()` function
  * **`question_text`**: the text that appears with the question
  * **`question_type`**: allowed values are: `free_response`, `checkbox`, `radio_button`, `slider`, and `info_text_box`.
  * **`text_field_type`** (free_response questions only): allowed values are: `NUMERIC`, `SINGLE_LINE_TEXT`, and `MULTI_LINE_TEXT`
  * **`max`** and **`min`** (slider questions only): numbers that define the bottom and top of the slider's range
  * **`answers`** (radio_button and checkbox questions only): a list of answer options for a multiple-choice question

* **`settings`**: currently, there are four attributes.  None of these need to change to support skip logic, but we may need to add an additional setting that says survey skip logic is active, and which overrules the `randomize` attribute:
  * **`randomize`**: `True` or `False`; if `True`, the survey questions should appear in random order.
  * **`number_of_random_questions`**: this only matters if `randomize == True`.  If it's `None`, then each survey the user takes should ask all the questions in the survey.  If it's set to an integer, then each survey should ask only that many questions, drawn at random from the questions in this survey.  For example, you could have a 30-question survey, but each time the survey gets asked, the user only sees a random 5 of those questions.
  * **`randomize_with_memory`**: `True` or `False`- if `True`, then the app remembers which questions were previously asked on a survey, and asks random questions without replacement, so it will go through the 30-question survey bank in 6 survey instances until it's asked all questions, and then start over.
  * **`trigger_on_first_download`**: `True` or `False`.  If `True`, then as soon as the app downloads this survey for the first time (usually when the user installs and registers the app), the survey will appear.  If `False`, the survey won't appear until its first explicitly scheduled time.

* **`survey_type`**: this is set to `tracking_survey` for a survey with questions, or `audio_survey` for a survey with a "Record" button and a voice prompt.  For this feature, we are only concerned with tracking surveys; you can ignore audio surveys.

* **`timings`**: this is a list of the times during each week that the survey is supposed to be asked to the user.  It's a list of 7 lists (one for each day of the week), and each day list is a list of integers, where each integer is the time, in seconds past midnight, that the survey is supposed to send.  So for example, if you want to send a survey only once per week at 5pm on Mondays (5pm is (17 hours) * (3600 seconds/hour) = 61,200 seconds past midnight), your timings list-of-lists would look like this: `[[], [61200], [], [], [], [], []]`

Here is an example JSON representation of a survey:

    {u'_id': ObjectId('55f34e5f73cc0a25217215ce'),
     u'content': [{u'question_id': u'5a0c14a3-7e7d-45df-ff71-7af4bff518e4',
       u'question_text': u'What do you most fear?',
       u'question_type': u'free_response',
       u'text_field_type': u'SINGLE_LINE_TEXT'},
      {u'answers': [{u'text': u'Cauliflower'},
        {u'text': u'Chia seeds'},
        {u'text': u'More cauliflower'},
        {u'text': u'Just food in general'}],
       u'question_id': u'92a9a918-b8c2-4535-e017-9c7cbd399a66',
       u'question_text': u'How many of these would you eat?',
       u'question_type': u'checkbox'},
      {u'answers': [{u'text': u'Harry Potter'},
        {u'text': u'Star Trek'},
        {u'text': u'Red vs. Blue'}],
       u'question_id': u'325519b7-92eb-47e1-cd70-49fe25ca21a2',
       u'question_text': u'OK. Which is your favorite?',
       u'question_type': u'radio_button'},
      {u'max': u'7',
       u'min': u'1',
       u'question_id': u'737c838b-3cb7-4d69-e4cc-16e90b1e4ff4',
       u'question_text': u'How much do you crave Chipotle today, on a scale of 1-7?',
       u'question_type': u'slider'},
      {u'question_id': u'c36ded54-bf41-45de-9bfe-240845fe87c2',
       u'question_text': u'This is just a piece of information- nothing to answer here.  Please move on to the next question.',
       u'question_type': u'info_text_box'},
      {u'question_id': u'a135435a-6d0b-437d-9312-4de6f828b11f',
       u'question_text': u'What do you think is the ideal number of surveys to take in a day?',
       u'question_type': u'free_response',
       u'text_field_type': u'NUMERIC'}],
     u'settings': {u'number_of_random_questions': 3,
      u'randomize': False,
      u'randomize_with_memory': True,
      u'trigger_on_first_download': True},
     u'survey_type': u'tracking_survey',
     u'timings': [[34320, 77520],
      [34320, 77520],
      [34320, 77520],
      [34320, 77520],
      [34320, 77520],
      [34320, 77520],
      [34320, 77520]]}


# Changes to support skip logic

### Rewrite/refactor the Handlebars.js components into AngularJS

This is lower priority than supporting skip logic, but it's in the same task spec in case refactoring into AngularJS makes it easier to support skip logic.

AngularJS is already used in one piece of the repo (a search filter, code for which is in `frontend/templates/navbar.html` and `frontend/static/javascript/search_filter.js`).  It references a copy of the AngularJS code at `frontend/static/javascript/libraries/angular.min.js`.

### New features to support skip logic

This needs a few new features in the survey editor interface:

* Each question can have attached to it a conditional statement about whether to display the question

* Every question in the survey should have a visible number (starting from Q1, as in Q1, Q2, etc.) in the UI so that the user can reference that question in conditional logic statements.  When a user re-orders, deletes, adds, etc. a question, the randomly-generated `question_id`s don't change, but the `question_id`s are invisible to the user; the visible question numbers in the UI *should* change automatically.

* The logic inside a conditional can reference the value of the answer to any previous question in the survey.
  * Conditional logic should reference other questions by the unique IDs of those questions, but the user won't know that; the user will only see the visible question number.
    * So when the user edits the conditional logic attached to Question 5 in the survey, the user should see an HTML select/dropdown menu offering Q1, Q2, Q3, or Q4.  But if the user selects Q4, what gets written into the JSON is the unique `question_id` of Q4.
    * And if after choosing Q4 in for the conditional logic statement, the user deletes Q2 from the survey, then the conditional logic statement automatically updates to say that it's based on Q3 (because the `question_id` of that question hasn't changed.
  
* Conditional logic does not need to take into account any information outside the current survey.  The only variables it can use are the answers to previous questions in the current survey.

* Conditional logic can only operate on answers with numeric values, i.e., the answers to `slider`, `free_response`: `NUMERIC`, and `radio_button` questions.  You don't need to enforce this restriction in the UI, but if it's relatively easy to build something enforcing that restriction, go ahead and do it.
  * `radio_button` questions don't have numeric answers, but we're going to give the answer options numeric values.  You don't need to make any JSON spec changes to reflect this; we'll just assume that the first answer choice has value 0, the second choice has value 1, and so on.  Please make a UI change reflecting this, though: in the `radio_button` question modal, the answer options should have numbers 0, 1, 2, etc. displayed next to them.  It's fine if both `radio_button` and `checkbox` questions have numbers next to the answer options (even though logical statements shouldn't be able to operate on checkbox answers); that's probably marginally easier to implement.

* The logic inside a conditional can include multiple logical expressions connected by `AND` and/or `OR` operators.

* Besides `AND` and `OR`, we only need to support 5 logical operators: `==`, `<`, `<=`, `>`, `>=`.  As long as we're only doing numeric operations, it's not necessary to support the `NOT` operator.

* Each logical expression with one of the `==`, `<`, `<=`, `>`, `>=` operators can take only two operands.  A logical expression with `AND` or `OR` can take one or more operands.


### JSON spec for a survey with skip logic

The only change to the previous survey JSON spec is that each question object now has an optional attribute `display_if`.

* If a question does not have a `display_if` attribute, always display that question.

* If the `display_if` logical expression evaluates as True, display the question.  If it evaluates as False, skip to the next question.

* The operators `==`, `<`, `<=`, `>`, `>=` take a list of two objects: the first object goes in front of the operator, and the second object goes after it.  So `{'>': [2, 1]}` encodes the expression `2 > 1`.

* The operators `and` and `or` take a list of any number of objects.  `{'and': [ {'>': [2, 1]}, {'==': [5, 6]}, {'<=': [0, 1]} ]}` encodes the expression `(2 > 1) AND (5 == 6) AND (0 <= 1)`.

* A string references a question by its unique ID.  `{'>': ['6695d6c4-916b-4225-8688-89b6089a24d1', 0]}` encodes the expression `([answer to Question with ID '6695d6c4-916b-4225-8688-89b6089a24d1'] > 0)`

* If a logical expression references a question that wasn't answered, treat that expression as False.  For example, if you're evaluating `(Q3 < 1) AND (4 > 3)` and Q3 wasn't answered (it's `Null`/`None`/`nil` etc.), it should evaluate as `(False) AND (4 > 3)`.

* Question randomization overrides skip logic; if `survey.settings.randomize == 'True'`, ignore the `display_if` attributes.

### Example JSON for a survey with skip logic

    {'_id': ObjectId('55f6d39e73cc0a0dbe13169a'),
     'content': [{'answers': [{'text': 'Never'},
        {'text': 'Rarely'},
        {'text': 'Occasionally'},
        {'text': 'Frequently'},
        {'text': 'Almost Constantly'}],
       'question_id': '6695d6c4-916b-4225-8688-89b6089a24d1',
       'question_text': 'In the last 7 days, how OFTEN did you EAT BROCCOLI?',
       'question_type': 'radio_button'},
      {'answers': [{'text': 'None'},
        {'text': 'Mild'},
        {'text': 'Moderate'},
        {'text': 'Severe'},
        {'text': 'Very Severe'}],
       'display_if': {'>': ['6695d6c4-916b-4225-8688-89b6089a24d1', 0]},
       'question_id': '41d54793-dc4d-48d9-f370-4329a7bc6960',
       'question_text': 'In the last 7 days, what was the SEVERITY of your CRAVING FOR BROCCOLI?',
       'question_type': 'radio_button'},
      {'answers': [{'text': 'Not at all'},
        {'text': 'A little bit'},
        {'text': 'Somewhat'},
        {'text': 'Quite a bit'},
        {'text': 'Very much'}],
       'display_if': {'and': [
                              {'>': ['6695d6c4-916b-4225-8688-89b6089a24d1', 0]},
                              {'>': ['41d54793-dc4d-48d9-f370-4329a7bc6960', 0]}
                              ]},
       'question_id': '5cfa06ad-d907-4ba7-a66a-d68ea3c89fba',
       'question_text': 'In the last 7 days, how much did your CRAVING FOR BROCCOLI INTERFERE with your usual or daily activities, (e.g. eating cauliflower)?',
       'question_type': 'radio_button'},
      {'display_if': {'or': [
                             {'and': [
                                      {'<=': ['6695d6c4-916b-4225-8688-89b6089a24d1', 3]},
                                      {'=': ['41d54793-dc4d-48d9-f370-4329a7bc6960', 2]},
                                      {'<': ['5cfa06ad-d907-4ba7-a66a-d68ea3c89fba', 3]}
                                     ]},
                             {'and': [
                                      {'<=': ['6695d6c4-916b-4225-8688-89b6089a24d1', 3]},
                                      {'<': ['41d54793-dc4d-48d9-f370-4329a7bc6960', 3]},
                                      {'=': ['5cfa06ad-d907-4ba7-a66a-d68ea3c89fba', 2]}
                                     ]},
                             {'and': [
                                      {'=': ['6695d6c4-916b-4225-8688-89b6089a24d1', 4]},
                                      {'<=': ['41d54793-dc4d-48d9-f370-4329a7bc6960', 1]},
                                      {'<=': ['5cfa06ad-d907-4ba7-a66a-d68ea3c89fba', 1]}
                                     ]},
                             ]},
       'question_id': '9d7f737d-ef55-4231-e901-b3b68ca74190',
       'question_text': "While broccoli is a nutritious and healthful food, it's important to recognize that craving too much broccoli can have adverse consequences on your health.  If in a single day you find yourself eating broccoli steamed, stir-fried, and raw with a 'vegetable dip', you may be a broccoli addict.  This is an additional paragraph (following a double newline) warning you about the dangers of broccoli consumption.",
       'question_type': 'info_text_box'},
      {'display_if': {'or': [
                             {'and': [
                                      {'=': ['6695d6c4-916b-4225-8688-89b6089a24d1', 4]},
                                      {'or': [
                                               {'>=': ['41d54793-dc4d-48d9-f370-4329a7bc6960', 2]},
                                               {'>=': ['5cfa06ad-d907-4ba7-a66a-d68ea3c89fba', 2]}
                                              ]}
                                     ]},
                             {'or': [
                                     {'>=': ['41d54793-dc4d-48d9-f370-4329a7bc6960', 3]},
                                     {'>=': ['5cfa06ad-d907-4ba7-a66a-d68ea3c89fba', 3]}
                                    ]}
                            ]},
       'question_id': '59f05c45-df67-40ed-a299-8796118ad173',
       'question_text': 'OK, it sounds like your broccoli habit is getting out of hand.  Please call your clinician immediately.',
       'question_type': 'info_text_box'},
      {'question_id': '9745551b-a0f8-4eec-9205-9e0154637513',
       'question_text': 'How many pounds of broccoli per day could a woodchuck chuck if a woodchuck could chuck broccoli?',
       'question_type': 'free_response',
       'text_field_type': 'NUMERIC'},
      {'display_if': {'<': ['9745551b-a0f8-4eec-9205-9e0154637513', 10]},
       'question_id': 'cedef218-e1ec-46d3-d8be-e30cb0b2d3aa',
       'question_text': 'That seems a little low.',
       'question_type': 'info_text_box'},
      {'display_if': {'==': ['9745551b-a0f8-4eec-9205-9e0154637513', 10]},
       'question_id': '64a2a19b-c3d0-4d6e-9c0d-06089fd00424',
       'question_text': 'That sounds about right.',
       'question_type': 'info_text_box'},
      {'display_if': {'>': ['9745551b-a0f8-4eec-9205-9e0154637513', 10]},
       'question_id': '166d74ea-af32-487c-96d6-da8d63cfd368',
       'question_text': "What?! No way- that's way too high!",
       'question_type': 'info_text_box'},
      {'max': '5',
       'min': '1',
       'question_id': '059e2f4a-562a-498e-d5f3-f59a2b2a5a5b',
       'question_text': 'On a scale of 1 (awful) to 5 (delicious) stars, how would you rate your dinner at Chez Broccoli Restaurant?',
       'question_type': 'slider'},
      {'display_if': {'>=': ['059e2f4a-562a-498e-d5f3-f59a2b2a5a5b', 4]},
       'question_id': '6dd9b20b-9dfc-4ec9-cd29-1b82b330b463',
       'question_text': 'Wow, you are a true broccoli fan.',
       'question_type': 'info_text_box'},
      {'question_id': 'ec0173c9-ac8d-449d-d11d-1d8e596b4ec9',
       'question_text': 'THE END. This survey is over.',
       'question_type': 'info_text_box'}],
     'settings': {'number_of_random_questions': None,
      'randomize': False,
      'randomize_with_memory': False,
      'trigger_on_first_download': False},
     'survey_type': 'tracking_survey',
     'timings': [[], [67500], [], [], [], [], []]}