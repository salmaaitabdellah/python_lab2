  
# python_lab2
LAB2
Mini calculatrice :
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
conversion de températures :
try:
    print("--- Menu de Conversion ---")
    print("1. Celsius vers Fahrenheit et Kelvin")
    print("2. Fahrenheit vers Celsius")
    choix = input("Votre choix (1/2) : ")
    if choix == "1":
        c = float(input("Entrez la température en Celsius : "))
        f = c * 9/5 + 32
        k = c + 273.15
        print(f"{c}°C = {f}°F = {k}K")
    elif choix == "2":
        f = float(input("Entrez la température en Fahrenheit : "))
        c = (f - 32) * 5/9
        print(f"{f}°F = {c:.2 obstetric}°C")
    else:
        print("Choix invalide.")

except ValueError:
    print("Erreur : Veuillez saisir un nombre valide.")
    Analyse de texte utilisateur:
phrase = input("Entrez un mot ou une phrase : ")
print(f"Longueur (len) : {len(phrase)}")
print(f"Majuscules (str.upper) : {phrase.upper()}")
print(f"Minuscules (str.lower) : {phrase.lower()}")
print(f"Inversion ([::-1]) : {phrase[::-1]}")
originale = phrase.lower().replace(" ", "")
inverse = originale[::-1]
if originale == inverse:
    print("Résultat : C'est un palindrome !")
else:
    print("Résultat : Ce n'est pas un palindrome.")
  