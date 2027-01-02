# libertyrock lmaudio utilidades
utilidades audio en debian/ubuntu

# 1. Repositorio lmaudio

### A. Crear el directorio de claves y descargar la firma GPG
```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

```bash
curl -fsSL https://libertyrock.github.io/lmaudio/lmaudio.gpg | sudo tee /etc/apt/keyrings/lmaudio.gpg > /dev/null
```

```bash
sudo chmod a+r /etc/apt/keyrings/lmaudio.gpg
```

### B. Añadir el repositorio a las fuentes de APT
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/lmaudio.gpg] https://libertyrock.github.io/lmaudio stable main" | sudo tee /etc/apt/sources.list.d/lmaudio.list > /dev/null
```

### C. Actualizar catálogo e instalar el paquete
```bash
sudo apt update && sudo apt install -y lmaudio
```

# 2. Extras lmaudio
En releases puedes encontrar el paquete de extras: vst, vst3, sounds, sfz, ir, nam
