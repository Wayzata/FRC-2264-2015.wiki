# Maths #
![](http://i.imgur.com/WKMDGPB.jpg)
Note: `p2` is the same as `w/2`.  
`tan Θ = l / d` -> `d = l / (tan θ)`  
`l / p2 = 7 / p1` -> `l = 7 * p2 / p1`  
`d = (p2 * 7) / (p1 * tan θ)`
# Current Broken Code #
```java
public class Test {
	/* MEASUREMENTS:
	 *  6 ft away, 7 inch tape appears as 64px
	 * 10 ft away, 7 inch tape appears as 39px
	 */
	private static final double p2 = 640 / 2;
	public static final double d(double theta, double p1) {
		return (7 * p2)/(Math.tan(theta) * p1);
	}
	public static final double theta(double d, double p1) {
		return Math.atan((7 * p2) / (d * p1));
	}
	public static void main(String ... args) {
		System.out.println("Using 64 px for tape width, should print 6 ft");
		System.out.println(d(1.40, 64) / 12);
		System.out.println("Using 39 px for tape width, should print 10 ft");
		System.out.println(d(1.40, 39) / 12);
		System.out.println("theta(6) = " + theta(6, 64));
		System.out.println("theta(10) = " + theta(10, 39));
	}
}
```
```
Using 64 px for tape width, should print 6 ft
0.5030571170094168
Using 39 px for tape width, should print 10 ft
0.8255296279128891
theta(6) = 1.4010180528265581
theta(10) = 1.3984171173985271
```
# Notes #
`Math.tan()` takes a value in __radians__, not degrees.