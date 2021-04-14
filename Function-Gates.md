Some gates or circuits are generated using a classical building algorithm. This is, for instance the case for the Quantum Fourier Algorithm which involves many different basic gates.

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    rr - F("QFT",  QOperator.qft)
    println(rr.render)
    rr.end()

![](http://gildas.mezzotint.fr/export/wiki_qsim/qft1.jpg)

You can expand the circuit : 

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    rr - F("QFT",  QOperator.qft, expand = true)
    println(rr.render)
    rr.end()

![](http://gildas.mezzotint.fr/export/wiki_qsim/qft2.jpg)
   
The gate F is not really a standard Quantum Gate : it calls a function written in Scala. This function uses the current QReg as parameter and applies the operator (including other F) on it.

In the previous line, a predefined function QOperator.qft is used. You can find this definition in the QOperator.scala file, in the object definition. You can, of course, provide your own function and call it using this scheme : 


    def qft(thisR: QReg): Unit = { // user designed Quantum Fourier Transform
      val s  = thisR.nbQbits -1  // how many QBits
      for( i <- 0 until s) {
        thisR - H(s - i)  // creates a Hadamard
        var minAngle: Double = (if (thisR.isInRadians) math.Pi/2 else 90)/math.pow(2,i)
        for(j <- 0 to i) {
          thisR - C(Rz(s-j, minAngle), s-i-1)
          minAngle = minAngle + minAngle
        }
      }
      thisR - H(0)
      // swaps
      for(i <- 0 until (s/2+1)) {
        if (i != (s-i)) thisR - Swap(i, s-i)
      }
    } // qft

You can use this definition in your design, with a **Function Gate** : 

    rr - F("QFT",  qft, "qft1", true)

This generates the following quantum circuit : 


![](http://gildas.mezzotint.fr/export/wiki_qsim/qft.jpg)

So, in

    rr - F("QFT",  qft, "qft1", true)

the first argument ("QFT") is the name of the function (it appears in the output of the circuit in the trace)
the second argument is the function to call (as Scala is a functionnal language)
the third argument is a comment to display (again, see the output of the circuit above).
If you want to draw the inner circuit, the last argument should be true : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/qft.jpg)

With no last arguments (or false), the function will unfold : 

    rr - F("QFT",  qft, "qft1") // or rr - F("QFT",  qft, "qft1", expand = false)

![](http://gildas.mezzotint.fr/export/wiki_qsim/qftunfold.jpg)

This feature let you use this process to build your own macro instructions or macro circuits.

Note that you can use the Scala functionnal currification to input some parameters. For instance the following definition : 

    def qft(myParam: Int)(thisR: QReg): Unit = {
  
let you send your param this way

      rr - F("QFT",  qft(myParam=25), "qft1")

So you can build your own parametrized macro instructions.

There is a last 'hidden' argument.

With the previous call, a trace would output a report for each gate of the function. Sometimes, you don't want to trace the inner details of your own macros, so you just want to skip the trace this way : 


      rr - F("QFT",  qft(myParam=25), "qft1", skipTrace = true)


