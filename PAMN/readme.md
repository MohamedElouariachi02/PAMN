# Proyecto "Pruebas" — Jetpack Compose

Este proyecto es una aplicación básica de Android desarrollada en **Kotlin** utilizando **Jetpack Compose**, el moderno toolkit declarativo de UI de Android.  
Sirve como ejemplo práctico para entender cómo se estructuran las pantallas con `Composable` functions, `Scaffold`, `Surface`, y temas personalizados (`Theme`).

---

## Características principales

El proyecto utiliza **Jetpack Compose** para construir la interfaz de usuario de forma moderna y declarativa, implementando un **Scaffold** como estructura base de la pantalla. Además, incluye un ejemplo de **función composable reutilizable** llamada `Greeting`, y permite visualizar la interfaz en tiempo real mediante la anotación **@Preview**, lo que facilita el diseño y la iteración sin necesidad de ejecutar la aplicación completa.

Las funciones marcadas con la anotación **@Composable** son la base de Jetpack Compose. Estas funciones definen cómo se dibuja la interfaz y cómo debe reaccionar a los cambios en los datos. En lugar de modificar manualmente los elementos visuales, se describe el estado deseado de la UI, y Compose se encarga de actualizarla automáticamente. Esto permite crear componentes reutilizables, modulares y fáciles de mantener dentro del ecosistema de Android moderno.


---

# Happy Birthday App — Jetpack Compose

Este proyecto es un ejemplo básico de aplicación Android desarrollada con **Kotlin** y **Jetpack Compose**.  
Muestra cómo combinar texto e imágenes dentro de una interfaz declarativa y moderna utilizando los componentes de **Material Design 3**.

---

### Uso de `MaterialTheme` y `Surface`
`Surface` actúa como un contenedor con un color de fondo tomado del tema (`MaterialTheme.colorScheme.background`), asegurando coherencia visual con las guías de **Material Design 3 (Material You)**.  
Esto también facilita el soporte de **modo oscuro** y personalización temática.

---

### Recursos externos con `stringResource()` y `painterResource()`
El proyecto aprovecha el sistema de recursos de Android para mantener el código limpio y escalable:

- `stringResource(R.string.happy_birthday_text)` obtiene texto desde `res/values/strings.xml`.  
- `painterResource(R.drawable.androidparty)` carga imágenes desde `res/drawable`.

Esto facilita la **internacionalización (i18n)** y el mantenimiento del contenido visual y textual.

---

### Diseño responsivo con `Modifier`
Los **Modifier** permiten ajustar el tamaño, la posición y el espaciado de los elementos de forma declarativa:

- `fillMaxSize()` → ocupa todo el espacio disponible.  
- `padding()` → agrega espaciado entre elementos.  
- `align()` → controla la alineación dentro de contenedores como `Column` o `Box`.

El uso encadenado de modificadores mejora la legibilidad y la flexibilidad del diseño.

---