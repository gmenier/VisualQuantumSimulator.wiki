## Overview

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    // trace(), pdf(), setRadians ...
    rr.init(12)

    // circuit
    rr - H()
    rr - <()

    println(rr.render)
    rr.end()


## Construction : QReg( how many QBits ) 

Let rr be a Quantum register defined by (for instance)


    val rr = QReg(10)


## init( starting value for the register )

The circuit begins with all QBits set to match state |0> : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/start.jpg)

You may change the QBits with X, or, if you want to provide a register value, you can use the init function (it is NOT a quantum gate) : 

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    rr.init(12)
   
    println(rr.render)

    rr.end()

![](http://gildas.mezzotint.fr/export/wiki_qsim/init.jpg)

## readQbit(#Qbit)

After a measurement, you can read the value (0 or 1) of a QBit using the function readQbii.

    var res = rr.readQbit(2)

Note that you HAVE to perform a rr - <(2) before being able to read the value of a QBit.

## readQbit

After a full measure rr - <() you can get the value of the register with 

    var res = rr.readQbit


## setRadians / setDegrees

By default, the angles are degrees, but you can change that, using : 

    rr.setRadians()
    rr.setDegrees()

This is a change for the instance rr only. See below if you want to change the default values (with QReg's methods).

## trace( how many lines in the circle drawings )
No Trace by default. To trigger an output each time a gate is performed : 

    rr.trace(4) 
  
The number 4 is for the graphical output. You'll get 4 lines of circle states in each picture.

By default, a trace with a console output will occur at each gate application. Each output is tagged with a trace step (as a number).

A picture will be created for each new register's state in the **vpsimages/** directory. The picture will be tagged with the same trace step number.

![](http://gildas.mezzotint.fr/export/wiki_qsim/s7.jpg)

![](http://gildas.mezzotint.fr/export/wiki_qsim/im4.jpg)

The state is drawn for each value as follows : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/value.jpg)

Each line is for a value (under the column 'V')/

First in blue :

![](http://gildas.mezzotint.fr/export/wiki_qsim/proba.jpg)

The probability of a value for the register (if a measurement occurs)

![](http://gildas.mezzotint.fr/export/wiki_qsim/phase.jpg)

In yellow, the phase of value.

![](http://gildas.mezzotint.fr/export/wiki_qsim/val.jpg)

Then the value (under 'V') and the binary value : note that the color of the bit is the color for the QBit : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/colors.jpg)

then the state is written as a complex and with Euler notation.

## drawOnlyPossible() and drawAll()

When the register has many values with a null probability, you can filter the null values or not. 

    rr.drawOnlyPossible()

This is a change for the instance rr only. See below if you want to change the default values (with QReg's methods).

## drawPhaseNormalization()

By default, the drawings imply a global phase normalization : the first state with a non-zero probability is taken as the zero phase and the following states phase have an offset. This doesn't change the outcome probability.

If you do not want this graphical normalization, use the following function : 

## drawNOPhaseNormalization()

This is a change for the instance rr only. See below if you want to change the default values (with QReg's methods).

## pdf

    rr.pdf("teleport.pdf", "Teleportation")

This method triggers the output of a report (see end()) as a pdf named 'teleport.pdf' and a inner label "Teleportation".

![](http://gildas.mezzotint.fr/export/wiki_qsim/pdf.jpg)

Note that you HAVE to end the use of your register with the method end() to have this file created.

## Default settings

You may change some default settings that will be used when instances of QReg are created.

`QReg.setDefaultRadians()`

`QReg.setDefaultDegrees()` (by default)

`QReg.setDefaultDrawPhaseNormalization()` (by default)

`QReg.setDefaultDrawNOPhaseNormalization()`

The following methods change the way the phases are drawn

`QReg.setDefaultDrawPhaseAntiClock()`(by default)

`QReg.setDefaultDrawPhaseClock()`

Sometimes, some consoles do not display some semi graphical characters. You may have some lines full of ? for instance. You can change the settings so that VQS only uses ASCII characters (and avoids semi graphical characters).

`QReg.setDefaultUseASCII()`

`QReg.setDefaultUseNOASCII()` (by default)

## trace function

As each step is performed, you may want to process or output the register's state to disk for instance. You may provide a callback function that'll be called each step starting with the start (step 0) and ending with the step value -1.

`rr.useTraceFunction( fct : (Int, QReg) => Unit)`

the tracing system will provide the step number as idTrace:Int and this as thisRegister.
For instance : 

`rr.useTraceFunction(   (idTrace, thisRegister) => {
       println(idTrace, thisRegister)
    }
)
`

To reset the trace function, use : 

`rr.resetTraceFunction()`

## end()

A circuit should end (guess ?) with the method _**end **_

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    // trace(), pdf(), setRadians ...
    rr.init(12)

    // circuit
    rr - H()
    rr - <()

    println(rr.render)
    rr.end()

This ends the quantum circuit, closes the trace files and if requested, writes the pdf report.
**DO NOT** forget to end your program with **rr.end()** (something VERY bad could happen).
