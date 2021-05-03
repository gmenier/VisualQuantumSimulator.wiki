
## VQS : Visual Quantum Simulator

[[images/im_qft.jpg]]

VQS is an universal Schrödinger full state quantum simulator. 

It features : 
* many trace views to help you get a graphical glimpse of internal processes involved in quantum computations step by step.

* Add your own gates or processes

* Exports the full traces as pdf documents (uses pdfbox)

* Based on a very limited set of classes (no huge linear algebra libraries)

* Designed as a Scala DSL 

Libraries dependencies :
 
* org.apache.pdfbox
* commons-logging
* org.scalatest

JNI : 
* SWI Prolog (necessary for the zx/zh expansion)


For a more detailled overview / setup, jump to 
[Introduction](https://github.com/gmenier/VisualQuantumSimulator/wiki/Introduction)
