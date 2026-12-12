# Alergicos a la pala

Fork privado de Prism Launcher para el servidor de Minecraft con temática RPG medieval **Alergicos a la pala**.

La interfaz y navegación de Prism se mantienen. Se personalizaron el nombre, el icono proporcionado y el mensaje de bienvenida en español que aparece al abrir el launcher sin instancias.

Este es un proyecto independiente: no es Prism Launcher oficial ni está afiliado o avalado por sus desarrolladores.

## Microsoft sign-in

Para este fork se registró una aplicación propia en Microsoft Identity Platform. Su Application (client) ID está configurado en `Launcher_MSA_CLIENT_ID` en `CMakeLists.txt`.

Si regeneras el proyecto desde cero, puedes proporcionar el mismo ID al configurar CMake:

```powershell
cmake -S . -B build -DLauncher_MSA_CLIENT_ID=172cbd3f-a876-4e5e-ae62-9e31eec7e6a0
```

Las claves API de CurseForge e Imgur también están vacías. Sus integraciones requieren claves registradas para este fork.

## Build and license

Este launcher se basa en [Prism Launcher](https://github.com/PrismLauncher/PrismLauncher) y está bajo GPL-3.0-only. Al redistribuir compilaciones modificadas, identifícalas como un fork independiente, proporciona el código fuente correspondiente y conserva las licencias y avisos de autoría requeridos por GPL-3.0.

Consulta las [instrucciones de compilación](https://prismlauncher.org/wiki/development/build-instructions/) del proyecto original para instalar las herramientas y compilar el launcher.
