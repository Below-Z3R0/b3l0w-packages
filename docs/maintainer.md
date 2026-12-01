# Publicar paquetes en b3l0w-packages

Este documento es para quien publica. El usuario solo necesita `## Consumirlo`
del [README](../README.md).

## La regla

Los paquetes se firman en la máquina del mantenedor. El CI de cada repo
construye el `.pkg.tar.zst` y lo deja en un release, pero **la firma no se hace
en CI**: la clave privada nunca sale de `~/.gnupg-b3l0w`.

## Publicar

```bash
# en la maquina del mantenedor
export GNUPGHOME="$HOME/.gnupg-b3l0w"
repo-add --sign x86_64/b3l0w.db.tar.gz x86_64/*.pkg.tar.zst
git add -A && git commit -m "paquetes: <release>" && git push
```

`repo-add --sign` agrega el paquete a la base, recalcula el índice y firma la
base con la clave. Cada `.pkg.tar.zst` tiene que tener su `.sig` al lado.

## Verificar antes de pushear

```bash
# la base y cada paquete
gpg --verify x86_64/b3l0w.db.tar.gz.sig x86_64/b3l0w.db.tar.gz
for f in x86_64/*.pkg.tar.zst; do gpg --verify "$f.sig" "$f" || echo "SIN FIRMA: $f"; done
# que el cliente lo vea igual
pacman -Sy --config /etc/pacman.conf
pacman -Si <paquete>
```

## Symlinks de la base

`repo-add` deja `b3l0w.db` y `b3l0w.files` como symlinks a `.tar.gz`. Este repo
se sirve por `raw.githubusercontent`, que **no sigue symlinks**: pacman
recibiría el texto del enlace. `repo-publish.sh` del repo `Manteiner` los
reemplaza por copias reales antes del commit.

## Errores comunes

| Síntoma | Causa |
|---|---|
| `SIN FIRMA` en `b3l0w doctor` | falta el `.sig` del paquete o de la base |
| pacman no ve paquetes nuevos | se pusheó el symlink en vez de la copia real |
| `invalid or corrupted package` | el paquete se subió pero la base no se regeneró |
