import turtle
t = turtle.Turtle()
s = turtle.Screen()
s.bgcolor("black")

# Turtle সেটিংস
t.width(3)
t.speed(0)  

col = ('magenta', 'yellow', 'green')

for i in range(500):
    t.pencolor(col[i % 3])
    t.forward(i * 4)
    t.right(121)

turtle.done()
