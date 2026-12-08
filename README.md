# Practica 1.1-Instalación de la pìla lamp

## 1.Descripción

En esta práctica se despliega una arquitectura web de un único servidor sobre una instancia EC2 de AWS e instalar y configurar la pila LAMP:
 - Linux: Ubuntu Server
 - Apache: servidor web
 - MySQL: sistema gestor de bases de datos
 - PHP: lenguaje del lado del servidor

## 2.Estructura del repositorio
```text
├── README.md
├── conf
│   └── 000-default.conf
├── htaccess
│   └── .htaccess
├── php
│   └── index.php
└── scripts
    ├── .env.example
    ├── install_lamp.sh
    └── install_tools.sh
```
El archivo .env real no se sube al repositorio (está en .gitignore). Se incluye .env.example como plantilla.

## 3.Creación de la instancia EC2
- Acceder a la consola de AWS y crear una instancia EC2.
- Seleccionar como AMI una Community AMI con la última versión de Ubuntu Server.
- Crear un par de claves (o usar vockey.pem de AWS Academy) para conectar por SSH.
- onfigurar el grupo de seguridad con los siguientes puertos abiertos:
- Protocolo	Puerto	Uso
 - SSH (TCP)	22	Acceso remoto
 - HTTP (TCP)	80	Tráfico web
 - HTTPS (TCP)	443	Tráfico web seguro
- Crear una dirección IP elástica y asociarla a la instancia.
- Conectar por SSH:

ssh -i vockey.pem ubuntu@<IP_ELASTICA>

## 4.Instalación de la pila LAMP

El script de la instalación de la pila LAMP será el siguiente:

![Script pila LAMP](img/Screenshot_1.png)


La instalación se automatiza con el script scripts/install_lamp.sh:
Para instalarlo, entraremos en la carpeta de la práctica, iremos a la carpeta de script y ejecutaremos el script de la pila LAMP.

![Instalación pila LAMP](img/Screenshot_2.png)

Comprobaciones:

![Texto descriptivo](img/Screenshot_3.png)


## 4.Ejecución de install_tools.sh

El script de la instalación de install_tools.sh será el siguiente:

![Script install_tools.sh](img/Screenshot_4.png)

Para instalarlo, entraremos en la carpeta de la práctica, iremos a la carpeta de script y ejecutaremos el script de la pila LAMP.

![Instalación install_tools.sh](img/Screenshot_5.png)

## 5.Coprobación del funcionamiento  de PHP
Al acceder desde el navegador a la IP elástica de la instancia se muestra la salida de phpinfo(), lo que confirma que Apache procesa correctamente archivos PHP (versión 8.5.4).

![Comprobación](img/Screenshot_6.png)
