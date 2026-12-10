#Responsive Website ka matlab hai ke jesa device ho website os hisab se content ko dikhae koi content chupe nh sb visible ho
#html
<body>
<div class="container">Strike Is Coming </div> 
<body>



#CSS
.container{
  height:400px
  width:400px
  font size:50px
  background-color:Aqua
}
 #but this is not responsive...leptop bhi same dikhega or mob/tab pe bhi
  #ab main chata hon ke deivce ki width jese he 600px ho iski height or width change hojae or background color bhi
  @media screen and (max-width:600)
  {
    .container{
      height:300px
      widht:300px
      background-color:orange
      font-size:30px
    }

  }
  now let see  how it will work in min-width
  @media screen and (min-width:800px)
  {
.container{
  background-color:orange
  font-size:60px
}
  }











  Example1's.css
*{
  margin:0
  padding:0
  box-sizing:border box
}
body{
  background-color:black
}
.container{
  height:400px
  width:400px
  background-color:orange
  display:grid
  grid-template-column:1fr 1fr 1fr 1fr
  grid-template-rows:1fr
}
