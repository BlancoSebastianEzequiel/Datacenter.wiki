## Entorno virtual

Instalar Python 3.6.6: ```pyenv install 2.7```

Configurar un entorno virtual para el proyecto: pyenv virtualenv 2.7 datacenter

Crear un archivo .python-version en el root del directorio del proyecto y escribir en la primera linea del archivo ```datacenter``` para que el entorno se active automáticamente.

Instalar dependencias: 
* ```pip install -r requirements.txt```  
o también se puede correr el siguiente script que encapsula dicha sentencia
* ```sh install.sh```
## Pycharm - Configurar instalación de dependencias
Entrar a ```settings -> Project: Datacenter -> Project interpreter``` .Luego tocar ```rueda de herramientas -> add -> new enviroment -> Location -> /home/sebastian/git/Datacenter/```
