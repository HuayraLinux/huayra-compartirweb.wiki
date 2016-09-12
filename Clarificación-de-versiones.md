Huayra-compartir es una aplicación que se encuentra en proceso de refactorización, así que
decidimos separar el desarrollo en dos ramas, para preservar la estabilidad de la aplicación
mientras duda la refactorización.

La rama "estable" es la que contiene el paquete estable, la versión 1:0.5.11 al momento de
escribir esta página:

![Alt text](https://monosnap.com/file/n8cTmsdZvYYvjivr5WJC99TtcjLAYS.png)

# ¿Por qué la refactorización?

Pensamos que huayra-compartir necesita ser rediseñada para cubrir más casos de uso, como por
ejemplo funcionar sin interfaz gráfica en modo servidor. Y el diseño actual acopla interfaz y
servicios, lo que nos dificulta migrar la arquitectura a herramientas que actualmente usamos
como electron y emberjs.

Con esta refactorización también encaramos otras tareas que pueden mejorar nuestra experiencia
de desarrollo, como separar la generación de paquete para que no sea nativo (http://ci.huayragnulinux.com.ar/huayralinux/pkg-huayra-compartirweb/) etc...