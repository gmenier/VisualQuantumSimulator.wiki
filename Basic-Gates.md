The following basis gates (one QBits) are provided (see the QOperator class).
Most of the operators need the number of the involved QBit in the register (starting with 0). The symbol _All_ means 'all Qbits' - you can omit it most of the time.

## **Hadamard H(#QBit) or H() or H(All)**

    import Vqs._

    val rr = QReg(3)
    rr - H(1)
    println(rr.render) // outputs the circuit's design to the console
    
![](http://gildas.mezzotint.fr/export/wiki_qsim/ch.jpg)

Applies **H** only on the second QBit (#1). 

The following instruction applies H on all QBits

       rr - H()

Or, you may write : 

       rr - H(All)

![](http://gildas.mezzotint.fr/export/wiki_qsim/cha.jpg)

## **Not or X(#QBit) or X() or X(All)**

      rr - X(0)

Note that you can also use **Not** instead of **X**: 

    import Vqs._
    val rr = QReg(3)
    rr - Not(0)
    println(rr.render)

![](http://gildas.mezzotint.fr/export/wiki_qsim/x0.jpg)

## **Bit and Phase Flip : Y(#QBit) or Y() or Y(All)**

      rr - Y(2)

![](http://gildas.mezzotint.fr/export/wiki_qsim/cy2.jpg)

## **Phase Flip : Z(#QBit) or Z() or Z(All)**

      rr - Z(3)

## **S(#QBit) or S() or S(All)**
is a Phase (**Z**) of **90°**

      rr - S()

## **s(#QBit) or s() or s(All)**
is a Phase (**Z**) of **-90°**

      rr - s(All)

## **T(#QBit) or T() or T(All)**
is a Phase (**Z**) of **45°**

      rr - T(0)

## **t(#QBit) or t() or t(All)**
is a Phase (**Z**) of **-45°**

      rr - t(2)

![](http://gildas.mezzotint.fr/export/wiki_qsim/ct2.jpg)

## **Rx(#QBit, angle) or Rx(All, angle) or Rx(angle = )**
is a **X** rotation. 

      rr - Rx(0,45)

![](http://gildas.mezzotint.fr/export/wiki_qsim/rx.jpg)

Angle is degrees : if you want to use radians, it is possible to switch using the following instructions : 

      rr.setDegrees()

      rr.setRadians()


## **Ry(#QBit, angle) or Ry(All, angle)**
is a **Y** rotation

      rr - Ry(All, 90)

## **Rz(#QBit, angle) or Rz(All, angle)**
is a **Z** rotation


      rr - Rz(0, 45)






