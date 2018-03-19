
<!DOCTYPE html>
<html>
<head>
 <link rel="stylesheet" href="style.css">
</head>
<body background="agenda.jpg">
<ul>
  <li><a class="active" href="#home">Agenda</a></li>
  <li><a href="#news">TODO</a></li>
  <li><a href="#contact">Contacts</a></li>
</ul>
<div class="columns">
   <div>
	<h1><b> Todo <b></h1> 
   </div>
   <div>
	<h2><b> Todo <b></h2>
   </div>
</div>

<div class="footer">
  <p>cominel's footer(all rights reserved)</p>
</div>

</body>
</html>

ul {
    list-style-type: none;
    margin: 0;
    padding: 0;
    overflow: hidden;
    background-color: #17202A;
}

li {
    float: left;
}

li a {
    display: block;
    color: white;
    text-align: center;
    padding: 14px 16px;
    text-decoration: none;
}

li a:hover:not(.active) {
    background-color: #566573  ;
}

.active {
    background-color: #8E44AD  ;
}
* {
    box-sizing: border-box;
}

.columns {
    display:grid;
    grid-template-columns:50%50%;
}

.footer {
  position: fixed;
  right: 0;
  bottom: 0;
  left: 0;
  width: 100%;
  background-color: #17202A;
  text-align: center;
color: white;
}
