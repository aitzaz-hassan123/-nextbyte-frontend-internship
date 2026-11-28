index.html
<div class='container'>
<div class='box Header' >Header</div>
<div class='box Sidebar'>Sidebar</div>
<div class='box Content1'>Content1</div>
<div class='box Content2'>Content2</div>
<div class='box Content3'>Cotent3</div>
<div class='box Footer'>Footer</div>
</div>
style.css
*{
  margin:0;
  padding:0;
}
body{
  background-color:black;
}
Grid main hum ik trah ka matrix create krte hain jismain row or column hote
yeh 2d layout bnane main mdad krta ha
.container{
  height:800px
  width:800px
  display:grid;
  grid-template-rows: 1fr 2fr 2fr 1fr 
  fr means total container ka kitna fraction lega
  grid-template columns:1fr 1fr 1fr
  gap:5px
  padding:10px
}
.box{
  backrgound-color:blue
}
.Header{
    grid column:1/4
}
.Sidebar{
  grid-column:2/4;
  grid-row:1-2;
}
