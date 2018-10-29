# Pseudo
# Player:
player class{
 construct set up
xpos,ypos,width, height, src(for image),sourceX, sourceY,sourceWidth, sourceHeight,xSpeed
}
drawimage{
 src,sx,sy,sw,sh,x,y,w,h
}

### player move
if player pressed left key{
x -= xspeed
if x is less than 0{
x = canvas width
}
}(same but opposite for right key pressed)

### enemy has hit a me
for Each enemy bullet
if has hit enemy {
if enemy bullet y pos + ebullet height greater than player ypos{
lives -1
}
collided = true
}
return collided 

# Enemy
enemy class
xpos,ypos,width, height, src(for image),sourceX, sourceY,sourceWidth, sourceHeight,xSpeed, delay, delayrate

draw enemy
 src,sx,sy,sw,sh,x,y,w,h

enemy move 
delay + delay rate
if delay % 3 = 0 & delay != 0 {
 x + xspeed
delay = 0
}

dropdown
xspeed *= -1
y+= h
x += xspeed

make enemies
variable set up, src,x,y,w,h,sx,sy,xs
new enemy(src,sx,sy,sw,sh,x,y,w,h,xs,delay)

push enemy into array

Bullet# 
