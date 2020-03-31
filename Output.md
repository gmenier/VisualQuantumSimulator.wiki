Vqs offers many ways to display the state of the register.

## Circle State

![](http://gildas.mezzotint.fr/export/wiki_qsim/cqft_.jpg)

is the final state of the register for the following code : 

      val rr: QReg = QReg(4)
      rr.init(1)
      rr - F("QFT",  QOperator.qft, "qft", skipTrace = true)
      rr.drawCircleImage("qft")
      rr.end()

**rr.drawCircleImage** outputs a qft.png image in the vqsimages directory.

The QFT offsets each value's phase. The distance to the center is the probability of a value. 

Top Left 'phase norm' is the normalizing state for the phases.

**rr.drawCircleImage("qft", zoom = 4)** zooms 4x the values positions : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/cqft4_.jpg)

much better.

**rr.drawCircleImage("qft", zoom = 14)** shows the value's phases (and same distance to the center - same probabilities)

![](http://gildas.mezzotint.fr/export/wiki_qsim/cqft14_.jpg)

You may display a title in the picture with the 'text' attribute : 

**rr.drawCircleImage("qft", zoom = 14, text = "my title")**

## Quantum text Schematics

**rr.render** outputs an ascii text with ANSI colors :

![](http://gildas.mezzotint.fr/export/wiki_qsim/render.jpg)

      val rr: QReg = QReg(4)
      rr.init(1)
      rr - F("QFT",  QOperator.qft, "qft", expand = true, skipTrace = true) // note 'expand=true'
      println(rr.render)
      rr.end()

You can also have a version without ANSI code and with an ASCII set of characters : 

![](http://gildas.mezzotint.fr/export/wiki_qsim/renderwithout.jpg)

      val rr: QReg = QReg(4)
      rr.init(1)
      rr - F("QFT",  QOperator.qft, "qft", expand = true, skipTrace = true) // note 'expand=true'
      println(rr.renderWithoutAnsi)
      rr.end()


