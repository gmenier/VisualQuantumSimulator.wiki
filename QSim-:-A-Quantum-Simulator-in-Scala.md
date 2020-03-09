QSim is a very light set of classes in Scala to provide a way to experiment and learn about Quantum Computing.

The dependecies are minimal : the code is almost self contained (no hudge linear algebra libraries are needed). It uses pdfbox to provide a pdf output of the trace.

Let's dive in examples : 

`      val rr: QReg = QReg(3)
      rr.drawAll()
      rr.pdf("teleport.pdf")
      rr.trace(2)
      rr - H(1) - C( X(2), 1)
      rr - H(0) - Rz(0, 45) - H(0)
      rr - C(X(1), 0) - H(0)
      rr - D(0) - D(1)
      val alice = rr.readQbit(0)
      val ep = rr.readQbit(1)
      if (ep == 1) rr - X(2)
      if (alice == 1) rr - Z(2)
      rr - H(2) - Rz(2, -45) - H(2)
      rr - D(2)
      rr.end()`




