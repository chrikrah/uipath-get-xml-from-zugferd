# Problem
In a .PDF there can be an attachment which contains e.g. the xml data of the .pdf "picture". Any hint / idea to check a) if there is an attachment and b) how to download that attachment? Without breaking UI Automation fingers?

# Solution
You can use UglyToad.PdfPig as a dependency and then do it in an invoke code activity. It's a 3rd party dependency of course. But that particular one has an Apache license, so no concern with commercial use. And it seems to be well mentained. Alternatively, you could bring in Apache PDFBox, but that one is Java-based, so you would have to bring in IKVM as a dependency to use it in an automation, which seems a little heavy for this. It does have a .getEmbeddedfiles() which PdfPig doesn't have, so that would make the code a bit clearer as well. Nevertheless see attached an example with PdfPig.
