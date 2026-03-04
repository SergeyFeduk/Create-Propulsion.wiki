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

---

### Stirling Engine
| Method                             | Description                                                        |
|------------------------------------|--------------------------------------------------------------------|
| `int getRpm()`                     | Returns signed output RPM.                                         |
| `void setActive(boolean active)`   | Activates or deactivates Stirling Engine, similarly to redstone.   |
| `void setSpeed(int targetSpeed)`   | Sets output RPM. Accepted values are +-64, +-128, +-192, +-256.    |

--- 

### Redstone Transmission
| Method                             | Description                                                                              |
|------------------------------------|------------------------------------------------------------------------------------------|
| `String getTransmissionMode()`     | Returns selected transmission mode.                                                      |
| `setTransmissionMode(String mode)` | Sets transmission mode. Valid values are 'direct' or 'incremental'                       |
| `int getShiftLevel()`              | Returns current shift level adjusted for selected mode.                                  |
| `void setShiftLevel(int level)`    | Sets current shift level to passed value. Accepted value range depends on selected mode. |

---

### Tilt Adapter
| Method                             | Description                                                                              |
|------------------------------------|------------------------------------------------------------------------------------------|
| `void setAngle(double target)`     | Sets target angle. Input value range is [-1; 1].                                         |
| `void resetAngle()`                | Resets angle to zero.                                                                    |

---

### Hot Air Pump
| Method                                                  | Description                                                                              |
|---------------------------------------------------------|------------------------------------------------------------------------------------------|
| `double getInjectionAmount()`                           | Returns injection amount of this pump.                                                   |
| `double getHotAir()`                                    | Returns absolute hot air amount of the balloon.                                          |
| `double getBalloonVolume()`                             | Returns absolute volume of the balloon.                                                  |
| `double predictSteadyHotAir(Optional<Double> tolerance)`| Performs bisection-based prediction of the hot air amount for dHotAirAmount = 0.         |