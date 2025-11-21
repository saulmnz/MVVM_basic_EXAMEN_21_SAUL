# SAUL ALVAREZ MONZON

> Añade a los estados auxiliares (sin cambiar el enum) una función própia que tendrá como parámetro una String y que devuelva una String
> En el estado AUX1 devolverá la string sin modificarla
> En el estado AUX2 devolverá la string en minúsculas
> En el estado AUX3 devolverá la string en mayúscula
> En la función estadosAuxiliares(msg: String = ""):
> El logcat (mensaje (corutina))debe usar lo que devuelve las funciones de los estados para imprimir el mensaje (msg)**


# CAMBIOS REALIZADOS 

- **En Datos.kt, AÑADÍ LA FUNCION EstadosAuxiliares.lambda** "NOMBRE REDUNDANTE (PARA NO LIARME YO)", ESTA FUNCIÓN RECOGE UN STRING COMO PARÁMETRO Y DEVUELVE OTRO

```kotlin
fun EstadosAuxiliares.lambda(texto: String, transformacion: (String) -> String): String =
    transformacion(texto)
```

- **EN MyViewModel.kt IMPLEMENTÉ LA FUNCIÓN LAMBDA EN LOS LOGCATS, AÑADIENDO UN .lowercase Y .uppercase EN LOS ESTADOS AUXILIARES ESPECIFICADOS EN EL ENUNCIADO**

```kotlin

 fun estadosAuxiliares(msg: String = "") {
        viewModelScope.launch {
            // inicializamos estado auxiliar
            // los recorremos
            var estadoAux = EstadosAuxiliares.AUX1
            Log.d(TAG_LOG, "estado (corutina): ${estadoAux}")
            Log.d(TAG_LOG, "mensaje (corutina): ${estadoAux.lambda(msg) { texto -> texto }}")
            delay(1500)
            estadoAux = EstadosAuxiliares.AUX2
            Log.d(TAG_LOG, "estado (corutina): ${estadoAux}")
            Log.d(TAG_LOG, "mensaje (corutina): ${estadoAux.lambda(msg) { texto -> texto.lowercase() }}")
            delay(1500)
            estadoAux = EstadosAuxiliares.AUX3
            Log.d(TAG_LOG, "estado (corutina): ${estadoAux}")
            Log.d(TAG_LOG, "mensaje (corutina): ${estadoAux.lambda(msg) { texto -> texto.uppercase() }}")
            delay(1500)

        }
    }

```