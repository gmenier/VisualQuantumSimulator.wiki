Some gates or circuits are generated using a classical building algorithm. This is, for instance the case for the Quantum Fourier Algorithm which involves many different basic gates.

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    rr - F("QFT",  QOperator.qft)
    println(rr.render)
    rr.end()

[[images/func0.jpg]]

You can expand the circuit : 

    import Vqs._
    import Vqs.operators._

    val rr = QReg(4)
    rr - F("QFT",  QOperator.qft, expand = true)
    println(rr.render)
    rr.end()

[[images/func1.jpg]]
   
The gate F is not really a standard Quantum Gate : it calls a function written in Scala. This function uses the current QReg as parameter and applies the operator (including other F) on it.

In the previous line, a predefined function QOperator.qft is used. You can find this definition in the QOperator.scala file, in the object definition. You can, of course, provide your own function and call it using this scheme : 


    def qft(thisR: QReg): Unit = { // user designed Quantum Fourier Transform
      val s  = thisR.nbQbits -1  // how many QBits
      for( i <- 0 until s) {
        thisR - H(s - i)  // creates a Hadamard
        var minAngle: Double = (if (thisR.isInRadians) math.Pi/2 else 90)/math.pow(2,i)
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

You can use this definition in your design, with a **Function Gate** : 

    rr - F(name = "QFT",  fun = qft, msg = "qft1", expand = true)


**name** : the first argument ("QFT") is the name of the function (it appears in the output of the circuit in the trace)

**fun** : the second argument is the function to call to build the algorithm. Note that thisR is provided as the register's context. 

**msg** :the third argument is a message to display.

**expand** should be true to display the inside algorithm.

This feature let you use this process to build your own macro instructions or macro circuits.

Note that you can use the Scala functionnal currification to input some parameters. For instance the following definition : 

    def qft(myParam: Int)(thisR: QReg): Unit = {
  
let you send your param this way

      rr - F("QFT",  qft(myParam=25), "qft1")

So you can build your own parametrized macro instructions.

**skipTrace** can be used to trigger (or not) the step-by-step trace : 

      rr - F("QFT",  qft(myParam=25), "qft1", skipTrace = true) // step inside if true
	  
	  
## **Example** (easier than the Quantum Fourier Transform) Building a Swap.

Swap is already a working operator in VQS. But let's say you want to craft your own : 

First, you'll have to define a function that place the require operators in the current register.

Since you have to specify two parameters (the two QBits to swap), you need two parameters. 

Scala can express curryfication in a very easy way, so, this is the definition : 

	
	def mSwap(first : Int, second : Int)(thisR: QReg): Unit = {
	
thisR provides the access to the current QReg.

Then, you'll have to check that the parameters are in the acceptable range : 

          // check the params
          if ((first <0) || (first>=thisR.nbQbits) || (second <0) || (second >=thisR.nbQbits) ||
             (second == first)
          ) QReg.notifyError("incorrects positions for the customSwap")
          // note that notifyError prints a msg and exit(1) immmediatly

**QReg.notifyError** prints an error and stops the program (System.exit(1))

Then, you may add your gates to the current Quantum Register : 

	thisR - C(Not(first), second) - C(Not(second),first) - C(Not(first), second)
	
And that's it.

So, This is an example of use : 

        import Vqs._
        import Vqs.operators._

        def mSwap(first : Int, second : Int)(thisR: QReg): Unit = {
          if ((first <0) || (first>=thisR.nbQbits) || (second <0) || (second >=thisR.nbQbits) ||
             (second == first)
          ) QReg.notifyError("incorrects positions for the customSwap")
          thisR - C(Not(first), second) - C(Not(second),first) - C(Not(first), second)
        } // mSwap


        val rr = QReg(4)
        rr - F("mySwap03", mSwap(0,3), expand = true)
        rr - F("mySwap01", mSwap(0,1), expand = true)
        rr - F("mySwap12", mSwap(1,2), expand = true)

        println(rr.render)
        rr.end()

And the resulting algorithm (expanded with expand = true) : 

[[images/myswap1.jpg]]

with expand = false : 

        rr - F("mySwap03", mSwap(0,3), expand = true)
        rr - F("mySwap01", mSwap(0,1))  // by default, expand = false
        rr - F("mySwap12", mSwap(1,2), expand = true)


[[images/myswap2.jpg]]




