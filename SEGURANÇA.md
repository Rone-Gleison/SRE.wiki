# HARDENING

## HARDENING | FS
HIDEPID=2
```python
proc  /proc proc rw,nosuid,nodev,noexec,relatime,hidepid=2 0 0
tmpfs /dev/shm tmpfs defaults,nodev,nosuid,noexec 0 0
```
## HARDENING | GRUB

Gerar o hash da senha:
```
grub-mkpasswd-pbkdf2
```
Criar arquivo /etc/grub.d/01_password com permissão 0755 e adicione o conteúdo, com:

```
#!/bin/sh
set -e
cat << EOF
set superusers=""root""
password_pbkdf2 root SUBSTITUIR_PELO_HASH_GERADO
EOF
```

Aplicar as alterações:

```
update-grub2
```