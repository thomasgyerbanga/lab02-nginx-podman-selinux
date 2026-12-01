# Lab02 - Nginx en conteneur Podman + Firewalld + SELinux

## Objectif
Déployer un site web Nginx dans un conteneur Podman rootless sur Rocky Linux,
le sécuriser avec Firewalld et SELinux, et valider l'accès depuis une autre VM.

## Architecture
- **Serveur :** Rocky Linux (KVM) - IP : `192.168.122.151`
- **Client de test :** Kali Linux - IP : `192.168.122.1`
- **Réseau :** NAT KVM `192.168.122.0/24`
- **Conteneur :** `web-8090` - Image `nginx:1.31.2`
- **Port :** `8090/tcp`
- **Site :** dossier `site/` monté dans le conteneur

## Déploiement

### 1. Lancer le conteneur

podman run -d --name web-8090 -p 8090:80 \
  -v ~/Labo/lab02-nginx-podman-selinux/site:/usr/share/nginx/html:ro,Z \
  nginx:1.31.2

podman ps
CONTAINER ID  IMAGE                           COMMAND               CREATED         STATUS         PORTS                 NAMES
1d406aa0589d  docker.io/library/nginx:latest  nginx -g daemon o...  57 minutes ago  Up 57 minutes  0.0.0.0:8090->80/tcp  web-8090
[ygt@localserver0 ~]$ 




##2.Ouvrir le port dans firewall

sudo firewall-cmd --add-port=8090/tcp --permanent

sudo firewall-cmd --reload

sudo firewall-cmd --list-all


##3.Autoriser le port dans selinux

sudo semanage port -a -t http_port_t -p tcp 8090

sudo semanage port -l | grep http_port_t

##4.Test depuis Kali Linux

curl -i http://192.168.122.151:8090

HTTP/1.1 200 OK
Server: nginx/1.31.2
<h1>Bonjour je suis Admin Systemes - Nginx Podman</h1><p>Site sur RedHat - Conteneur Nginx - Firewall - SELinux</p>

