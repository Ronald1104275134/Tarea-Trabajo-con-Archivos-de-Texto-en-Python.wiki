
# Creación y escritura en el archivo de notas
with open('my_notes.txt', 'w') as file:
    # Escribir al menos tres líneas de notas personales
    file.write("1. Recordar comprar leche.\n")
    file.write("2. Llamar a mamá para su cumpleaños.\n")
    file.write("3. Estudiar para el examen de matemáticas.\n")

# Lectura del archivo de notas
with open('my_notes.txt', 'r') as file:
    # Leer el contenido del archivo línea por línea
    lines = file.readlines()
    # Mostrar en la consola cada línea leída
    for line in lines:
        print(line.strip())  # Strip para eliminar los saltos de línea

# Cierre del archivo
file.close()
