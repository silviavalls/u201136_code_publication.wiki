def f_distances (a,b,x,y): #Definim la funció i li entrem 4 paràmetres
    y2 = a*x + b 
    vdif = y2 - y  #Vector diferències

    return vdif

def get_error(a,b,x,y): #Definim la funció i li entrem els paràmetres necesaris
    n = len(x)   #allargada del vector x
    distancias = f_distances(a,b,x,y) #Utilitzem la funció creada en l'exercici P0
    error = (sum(distancias**2))/n #On 'sum' executarà el sumatori de la funció distàncies

    return error
    