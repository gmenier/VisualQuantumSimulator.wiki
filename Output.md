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

After H, there is a Pi local phase. The inner blue circle is the probability as a surface. 

The outer light blue circle is the square root of this value (it is sometimes more readable than the regular value, so both are displayed).

rr.trace(1) means only one line of circles. The small white line top left shows the counterclock wise configuration of the angle display.

	QReg.setDefaultDrawPhaseClock()
	QReg.setDefaultDrawPhaseAntiClock()

to switch counter/anticounter wise.

## **Multibit Circles**

        import Vqs._
        import Vqs.operators._

        QReg.setDefaultDrawBitCircles() // Multibit circles

        val rr: QReg = QReg(2)

        rr.trace(1) // triggers the trace
        rr.init(1)
        rr - H()
        rr.end()
		

By default, each drawings depicts the probability and phase as circles and clock like symbols.

You may include multibits circles : 

		QReg.setDefaultDrawBitCircles()	
		
This will change the output of the pictures : 

[[images/ttr1.png]]

 The inner circle alternate between red (0) and green (1) : it is the Least Significant Bit (LSB) or the bit for the basis of the first QBit.
 
 The outer circle depicts the Most Significant Bit (0 = Red, 1 = Green).
 
 Both are dark red and dark green in this first step. They light up when a state is involved (but may not change).
 
 [[images/ttr2.png]]
 
 [[images/ttr3.png]]
 
 This drawing is usefull when it comes to CNOT : 
 
 [[images/ttrcnot.png]]
 
 A C(Not(#1), #0) is a CNot performing on the MSB Qbit, and controlled by the LSB.
 
 A small white circle on the LSB inner circle points to the controller. When the small circle is white, it means that the controller is one, and enables the Not.
 
 The light outer circle shows that the Not is only in action on the MSB Qbit.
 
 This is applicable to Toffoli etc..
 
        import Vqs._
        import Vqs.operators._

        QReg.setDefaultDrawBitCircles()

        val rr: QReg = QReg(4)

        rr.trace(4) // triggers the trace
        rr.init(1)
        rr - CL( Not(1),List(0,3,2))
        rr.end()

[[images/ttrmore.png]]

In the previous screencapture, not all the mini circles are lit, so the Not is not active on the QBit #1.

The following example involves a conditionnal swap : 

        import Vqs._
        import Vqs.operators._

        QReg.setDefaultDrawBitCircles()

        val rr: QReg = QReg(4)

        rr.trace(4) // triggers the trace
        rr.init(1)
        rr - CL( Swap(0,1),List(2,3))
        rr.end()
		
[[images/ttrswap.png]]

Empty circles (or black circles) stand for impossible states, so no changes occur.
But, the drawing shows that, should the states be possible (have a non zero value), it could change the amplitude of probability of the state 13 and of the state 14.

## **Measurements**

A measure collapse the possible states : 

        import Vqs._
        import Vqs.operators._

        QReg.setDefaultDrawBitCircles()

        val rr: QReg = QReg(2)

        rr.trace(2) // triggers the trace
        rr.init(1)
        rr - H()
        rr - <(0)
        rr.end()
		
The outputs are (for instance, since it depends on the outcome of <(0)) : 

[[images/t0.png]]
[[images/t1.png]]
[[images/t2.png]]
[[images/t3.png]]

Here, the outcome of the measurement of Qbit #0 is (of course) 0 : 

[[images/r0.png]]
