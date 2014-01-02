Ajax stand for Asynchronus Javascipt And Xml.

Ajax is about updating part of web page not the whole page.

Ajax is a thenique to create interactive and fast and dynamic web page.


How to
   JavaScript like this:


`var xmlhttp = New XMLHttpRequest();`
`xmlhttp.onreadystatechange=myfunc;
httpRequest.open('get','url adress',bAsync);
httpRequest.send();
`
myfunction{
    if (httpRequest.onreadystatechange==4 & httpRequest.status==200){
       document.getElementByID("Catalog").innerHtml = httpRequest.
}`


