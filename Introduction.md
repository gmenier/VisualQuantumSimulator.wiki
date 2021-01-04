VQS (Visual Quantum Simulator) is an universal _lightweight_ Schrödinger full state Quantum Simulator, designed as a light set of classes in Scala (with a DSL).

Vqs provides a way to experiment and learn about Quantum Computing.

![](http://gildas.mezzotint.fr/export/wiki_qsim/qft.jpg)

The dependencies are kept minimal : no huge linear algebra libraries are needed (It uses pdfbox to provide a pdf output of the trace - so you can print your design and study them at your own pace - a pen and a coffee is a plus, of course).

Let's see one simple example : 

      import Vqs._            // Vqs lib
      import Vqs.operators._  // the buildin operators

      val rr = QReg(3)        // a Register with 3 Qbits

      rr.pdf("teleport.pdf"); rr.trace(2) 
         // trace mode with a pdf and 2 lignes for each  states

      rr - H(1) - C(X(2), 1) // Hadamard on Qbit 1, CNot on Qbit2 control on Qbit1
      rr - H(0) - Rz(0, 45) - H(0)
      rr - C(X(1), 0) - H(0)
      rr - <(0) - <(1) // measure

      val alice = rr.readQbit(0)
      val ep = rr.readQbit(1)
      if (ep == 1) rr - X(2)
      if (alice == 1) rr - Z(2)

      rr - H(2) - Rz(2, -45) - H(2)
      rr - <(2) // measure

      rr.end()  // end of simulation

This is the well-known example of teleportation in Quantum computing.

This is the circuit generated automatically by VQS : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/im4.jpg)     

If you already know about Quantum Computing, this should be obvious. If not, don't worry, and don't give up yet - have a look at the tutorials.

     val rr = QReg(3)

**QReg(3)** initiates a 3 Qbits register.

      rr.pdf("teleport.pdf"); rr.trace(2)

The two following instructions set the register into a trace state : each quantum operator will trigger an output in the console and in a pdf file. If you do not want to trace the circuit, just discard these two instructions.

The symbol " - " is the wire in Quantum shematics. A mini DSL language is used to express a sequence of operators.

      rr - H(1) - C(X(2), 1)

is the application of a Hadamard gate on QBit #1 (starting with the QBit #0) then a CNot applied on the QBit #2 with a condition on the QBit #1. You may of course, go on with application of gates on the same line, or (for readability) start a new line.

The **if**, **val** (etc..) instructions are Scala's. The gates are only triggered by the **-** symbols.

      rr.end()

The simulation ends with, well, **.end()**.

Let's see the output of a trace.

![](http://gildas.mezzotint.fr/export/wiki_qsim/im1.jpg)

The upper part is the quantum circuit. Each QBit starts with a pure state (0). In the lower part, you can see the state of the register : the value is under the 'V'. It is 0 with the probability of 1 (the blue bar at the left), with no phase (the yellow bar). You can also see the complex notation right (and the Euler notation).

After each gate's application, you can see the circuit growing and the different probabilities and phases of the register's state : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/im2.jpg)
![](http://gildas.mezzotint.fr/export/wiki_qsim/im3.jpg)
and the last one : 
![](http://gildas.mezzotint.fr/export/wiki_qsim/im4.jpg)

The angles are displayed in degrees (but you can change that). The Quantum gate **<** is not a gate at all : it is (one of) the measure of the QBit. 

      rr - <(0) - <(1)

After a **<**, no gate is possible anymore, thus cutting the wire for this QBit (as seen in the output)

The simulator generates a trace in the console, but also a trace in an 'vqsimages' directory. For each step, a picture of the states is provided as a jpg : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/s1.jpg)

Each value of the Quantum register is depicted as a circle. Here, for a quantum register of 3 QBits, you may find one of 8 values. 

The inner blue circle has a surface proportional to the probability. In the previous picture, only the value 0 is possible. 

You may wonder what the red and green outer circles mean : each circle stands for the bit driven by the related QBit. The inner circle is driven by QBit #0, then the middle circle is for the QBit #1 and the most outer circle is for the #2. 

The color is for the QBit possible measure (0 = red, 1 = green).

So for the value 0, or 000, each circle hold a bit of value 0 (red), brought by each QBit.

Green stands for 1. So, for instance, the value 5 of the Quantum register, is made of 101 or, 1 for the inner circle (QBit #0 should be 1), 0 for the following circle (red or 0 for the QBit #1) and 1 (green for the last QBit #2 or for the outer circle). 

Reading the circles, let you actually see the binary encoding and the influence of each QBit on the register's value.

Let see another picture : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/s3.jpg)

Only two register values are possible : 0 and 6 (more or less with the same probability). Some number are underlined : this means that, for this steps, these states have changed.

You may have noticed some white and black dots on the circle for the QBit #1 (the middle circle). This shows that the QBit #1 is a driver for a Conditionnal gate (for instance a CNot). The dot is white (on) for the states actually involved in the condition, and black (off) for the states that do not.

The white bar orientation is for the phase of each value : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/s5.jpg)

After the reading of a QBit, some values are discarded and the circle is cut to show that the value is not possible anymore :

![](http://gildas.mezzotint.fr/export/wiki_qsim/s6.jpg)

A pdf file is also generated, so you may print the full trace to analyze you quantum algorithm.

![](http://gildas.mezzotint.fr/export/wiki_qsim/pdf.jpg)

So the main idea of this library is to provide a simple way to experiment and learn with simple quantum circuits - and see what happens.

See the next pages for further documentation.

If you want to dive in, you may have a look at the source code of the class QStudy : this is a collection of simple quantum algorithms.

See 'outputs' for the different available visuals.

![](http://gildas.mezzotint.fr/export/wiki_qsim/cqft14_.jpg)




