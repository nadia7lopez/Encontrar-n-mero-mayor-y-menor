# Encontrar-n-mero-mayor-y-menor
def num_mayor_menor():
    
    numeros = []
    
    print("Ingresa 8 números enteros:")
    for i in range(8):
        num = int(input(f"Número {i + 1}: "))
        numeros.append(num)

    mayor = max(numeros)
    menor = min(numeros)

    print("Números almacenados:", numeros)
    print("Número mayor:", mayor)
    print("Número menor:", menor)

num_mayor_menor()


