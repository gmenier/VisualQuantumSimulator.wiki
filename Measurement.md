## <(#Qbit) or <() or <(All)

The measurement is performed along the bloch Sphere's Z axis.

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    rr - H() - <()
    println(rr.render)
    rr.end()

[[images/meas1.jpg]]

## rr.?(#Qbit)

As soon as you have stated that you want to perform a measure using <, you may read the value using rr.?(#Qbit). 

Beware : if you haven't performed a measure by < first, this will trigger an error and will stop the simulator.

## rr.?() or rr.?(All)

returns the full read of the QReg as a number (decimal number). 

You may convert this number to a binary using  QUtils.toBinary( rr.?(), 4 ) (4 is the fixed size of the binary value).

## Non Quantum measurement

In a quantum computer, it is not possible to get the real state of a QBit or the amplitude of probability of a possible state.

But, of course, in a simulator, you can.

For instance, **rr(n)** returns the complex number for the state n (as a **Vqs.complex.QComplex**)

(in Progress) You may also get the state of a QBit using **rr.peekQBitState(numQbit : Int, phasenorm : Boolean = true)** to get a couple of complex number. It is of course only possible on untangled QBits.
Samewise with **pokeQBitState** to change the state of a QBit. 