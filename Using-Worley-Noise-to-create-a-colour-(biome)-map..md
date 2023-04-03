# Using Worley Noise to create a colour (biome) map.

We can use Worley Noise to create images that look like this:

![output](https://user-images.githubusercontent.com/13535885/229455664-1f047950-d214-4c51-94e4-24a09220d783.png)

Typically such an image is for biome generation in games like Minecraft. To achieve the above image I used the following code:
Noise Generator:
```java
JNoiseDetailed<WorleyNoiseResult<Vector>> noise = JNoise.newBuilder()
            .worley(WorleyNoiseGenerator.newBuilder().build())
            .buildDetailed();
```

Note that we need to use buildDetailed() so we can get the closest point later on for colouring entire regions:
```java
WorleyNoiseResult<Vector> noiseResult = noise.evaluateNoiseResult(x, y);
Vector closestPoint = noiseResult.getClosestPoint();
```
At this point it is time to map the sections (closest Points) to their meaning. In this case we will use a colour (for illustration), you could however of course use a biome in a game, a number, or basically anything else.

Every point receives its own colour, e.g. using a HashMap that will compute a random colour for a new point when it is added, feel free to use the ```Vector``` class as it is a record and has a correct ```hashCode()``` and ```equals()``` function. 
Here an example:
```java
int colour = rgbFromPoint.computeIfAbsent(closestPoint, point -> getRandomColour(point));
bufferedImage.setRGB(x, y, colour);
```
How you determine your random colour or feature is up to you, a simple approach (used in the above image) is to only take the decimal expansion of the closest point's x and y value and convert the decimal (xFract, yFract, 0.5) into the colour:
```java
getRGBIntFromDecimalColor(point.x() - (int) point.x(), point.y() - (int) point.y(), 0.5)
```
If you so happen to also require the ```getRGBIntFromDecimalColor``` method, it is extremely useful and will allow you to convert decimals x,y,z in [0, 1] into a corresponding RGB int value.
```java
public static int getRGBIntFromDecimalColor(double red, double green, double blue) {
    long R = Math.round(255 * red);
    long G = Math.round(255 * green);
    long B = Math.round(255 * blue);

    R = (R << 16) & 0x00FF0000;
    G = (G << 8) & 0x0000FF00;
    B = B & 0x000000FF;

    return (int) (0xFF000000 | R | G | B);
}
```
