# Monom

 Monom class represent a simple monom of shape ax^b, where 'a' is a number that represent the coefficient and it could be double ,'b' represent the power that couldn’t be negative and couldn’t be fraction.   
 
 More information about Monom can be found-https://hu.wikipedia.org/wiki/Monom

The class include this methods: 

* Monom(double a, int b) - constractor that get coefficient and power .                                              
* Monom(Monom ot) - copy constractor. 
* Monom(String s) -the function get String and build monom from it only if the string legal.                                       
* double get_coefficient() - return the coefficient of this monom.                                               
* int get_power() - return the power of this monom.                                                            
* Monom derivative() - returns the derivative of this monom.                                                       
* double f(double x) - Calculates the monom with the value x.
* add(Monom m) - add to monoms with the same powers. 
* multipy(Monom d) - multiply to monoms.     
* String toString() -return String that represent this monom.     
* boolean isZero() - check if the monom is 0.
* equals(Monom m) -  check if this monom equal to monom m.
* initFromString (String s)- become the monom string to an object function.
* function copy() - create a new monom of this monom.

  _____________________________________________________________________________________________________________

 End cases (Monom): 

* The monom constructor get x (small) and not X (big). 
* The monom is built of the shape ax^b. there isn’t * (multiply)  between a and x. 
* The monom doesn’t perform arithmetic operations like: "11x+2", "1+1" , "10^3" , "2x^5-8". 
* The monom doesn’t receives chars except :  '-' ,  ' ^ ' , ' x '  , '.'  and chars from '0' to '9'.  
* x cannot be replaced by another parameter . 
* The function gets a simple monom. 
* * The function doesn’t gets a sequence of  ' + ' like: "+5x^2"
* The monom get the char ' ' (space) !!!!