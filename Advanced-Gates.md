## Overview

Following the principle of Function Gates, some of the gates are build on macro code written in Scala.

As seen before, this is the case of the simple Quantum Fourier Transform :


    import Vqs._
    val rr = QReg(4)
    rr - F("QFT",  QOperator.qft)
    println(rr.render)
    rr.end()

Some of the most usefull functions have their own pseudo Quantum operator : this is the case of Quantum Fourier Transform : You can use the F(unction) gate as above, or use the following line : 

    rr - QFT()

## Quantum Fourier Transform : QFT(name="QFT", msg="", expand= false, skipTrace= true)

Performs a Quantum Fourier Transform of all of the QBits. You may change the default parameters shown above.

 

