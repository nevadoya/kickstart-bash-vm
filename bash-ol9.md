## Virtual machine on kvm/qemu
Create you custom partition lvm for ol9.0, the name of your file could be create_vm.sh

```bash
#!/bin/bash

# Asegurar que el script se ejecute como root
if [ "$EUID" -ne 0 ]; then
  echo "❌ Error: Este script debe ser ejecutado como el usuario root."
  exit 1
fi

echo "🚀 Iniciando proceso de automatización para Oracle Linux 9..."

# DEFINICIÓN DE CONFIGURACIÓN Y CONTRASEÑAS (REEMPLAZA AQUÍ)
# ----------------------------------------------------------------------
HASH_ROOT='TU_HASH_DE_ROOT_AQUI'
HASH_CARLA='TU_HASH_DE_CARLA_AQUI'
# ----------------------------------------------------------------------

# Definición de rutas estándar
IMAGES_DIR="/var/lib/libvirt/images"
KS_FILE="${IMAGES_DIR}/ol9.cfg"
ISO_FILE="${IMAGES_DIR}/OracleLinux-R9-U7-x86_64-dvd.iso"

# 1. Verificar que la imagen ISO exista en la ruta correcta antes de continuar
if [ ! -f "$ISO_FILE" ]; then
  echo "❌ Error: No se encontró el archivo ISO en: $ISO_FILE"
  echo "Por favor, asegúrate de que el archivo esté exactamente en esa ruta antes de volver a ejecutar este script."
  exit 1
fi

echo "📝 Creando archivo Kickstart en ${KS_FILE}..."

# 2. Creación del archivo Kickstart (Usa las variables de contraseñas de arriba)
cat << EOF > "${KS_FILE}"
# Archivo de configuración Kickstart para Oracle Linux 9
lang es_PE.UTF-8
keyboard --vckeymap=es --xlayouts='es'
timezone America/Lima --utc

# Configuración de Red (IP fija, Gateway, DNS y Hostname)
network --bootproto=static --device=link --ip=192.168.1.7 --netmask=255.255.255.0 --gateway=192.168.1.1 --nameserver=9.9.9.9,1.1.1.1 --hostname=ws3.intranet.edu --activate

# Autenticación y Usuarios con contraseñas independientes y encriptadas
rootpw --iscrypted ${HASH_ROOT}
user --name=carla --groups=wheel --iscrypted --password=${HASH_CARLA}

# Modo de instalación
text
skipx
eula --agreed
firstboot --disabled
reboot

# Configuración de Discos y LVM (Disco de 40GB)
bootloader --location=mbr
clearpart --all --initlabel

# Partición /boot fuera de LVM
part /boot --fstype=xfs --size=1024

# Base para el volumen LVM (Ocupa el resto del disco)
part pv.01 --size=1024 --grow

# Definición del Volume Group
volgroup vg_system pv.01

# Particiones LVM
logvol / --fstype=xfs --name=lv_root --vgname=vg_system --size=10240
logvol /var --fstype=xfs --name=lv_var --vgname=vg_system --size=20480
logvol swap --fstype=swap --name=lv_swap --vgname=vg_system --size=2048

# Selección de Paquetes desde el DVD
%packages
@^minimal-environment
bash-completion
vim-enhanced
glibc-langpack-es
%end

# Scripts Post-instalación
%post --log=/root/kickstart-post.log
echo "192.168.1.7 ws3.intranet.edu ws3" >> /etc/hosts
localectl set-keymap es
%end
EOF

echo "🔒 Aplicando permisos de seguridad de libvirt al archivo Kickstart..."
# 3. Asignación de dueños y permisos para evitar bloqueos de AppArmor/KVM
chown root:libvirt-qemu "${KS_FILE}"
chmod 644 "${KS_FILE}"

echo "🖥️  Lanzando el comando virt-install para aprovisionar la Máquina Virtual..."
# 4. Ejecución de la instalación desatendida conectada al puente br0
virt-install \
  --name ws3 \
  --memory 2048 \
  --vcpus 2 \
  --disk path="${IMAGES_DIR}/ws3.qcow2",size=40,bus=virtio \
  --os-variant ol9.0 \
  --network bridge=br0,model=virtio \
  --graphics none \
  --console pty,target_type=serial \
  --location "${ISO_FILE}" \
  --initrd-inject="${KS_FILE}" \
  --extra-args "inst.ks=file:/ol9.cfg console=ttyS0"
```

You need modify your file, hash password is good, use sed -i command to write:
Roor user

```bash
sed -i "s|HASH_ROOT='TU_HASH_DE_ROOT_AQUI'|HASH_ROOT='$(openssl passwd -6)'|" create_vm.sh
```

Carla user

```bash
sed -i "s|HASH_ROOT='TU_HASH_DE_ROOT_AQUI'|HASH_ROOT='$(openssl passwd -6)'|" create_vm.sh
```

As root add execute permission

```bash
chmod +x create_vm.sh
```

After ru the script

```bash
./create_vm.sh
```

