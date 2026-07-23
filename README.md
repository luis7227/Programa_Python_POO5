# Programa_Python_POO5
Situacion Problema para calcular las horas laboradas por empleados y determinar si esta en su hora estándar o en su defecto el trabajador supera las horas laborales
# ==========================================
# Problema 1
# Autor: Jose Luis Tafur Sanchez
# Ingeniería de Telecomunicaciones
# ==========================================

# Matriz con el nombre del recurso y las horas trabajadas
recursos = [
    ["jose", 8, 9, 9, 8, 8],
    ["Luis", 6, 8, 9, 8, 8],
    ["Daniela", 9, 9, 8, 7, 9],
    ["Camila", 8, 6, 9, 8, 8]
]
def calcular_jornada(recurso):
    nombre = recurso[0]
    horas = recurso[1:]

    total = sum(horas)

    if total > 40:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario Estándar"

    return nombre, total, clasificacion


print("=" * 50)
print("REPORTE DE HORAS SEMANALES")
print("=" * 50)

for recurso in recursos:
    nombre, total, clasificacion = calcular_jornada(recurso)

    print(f"Recurso: {nombre}")
    print(f"Total de horas: {total}")
    print(f"Clasificación: {clasificacion}")
    print("-" * 50)
    
