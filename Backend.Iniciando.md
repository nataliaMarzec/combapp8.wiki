# Iniciando..
***
***

 1- Crear archivos .gitignore y md .

 2- Agregar licencia MIT.

 3- Instalar Nodejs , Curl y Yarn: 
~~~
  sudo apt-get install curl

  curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -
sudo apt-get install -y nodejs 

  curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn 
~~~

 4- crear folder backend `mkdir backend`

 5- crear package.json `npm init` en folder backend. Luego configurarlo con los datos del proyecto.

 6- Instalar Express y body-parser `npm install express body-parser --save`

 
