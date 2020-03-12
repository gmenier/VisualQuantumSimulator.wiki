Some gates or circuits are generated using a Scala algorithm. This is, for instance the case for the Quantum Fourier Algorithm which involves many different basic gates.

    def qft(thisR: QReg): Unit = { // user designed Quantum Fourier Transform
      val s  = thisR.nbQbits -1  // how many QBits
      for( i <- 0 until s) {
        thisR - H(s - i)  // creates a Hadamard
        var minAngle: Double = 90/math.pow(2,i)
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

And you can use this definition in you design, using a **Function Gate** : 

    rr - F("QFT",  qft, "qft1")

This generates the following quantum circuit : 


![](http://gildas.mezzotint.fr/export/wiki_qsim/qft.jpg)

So, in

    rr - F("QFT",  qft, "qft1")

the first argument ("QFT") is the name of the function (it appears in the output of the circuit in the trace)
the second argument is the function to call (as Scala is a functionnal language)
the third argument is a comment to display (again, see the output of the circuit above).

As you can see, this function introduced here, is supposed to be used in a degree state for the register.

You may want to deal with radians too, so you can fix the definition using : 

    var minAngle: Double = (if (thisR.isInRadians) math.Pi/2 else 90)/math.pow(2,i)



