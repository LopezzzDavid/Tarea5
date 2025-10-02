# QEMU VM & Análisis de Red

Proyecto que documenta la creación de una máquina virtual con QEMU y análisis de red usando Nmap.

## 📖 Descripción

Este repositorio muestra el proceso completo de:
- Instalación y configuración de QEMU
- Creación de una VM con Ubuntu Server 24.04 LTS
- Análisis de red y auditoría con Nmap
- Configuración de SSH para acceso remoto

## 🎯 ¿Qué es QEMU?

QEMU (Quick Emulator) es un virtualizador de código abierto que permite ejecutar sistemas operativos completos dentro de otro sistema. Es ideal para:
- Pruebas de software sin riesgo
- Desarrollo multiplataforma
- Aprendizaje de administración de servidores
- Análisis de seguridad en entornos aislados

## 🚀 Inicio Rápido

### Requisitos
- Linux (Ubuntu/Debian)
- 4 GB RAM disponible
- 20 GB espacio en disco

### Instalación

```bash
# 1. Instalar QEMU
sudo apt update && sudo apt install qemu-system-x86 qemu-utils -y

# 2. Descargar Ubuntu Server ISO
# Desde: https://ubuntu.com/download/server

# 3. Crear disco virtual
qemu-img create -f qcow2 disk.qcow2 20G

# 4. Instalar (primera vez)
qemu-system-x86_64 \
  -hda disk.qcow2 \
  -boot d \
  -cdrom ~/Descargas/ubuntu-24.04.3-live-server-amd64.iso \
  -m 2048 \
  -smp 2

# 5. Iniciar VM (después de instalar)
qemu-system-x86_64 -hda disk.qcow2 -m 2048 -smp 2
```

### Durante la Instalación

1. Selecciona "Try or Install Ubuntu Server"
2. Configura red (automática)
3. Acepta configuración de disco predeterminada
4. Crea usuario y contraseña
5. **Importante**: Marca "Install OpenSSH server"
6. Completa la instalación

## 🔍 Análisis con Nmap

### Instalación en la VM

```bash
sudo apt update && sudo apt install nmap -y
```

### Comandos Básicos

```bash
# Escaneo básico
nmap localhost

# Detectar servicios y versiones
sudo nmap -sV localhost

# Escaneo completo
sudo nmap -A localhost

# Todos los puertos
sudo nmap -p- localhost
```

### Ejemplo de Resultado

```
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu
```

Confirma que SSH está activo y listo para conexiones.

## 🌐 Conexión SSH

Para conectarte desde tu sistema anfitrión:

```bash
# Iniciar VM con redirección de puerto
qemu-system-x86_64 \
  -hda disk.qcow2 \
  -m 2048 \
  -smp 2 \
  -netdev user,id=net0,hostfwd=tcp::2222-:22 \
  -device e1000,netdev=net0

# Conectar desde otra terminal
ssh -p 2222 usuario@localhost
```

## 📊 Parámetros Clave

### QEMU
- `-hda`: Disco duro virtual
- `-m 2048`: 2GB de RAM
- `-smp 2`: 2 núcleos CPU
- `-boot d`: Arrancar desde CD/DVD

### Nmap
- `-sV`: Detectar versiones
- `-O`: Detectar SO
- `-A`: Escaneo agresivo
- `-p-`: Todos los puertos

## ⚠️ Seguridad

- ✅ Usa Nmap solo en tus propios sistemas
- ✅ Obtén autorización explícita antes de escanear redes
- ❌ El escaneo no autorizado es ilegal
- ✅ Úsalo con fines educativos y éticos

## 📝 Resumen del Proceso

1. **Instalación de QEMU**: Configuración del entorno de virtualización
2. **Creación de VM**: Disco virtual de 20GB en formato QCOW2
3. **Instalación de Ubuntu Server**: Sistema operativo base con SSH
4. **Análisis con Nmap**: Verificación de servicios y puertos abiertos
5. **Configuración SSH**: Acceso remoto mediante redirección de puertos

## 🛠️ Comandos Útiles

```bash
# Apagar la VM correctamente
sudo poweroff

# Liberar mouse/teclado de QEMU
Ctrl + Alt + G

# Ver información del sistema
uname -a

# Actualizar paquetes
sudo apt update && sudo apt upgrade
```

## 📚 Recursos

- [Documentación QEMU](https://www.qemu.org/documentation/)
- [Guía de Nmap](https://nmap.org/book/)
- [Ubuntu Server](https://ubuntu.com/server/docs)