Polynom class represents an ArrayList of Monoms. 

More information about Polynom can be found - https://en.wikipedia.org/wiki/Polynomial

This class include the methods : 

* Polynom() - Defult constractor.                            
* double area(double x0, double x1, double eps) - calculates the area of the Polynomial by using Riemann sum.
Riemann's Integral:https://en.wikipedia.org/wiki/Riemann_integral.
* Polynom(String s) - -the function get String and build polynom from it only if the string is legal.                    
* Polynom_able derivative() - compute a new Polynom which is the derivative of this Polynom.
* double f(double x) -Calculates the polynom with the value x.                     
* Polynom_able copy() -create a deep copy of this polynom.
* void add(Polynom_able p1) - add p1 with this polynom.             
* Iterator <Monom> iteretor()- Iterator function for Polynom. 
* void add(Monom m1) - add m1 with this Polynom.                   
* void multiply(Monom m1) - multiply m1 with this Polynom.                 
* String toString() - return String that represent this Polynom.
* void multiply(Polynom_able p1) - multiply p1 with this polynom.        
* boolean isZero() - check if this is the zero polynom.
* Boolean equals(Polynom_able p1) - check if this polynom is logically equals to p1.       
* double root(double x0, double x1, double eps) - calculates a Polynomial root by using the intermediate value. 
* function initFromString(String s) - become the polynom string to an object function.

_______________________________________________________________________________________________________________________

End cases: 
* The function gets a simple Polynom. 
* The Polynom doesn’t accept: ( ) and  * . 
* The function doesn’t gets a sequence of  ' + ' and  ' – ' like: "++++5x^2+6x" , "---+-+-++++3x-5x^3+9" .
* The Polynom get the char ' ' (space) !!!!