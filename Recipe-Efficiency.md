As you maybe noticed, some machines has Efficiency bar. What is it?

Efficiency displays how fast machine operating.

![GUI](https://user-images.githubusercontent.com/4759881/153651001-6a9e96b1-b9aa-4a6f-a065-405b4b68aaed.png)

The idea of Efficiency means the longer machine runs, the faster recipe production speed.

Imagine like if machine is accumulating steam pressure an bigger pressure making machine operate faster.

Efficiency multipies to recipe base time.

Efficiency has maximum cap and speed multiplier. Both values can be configured in **ncsteamadditions.cfg**

    # Value 100 Means normal machine efficiency. 5000 max. 0 - normal operation
    I:efficiency_cap=150

    # Bigger value means faster speed. 200 max. How fast efficiency changing
    I:efficiency_change_speed=100

You can fully disable efficiency logic by setting **I:efficiency_cap** to 0.

If machine is standing (not operating) efficiency will slowly drop down.

This functionality is not affecting [Digital Transformer Efficiency](../wiki/Digital-Transformer).