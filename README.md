# Interactive 3D Cube

A wireframe cube that spins in 3D, drawn with nothing but Java Swing. There's no 3D library or OpenGL involved, just eight points, some trig and `Graphics.drawLine`.

https://github.com/user-attachments/assets/0684d920-e3f0-4db1-9e80-3e6e825708c9

## How it works

About 60 times a second, the cube's eight corners are rotated around the X and Y axes with the standard rotation matrices. Each point is then projected onto the screen by dividing its x and y by its distance from the camera (`x / (z + d)`), which is what makes the far side of the cube look smaller. Those coordinates get scaled to pixels, and the 12 edges are drawn as lines between them.

All of that lives in [`src/Panel.java`](src/Panel.java).

## Run it

You need JDK 17 or newer.

```bash
git clone https://github.com/diyar-niyazov/Interactive-3D-Cube.git
cd Interactive-3D-Cube
javac -d bin src/*.java
java -cp bin Main
```

## Controls

The cube starts out green and spinning to the right.

| Key | What it does |
| --- | --- |
| `←` `→` | Spin left or right. Press the opposite arrow to stop. |
| `↑` `↓` | Spin up or down. Press the opposite arrow to stop. |
| `Space` | Pause or resume |
| `,` `.` | Slow down or speed up |
| `W` `S` | Move the camera closer or farther away |
| `1` to `0` | Change the line color: red, orange, yellow, green, blue, magenta, pink, dark gray, light gray, white |
| `=` `-` | Show or hide the corner points |
