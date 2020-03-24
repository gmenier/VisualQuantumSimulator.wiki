## Swap(#QBitA, #QBitB)

Exchanges two QBits


    import Vqs._

    val rr = QReg(2)
    rr.init(2)

    rr - Swap(0,1) - <()

    println(rr.render)
    rr.end()

![](http://gildas.mezzotint.fr/export/wiki_qsim/swap.jpg)




