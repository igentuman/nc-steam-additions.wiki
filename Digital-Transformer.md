Lets talk about magic of Digital Transformer
This is multiuniversal processor which has 4 fluid and 4 item inputs and can output items and fluids.
It's very slow, because it needs a computer attached to control it's efficiency.

The idea is around keeping **Current Reactivity** value as close as possible to **Target Reactivity** values.

Chart of Efficiency looks like that:

![CHart](https://clip2net.com/clip/m0/3729a-clip-4kb.png?nocache=1)
***
So as you can see, if you adjust **Current Reactivity** very precisely, you will get even better Efficiency.

**Current Reactivity** and **Target Reactivity** are hidden values and they are changing each 400 seconds and always in range of [0...20]
And sometimes you'll be lucky and randomly set values can be very near each other. But who needs luck?

You can use following OC methods:

`getRecipeProgress()` - returns % of recipe progress

`getRecipeEfficiency()` - returns Efficiency of recipe (this value as bigger as closest **Current Reactivity** and **Target Reactivity**)

`adjustEfficiency(float step)` - positive/negative value to increase or decrease **Current Reactivity**

Adjustmnents are not applying instantly. You need to wait.

Algorithm is simple.
1. Keep an eye on recipe progression and Efficiency
2. Adjust current reactivity
3. ????
4. PROFIT!

Example script. Not the best, but will do the drill

    require "component"
    local transformer = component.digital_transformer
    
    local lastEfficiency = 0
    local curEfficiency = 0
    local adjustment = 1
    local sleepTicks = 10
    
    while true do
      sleepTicks=sleepTicks-1
      if sleepTicks == 0 then
          sleepTicks = 10
          curEfficiency = transformer.getRecipeEfficiency()
          if curEfficiency > 0 then
            if lastEfficiency > curEfficiency then
              adjustment = adjustment * (-1)
            end
            transformer.adjustEfficiency(adjustment)
            lastEfficiency = curEfficiency
          end
      end
    end