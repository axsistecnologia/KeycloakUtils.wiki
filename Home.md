# Proceso de implementación de Keycloak-docker

Requerimientos de infraestructura:

* Servidor Linux(Para este manual se implementa Ubuntu 20.04)
* Docker Container Instalado [Instrucciones aqui](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04-es)
* Imagen usada: `docker pull jboss/keycloak`
* Defina los valores de las siguientes variables:
> * `KEYCLOAK_USER` Este valor se usara para la administración de super usuario
> * `KEYCLOAK_PASSWORD` Este valor se usara para la administración de super usuario
> * `KEYCLOAK_HOSTNAME` Este valor define el dominio que utilizara la aplicación algo: login.miempresa.com
> * `PROXY_ADDRESS_FORWARDING` `false`
El siguiente volumen es requerido:

> * Host/volume `/srv/docker/keycloak/data/certs` Path in container `/etc/x509/https` Necesario para configurar ssl

Configuración de puertos:

> * `0.0.0.0:80` a `8080/tcp`
> * `0.0.0.0:443` a `8443/tcp`

