# Actividad 3.1: HTTPS con Let's Encrypt, Docker y Docker Compose (PrestaShop)

**Módulo:** Despliegue de Aplicaciones Web · **Curso:** 2026/2027 · **Centro:** IES Celia Viñas
**Alumno:** Javi

---

## Enlaces de la práctica

| | |
|---|---|
| **Repositorio de GitHub** | https://github.com/jgaragu1705/actividad3-1-https-docker-prestashop |
| **Sitio web con HTTPS** | https://javi-daw.ddnsking.com |

---

## Índice

1. [Objetivo de la práctica](#1-objetivo-de-la-práctica)
2. [Conceptos básicos](#2-conceptos-básicos)
3. [Arquitectura del despliegue](#3-arquitectura-del-despliegue)
4. [Paso 1: Crear la instancia EC2 en AWS](#4-paso-1-crear-la-instancia-ec2-en-aws)
5. [Paso 2: Configurar el grupo de seguridad](#5-paso-2-configurar-el-grupo-de-seguridad)
6. [Paso 3: Registrar el dominio y configurar el DNS](#6-paso-3-registrar-el-dominio-y-configurar-el-dns)
7. [Paso 4: Instalar Docker y Docker Compose](#7-paso-4-instalar-docker-y-docker-compose)
8. [Paso 5: Configuración del archivo compose.yml](#8-paso-5-configuración-del-archivo-composeyml)
9. [Paso 6: Variables de entorno (.env)](#9-paso-6-variables-de-entorno-env)
10. [Paso 7: Puesta en producción](#10-paso-7-puesta-en-producción)
11. [Paso 8: Comprobación del certificado HTTPS](#11-paso-8-comprobación-del-certificado-https)
12. [Renovación automática del certificado](#12-renovación-automática-del-certificado)
13. [Estructura del repositorio](#13-estructura-del-repositorio)
14. [Conclusión](#14-conclusión)

---

## 1. Objetivo de la práctica

El objetivo es habilitar el protocolo **HTTPS** en una tienda online **PrestaShop** que se ejecuta sobre **contenedores Docker** en una instancia **EC2 de Amazon Web Services**.

Para obtener el certificado se usa la imagen Docker **HTTPS-PORTAL**, que se encarga de pedir automáticamente un certificado gratuito a **Let's Encrypt** y de renovarlo antes de que caduque, sin que tengamos que instalar ni configurar Certbot a mano.

---

## 2. Conceptos básicos

### ¿Qué es HTTPS?
Es la versión segura del protocolo HTTP. Cifra la comunicación entre el navegador y el servidor mediante **TLS**, de forma que nadie que esté en medio puede leer ni modificar los datos (contraseñas, datos de pago, etc.). Para usarlo, el servidor necesita un **certificado** emitido por una **Autoridad de Certificación (AC)**.

### ¿Qué es Let's Encrypt?
Es una Autoridad de Certificación **gratuita** y **automatizada** que emite certificados X.509 para TLS. Sus certificados duran **90 días**, por eso es importante que la renovación sea automática.

### ¿Qué es el protocolo ACME?
Para que Let's Encrypt nos dé un certificado, tenemos que demostrar que **controlamos el dominio**. Eso se hace con el protocolo **ACME** (*Automated Certificate Management Environment*): Let's Encrypt nos pide que pongamos un archivo concreto accesible en `http://nuestro-dominio/.well-known/acme-challenge/...` y, si lo encuentra, verifica el dominio y firma el certificado. Por eso **el puerto 80 tiene que estar abierto**.

### ¿Qué es HTTPS-PORTAL?
Es una imagen Docker (`steveltn/https-portal`) que lleva dentro:
- **Nginx**, que hace de *proxy inverso* y recibe todas las peticiones por los puertos 80 y 443.
- Un **cliente ACME**, que pide y renueva los certificados a Let's Encrypt automáticamente.

Con solo indicarle el dominio y a qué servicio tiene que reenviar las peticiones, nuestra aplicación queda funcionando con HTTPS.

---

## 3. Arquitectura del despliegue

```
                    Internet
                       │
           https://javi-daw.ddnsking.com
                       │
        ┌──────────────▼───────────────┐
        │   Instancia EC2 (AWS)        │
        │   IP elástica: 54.88.80.45   │
        │                              │
        │  ┌────────────────────────┐  │
        │  │ https-portal (Nginx +  │  │  ← puertos 80 y 443
        │  │ Let's Encrypt)         │  │
        │  └───────────┬────────────┘  │
        │      frontend-network        │
        │  ┌───────────▼────────────┐  │
        │  │ prestashop (Apache+PHP)│  │
        │  └───────────┬────────────┘  │
        │      backend-network         │
        │  ┌───────────▼────────────┐  │
        │  │ mysql (base de datos)  │  │
        │  └────────────────────────┘  │
        │  phpmyadmin (puerto 8080)    │
        └──────────────────────────────┘
```

- El usuario solo habla con **https-portal**, que es el único servicio expuesto en los puertos 80 y 443.
- **https-portal** descifra la petición HTTPS y se la pasa por HTTP a **prestashop** a través de la red interna `frontend-network`.
- **prestashop** consulta la base de datos **mysql** por la red `backend-network`.
- **mysql** no está en la red `frontend-network`, así que el proxy no tiene acceso directo a ella.

---

## 4. Paso 1: Crear la instancia EC2 en AWS

Se ha creado una instancia EC2 con **Ubuntu Server**. Según los requisitos de la práctica, se recomienda como mínimo:

- **Tipo de instancia:** `t2.small`
- **Almacenamiento:** 20 GB

PrestaShop y MySQL consumen bastante memoria, por eso no es recomendable una `t2.micro`.

Además, se ha asociado una **IP elástica** (`54.88.80.45`) a la instancia. Así la IP pública **no cambia** aunque la instancia se pare y se vuelva a arrancar, y no hay que tocar el DNS cada vez.

![Instancia EC2 en AWS](images/01-instancia-ec2.png)

---

## 5. Paso 2: Configurar el grupo de seguridad

En el grupo de seguridad de la instancia se han abierto los siguientes puertos de entrada:

| Puerto | Protocolo | Para qué sirve |
|---|---|---|
| **22** | TCP | Conexión por **SSH** para administrar la máquina. |
| **80** | TCP | **HTTP**. Lo necesita Let's Encrypt para verificar el dominio (reto ACME) y para redirigir a HTTPS. |
| **443** | TCP | **HTTPS**. Por aquí llega el tráfico cifrado de la tienda. |

![Reglas de entrada del grupo de seguridad](images/02-grupo-seguridad.png)

---

## 6. Paso 3: Registrar el dominio y configurar el DNS

Let's Encrypt **no emite certificados para direcciones IP**, solo para nombres de dominio. Por eso se ha registrado un dominio gratuito en **No-IP** (el enunciado proponía Freenom, pero ese servicio ya no permite registrar dominios gratuitos).

Se ha creado un registro DNS de **tipo A** que hace que el dominio resuelva a la IP elástica de la instancia:

| Nombre | Tipo | Contenido |
|---|---|---|
| `javi-daw.ddnsking.com` | A | `54.88.80.45` |

![Registro DNS en No-IP](images/03-noip-hostname.png)

Para comprobar que el dominio ya resuelve a nuestra IP se puede usar desde la instancia:

```bash
getent hosts javi-daw.ddnsking.com
# 54.88.80.45     javi-daw.ddnsking.com
```

> **Nota:** en la cuenta gratuita de No-IP hay que **confirmar el hostname cada 30 días** (llega un correo de aviso). Si no se confirma, el hostname se desactiva y el dominio deja de resolver.

---

## 7. Paso 4: Instalar Docker y Docker Compose

Docker y el plugin de Docker Compose se han instalado en la instancia mediante el script `install_docker.sh`. Para comprobar que están instalados:

```bash
docker --version
docker compose version
```

![Versiones de Docker y Docker Compose](images/04-docker-version.png)

> Se usa **Docker Compose v2** (el comando es `docker compose`, sin guion).

---

## 8. Paso 5: Configuración del archivo compose.yml

Se ha partido del `docker-compose.yml` de la práctica anterior de PrestaShop y se le ha añadido el servicio **https-portal**. El archivo se llama `compose.yml`, que es el nombre recomendado en Docker Compose v2 (también reconoce `docker-compose.yml`).

```yaml
services:
  mysql:
    image: mysql:9.1
    ports: 
      - 3306:3306
    environment: 
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_DATABASE=${MYSQL_DATABASE}
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
    volumes: 
      - mysql_data:/var/lib/mysql
    networks: 
      - backend-network
    restart: always
  
  phpmyadmin:
    image: phpmyadmin:5.2.1
    ports:
      - 8080:80
    environment: 
      - PMA_ARBITRARY=1
    networks: 
      - backend-network
      - frontend-network
    restart: always
    depends_on: 
      - mysql

  prestashop:
    image: prestashop/prestashop:8
    environment: 
      - DB_SERVER=mysql
    volumes:
      - prestashop_data:/var/www/html
    networks: 
      - backend-network
      - frontend-network
    restart: always
    depends_on: 
      - mysql

  https-portal:
    image: steveltn/https-portal:1
    ports:
      - 80:80
      - 443:443
    restart: always
    environment:
      DOMAINS: "${DOMAIN} -> http://prestashop:80"
      STAGE: 'production' # Don't use production until staging works
      # FORCE_RENEW: 'true'
    networks:
      - frontend-network

volumes:
  mysql_data:
  prestashop_data:

networks: 
  backend-network:
  frontend-network:
```

![compose.yml en VS Code](images/05-compose-yml.png)

### Explicación de cada servicio

#### `mysql`
- **Imagen:** `mysql:9.1`, el servidor de base de datos.
- **environment:** crea la base de datos y el usuario de PrestaShop. Los valores se leen del archivo `.env` con la sintaxis `${VARIABLE}`, así las contraseñas no están escritas en el `compose.yml`.
- **volumes:** `mysql_data:/var/lib/mysql` guarda los datos en un volumen, para que **no se pierdan** si se borra o recrea el contenedor.
- **networks:** solo está en `backend-network`, así que **no es accesible desde el proxy** (https-portal).
- **restart: always:** si el contenedor se cae o se reinicia la máquina, Docker lo vuelve a arrancar solo.

#### `phpmyadmin`
- **Imagen:** `phpmyadmin:5.2.1`, la interfaz web para gestionar MySQL.
- **ports:** `8080:80` publica phpMyAdmin en el puerto 8080 de la máquina.
- **PMA_ARBITRARY=1:** permite escribir a mano el servidor al que conectarse en la pantalla de login (se pone `mysql`, que es el nombre del servicio).
- **depends_on:** espera a que arranque `mysql` antes de arrancar.

#### `prestashop`
- **Imagen:** `prestashop/prestashop:8`, que trae PrestaShop 8 con Apache y PHP.
- **DB_SERVER=mysql:** le dice a PrestaShop que el servidor de base de datos es el servicio `mysql`. Docker resuelve ese nombre por su DNS interno.
- **volumes:** `prestashop_data:/var/www/html` guarda los archivos de la tienda (módulos, imágenes, configuración...).
- **networks:** está en las dos redes: en `backend-network` para hablar con MySQL y en `frontend-network` para recibir las peticiones de https-portal.
- **No publica ningún puerto** (`ports`). Solo es accesible a través de https-portal, que es justo lo que queremos.

#### `https-portal`
Es el servicio nuevo de esta práctica.
- **Imagen:** `steveltn/https-portal:1`.
- **ports:** `80:80` y `443:443`. Es el **único servicio** que usa estos puertos de la máquina.
- **DOMAINS:** `"${DOMAIN} -> http://prestashop:80"` significa que todas las peticiones que lleguen al dominio indicado en `.env` se reenvían al servicio `prestashop` por el puerto 80. https-portal se encarga del cifrado y PrestaShop solo recibe HTTP normal por la red interna.
- **STAGE:** indica qué tipo de certificado se pide:
  - `local`: certificado autofirmado, para pruebas en local.
  - `staging`: certificado de prueba de Let's Encrypt (el navegador no lo da por válido). Es el valor por defecto y sirve para probar sin gastar los límites de Let's Encrypt.
  - `production`: **certificado válido** de Let's Encrypt. Es el que se usa aquí, una vez comprobado que todo funciona.
- **FORCE_RENEW** (comentado): si se activa, fuerza a pedir un certificado nuevo aunque el actual siga siendo válido.
- **networks:** solo `frontend-network`, porque únicamente necesita llegar a PrestaShop.

### Volúmenes y redes
- **Volúmenes** `mysql_data` y `prestashop_data`: guardan los datos de forma persistente.
- **Redes** `frontend-network` y `backend-network`: separan el tráfico. El proxy está en la red de *frontend* y la base de datos en la de *backend*, así que la base de datos queda aislada del exterior.

> **Nota:** en el ejemplo del enunciado aparece la línea `version: '3.4'` al principio. Se ha quitado porque en Docker Compose v2 está **obsoleta**: se ignora y solo muestra un aviso.

---

## 9. Paso 6: Variables de entorno (.env)

Las contraseñas y el dominio se guardan en un archivo `.env` en la misma carpeta que el `compose.yml`. Docker Compose lo lee automáticamente al arrancar.

El `.env` real **no se sube al repositorio** (está en el `.gitignore`) porque contiene contraseñas. En su lugar se sube un `.env.example` con las mismas variables y valores de ejemplo:

```env
MYSQL_ROOT_PASSWORD=cambiar_root
MYSQL_DATABASE=prestashop
MYSQL_USER=ps_user
MYSQL_PASSWORD=cambiar_password
DOMAIN=tu-dominio.ddnsking.com
```

![Archivo .env.example](images/06-env-example.png)

Para usarlo, se copia y se rellena con los valores reales:

```bash
cp .env.example .env
nano .env
```

En esta práctica, la variable `DOMAIN` vale `javi-daw.ddnsking.com`.

---

## 10. Paso 7: Puesta en producción

Con el dominio resolviendo a la IP de la instancia y los archivos `compose.yml` y `.env` preparados, se despliegan todos los servicios:

```bash
cd ~/prestashop
docker compose up -d
```

- `up` crea y arranca todos los contenedores definidos en el `compose.yml`.
- `-d` (*detached*) los deja funcionando en segundo plano.

Para comprobar que los cuatro contenedores están en marcha:

```bash
docker compose ps
```

![Contenedores en ejecución](images/07-docker-compose-ps.png)

El contenedor `https-portal` aparece como `healthy` y es el único que publica los puertos 80 y 443.

### Obtención del certificado

Al arrancar, https-portal pide automáticamente el certificado a Let's Encrypt. En los logs se puede ver el proceso:

```bash
docker compose logs https-portal | grep -E "Found domains|verified|signed"
```

![Logs de obtención del certificado](images/08-logs-certificado.png)

Las líneas importantes son:

| Línea del log | Qué significa |
|---|---|
| `Found domains: javi-daw.ddnsking.com` | https-portal ha leído el dominio de la variable `DOMAINS`. |
| `javi-daw.ddnsking.com verified!` | Let's Encrypt ha superado el reto ACME: hemos demostrado que controlamos el dominio. |
| `Certificate signed!` | Let's Encrypt ha firmado y emitido el certificado. |

---

## 11. Paso 8: Comprobación del certificado HTTPS

Al entrar en **https://javi-daw.ddnsking.com** la tienda PrestaShop carga correctamente por HTTPS, sin avisos de seguridad del navegador:

![Tienda PrestaShop funcionando con HTTPS](images/09-tienda-https.png)

En el visor de certificados del navegador se puede comprobar que el certificado es válido y lo ha emitido Let's Encrypt:

| Campo | Valor |
|---|---|
| **Emitido para (CN)** | `javi-daw.ddnsking.com` |
| **Emitido por** | Let's Encrypt (`YR2`) |
| **Válido desde** | 4 de diciembre de 2026 |
| **Válido hasta** | 4 de marzo de 2027 (90 días) |

![Certificado de Let's Encrypt](images/10-certificado.png)

---

## 12. Renovación automática del certificado

Los certificados de Let's Encrypt solo duran **90 días**. HTTPS-PORTAL lleva un **cron interno** que revisa los certificados periódicamente y los **renueva automáticamente** antes de que caduquen, así que no hay que hacer nada a mano.

Además, como todos los servicios tienen `restart: always`, si la instancia se reinicia los contenedores vuelven a arrancar solos y la web sigue funcionando con HTTPS.

---

## 13. Estructura del repositorio

```
actividad3-1-https-docker-prestashop/
├── compose.yml        # Definición de los servicios (mysql, phpmyadmin, prestashop, https-portal)
├── .env.example       # Plantilla de variables de entorno (sin contraseñas reales)
├── .gitignore         # Evita subir el .env real
├── README.md          # Este documento técnico
└── images/            # Capturas de pantalla del proceso
```

---

## 14. Conclusión

Con esta práctica se ha conseguido desplegar una tienda PrestaShop con **HTTPS válido** de una forma muy sencilla. Comparado con instalar Certbot a mano en Apache, usar **HTTPS-PORTAL** tiene varias ventajas:

- Basta con **añadir un servicio** al `compose.yml` e indicar el dominio.
- La **obtención y la renovación** del certificado son totalmente automáticas.
- La aplicación (PrestaShop) **no necesita saber nada de HTTPS**: el proxy se encarga del cifrado.
- Al estar todo en contenedores, el despliegue se puede repetir en otra máquina con un solo `docker compose up -d`.