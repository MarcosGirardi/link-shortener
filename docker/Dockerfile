FROM node:20-bookworm

# Instalar dependencias del sistema
RUN apt-get update && apt-get install -y \
    openssh-server \
    git \
    curl \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# Configurar SSH
RUN mkdir /var/run/sshd

# Crear usuario de desarrollo con el mismo UID que tu usuario de Mac
RUN useradd -m -u 501 -s /bin/bash marcos \
    && echo "marcos:marcos" | chpasswd \
    && usermod -aG sudo marcos

# Crear directorio .ssh para el usuario
RUN mkdir -p /home/marcos/.ssh \
    && chmod 700 /home/marcos/.ssh \
    && chown marcos:marcos /home/marcos/.ssh

# Configurar SSH: deshabilitar login de root, habilitar autenticación por contraseña
RUN sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin no/' /etc/ssh/sshd_config \
    && sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config

# Directorio de trabajo
WORKDIR /workspace
RUN chown marcos:marcos /workspace

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]
