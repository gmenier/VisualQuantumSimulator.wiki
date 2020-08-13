The most common conditional gate is the CNot : 

    import Vqs._
    import Vqs.operators._

    val rr = QReg(3)
    rr - C(X(2),0) // Not on the QBit #2 with a condition on QBit #0
    println(rr.render)
    rr.end()

![](http://gildas.mezzotint.fr/export/wiki_qsim/cnot.jpg)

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

![](http://gildas.mezzotint.fr/export/wiki_qsim/crx.jpg)

For many conditional QBit, use CL (C with a List) : 

    import Vqs._
    import Vqs.operators._

    val rr = QReg(3)
    rr - CL( Rx(2,45), List(0,1) )
    println(rr.render)
    rr.end()

![](http://gildas.mezzotint.fr/export/wiki_qsim/clrx.jpg)

