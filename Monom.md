# Monom

 Monom class represent a simple monom of shape ax^b, where 'a' is a number that represent the coefficient and it could be double ,'b' represent the power that couldn’t be negative and couldn’t be fraction.   
 
 More information about Monom can be found-https://hu.wikipedia.org/wiki/Monom

The class include this methods: 

* Monom(double a, int b) - Defult constractor.                                              
* Monom(Monom ot) - copy constractor.                                                    
* double get_coefficient() - return the coefficient of this monom.                                               
* int get_power() - return the power of this monom.                                                            
* Monom derivative() - returns the derivative of this monom.                                                       
* double f(double x) - Calculates the monom with the value x.
* Monom(String s) -the function get String and build monom from it only if the string legal.   
* add(Monom m) - add to monoms with the same powers. 
* multipy(Monom d) - multiply to monoms.     
* String toString() -return String that represent this monom.     
* boolean isZero() - check if the monom is 0.
* equals(Monom m) -  check if this monom equal to monom m.
* initFromString (String s)- become the monom string to an object function.
* function copy() - create a new monom of this monom.