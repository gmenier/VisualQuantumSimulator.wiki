Conditionnal Gates

The most common is the CNot : 

    import Vqs._
    val rr = QReg(3)
    rr - C(X(2),0) // Not on the QBit #2 with a condition on QBit #0
    println(rr.render)

![](http://gildas.mezzotint.fr/export/wiki_qsim/cnot.jpg)

You can express any conditionnal **op** with a **conditionnal QBit** using the scheme : 

    import Vqs._
    val rr = QReg(3)
    rr - C( op , #conditionnal QBit ) 
    println(rr.render)

For instance : 

    import Vqs._
    val rr = QReg(3)
    rr - C( Rx(2,45), 0)
    println(rr.render)

![](http://gildas.mezzotint.fr/export/wiki_qsim/crx.jpg)

For many conditionnal QBit, use CL (C with a List) : 

    import Vqs._
    val rr = QReg(3)
    rr - CL( Rx(2,45), List(0,1) )
    println(rr.render)

![](http://gildas.mezzotint.fr/export/wiki_qsim/clrx.jpg)

