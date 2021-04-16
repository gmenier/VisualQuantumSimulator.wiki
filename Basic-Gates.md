The following basis gates (one QBits) are provided (see the QOperator class).
Most of the operators need the number of the involved QBit in the register (starting with 0). The symbol _All_ means 'all Qbits' - you can omit it most of the time.

## **Hadamard H(#QBit) or H() or H(All)**

    import Vqs._
    import Vqs.operators._

    val rr = QReg(3)
    rr - H(1)
    println(rr.render) // outputs the circuit's design to the console
    rr.end()

    
[[images/h1.jpg]]

Applies **H** only on the second QBit (#1). 

The following instruction applies H on all QBits

       rr - H()

Or, you may write : 

       rr - H(All)

[[images/hall.jpg]]

## **Not or X(#QBit) or X() or X(All)**

      rr - X(0)

Note that you can also use **Not** instead of **X**: 

    import Vqs._
    import Vqs.operators._

    val rr = QReg(3)
    rr - Not(0)
    println(rr.render)
    rr.end()

[[images/x0.jpg]]

## **Bit and Phase Flip : Y(#QBit) or Y() or Y(All)**

      rr - Y(2)

[[images/y2.jpg]]

## **Phase Flip : Z(#QBit) or Z() or Z(All)**

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    rr - Z(0) - Z(2)
    println(rr.render)
    rr.end()

[[images/z02.jpg]]

## **S(#QBit) or S() or S(All)**
is a Phase (**Z**) of **90°**

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    rr - S(3)
    println(rr.render)
    rr.end()

[[images/s3.jpg]]

## **mS(#QBit) or mS() or mS(All)**
is a Phase (**Z**) of **-90°**

 
    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    rr - mS(3)
    println(rr.render)
    rr.end()


[[images/ms3.jpg]]

## **T(#QBit) or T() or T(All)**
is a Phase (**Z**) of **45°**

      rr - T(3)

[[images/t3.jpg]]

## **mT(#QBit) or mT() or mT(All)**
is a Phase (**Z**) of **-45°**

      rr - mT(3)

[[images/mt3.jpg]]

## **Rx(#QBit, angle) or Rx(All, angle) or Rx(angle = )**
is a **X** rotation. 

      rr - Rx(0,45)

[[images/rx0.jpg]]

Default Angle settings is degrees : if you want to use radians, it is possible to switch using the following instructions : 

      rr.setDegrees()

      rr.setRadians()


## **Ry(#QBit, angle) or Ry(All, angle)**
is a **Y** rotation

      rr - Ry(0, 90)

[[images/ry0.jpg]]

## **Rz(#QBit, angle) or Rz(All, angle)**
is a **Z** rotation


      rr - Rz(0, 45)

[[images/rz0.jpg]]






