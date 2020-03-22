Some settings can be changed :

let rr be a Quantum register defined by (for instance)

  val rr = QReg(10) 

By default, the angles are degrees, but you can change that, using : 

  rr.setRadians() 
  rr.setDegrees()

No Trace by default. To trigger an output each time a gate is performed : 

  rr.trace(4) 
  
The number 4 is for the graphical output. You'll get 4 lines of circle states in each picture.

The circuit begins with all QBits set to pure state 0 : 


