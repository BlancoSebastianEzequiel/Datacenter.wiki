## Entorno virtual

Instalar Python 2.7: ```pyenv install 2.7```

Configurar un entorno virtual para el proyecto: pyenv virtualenv 2.7 datacenter

Crear un archivo ```.python-version``` en el root del directorio del proyecto y escribir en la primera linea del archivo ```datacenter``` para que el entorno se active automáticamente.

Para no escribir la contraseña ```frenetic``` contantemente cada vez que usamos la VM podemos instalar sshpass que nos ayudara a no escribirlo ```sudo apt-get install sshpass```

## Instalar dependencias: 
* ```pip install -r requirements.txt```  
o también se puede correr el siguiente script que encapsula dicha sentencia
* ```sh scripts/install.sh```
## Pycharm - Configurar instalación de dependencias
Entrar a ```settings -> Project: Datacenter -> Project interpreter``` .Luego tocar ```rueda de herramientas -> add -> new enviroment -> Location -> /home/sebastian/git/Datacenter/```

## Levantar proyecto en maquina virtual
ver [maquina virtual](https://github.com/BlancoSebastianEzequiel/Datacenter/wiki/Maquina-Virtual)
## Levantar proyecto en nuestro local
ver [Local](https://github.com/BlancoSebastianEzequiel/Datacenter/wiki/Local)
