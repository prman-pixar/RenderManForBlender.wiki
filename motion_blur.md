#Introduction#
<b><i>What is motion blur?</i></b><br><br>

<i>In traditional motion picture photography the shutter is a rotating disc with an opening the size of a given angle. Movements during the shutter open time will blur the exposed image. Motion blur <i>shutter times</i> are specified with values ranging from 0.00 to 1.00. </i>

<br><br>

#Motion Blur Settings#
<b><i>Properties > Render > Motion Blur</b></i><br>

<br>

<b>Motion Blur</b>, <i>enable/disable</i><br>
<b>Motion Segments</b>, amount of additional motion snapshots taken during shutter open time. The blurring effect will be a continuous straight movement between the snapshots. Values higher than one allow smoother and very fast rounded motion in the blurred effect. A value of two will create a total of three motion snapshots with two linear segments between them during the shutter's open time.<br>
<b>Shutter Open</b>, when to open shutter for the beginning of the first motion segment in a frame's duration.<br>
<b>Shutter Close</b>, determines when the last motion segment ends during a frame's duration.<br>
<b>Shutter Open Speed</b>, softness of the shutter opening where a value above zero fades the beginning of motion blur.  You can think of this as the location in the frame where the shutter stops opening.<br>
<b>Shutter Close Speed</b>, hardness of the closing shutter where a value below one fades the end of motion blur effect.  You can think of this as the location in the frame where the shutter begins to close.<br><br>
<i>Helpful Tip</i>: Real cameras do not have shutters that open and close instantly, so for a realistic motion blur the open speed and close speed parameters should be used.