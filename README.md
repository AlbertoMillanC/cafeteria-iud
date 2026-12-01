# Cafetería IU Digital - Proyecto Integrador EA4

**Estudiante:** Carlos Alberto Millán Castaño  
**Grupo:** POII-ACTIVIDADES 8  
**Materia:** Programación Orientada a Objetos II  
**Docente:** Ing. Jorge Armando Julio Cruz  

Proyecto en Java con interfaz gráfica Swing y base de datos SQLite para registrar pedidos de cafetería, aplicar descuentos con interfaz funcional y lambdas, y exportar el historial a CSV.

## Cómo compilar y ejecutar

El conector `sqlite-jdbc-3.46.1.3.jar` está en la carpeta `lib/`.

```powershell
# Compilar
javac -encoding UTF-8 -d out -cp "lib/sqlite-jdbc-3.46.1.3.jar" (Get-ChildItem -Path src/main/java -Filter *.java -Recurse | ForEach-Object { $_.FullName })

# Ejecutar con SQLite
java -cp "out;lib/sqlite-jdbc-3.46.1.3.jar" edu.iudigital.ea4.Main

# Ejecutar sin driver para probar el manejo de error JDBC
java -cp "out" edu.iudigital.ea4.Main
```
