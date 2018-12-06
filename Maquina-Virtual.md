## Descargarse VM
* click [aqui](http://campus.fi.uba.ar/mod/url/view.php?id=101194)
* Descargarse ```oracle VM VirtualBox ``` (version 5)



## Instalar dependencias: 
* ```pip install -r requirements.txt```  
o también se puede correr el siguiente script que encapsula dicha sentencia
* ```sh scripts/install.sh```
## Pycharm - Configurar instalación de dependencias
Entrar a ```settings -> Project: Datacenter -> Project interpreter``` .Luego tocar ```rueda de herramientas -> add -> new enviroment -> Location -> /home/sebastian/git/Datacenter/```

## Contrseña de la VM
Para no escribir la contraseña ```frenetic``` contantemente cada vez que usamos la VM podemos instalar ```sshpass``` que nos ayudara a no escribirlo:
### instalarlo en Ubuntu
```$ sudo apt-get install sshpass```
    
### instalarlo en OS X

Instalar en OS X es complicado, ya que no hay una versión oficial para ello. Antes de empezar, usted necesita [install xcode and command line tools](http://guide.macports.org/chunked/installing.xcode.html).

### Installing with Homebrew

[Homebrew](http://brew.sh/) no le permite instalar ```sshpass``` por defecto. Pero puedes usar el siguiente paquete de ```brew``` no oficial para eso: 
 
```$ brew install https://raw.githubusercontent.com/kadwanev/bigboybrew/master/Library/Formula/sshpass.rb```

En el archivo  ```scripts/resync.sh``` se puede ver como utilizamos este modulo para no ingresar la contraseña de la VM.

## levantar VM
* iniciar VM
* abrir terminal
Escribir lo siguiente:
* ```$ sudo dhclient eth1```
* ```$ ifconfig eth1```
* Leer la direccion ip que esta despues de addr:
* Desde la terminal propia de nuestro host (Windows/Linux/Mac), nos conectamos usando ssh y escribimos:
* ``` sudo ssh -Y frenetic@<GUEST-IP> ``` Donde en password escribimos: ```frenetic```
* O tambien para no escribir una y otra vez este comando, como el GUEST-IP va a ser siempre el mismo (192.168.56.3) y podemos ejecutar ```sh scripts/conect_to_VM.sh```. En caso de que la ip no sea la que esta harcodeada en el script se debe modificar
## Copiar nuestro repositorio a la VM
* Abrir una terminal en el directorio de nuestro repositorio
* Ejecutar una unica vez ```sh scripts/copy_to_VM.sh``` con password: ```frenetic```
* Luego, en caso de haber cambios en algun archivo de nuestro repo, para actualizar la carpeta de la VM se debe ejecutar: ```sh scripts/resync.sh```. Le configure para no escribir el password: ```frenetic```.
## Levantar topologia y controlador
* Abrir una terminal en el directorio de nuestro repositorio
* Ejecutar ``` sh scripts/conect_to_VM.sh``` con password: ```frenetic```
* Ejecutar ```pox/pox.py launch```
* Abrir otra terminal en el directorio de nuestro repositorio
* Ejecutar ``` sh conect_to_VM.sh``` con password: ```frenetic```
* Ejecutar ```sudo mn --custom src/topology.py --topo mytopo --mac --switch ovsk --controller remote```  
Frente al mínimo cambio en algún archivo, para reflejar el cambio en la VM ejecutar: ```sh scripts/resync.sh```