# Welcome to the copytoclipboard wiki!

Small function that copies into the clipboard the content of the element specified by the ID passed as a parameter. **This solution does not use Flash nor needs other libraries/frameworks** (even when there's a jQuery version too)

This is how it works:

1. Creates a temporary hidden text field.
2. Copies the content of the element to that text field.
3. Selects the content of the text field.
4. Executes the command copy like: document.execCommand("copy").
5. Removes the temporary text field.

The main issue is that not all browsers support this feature at the moment, but you can use it on the main ones from:

* Chrome 43
* Internet Explorer 10
* Firefox 41