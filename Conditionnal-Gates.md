Conditionnal Gates

The most common is the CNot : 

    import Vqs._
    val rr = QReg(3)
    rr - C(X(2),0) // Not on the QBit #2 with a condition on QBit #0
    println(rr.render)

![](http://gildas.mezzotint.fr/export/wiki_qsim/cnot.jpg)

