# HidroTrack

Simulador web de deriva de hidrocarburos en Campeche, la Sonda y Laguna de Términos.

- [Abrir la aplicación](https://ple1din.github.io/HidroTrack/)
- [Código de la aplicación actual](project/)
- [Documentación técnica](docs/DOCUMENTACION__del_proyecto.md)

## Ejecutar en local

Con Node.js 24, abre PowerShell en la raíz del repositorio y ejecuta estos comandos.

```powershell
cd project
npm.cmd ci
npm.cmd run dev -- --host 127.0.0.1
```

La URL de desarrollo por defecto es [http://127.0.0.1:5173/](http://127.0.0.1:5173/). GitHub Pages compila la aplicación de `project/` al recibir cambios en esa carpeta en la rama `main`.

El prototipo anterior de Django se conserva en la raíz del repositorio. Sus archivos estáticos están en `public/static/`.
