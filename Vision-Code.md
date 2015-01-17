# Maths #
![](http://i.imgur.com/WKMDGPB.jpg)
Note: `p₁` is `p` above, `p₂` is `w/2` above.

`tan Θ = l / d` → `d = l / (tan θ)`

`l / p₂ = 7 / p₁` → `l = 7 * p₂ / p₁`

`d = (p₂ * 7) / (p₁ * tan θ)`

To simplify calculations:

`k = 7 * p₂ / (tan θ)`

`d = k / p₁`

# Measurements #
| d (ft) | p₁ (pixels) | p₂ (pixels) |
|:------:|:-----------:|:-----------:|
| 6ft    | 64px        | 320px       |
| 10ft   | 39px        | 320px       |

![6ft](http://i.imgur.com/QOhtQUJ.jpg)
![10ft](http://i.imgur.com/dzGIHsA.jpg)

# Calculations #
`θ = 0.4494414136841716 radians` for the webcam we're using.
`25.751096142496316 degrees`, for those of you not in trig.
`tan θ` is therefore `0.48236632331321555`.

```
k = 7 * 320 / 0.48236632331321555
  = 4643.773604703946
```

# ‼Working‼ Test Code #
```java
import java.util.function.UnaryOperator;

public class Test {
	private static final double k = 4643.773604703946; // Check the wiki.
	public static final Double getDistanceFromTapeWidth(double tapeWidth) {
		return k / tapeWidth;
	}
	
	public static void main(String ... args) {
		System.out.println("Using 64 px for tape width, should print 6 ft");
		System.out.println(getImperialFtToFtIn(getDistanceFromTapeWidth(64.0) / 12));
		System.out.println("Using 39 px for tape width, should print 10 ft");
		System.out.println(getImperialFtToFtIn(getDistanceFromTapeWidth(39.0) / 12));
	}
	
	public static String getImperialFtToFtIn(double in) {
		int ft = 0;
		while(in > 1.0) {
			--in;
			++ft;
		}
		return String.format("%dft %.02fin", ft, in*12);
	}
}
```
```
Using 64 px for tape width, should print 6 ft
6ft 0.56in
Using 39 px for tape width, should print 10 ft
9ft 11.07in
```