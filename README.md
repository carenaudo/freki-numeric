# numeric

Numerical methods for [Freki](https://github.com/carenaudo/freki-index): differential equations, roots, systems of equations,
lowest points, integrals, and curves through points or fitted to them. It needs no effects.

```
freki add numeric
```

```freki
use numeric

// `given` holds the constants: the rate and the temperature of the room.
fn cooling(_t: float, y: Array<float>, given: Array<float>) -> Array<float> {
    [-given[0] * (y[0] - given[1])]
}

fn main() {
    match numeric.solve_ode(cooling, [90.0], [0.0, 5.0, 10.0], [0.3, 20.0], 1.0e-8) {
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
