- VSCode: https://code.visualstudio.com
- Al iniciar VSCode, actualizar Git si te lo pide
- Si utilizas Windows, GitBash https://gitforwindows.org/
- Crear un repo para guardar los experimentos / progreso del curso: https://github.com/new
- Copiar HTTPS url, y hacer clone dentro de una carpeta de proyectos. Navegar a tu carpeta de proyectos mediante la terminal o GitBash, y hacer `git clone la-url-https-de-tu-repo`.
- Instalar Live HTML Previewer Plugin VSCode: https://marketplace.visualstudio.com/items?itemName=hdg.live-html-previewer

U: .\inlab
Pass: Kntb$289

## Node.js
### Windows binary
- Descargar el .zip con los binarios para Windows de la versión más reciente de Node: https://nodejs.org/en/download/ Extraer el zip a la carpeta de descargas (`C:\Users\inlab\Downloads`)
- En Git Bash, hacer `cat "PATH=/c/Users/inlab/Downloads/node-v8.11.3-win-x64/node-v8.11.3-win-x64:$PATH" > ~/.bashrc`
- Abre una nueva terminal de Git Bash y ya puedes usar Node (comprovar con `node --version`).

### Versión portable
- Instalar Node.js Portable: https://sourceforge.net/projects/nodejsportable/. Situar en la carpeta descargas.
- Usando GitBash, `cat "PATH=/c/Users/inlab/Downloads/NodeJSPortable/Data:/c/Users/inlab/Downloads/NodeJSPortable/App/NodeJs:$PATH" > ~/.bashrc`
- Abre una nueva terminal de Git Bash y ya puedes usar Node (comprovar con `node --version`).

