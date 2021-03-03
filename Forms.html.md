 <!DOCTYPE html>
 <html lang="en" dir="ltr">
   <head>
     <meta charset="utf-8">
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

          <form action="blabla.html" method="get">
            <p>Username :
            <input type="text" name="Username" value="what's your name?"></p>
          </form>

<h2>PASSWORD INPUT</h2>
        <p>In the same < input > element you can define the <b>type=password</b>. This will hide the characters on the screen, but should never be used for very sensitive info. You would need an SSL to secure such data.</p>

            <h3>EXAMPLE</h3>
          <form class="login" action="index.html" method="post">
          <p>Username :
          <input type="text" name="Login" value="Login" maxlength="15"></p>
          <p>Password :
          <input type="password" name="Password" maxlength="15"></p>
          </form>

        <h2>TEXT AREA</h2>
          <p>The <b>< textarea ></b> is not an empty element, therefore you need an opening and closing tags. Without any script, the user will have to delete what's inside the box manually.</p>
          <h3>EXAMPLE</h3>
          <form class="feedback" action="index.html" method="get">
          <p>What do you think of Yasuo players?</p>
          <textarea name="name" rows="4" cols="40">Tell us what you think...</textarea>
          </form>

          <h2>RADIO BUTTON</h2>
            <p>The input type radio is used when a choice has to be made between few options <b>type=radio</b></p>
            <ul>
              <li><b>name</b> should be the same for all the radio buttons as it is sent to the server along with the value they chose.</li>
              <li><b>value</b> is what is sent to the server depending on which option is used </li>
              <li><b>checked</b> indicates what should be selected "by default" when the page is opened</li>
            </ul>
            <p>Careful, never use radio buttons is the option should be unselected or empty by the user.</p>

              <h3>EXAMPLE</h3>
            <form class="position" action="index.html">
              <p>What position do you play ?
              <br>
            <input type="radio" name="Position" value="Support">
            Support
            <input type="radio" name="Position" value="Adc">
            Adc
            <input type="radio" name="Position" value="Mid">
            Mid
            <input type="radio" name="Position" value="Jungle">
            Jungle
            <input type="radio" name="Position" value="Top">
            Top</p>
            </form>