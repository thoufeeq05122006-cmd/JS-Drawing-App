# Ex07 Smiley Drawing using HTML5 Canvas
## Date:04/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```

<html>
<head>
<title>Drawing Application</title>
<style>
body{text-align:center;font-family:Arial;background:#eee}
canvas{background:white;border:2px solid black;cursor:crosshair}
button,select,input{padding:8px;margin:5px}
</style>
</head>
<body>

<h2>Simple Drawing Application</h2>

<select id="shape">
<option value="line">Line</option>
<option value="circle">Circle</option>
<option value="rect">Rectangle</option>
</select>

<input type="color" id="color">
<input type="number" id="width" value="3" min="1" max="20">

<button onclick="erase()">Erase</button>
<button onclick="clearCanvas()">Clear Canvas</button>

<br><br>

<canvas id="canvas" width="400" height="300"></canvas>

<script>
let c=document.getElementById("canvas");
let ctx=c.getContext("2d");
let drawing=false,x,y;

c.onmousedown=function(e){
drawing=true;
x=e.offsetX;
y=e.offsetY;
};

c.onmouseup=function(e){
if(!drawing)return;
let a=e.offsetX,b=e.offsetY;
ctx.beginPath();
ctx.strokeStyle=document.getElementById("color").value;
ctx.lineWidth=document.getElementById("width").value;
let s=document.getElementById("shape").value;

if(s=="line"){
ctx.moveTo(x,y);
ctx.lineTo(a,b);
}
else if(s=="circle"){
ctx.arc(x,y,Math.sqrt((a-x)**2+(b-y)**2),0,2*Math.PI);
}
else{
ctx.rect(x,y,a-x,b-y);
}
ctx.stroke();
drawing=false;
};

function clearCanvas(){
ctx.clearRect(0,0,c.width,c.height);
}

function erase(){
document.getElementById("color").value="#ffffff";
document.getElementById("shape").value="line";
}
</script>

</body>
</html>




```
## OUTPUT
![alt text](<Screenshot 2026-12-03 224927.png>)


![alt text](<Screenshot 2026-12-03 224952.png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
