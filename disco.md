# GERENCIAMENTO DE DISCO

> Ao criar/estender Volume Físico (PV) ou Grupo de Volumes (VG) substituir o **X**  pelo valor correspondente {.is-warning}

## LISTAR DISCOS

Os disco estarão com prefixo **sd** e sequenciado por ordem alfabética,  conforme saída do comando lsblk, onde exibe os discos: **sda****,** **sdb****,** e  **sdc**:

Execute o comando:# lsblk
```python

NAME                  MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINT
sda                     8:0    0   60G  0 disk
├─sda1                  8:1    0    1G  0 part  /boot/efi
├─sda2                  8:2    0    1G  0 part  /boot
└─sda3                  8:3    0   39G  0 part
  ├─vg0-root          252:0    0    1G  0 lvm   /
  ├─vg0-swap          252:1    0    2G  0 lvm   [SWAP]
  ├─vg0-usr           252:2    0    4G  0 lvm   /usr
  ├─vg0-tmp           252:4    0  512M  0 lvm   /tmp
  ├─vg0-var_tmp       252:5    0  512M  0 lvm   /var/tmp
  ├─vg0-var_log       252:6    0    7G  0 lvm   /var/log
  ├─vg0-opt           252:7    0   10G  0 lvm   /opt
  ├─vg0-var_log_audit 252:9    0    2G  0 lvm   /var/log/audit
  ├─vg0-home          252:10   0    5G  0 lvm   /home
  └─vg0-var           252:11   0    7G  0 lvm   /var
sdb                     8:32   0   50G  0 disk
└─vg1-data            252:3    0   50G  0 lvm
sdc                     8:16   0   10G  0 disk
sr0                    11:0    1 1024M  0 rom
```
### REESCAN SCSI 

Reescaneamento e detecção de dispositivos SCSI, em situações onde aumento do disco pelo Vcenter não exibe instanteneamente.

Primeiro: descobrir qual é o identificador SCSI associado ao disco /dev/sdc

```
lsblk -S
```
saida:

```
NAME HCTL       TYPE VENDOR   MODEL                               REV 
sda  2:0:0:0    disk VMware   Virtual disk                        2.0
sdb  2:0:2:0    disk VMware   Virtual disk                        2.0
sdc  3:0:0:0    disk VMware   Virtual disk                        2.0
sdd  3:0:1:0    disk VMware   Virtual disk                        2.0
sde  4:0:0:0    disk VMware   Virtual disk                        2.0

```
- Colete na coluna HCTL o valor correspondente ao disco que irá fzr o rescan.

Segundo: Forçar um reescaneamento (rescan) do dispositivo SCSI específico 3:0:0:0

```
echo 1 > /sys/class/scsi_device/3:0:0:0/device/rescan
```
### LISTAR GRUPOS DE VOLUMES (VG)

Os Volumes Lógicos (VG) estarão com prefixo **VG** e seguido de sequencia numérica,  conforme saída do comando vgs, onde exibe os VGs: **vg0****,** **vg1****,** e  **vg2**:

```python
Execute o comando:# vgs
  VG  #PV #LV #SN Attr   VSize   VFree
  vg0   1  10   0 wz--n-  39.00g 4.00m
  vg1   1   1   0 wz--n- <50.00g    0
  vg2   1   1   0 wz--n- <10.00g    0
```

## CRIAR LVM- XFS | EXT4

```python
1- Indentificar a nova partição (letra) disponivel:# lsblk
2- Criar Volume Físico:# pvcreate /dev/sdX
3- Listar os VG's para seguir sequencia:vgs
4- Criar VG com base no item 3:# vgcreate vgY /dev/sdX
5- Criar Volume Lógico igual diretório:# lvcreate -l +100%FREE -n nome_lvm vgY
6- Formatar o Volume Lógico, neste ex. usado o XFS:# mkfs.xfs /dev/vg1/nome_lvm
```

## CRIAR LVM COM LUKS

```python
1- Indentificar a nova partição (letra) disponivel:# lsblk
2- Criar Volume Físico:# pvcreate /dev/sdX
3- Listar os VG's para seguir sequencia:vgs
4- Criar VG com base no item 3:# vgcreate vgY /dev/sdX
5- Criar Volume Lógico igual diretório:# lvcreate -l +100%FREE -n nome_lvm vgY
6- Instalar/Habilitar o Luks:# dnf install cryptsetup
7-  Criar o label criptografado:# cryptsetup luksFormat /dev/mapper/vg1-data 
8- Descriptografar o label:# cryptsetup luksOpen /dev/mapper/vg1-data data
9- Formatar o label para montagem:# mkfs.xfs /dev/mapper/data
10- Montar a partição:# mount /dev/mapper/data /data
```

