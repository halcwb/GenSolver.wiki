Welcome to the GenSolver wiki!

This wiki will explain the mathematical background of GenSolver.

#Restrictions imposed by product and sum equations
Known properties of arguments of an equation may pose restrictions on the possible values of other arguments in the equation. For example if in an equation ![f1](http://bit.ly/1Tz0Myq) we know the maximum of ![x1](http://www.sciweavers.org/tex2img.php?eq=%24x_1%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) is 10 and the maximum of ![x2](http://www.sciweavers.org/tex2img.php?eq=%24x_2%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) is 20, the value of y can never exceed ![f2](http://www.sciweavers.org/tex2img.php?eq=%2410%20%2A%2020%20%3D%20200%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0). We will initiate every minimum value with 0 and every maximum value with a very large number, say intmax. Because our variables are positive numbers unequal to 0, this initial value simply serves as a symbol to denote the value is not appointed. This particular choice does, however, allow us to choose the maximum or minimum of two values rather intuitively, even when values are not appointed yet.

Below we present all restrictions for simple equations. We only discuss restrictions posed by known minimums and maximums. Nothing can be said about restrictions posed by the increment of an argument until all possible values in the arguments are known. We should keep in mind that the restriction should always be stricter than the known value. This is ensured by taking the maximum of the known value and the new value in case of a minimum and the minimum of the known value and the new value in case of a maximum. For readability purposes we have chosen not to include these rules here. If  without loss of generality we can write the formula for ![x1](http://www.sciweavers.org/tex2img.php?eq=%24x_1%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) instead of ![x1](http://www.sciweavers.org/tex2img.php?eq=%24x_1%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) and ![x2](http://www.sciweavers.org/tex2img.php?eq=%24x_2%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0), we have done this without further notice. 

##Formulas for product equations
* ![fp1](http://www.sciweavers.org/tex2img.php?eq=%24min%28y%29%20%3D%20min%28x_1%29%20%2A%20min%28x_2%29%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
* ![fp2](http://bit.ly/1laSbXr)

##Formulas for division equations
* ![fd1](http://www.sciweavers.org/tex2img.php?eq=%24min%28y%29%20%3D%20%5Cdfrac%7Bmin%28x_1%29%7D%7Bmax%28x_2%29%7D%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
* ![fd2](http://www.sciweavers.org/tex2img.php?eq=%24max%28y%29%20%3D%20%5Cdfrac%7Bmax%28x_1%29%7D%7Bmin%28x_2%29%7D%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

##Formulas for sum equations
* ![fs1](http://www.sciweavers.org/tex2img.php?eq=%24min%28y%29%3Dmin%28x_1%29%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
* ![fs2](http://www.sciweavers.org/tex2img.php?eq=%24min%28y%29%20%3D%20min%28x_1%29%20%2B%20min%28x_2%29%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
* ![f23](http://www.sciweavers.org/tex2img.php?eq=%24min%28y%29%20%3D%20min%28x_1%29%20-%20max%28x_2%29%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
* ![f23](http://www.sciweavers.org/tex2img.php?eq=%24max%28y%29%20%3D%20max%28x_1%29%20-%20min%28x_2%29%24&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

