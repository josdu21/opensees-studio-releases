# OpenSees Studio — instaladores

Programa de escritorio para modelar y analizar estructuras de barras y placas con OpenSees, con interfaz propia y agente de IA.

Este repositorio solo publica las versiones para Windows (pestaña **Releases**). No contiene el código.

## Instalar

1. Descargue `OpenSeesStudio-<versión>-setup.exe` de la [última versión](../../releases/latest).
2. Ejecútelo. Se instala para su usuario, sin permisos de administrador, en `%LOCALAPPDATA%\Programs\OpenSees Studio`.

Windows puede mostrar "editor desconocido" la primera vez: elija **Más información → Ejecutar de todas formas**.

## Actualizaciones

El programa revisa este repositorio al abrir y una vez al día. Cuando hay una versión nueva, muestra un aviso con sus notas y el botón **Actualizar**, que descarga, verifica e instala la versión nueva y vuelve a abrir el programa.

Cada versión incluye `latest.json`, con el SHA-256 del instalador y una firma ed25519. El programa rechaza cualquier instalador cuya firma no coincida con la clave que trae incorporada.
