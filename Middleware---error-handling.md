app.UseStatusCodePagesWithReExecute("/StatusCode");
  Accept the same status code pattern but it does different when executed. What re-execute means that when it detect error code it will go all the way to the end in the pipe line and come back and redirect the error. In this case you will have a controller called Status Code Controller with custom error code. If you observe the URL is not changed.

app.UseStatusCodePagesWithRedirects("/{0}.html");
  when error occurs will redirect error message to what ever status code is. For page not found -404.html. 404.html is custom error message.
app.UseStatusCodePages();
  When error occurs will through it.