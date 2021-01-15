## <(#Qbit) or <() or <(All)

The measurement is performed along the bloch Sphere's Z axis.

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    rr - H() - <()
    println(rr.render)
    rr.end()

![](http://gildas.mezzotint.fr/export/wiki_qsim/meas.jpg)

## rr.readMQbit(#Qbit) or rr.?(#Qbit)

As soon as you have stated that you want to perform a measure using <, you may read the value using the rr.readMQbit(#Qbit) or its alias rr.?(#Qbit). Beware : if you haven't performed a measure by < first, this will trigger an error and will stop the simulator.

