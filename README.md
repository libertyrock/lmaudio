# libertyrock lmaudio utilidades
utilidades audio en debian/ubuntu

### 1. Crear el directorio de claves y descargar la firma GPG
>sudo install -m 0755 -d /etc/apt/keyrings

>curl -fsSL [https://libertyrock.github.io/lmaudio/lmaudio.gpg](https://libertyrock.github.io/lmaudio/lmaudio.gpg) | sudo tee /etc/apt/keyrings/lmaudio.gpg > /dev/null

>sudo chmod a+r /etc/apt/keyrings/lmaudio.gpg

### 2. Añadir el repositorio a las fuentes de APT
>echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/lmaudio.gpg] [https://libertyrock.github.io/lmaudio](https://libertyrock.github.io/lmaudio) stable main" | sudo tee /etc/apt/sources.list.d/lmaudio.list > /dev/null

### 3. Actualizar catálogo e instalar el paquete
>sudo apt update && sudo apt install -y lmaudio
