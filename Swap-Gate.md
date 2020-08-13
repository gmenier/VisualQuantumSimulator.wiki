## Swap(#QBitA, #QBitB)

Exchanges two QBits


    import Vqs._
    import Vqs.operators._

    val rr = QReg(2) // 2 Qbits
    rr.init(2) // inits to [0,1]

    rr - Swap(0,1) - <()   // swaps and performs a measurement

    println(rr.render) // displays the circuit
    rr.end()

![](http://gildas.mezzotint.fr/export/wiki_qsim/swap.jpg)




