Create: Propulsion 0.2.0 and further versions add compatibility with ComputerCraft: Tweaked.

### Thruster

| Method                           | Description                                                |
|----------------------------------|------------------------------------------------------------|
| `int getObstruction()`           | Returns empty blocks behind thruster (max 10).             |
| `void setPower(float power)`     | Override thruster power [0-1].                             |
| `float getPower()`               | Returns thruster power as percentage [0-1]                 |
| `String getFuelName()`           | Returns the name of the fuel currently in thruster.        |
| `float getFuelThrustMultiplier()`| Returns the thrust multiplier of the current fuel.         |
| `float getFuelConsumptionMultiplier()` | Returns the fuel consumption multiplier of the current fuel. |

> 0.2.1 and further versions also add IFluidHandler methods, such as tanks, pushFluid and pullFluid

> Since 0.3.0 if peripheral is attached to thruster - control over thruster is possible only via peripheral methods

> Creative Thruster peripheral is identical to normal Thruster peripheral except it does not have IFluidHandler methods.
---

### Optical Sensor

> **Only full optical sensor has a redstone peripheral.**

| Method                         | Description                                      |
|--------------------------------|--------------------------------------------------|
| `float getDistance()`          | Returns the distance of the last raycast in blocks. |
| `void setMaxDistance(int distance)` | Sets the maximum sensing distance (blocks).    |

---

### Lodestone Tracker

| Method                  | Description                                            |
|-------------------------|--------------------------------------------------------|
| `float getAngle()`      | Returns angle in degrees (0 = pointing south).         |

---

### Redstone Magnet

| Method                       | Description                                                |
|------------------------------|------------------------------------------------------------|
| `void setPower(int power)`   | Set magnet power ([0–15]). Ignores redstone if ≠ 0.        |

---

### Physics Assembler
| Method                       | Description                                                |
|------------------------------|------------------------------------------------------------|
| `void shipify()`             | Shipifies the region defined by inserted Assembly Gauge.   |