### Montagem Automática

```python
1- Criar arquivo com senha criptografada e permissão de leitura somente para o root:
# dd if=/dev/urandom of=/root/.crypt bs=4096 count=1
# cryptsetup luksAddKey /dev/mapper/vg1-data /root/.crypt
#chmod 0400 /root/.crypt
2- Inserir  ao /etc/crypttab:
#data    /dev/mapper/vg1-data    /root/.crypt     luks
3- Inserir ao /etc/fstab:
#/dev/mapper/data                            /data          xfs  rw,nosuid,nodev,noexec      0 0
```

### Montagem Manual

```python
Liberar criptografia manualmente utilizando senha:
# cryptsetup luksOpen /dev/mapper/vg1-data data
# mount /dev/mapper/data /data
```

## ESTENDER LVM EXT4 | XFS

### UTILIZANDO NOVO DISCO

```python
1- Indentificar a nova partição (letra) disponivel:# lsblk
2- Criar Volume Físico, substituindo o x pela letra do passo 1:# pvcreate /dev/sdb
3- Estender VG:# vgextend vg0 /dev/sdb
4- Estender LVM:# lvextend -l +100%FREE /dev/mapper/vg0-var (vg0-var como exemplo)
5- Apresente o novo volume:
  - Sistema XFS# xfs_growfs /dev/mapper/vg0-var
  - Sistema EXT4# resize2fs /dev/mapper/vg0-var
  - Sistema BTRFS# btrfs filesystem resize max <ponto_de_montagem>
  
6- Aplicar se a etapa 5 não funcionar. altere o valor do x conforme o recurso desejado.
  - lvextend -r -L +1G /dev/mapper/vg1-data
```

### UTILIZANDO DISCO EXISTENTE ESTENDIDO

```python
1- Estenda o Volume Fisico:# pvresize /dev/sdb
2- Verificar se teve alteração no volume:# pvs
3- Estenda o LVM:#  lvresize -l +100%FREE /dev/mapper/vg1-data
4- Apresente o novo volume:
  - Sistema XFS# xfs_growfs /dev/mapper/vg1-data
  - Sistema EXT4# resize2fs /dev/mapper/vg1-data
  - Sistema BTRFS# btrfs filesystem resize max <ponto_de_montagem>
```

## ESTENDER LVM COM LUKS2

### UTILIZANDO NOVO DISCO

```python
1- Indentificar a nova partição (letra) disponivel:# lsblk
2- Criar Volume Físico, substituindo o x pela letra do passo 1:# pvcreate /dev/sdb
3- Estender VG:# vgextend vg1 /dev/sdb
4- Estender LVM:# lvextend -l +100%FREE /dev/mapper/vg1-data (vg1-data como exemplo)
5- Estenda o label# cryptsetup resize /dev/mapper/data - (irá solicitar senha)
6- Apresente o novo volume do label:
 - SISTEMA XFS# xfs_growfs /dev/mapper/data
 - SISTEMA EXT4# resize2fs /dev/mapper/data
 - Sistema BTRFS# btrfs filesystem resize max <ponto_de_montagem>
```

### UTILIZANDO DISCO EXISTENTE CRIPTOGRAFADO (LUKS)

```python
1- Estenda o Volume Fisico:# pvresize /dev/sdb (sdb como ex.)
2- Verificar se teve alteração no volume:# pvs
3- Estenda o LVM:#  lvresize -l +100%FREE /dev/mapper/vg1-data (vg1 como ex.)
4- Estenda o label# cryptsetup resize /dev/mapper/data - (irá solicitar senha)
5- Apresente o novo volume do label:
  - SISTEMA XFS# xfs_growfs /dev/mapper/data
  - SISTEMA EXT4# resize2fs /dev/mapper/data
  - Sistema BTRFS# btrfs filesystem resize max <ponto_de_montagem>
```

## ESTENDER PARTIÇÃO

```python
Acessar sda:# parted /dev/sda
Estenda a partição do LV:# resizepart 3 100%
Depois siga com a instrução para estender o LV

```

## DELETAR LVM | LUKS
OBS: Esse procedimento irá deletar todos os dados no volume:
```python
Desmonte o volume do diretorio correspondente:# umount /nome/diretorio
Localize o LV para exlusão:# lvs
Parar LUKS se tiver habilitado:# cryptsetup luksClose nome_label
Exclua o LV correspondete:# lvremove /dev/mapper/nome_lv
Localize o VG para exlusão:# vgs
Desative o VG correspondente:# vgchange -an nome-vg
Exclua o VG correspondente:# vgremove nome-vg
Exclua o PV correpondente:# pvremove /dev/sdX
Exclua o apontamenot no fstab: vim /etc/fstab

```
