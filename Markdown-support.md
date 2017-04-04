# What parts of Beiwe support Markdown formatting?

The Android app uses the [AndDown library](https://github.com/commonsguy/cwac-anddown) and supports Markdown formatting in two places:

* **The text of a survey question**, but not the answer choices (for radio button and checkbox questions).  If a researcher wants a survey to contain a long page of formatted informational text, the researcher can include an Info Text Box question in the survey, and format that question's question text using Markdown.

* **The voice recording prompt for an audio survey**.  However, voice recording prompts are currently limited to a single line.  We can change them to support multi-line prompts; this should be very easy.

iOS does not currently (as of April, 2017) support Markdown.  If a researcher creates survey questions 

# What subset of Markdown is supported?

#### Headings: H1 is the biggest, and H6 is the smallest
```
# H1
## H2
### H3
#### H4
##### H5
###### H6
```
#### Fonts:
```
_italic_ or *italic*
__bold__ or **bold**
**_both bold and italic_**
```
#### Blockquotes:
```
> Everything on the line beginning with this caret is indented as a block quote, even if it's a really long line and it wraps around.
```
#### Bulleted lists:
```
You can create bullet lists. Each list item must be preceded by the bullet character
(Unicode U+2022, which you can copy-paste from Microsoft Word's bullet lists) and
then a space.  Each item must also be followed by a double newline:

• Item one

• Item two

• Item three
```