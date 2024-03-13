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

## Syntax Highlighting

You can add an optional language identifier to enable syntax highlighting in your fenced code block. Syntax highlighting changes the color and style of the source code to make it easier to read.

For example, to syntax highlight Ruby code

```ruby
require `redcarpet`
markdown=Redcarpet.new("Hello World!")
puts markdown.to_html
```
## Supported Color model
In issues, pull requests, and discussions, you can call out colors within a sentence using backticks. A supported color model within a backticks will display a visualization of the color.
The background color is `#ffffff` for light mode and `#000000` for light mode.
## Links

You can create an inline link by wrapping link text in brackets `[]` and then wrapping the URL in the parenthesis `()`.You can also use the keyboard shortcut `Command`+ `K` to create a link. When you have text selected, you can paste a URL from your clipboard to automatically create a link from the selection.

See an example link below: 

**"This page was created using Markdown in [Git hub pages](https://github.com/GitHubMotiar/Learning_Markdown/wiki/Markdown-Basic-Syntax)"**

Now see below what was behind the output sentence above. For your understanding I have put the backend line in backticks. 

`This page was created using Markdown in [Git hub pages](https://github.com/GitHubMotiar/Learning_Markdown/wiki/Markdown-Basic-Syntax)`


