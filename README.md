# python_lab2
LAB2
try:
    num1 = float(input("Entrez le premier nombre : "))
    num2 = float(input("Entrez le deuxième nombre : "))
    print("Opérations disponibles : +, -, *, /")
    op = input("Choisissez l'opérateur : ")
    if op == "+":
        print(f"{num1} + {num2} = {num1 + num2}")
    elif op == "-":
        print(f"{num1} - {num2} = {num1 - num2}")
    elif op == "*":
        print(f"{num1} * {num2} = {num1 * num2}")
    elif op == "/":
        if num2 != 0:
            print(f"{num1} / {num2} = {num1 / num2}")
        else:
            print("Erreur : Division par zéro impossible !")
    else:
        print("Erreur : Opérateur invalide.")
        
except ValueError:
    print("Saisie invalide, merci d'entrer des nombres.")
