Ajax stand for Asynchronus Javascipt And Xml.

Ajax is about updating part of web page not the whole page.

Ajax is a thenique to create interactive and fast and dynamic web page.


How to
   JavaScript like this:


`var xmlhttp = New XMLHttpRequest();`

`function loadXMLDoc(url,cfunc){ //realize the xmlhttprequest`

`   xmlhttp.onreadystatechange=cfunc;`

`   xmlhttp.open('GET',url,true);`

`   xmlhttp.send();`

`}`

`...`

`//`
`function myfunction() {`
`    loadXMLDoc("ajax_info.txt",function() {`
`       if (xmlhttp.onreadystatechange==4 && xmlhttp.status==200){`
`          document.getElementByID("Catalog").innerHtml = xmlhttp.responseText;`
`       }`
`     )`
`}`

<button type="button" onclick="myFunction()">Change Content</button>

use xml data could bring much more power and consistance
