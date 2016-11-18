This page is a specification for refactoring the survey builder to support survey branching logic.

### Jinja templates

All the templates are in frontend/templates.

**`edit_survey.html`** includes three other templates:

* **`survey_schedule.html`**: you can mostly ignore this.  This is the box at the top of the screen that gives options about what times of the week the survey gets asked.

* **`questions_summary.html`**: this one is important.

* **`randomize_questions.html`**: This shows some checkboxes at the bottom of the screen about whether to randomize the questions in a survey.  We need two changes to this:
  1. Rewrite it to work in AngularJS instead of in Handlebars
  2. A survey can have *either* branching logic *or* randomized questions, but not both.  This interface should reflect that.  One way of doing this is to create an additional checkbox (somewhere in `edit_survey.html`) for whether the survey uses branching logic, and if that checkbox is checked, then disable the Randomize Questions checkboxes using `<input disabled>`.

### JavaScript files

All the relevant JS files are in frontend/static/javascript/survey-editor/

* **`handlebars-question-rendering.js`**  This file has helper functions for turning a question data object into a text representation of the question on the main survey page.

* **`question-from-modal.js`**  

* **`radiobutton-checkbox-questions.js`**

* **`schedule.js`**  You can ignore this file; it's all linked to the survey scheduling functionality in the `survey_schedule.html` template.

* **`set-up-modal.js`**

* **`survey-editor.js`**