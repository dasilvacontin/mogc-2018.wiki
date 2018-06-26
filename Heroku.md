1. Ir a https://heroku.com y crear una cuenta / iniciar sesión.
2. Crear una nueva App de Heroku ("New <>")
3. Una vez creada, en la pestaña/tab de "Deploy", seleccionad "GitHub" como método de deployment. Seleccionad vuestro repo.
4. En la sección de "Automatic Deploys", haced click a "Enable automatic deploys".
5. La raíz de vuestro repositorio tiene que tener un `package.json` con las dependencias de express y socket.io, y especificar un script de `start` con el archivo de servidor que queráis que se ejecute. https://github.com/dasilvacontin/mogc-2018/blob/master/package.json
5. Realizad un "Manual Deploy" para comenzar.