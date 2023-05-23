def f_distances (a,b,x,y): #Definim la funció i li entrem 4 paràmetres
    y2 = a*x + b 
    vdif = y2 - y  #Vector diferències

    return vdif

def get_error(a,b,x,y): #Definim la funció i li entrem els paràmetres necesaris
    n = len(x)   #allargada del vector x
    distancias = f_distances(a,b,x,y) #Utilitzem la funció creada en l'exercici P0
    error = (sum(distancias**2))/n #On 'sum' executarà el sumatori de la funció distàncies

    return error
    

In the first exercise (P0) of the code published, we calculate the mean square error (MSE) corresponding to two parameters, which are chosen (an 'a' and a 'b'). First we define this function called 'f_distances' which takes two input values ​​(a,b) and calculates the difference value between the predicted rect and the observed one (the actual value for each point in the data set). I use this function called get_error to calculate the mean square error associated with the set of parameters a and b using the f_distances function.
