FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    openssh-server sudo python3 \
    sysvinit-utils procps iproute2 net-tools curl \
    && apt-get clean

RUN mkdir /var/run/sshd

RUN useradd -m ansible && echo "ansible:ansible" | chpasswd && \
    usermod -aG sudo ansible && \
    echo "ansible ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

CMD ["/usr/sbin/sshd", "-D"]
