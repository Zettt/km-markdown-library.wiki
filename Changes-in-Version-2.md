* General improvements:
	* The system used to verify whether a selection exists now uses a better, more reliable, technique. This improvement also makes it possible to use these macros in every system language.
Visual
	* All macros use custom icons for macros.
	* Markdown Menu is now sorted		
* Wrapping text
	* All text "wrappers" are now improved. Macros for making text italic, bold, enclosing in brackets, etc. use a central KM6 Plug-In.
	* The plugin doesn't need to be compiled on every run, it is a generic AppleScript that "wraps" text with two given wrap characters.
	You can also use this plugin for your own macros!
* New Link:
	* The Link macro now tries to catch the title of a web page.
	* All Link macros are now in a separate macro group. The shortcut is still the same. (`⌃⌥l`) A palette will be shown giving you three options for links. Use `1`, `2`, and `3` to select one. In most cases you will want to go with `⌃⌥l` + `1`.
* Image
	* Now checks whether an image title has been given and doesn't output "" unnecessarily.
* Footnote
	* The footnote macro now remembers your text position and restores it. This is a bit slow with longer text though.
Header
	* Is now a universal "how many levels?" macro. It strips out #'s from the beginning and end of text on the clipboard.
	* This macro now has an additional option that allows you to Title Case the selected in one go.
* Preview and conversion
	* There are two new macros that allow you to preview a selection in Marked or convert a selection to Markdown. In the latter case, results are put on the clipboard.
