# Maths #
![](http://i.imgur.com/WKMDGPB.jpg)
Note: `p1` is `p` above, `p2` is `w/2` above.

`tan Θ = l / d` → `d = l / (tan θ)`

`l / p2 = 7 / p1` → `l = 7 * p2 / p1`

`d = (p2 * 7) / (p1 * tan θ)`

To simplify calculations:

`d = k / p1`

`k = 7 * p2 / (tan θ)`

# Measurements #
| d (ft) | p1 (pixels) | p2 (pixels) |
|:------:|:-----------:|:-----------:|
| 6ft    | 64px        | 320px       |
| 10ft   | 39px        | 320px       |

# Calculations #
`θ = 0.4494414136841716 radians` for the webcam we're using.
`25.751096142496316 degrees`, for those of you not in trig.
`tan θ` is therefore `0.48236632331321555`.

```
k = 7 * 320 / 0.48236632331321555
  = 4643.773604703946
```