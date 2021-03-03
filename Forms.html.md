 <!DOCTYPE html>
 <html lang="en" dir="ltr">
   <head>
     <meta charset="utf-8">
     <title>FORMS</title>
   </head>
   <body>
     <h1>FORMS</h1>
     <br>
      <h2>FORM STRUCTURE</h2>
      <p>All the form controls live in the < form > element.
      It should always carry the <b>action</b> attribute and usually will have a <b>method</b> and <b>id</b> attribute as well.
      Method : Form can be sent using one of two method :</p>
      <ul>
        <li>GET : the values from the form are added at the end of the URL (specified in the action attribute). use this for : </li>
        <ul>
          <li>Short form (search boxes for instance)</li>
          <li>When you are just retrieveing data with no need to store it or delete it from a database</li>
        </ul>
        <li>POST : The values are sent to HTTP headers. You should use the Post method if :</li>
        <ul>
          <li>user can upload a file</li>
          <li>you need to add or delete info in a database</li>
          <li>your form is gigalong</li>
          <li>sensitive information is required (Password)</li>
        </ul>
      </ul>
      <p>We also give as rule of thumb an <b>id</b> to forms, in order to enable scripts to do their job. (Check if a required field has a value for instance)</p>
        <h2>TEXT INPUT</h2>
        <p>The <b>< input ></b> element is used followed by several attributes that will dictate what kind of input you will get. Let's have a look at a few of these attributes :
        <ul>
          <li><b>type="text"</b> : this will create a single line input.</li>
          <li> <b>name</b> will name the piece of data gathered by the form a very common example would be <i>name="username"</i> </li>
          <li>maxlength is quite common for database where there is a size lkimit for example.</li>
          <li>size might be found in boomer code, but this type of things are now handled by CSS</li>
        </ul> </p>
        
            <h3>EXAMPLE</h3>
          <form class="field" action="index.html" method="get">
            <p>Username :
            <input type="text" name="Username" value="what's your name?"></p>
          </form>