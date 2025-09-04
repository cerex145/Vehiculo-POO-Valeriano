# Proyecto Vehículos POO en Kotlin 🚗

Este repositorio contiene un ejemplo de **Programación Orientada a Objetos (POO)** en **Kotlin**, usando como temática los **vehículos**.  
Se implementan **clases, constructores, herencia, clases abstractas, interfaces y polimorfismo**.

---

## 🎯 Objetivo
- Comprender cómo definir y usar **clases y objetos** en Kotlin.  
- Crear **constructores primarios y secundarios**.  
- Usar **`init`** para inicialización.  
- Implementar **getters y setters personalizados**.  
- Aplicar **herencia** con `open` y `override`.  
- Definir **clases abstractas** e **interfaces**.  
- Aplicar **polimorfismo** en listas de objetos.  

---

## 📂 Estructura del proyecto
```
VehiculosPOO/
└── src/
    └── vehiculos/
        ├── Vehiculo.kt          # Clase base con propiedades y constructores
        ├── Camioneta.kt         # Subclase que hereda de Vehiculo
        ├── VehiculosTerrestres.kt # Clase abstracta + interfaz + clases concretas
        └── main.kt              # Ejecución y pruebas
```

---

## 🧩 Clases principales

### Clase `Vehiculo`
- Propiedades: `Ancho`, `Alto`, `Largo`.  
- Propiedad calculada `capacidad` (con getter/setter).  
- Propiedad `carga` (90% de la capacidad).  
- Bloque `init` que muestra mensaje al crear el objeto.  
- **Constructor secundario** que ajusta la altura según el número de pasajeros.  
- Método `imprimirDetalles()` para mostrar dimensiones y capacidad.  

### Subclase `Camioneta`
- Hereda de `Vehiculo`.  
- Sobrescribe `capacidad` con fórmula cilíndrica (`PI`).  
- Sobrescribe `carga` (80% de la capacidad).  
- Sobrescribe `tipo` para mostrar `"camioneta"`.  

### Clase abstracta `VehiculoTerrestre`
- Propiedad abstracta `color`.  

### Interfaz `AccionVehiculo`
- Método `mover()`.  

### Clases `Auto` y `Moto`
- Heredan de `VehiculoTerrestre`.  
- Implementan `AccionVehiculo`.  
- Definen su propio color y comportamiento de `mover()`.  

---

## ▶️ Ejemplo de uso (`main.kt`)

```kotlin
package vehiculos

fun main() {
    val v1 = Vehiculo()
    v1.imprimirDetalles()

    val v2 = Vehiculo(Ancho = 200)
    v2.imprimirDetalles()

    val v3 = Vehiculo(Alto = 160, Largo = 450)
    v3.imprimirDetalles()

    val v4 = Vehiculo(pasajeros = 5)
    v4.imprimirDetalles()

    val camioneta = Camioneta(Diametro = 250, Alto = 180)
    camioneta.imprimirDetalles()

    val auto = Auto()
    val moto = Moto()
    println("El auto es de color: ${auto.color}")
    auto.mover()
    println("La moto es de color: ${moto.color}")
    moto.mover()

    val flota: List<AccionVehiculo> = listOf(auto, moto)
    println("— Todos los vehículos se mueven —")
    flota.forEach { it.mover() }
}
```

---

## ⚙️ Ejecución

En IntelliJ IDEA:  
1. Crear un proyecto Kotlin y copiar la carpeta `src`.  
2. Ejecutar `main.kt`.

En CLI:
```bash
kotlinc src -include-runtime -d VehiculosPOO.jar
java -jar VehiculosPOO.jar
```

---

## 📌 Estado actual
✔️ Clases y constructores  
✔️ Métodos `init`  
✔️ Getter y Setter personalizados  
✔️ Herencia implementada (`Camioneta` hereda de `Vehiculo`)  
✔️ Clases abstractas e interfaces (`VehiculoTerrestre`, `AccionVehiculo`)  
✔️ Polimorfismo (`Auto`, `Moto`)  
