# numeric

Numerical methods for [Freki](https://github.com/carenaudo/freki-index): differential equations, roots, systems of equations,
lowest points, integrals, and curves through points or fitted to them. It needs no effects.

```
freki add numeric
```

```freki
use numeric

struct Coffee { rate: float, room: float }

// The last parameter holds the constants, in any type you like.
fn cooling(_t: float, y: Array<float>, given: Coffee) -> Array<float> {
    [-given.rate * (y[0] - given.room)]
}

fn main() {
    let coffee = Coffee { rate: 0.3, room: 20.0 }
    match numeric.solve_ode(cooling, [90.0], [0.0, 5.0, 10.0], coffee, 1.0e-8) {
        Ok(y) => print(y[2][0].fixed(3)), // 23.485
        Err(e) => print(e),
    }
}
```

- `solve_stiff` is for stiff equations, such as fast reactions next to slow ones.
- `solve_until` stops when something happens, such as a drop reaching the ground.
- `fit` finds the constants of a formula from measurements, with their standard errors.

`freki doc numeric` lists everything.

MIT license.
