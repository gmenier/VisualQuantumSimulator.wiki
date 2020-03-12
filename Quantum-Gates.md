The following basis gates are provided (see the QOperator class).

**Hadamard H(#QBit) or H() or H(All)**

      import QReg._

      val rr = QReg(3)

      rr - H(0)

Applies H only on the first QBit. 
The following instruction applies H on all QBits

      rr - H()

Or, you may write : 

      rr - H(All)



**Inversion X(#QBit) or X() or X(All)**



