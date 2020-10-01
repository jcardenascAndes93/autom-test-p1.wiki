## 1. Tiempo y presupuesto

Se cuenta con un tiempo total de 8 horas para el diseño de la suite de pruebas y su implementación.

En cuanto a infraestructura se cuenta con una máquina local con sistema operativo Linux. Esta máquina tiene 16GB de RAM y 12 núcleos.

## 2. Enfoque

Las pruebas implementadas buscan encontrar los bugs inyectados en el apk modificado al comparar el comportamiento de la aplicación con el apk limpio.

## 3. Objetivos

* Realizar pruebas exploratorias que permitan sobre la aplicación (apk limpio)
* Comparar el comportamiento de la aplicación con el apk limpio y el apk modificado a través de pruebas exploratorias
* Identificar bugs
* Diseñar las pruebas que validan las funcionalidades con los bugs encontrados
* Comparar los resultados de las pruebas ejecutadas sobre el apk modificado y el apk limpio


## 4. Niveles

La suite de pruebas se basa en el proceso de desarrollo BDD _(Behavior-driven development)_ de esta forma se tienen pruebas muy descriptivas y fáciles de comprender por cualquier persona y que cubren los bugs encontrados a partir de la exploración realiada sobre la aplicación.

## 6. Técnicas

​Las pruebas BDD se ejecutan con la herramienta _Kraken_ basada en _Cucumber_ para correr pruebas sobre dispositivos Android. Adicionalmente, las pruebas para los dos apk se ejecutaron sobre un emulador Android.

## 7. Bugs encontrados en el apk modificado
A continuación se listan los bugs encontrados a partir de la implementación de la estrategia de pruebas
1. La opción de _cuentas_ no ejecuta ninguna acción (Se espera poder administrar las cuentas asociadas)
2. La categoría _Todos los subreddits_ tiene el label del título incorrecto (Se espera que sea _Todos los subreddits_)
3. La categoría _Página principal_ tiene el label del título incorrecto (Se espera que sea _Página principal_)
4. Al modificar alguno de los parámetros del menú de ajustes y regresar al home de la aplicación, esta no responde correctamente
5. La aplicación no responde cuando se consultan las novedades que incluye la versión de la app
6. No es posible fijar una categoría de subreddit desde el home (La opción _Fijar al menú principal_ no se muestra)
7. No es posible quitar del home una categoría subreddit que ya se haya fijado (La opción _Quitar del menú principal_ no se muestra)
8. La sección _Subrredits suscritos_ no se muestra en el home
9. La opción _Temas_ no permite cambiar el tema UI de la aplicación si no que abre el gestor de cuentas

## 8. Resultados de la ejecución de las pruebas
* En este [enlace](https://clean-apk-report.web.app/) se puede ver el reporte de la ejecución realizada sobre el apk limpio
* En este [enlace](https://apk-mod-report.web.app/) se puede ver el reporte de la ejecución realizada sobre el apk modificado

