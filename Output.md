Vqs offers many ways to display the state of the register.

## Circle State

**rr.drawCircleImage** outputs a qft.png image in the **vqsimages** directory.

[[images/qftflower.jpg]]

        import Vqs._
        import Vqs.operators._

        val rr: QReg = QReg(4)
        rr.init(1)
        rr - QFT("")
        rr.drawCircleImage("qft", text="example")
        rr.end()


The QFT offsets each value's phase. The distance to the center is the probability of a value. 

Top Left 'phase norm' is the normalizing state for the phases.

**rr.drawCircleImage("qft", zoom = 4)** zooms 4x the values positions. (Autozoom by default - 0)


## Quantum text Schematics

**rr.render** outputs an ascii text with ANSI colors :

[[images/ansi.jpg]]


**rr.renderWithoutAnsi** outputs a minimalistic rendering : 

[[images/without.jpg]]

Using the config **QReg.setDefaultUseASCII()** and **QReg.setDefaultUseNoASCII()**, you can switch on/off the rendering of ASCII set of characters.
	
for instance : 

[[images/ascii.jpg]]



## **Trace output**

The trace mod outputs pictures in the vqsimages directory as well as step by step schematics.

    import Vqs._
    import Vqs.operators._

    val rr: QReg = QReg(1)

    rr.trace(1) // triggers the trace
    rr.init(1) // init the Register to the value 1 
    rr - H() // performs Hadamard
    rr.end() // end

outputs the following steps in the console : 

[[images/tr1.png]]

The only possible measurement is |0> so the only visible value under 'V' is 0.

The blue bar Proba is the probability to measure |0>, a+ib is the complex amplitude of probability. Then the Polar/Euler.

[[images/tr2.png]]

rr.init changes the probability, only |1> is possible then.

[[images/tr3.png]]

After rr - H, the local phase is depicted as a yellow bar. 1/v2 is 1/SquareRoot(2)

For each steps, you'll find the following pictures in vqsimages : 

[[images/ptr1.png]]

[[images/ptr2.png]]

Red circle pinpoints the states which amplitude of probability may have changed at this step.

[[images/ptr3.png]]

After H, there is a Pi local phase.


rr.trace(1) triggers the start of the trace. '1' means the states will be drawn on one line.
The first image (trace_0.png) is the QRegister right at the start.

Since we only have one QBit (see QReg(1)), only 2 values are possible 0 and 1.
The green ring shows that for the value 0, the expected value of the QBit is 0. For the value 1, the red circle stands for a 1.
The value 1 is not possible : thus the right circle is filled with black. The left circle (for the value 0) is certain, so it is filled with blue. The vertical line depicts the phase (which is 0 here). It may change and increase counterclock wise.

The console outputs the state after the start : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/out0.jpg)

The schematic drawing stops before the first instruction (init) : each steps triggers a new output so you can have each step of state (for each step of circuit).

So the following instruction : 

    rr.init(1)

Initializes the register (writing the value 1 in it). So it changes the complex models for the two values 0 and 1 : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/trace1.jpg)

This time, the right circle is filled with blue and the value 0 is not possible anymore. Notice the underligned values. In this example, we only have one QBit (2 values) but in a QRegister with more values, the lines show which values state has changed.
You may notice that the circle are still red and green but with more intensity : this means that the instruction involves the first QBit. We'll see that you can track which QBit is involved keeping track of the color of the increasing circles.

This is the console output : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/out1.jpg)

Now a rr - H() is performed : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/trace2.jpg)

with the console's output : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/out2.jpg)

Obviously the phases have changed, as well as the probabilities. The probability is the inner blue circle. The square is sometimes easier to see : it is the outer blue circle.

Under Bin in the console, you can read the binary possible pure values. Note that the 0/1 has the same color than the QBit related (red in this picture). Then you have the complex value and the Euler value.

Let's see the same algorithm with a 2 Qbit Register this time : 

    val rr: QReg = QReg(2)
    rr.trace(1)

    rr.init(1)

    rr - H()

    rr.end()

The last image output : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/trace22.jpg)

Notice the binary representation using green and red circles (the inner circle is for QBit #0). Note the different phases values.

and for the console : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/out22_.jpg)

See how this representation relates to the values drawn as circles.

## CNot and C dot

Some dots are used to pinpoint the QBits involved in a conditionnal : 

    val rr: QReg = QReg(3)
    rr.trace(2) // note that we'll have two lines this time

    rr.init(1)

    rr - H(0)

    rr - C(Not(1), 0)

    rr.end()


![](http://gildas.mezzotint.fr/export/wiki_qsim/cnt3.jpg)

Let's see the trace : 


![](http://gildas.mezzotint.fr/export/wiki_qsim/cnt0.jpg)

init(1) sets all the QBits to either 0 or 1, so all Qbits are involved : all the circles have light color 

![](http://gildas.mezzotint.fr/export/wiki_qsim/cnt1.jpg)


With the H(0), only the first Qbit (the Qbit number 0) is involved : only its circle has a light color. But changing this Qbit changes all the states of the values (so all the values are underlined)

![](http://gildas.mezzotint.fr/export/wiki_qsim/cnt2.jpg)

This last picture shows the effect of the CNOT and which Qbits are involved : C(Not(1), 0). A Not is applied on the QBit #1 conditionnal to the QBit #0. As you can see, the color of the (#1) QBit's middle circle (changed by the Not) is light color (remember the inner circle is for the first QBit (#0), the outer circle is for the Qbit #2. 

A small dot appears on the central circle showing that a conditionnal exists on this (#0) QBit. 

The dot is white when the condition is ok : So the Not applies (on the #1 QBit) only on the values 1, 3, 5 and 7 (that is when the (#0) QBit is 1). Practically, here, 1 is swapped with 3 and 5 is swapped with 7 (no effect).


