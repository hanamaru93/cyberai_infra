FROM debian:13

ENV DEBIAN_FRONTEND=noninteractive

RUN apt update && apt install -y \
    python3 python3-pip \
    zabbix-agent2 \
    git \
    openssh-server \
    supervisor \
 && git clone https://github.com/AbelPhilippe/ASLM.git /opt/app/ \
 && mkdir /var/run/sshd \
 && rm -rf /var/lib/apt/list/*

 RUN useradd -m -s /bin/bash appuser && \
    echo "appuser:changeme" | chpasswd

WORKDIR /opt/app

RUN python3 -m venv venv && source venv/bin/activate
RUN pip3 install -r requirements.txt

COPY zabbix /etc/zabbix/
COPY supervisord.conf /etc/supervisor/conf.d/supervisord.conf
COPY entrypoint.sh /entrypoint.sh

RUN chmod +x /entrypoint.sh

EXPOSE 8000 22

ENTRYPOINT [ "entrypoint.sh" ]