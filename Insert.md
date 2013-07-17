## Link Macros ##

### New Link ###

I'm proudest of the New Link macro, because this is the one that makes heaviest usage of variables, text manipulation and scripting.

First, again, it's works different depending on text selection. Second, you will sometimes see the following bug. When the macro "cuts" your text selection, the cursor moves to the end of the previous word. The macro doesn't know about this change and when it inserts your formatted link it will append it to the previous word, leaving no whitespace in between. I tried to work around this, but this is actually OS X doing its thing, and there's no way I can change the operating system to work different.

![New Link Screenshot](http://f.cl.ly/items/140B2r1A1p151D422N34/km-markdown-library%20New%20Link%20Screenshot.png)

If you had a text selection, this text will appear in the first field, so that you can easily modify it, if necessary.  
The second field includes your current clipboard. This is supposed to be a workflow improved. I often happen to go to the browser and putting the URL on the clipboard before going back to the editor. So it's more convenient this way.  
Version 2 changes the way the link title is handled. (The part that goes in double quotes inside the parenthesis part of Markdown link, e.g. `[](http://example.com "link title")`). This field is empty by default so that you can insert a custom text, if so desired. If you leave it empty, however, this macro goes ahead and fetches the links `<title>` tag and uses it as its link title.  
Lastly the checkbox below allows you to make a link inline or a reference link. (It is set to Inline by default)

## Image ##

![Image Macro Screenshot](http://f.cl.ly/items/1k1d2e0E383J300U2M3c/km-markdown-library%20Image%20Macro%20Screenshot.png)



## Footnote ##