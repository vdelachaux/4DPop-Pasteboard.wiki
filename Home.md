Copying and pasting are so common, a bit like walking or talking, that you don't really know how it works.

This component gives you the means to explore the 2 containers associated with these actions in 4D.

But let's start by explaining the copy-paste principle:

When you copy something like text, image, file, mail, ... the developer of the application where you perform this action (it can be the system if you are on the desktop) puts in the clipboard the information corresponding to what is copied. But he doesn't know where you're going to paste what you've just memorized. If you make the paste in the same application, it can afford to put only information that it knows how to manage since it is the same developer who will manage the "paste". But he doesn't know… So he has to plan what you can do with it and fill the clipboard with different formats of what is being copied. If, for example, you copy a text in a word processor he will be able to put in the clipboard: Plain text, utf8 text, utf16 text, styled text in RTF format, styled text in HTML format... He must have thought of everything because it is especially at the time of pasting that the work is done. At the moment you paste, the application developer where this action takes place (it is not necessarily the same one) first looks at where the action takes place then according to this place he will shop around in the clipboard to find what is most appropriate.

