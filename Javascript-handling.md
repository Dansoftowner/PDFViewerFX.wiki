PDFViewerFX library uses the [pdf.js](https://github.com/mozilla/pdf.js/) javascript library, and 
just wraps it into a javaFX node.

That's why you can execute javascript code with the PDFDisplayer.
For example:
```java
   PDFDisplayer pdfDisplayer = new PDFDisplayer(new File("path/to/your/file.pdf"));
   
   //execute js
   pdfDisplayer.executeScript("document.getElementById('secondaryToolbarToggle').style.backgroundColor = 'red';");
```
It will produce this result:

![the element turned into red color](https://raw.githubusercontent.com/Dansoftowner/PDFViewerFX/master/screenshots/jstasks/redbtn.jpg)

Or
```java
pdfDisplayer.executeScript("document.getElementById('secondaryToolbarToggle').style.backgroundColor = 'blue';");
```
It will produce this result:

![the element turned into blue color](https://raw.githubusercontent.com/Dansoftowner/PDFViewerFX/master/screenshots/jstasks/bluebtn.jpg)

And of course, you can execute every other js code with it.


