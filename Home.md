<strong>Derivation</strong>
Search Algorithm is a critical part of the NASA swarmathon competition. We have square ground to find the cube. We do not know the distribution of cubes in the competition, so we have to cover all sides of the ground. Spiral search is one of the easiest search to implement and at the same time quite suitable for our kinds of situation.

The mathematical relation between coordinates, distance with the center and the angle between the center and that point theta are utilized to derive the equations needed for the spiral search. The mathematical relation and desired search pattern are as follows,
[caption id="attachment_195" align="aligncenter" width="500"]<a href="http://www.kulsapkota.com/wp-content/uploads/2017/04/combined-1.png"><img src="http://www.kulsapkota.com/wp-content/uploads/2017/04/combined-1-300x158.png" alt="" width="400" height="258" class="size-medium wp-image-195" /></a> Maths for spiral search[/caption]



<strong>Implementation</strong>
Once, we understand the math behind this. Implementation is straight forward. We choose a starting radius: we complete a circle increasing the angle from 0 Degree to 360 Degree. After completing a round we increase the radius and repeat until the radius reaches the half size of the arena. If it reaches the maximum length we reset the search radius and repeat.
<head>
  <link href="css/shCore.css" rel="stylesheet" type="text/css" />
  <link href="css/shThemeDefault.css" rel="stylesheet" type="text/css" />
</head>