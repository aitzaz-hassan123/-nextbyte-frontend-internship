.container{
  height: 600px;
  background-color: aquamarine;
  display: flex;
  justify-content: center; /*main axis ke around work krta
  if flex direction row main axis=row
  if flex direction=column main axis=column */
  align-items: center;
  /*cross axis ke around work krta
  if flex direction row cross axis=vertical
  if flex direction=column cross axis=horizontal */
  flex-wrap: wrap;
  gap: 10px;
  
}
.Box{
  height: 100px;
  width: 100px;
}
.first{
  /*flex-grow: 1;
  Parent main agr Avb space  ho tu osko utilize krne keleye use hota*
  1=Avb space ka 1 hissa
  2=avb space ke 2 hise
  */
  background-color: orange;
  /*flex-shrink: 4;
  Baqio ke muqable 4x tezz shrink hoga neeche ki traf used to make website response*/
  /*flex-basis: 500px;*/
  /*main axis ke around length ko overwrite krdeta hai agr phele se likhi ho ho
  main axis=horizontal increase i.e flex direction=row width
  main axis =vertical  flex direction=column increase height*/
  /*align-self: flex-start;
   alehda se ap apko align krta hai like flow tor deta ha */
}
.second{
   /*flex-grow: 2;*/
  background-color:green;
}
.third{
  background-color: gray;
}

<div class='container'>

<div class='Box first'> first </div>
<div class='Box second'> second</div>
<div class='Box third'> third </div>

</div>