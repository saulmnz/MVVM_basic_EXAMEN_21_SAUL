# SAÚL ÁLVAREZ MONZÓN

## EJERCICIO 1:

> Implementa una cuenta atrás en el código (5...4...3...2...1)
> Utiliza los Estados auxiliares para la cuenta atrás
> Configura un cuadro de texto para mostrar la cuenta atrás
> Cuando el usuario le da al "Start" empieza la cuenta atrás
> Si la cuenta atrás llega a uno y el usuario aun no acertó, la app vuelve al estado INICIO

## IMPLEMENTACIONES EN EL CÓDIGO

- **IU SE OBSERVA A estadoAuxiliar y cuentaAtras para mostratr el texto solo cuando AUX1 está activo**

```kotlin

val estadoAuxiliar by miViewModel.estadoAuxiliar.collectAsState()
val cuentaAtras by miViewModel.cuentaAtras.collectAsState()


if (estadoAuxiliar == EstadosAuxiliares.AUX1 && cuentaAtras > 0) {
    Text(text = "$cuentaAtras", fontSize = 48.sp)
}

```

- **VIEWMODEL, AÑADO NUEVOS MutableStateFlow, ESTADO AUXILIAR CONTROLA LA CUENTA ATRAS, AL PULSAR START SE CAMBIA A AUX1 Y SE LANZA LA CUENTA ATRÁS EN LA CORRUTINA, SI LLEGA A 1 EL ESTADO SIGUE SIENDO ADIVINANDO VOLVIENDO A INICIO Y COMO CORRESPONDIENTE A AUX3**

```kotlin

val estadoAuxiliar = MutableStateFlow(EstadosAuxiliares.AUX3)

val cuentaAtras = MutableStateFlow(0)

fun crearRandom() {

    estadoAuxiliar.value = EstadosAuxiliares.AUX1

    viewModelScope.launch {
        for (i in 5 downTo 1) {
            cuentaAtras.value = i
            delay(1000)
            if (estadoAuxiliar.value != EstadosAuxiliares.AUX1) break
        }
        cuentaAtras.value = 0
        estadoAuxiliar.value = EstadosAuxiliares.AUX3

        if (estadoActual.value == Estados.ADIVINANDO) {
            estadoActual.value = Estados.INICIO
        }
    }

}
```