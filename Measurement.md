## <(#Qbit) or <() or <(All)

The measurement is performed along the bloch Sphere's Z axis.

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    rr - H() - <()
    println(rr.render)
    rr.end()

![](http://gildas.mezzotint.fr/export/wiki_qsim/meas.jpg)

## rr.?(#Qbit)

As soon as you have stated that you want to perform a measure using <, you may read the value using the rr.readMQbit(#Qbit) or its alias rr.?(#Qbit). Beware : if you haven't performed a measure by < first, this will trigger an error and will stop the simulator.

## rr.?() or rr.?(All)

returns the full read of the QReg as a number (decimal number). You may convert this number to a binary using  QUtils.toBinary( rr.?(), 4 ) (4 is the fixed size of the binary value).

