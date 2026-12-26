# numeric

Numerical methods for [Freki](https://github.com/carenaudo/freki-index): differential equations, roots, systems of equations,
lowest points, integrals, and curves through points or fitted to them. It needs no effects.

```
freki add numeric
```

```freki
use numeric

fn main() {
    let rate = 0.3
    let room = 20.0
    match numeric.solve_ode(|_t, y| [-rate * (y[0] - room)], [90.0], [0.0, 5.0, 10.0], 1.0e-8) {
        Ok(y) => print(y[2][0].fixed(3)), // 23.485
        Err(e) => print(e),
    }
}
```

- `solve_stiff` is for stiff equations, such as fast reactions next to slow ones.
- `solve_until` stops when something happens, such as a drop reaching the ground.
- `fit` finds the constants of a formula from measurements, with their standard errors.
- Numbers may have units: `integral` of a force in `N` over a way in `m` is a `float<N*m>`.

Before 0.4.0, these functions took the constants as a parameter `given`. Now write the function in place, where it can
use them: `numeric.root(f, 0.0, 1.0, given)` becomes `numeric.root(|x| f(x, given), 0.0, 1.0)`.

`freki doc numeric` lists everything.

MIT license.
