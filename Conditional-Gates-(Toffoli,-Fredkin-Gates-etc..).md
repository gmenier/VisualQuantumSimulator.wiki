The most common conditional gate is the CNot : 

    import Vqs._
    import Vqs.operators._

    val rr = QReg(3)
    rr - C(X(2),0) // Not on the QBit #2 with a condition on QBit #0
    println(rr.render)
    rr.end()

[[images/cnot.jpg]]

You can express any conditional **op** with a **conditional QBit** using the scheme : 

    import Vqs._
    import Vqs.operators._

    val rr = QReg(3)
    rr - C( op , #conditional QBit ) 
    println(rr.render)
    rr.end()

For instance : 

    import Vqs._
    import Vqs.operators._

    val rr = QReg(3)
    rr - C( Rx(2,45), 0)
    println(rr.render)
    rr.end()

[[images/cnot1.jpg]]

For many conditional QBits (such as Toffoli), use CL (C with a List) : 

    import Vqs._
    import Vqs.operators._

    val rr = QReg(3)
    rr - CL( Rx(1,45), List(0,2) )
    println(rr.render)
    rr.end()

[[images/cnot2.jpg]]

Friedkin Gate (note the red lower case 'x'): 

	import Vqs._
    import Vqs.operators._

    val rr = QReg(3)
    rr - C( Swap(1,2), 0 )
    println(rr.render)
    rr.end()

 [[images/friedkin.jpg]]