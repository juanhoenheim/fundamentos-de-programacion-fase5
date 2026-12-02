
# Programa: Promocion de productos de un restaurante

# Matriz del menu
# [nombre, categoria, precio_base]

menu = [
    ["Hamburguesa", "Comidas", 25000],
    ["Pizza", "Comidas", 18000],
    ["Limonada", "Bebidas", 8000],
    ["Bandeja paisa", "Comidas", 32000],
    ["Cafe", "Bebidas", 5000],
    ["Ensalada", "Saludables", 22000]
]

# Datos de la promocion
categoria_objetivo = "Comidas"
umbral_precio = 20000
descuento = 0.15


# Funcion para calcular el precio final
def calcular_precio_final(categoria, precio_base):

    if categoria == categoria_objetivo and precio_base > umbral_precio:
        precio_final = precio_base * (1 - descuento)
    else:
        precio_final = precio_base

    return precio_final


# Recorrer la matriz y mostrar los resultados

print("PROMOCION DEL RESTAURANTE")
print("-" * 55)

print(f"{'Producto':<20} {'Precio base':>15} {'Precio final':>15}")

print("-" * 55)

for producto in menu:

    nombre = producto[0]
    categoria = producto[1]
    precio_base = producto[2]

    precio_final = calcular_precio_final(categoria, precio_base)

    print(f"{nombre:<20} ${precio_base:>14,.0f} ${precio_final:>14,.0f}")

print("-" * 55)
