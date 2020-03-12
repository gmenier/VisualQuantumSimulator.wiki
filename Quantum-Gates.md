The following basis gates are provided (see the QOperator class).

**Hadamard H(#QBit) or H() or H(All)**

      import QReg._

      val rr = QReg(3)

      rr - H(0)

Applies H only on the first QBit. 

The following instruction applies H on all QBits

example :       rr - H()

Or, you may write : 

example :       rr - H(All)



**Inversion X(#QBit) or X() or X(All)**

      rr - X()


**Y(#QBit) or Y() or Y(All)**

**Phase Z(#QBit) or Z() or Z(All)**

**S(#QBit) or S() or S(All)**
is a Phase (Z) of 90°

**mS(#QBit) or mS() or mS(All)**
is a Phase (Z) of -90°

**T(#QBit) or T() or T(All)**
is a Phase (Z) of 45°

**mT(#QBit) or mT() or mT(All)**
is a Phase (Z) of -45°

**Rx(#QBit, angle) or Rx(All, angle) or Rx(o_= angle)**
is a X rotation

**Ry(#QBit, angle) or Ry(All, angle) or Ry(o_= angle)**
is a Y rotation

**Rz(#QBit, angle) or Rz(All, angle) or Rz(o_= angle)**
is a Z rotation






