# Overview
Nearly all Markdown applications support the basic syntax outlined in the original Markdown design document. There are minor variations and discrepancies between Markdown processors — those are noted inline wherever possible. 

## Quoting Code

You can call out code or command within a sentence with single backticks. The text within the backticks will not be formatted. You can also press the command + E (Mac) or Ctrl + E (Windows/Linux) keyboard to insert a backticks for code block within a line of a Markdown.

Use `git status` to list all new or modified files that haven't been yet committed.

To format code or text into its own distinct block, use the triple backtracks

Some basic git commands are:
```
git status
git add
git commit
```
## Fenced Code block

You can create fenced code blocks by creating triple backticks ` ``` ` before and after the code block. You can place a blank line before and after code blocks to make the raw formatting easier to read.

```
function test (){
console.log("notice the blank line before this function"
}
```
