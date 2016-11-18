This page is a specification for refactoring the survey builder to support survey branching logic.

# Current state of the code

### Jinja templates

All the templates are in the directory frontend/templates.

* **`edit_survey.html`** is the main template.  It shows the questions in the survey.  There are two survey types: `audio_survey`s and `tracking_survey`s.  We're not changing anything about audio surveys; those surveys just have a "prompt" (something telling the respondent what to say).  We're only concerned with tracking surveys; those are surveys with questions that you answer on a screen.  The template `edit_survey.html` also includes three other templates:

  * **`survey_schedule.html`**: you can mostly ignore this.  This is the box at the top of the screen that gives options about what times of the week the survey gets asked.

  * **`question_summary.html`**:  This is written in Handlebars; it provides the text representation of a question in the main `edit_survey.html` page, and the four buttons attached to each question: Edit, Delete, Move Up, and Move Down.  It should be rewritten in AngularJS.

  * **`randomize_questions.html`**: This shows some checkboxes at the bottom of the screen about whether to randomize the questions in a survey.  We need two changes to this:
    1. Rewrite it to work in AngularJS instead of in Handlebars
    2. A survey can have *either* branching logic *or* randomized questions, but not both.  This interface should reflect that.  One way of doing this is to create an additional checkbox (somewhere in `edit_survey.html`) for whether the survey uses branching logic, and if that checkbox is checked, then disable the Randomize Questions checkboxes using `<input disabled>`.

* **`edit_question.html`** is the template for the create/edit question popup/modal form.

### JavaScript files

All the relevant JS files are in frontend/static/javascript/survey-editor/

* **`handlebars-question-rendering.js`**  This file has helper functions for turning a question data object into a text representation of the question on the main survey page.

* **`question-from-modal.js`**  You edit questions in a modal/popup (there's no inline editing).  `questions-from-modal.js` has functions to take the input from the modal form and turn that into a question data object.

* **`radiobutton-checkbox-questions.js`**  This file has functions for creating/editing radio button and checkbox questions in the modal/popup form.  Radio button and checkbox questions are similar in that they have an arbitrary number of answers, so these functions are for increasing or decreasing the number of answer fields in the create/edit question modal.  AngularJS could easily replace this functionality.

* **`schedule.js`**  You can probably ignore this file; it's all linked to the survey scheduling functionality in the `survey_schedule.html` template.

* **`set-up-modal.js`**  Most of this file is for parsing a question data object and populating the fields in the edit question modal form.  This is functionality that would probably be much cleaner to write in AngularJS.

* **`survey-editor.js`**  This file has most of the functionality for the main survey editor page (i.e., not the edit question modal/popup).  It has functions to add new questions, edit questions, re-order questions, and delete questions.  It also has functions to read in an entire survey when you load the page, and to export the whole survey when you click "Save and Deploy."  This file references functions defined in some of the other files (for example, lines 171-172 call functions `clearModal()` and `populateEditQuestionModal()` which are defined in `set-up-modal.js`); I think it's the only JS file in this directory that references other files, but I'm not totally sure.