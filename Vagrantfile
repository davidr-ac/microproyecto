Vagrant.configure("2") do |config|

  config.vm.box = "bento/ubuntu-22.04"

  # =========================
  # WEB1 - Consul Server
  # =========================
  config.vm.define "web1" do |web1|
    web1.vm.hostname = "web1"
    web1.vm.network "private_network", ip: "192.168.56.11"

    web1.vm.provision "shell", privileged: true, inline: <<-SHELL
      apt update
      apt install -y curl unzip nodejs npm

      # Instalar Consul
      wget -q https://releases.hashicorp.com/consul/1.17.0/consul_1.17.0_linux_amd64.zip
      unzip -o consul_1.17.0_linux_amd64.zip
      mv consul /usr/local/bin/

      mkdir -p /opt/consul
      mkdir -p /etc/consul.d
      mkdir -p /home/vagrant/app

      # Crear aplicación Node
      cat <<EOF > /home/vagrant/app/app.js
const http = require('http');
const server = http.createServer((req, res) => {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('web1\\n');
});
server.listen(3000);
EOF

      # Servicio Node
      cat <<EOF > /etc/systemd/system/web.service
[Unit]
Description=Node Web Service
After=network.target

[Service]
ExecStart=/usr/bin/node /home/vagrant/app/app.js
Restart=always
User=vagrant
Environment=PATH=/usr/bin:/usr/local/bin
WorkingDirectory=/home/vagrant/app

[Install]
WantedBy=multi-user.target
EOF

      # Configuración Consul
      cat <<EOF > /etc/consul.d/web.json
{
  "service": {
    "name": "web",
    "port": 3000,
    "check": {
      "http": "http://localhost:3000",
      "interval": "10s"
    }
  }
}
EOF

      # Servicio Consul
      cat <<EOF > /etc/systemd/system/consul.service
[Unit]
Description=Consul Agent
After=network.target

[Service]
ExecStart=/usr/local/bin/consul agent -server -bootstrap-expect=1 -node=web1 -data-dir=/opt/consul -bind=192.168.56.11 -client=0.0.0.0 -config-dir=/etc/consul.d
Restart=always

[Install]
WantedBy=multi-user.target
EOF

      systemctl daemon-reload
      systemctl enable web
      systemctl enable consul
      systemctl start web
      systemctl start consul
    SHELL
  end


  # =========================
  # WEB2 - Consul Client
  # =========================
  config.vm.define "web2" do |web2|
    web2.vm.hostname = "web2"
    web2.vm.network "private_network", ip: "192.168.56.12"

    web2.vm.provision "shell", privileged: true, inline: <<-SHELL
      apt update
      apt install -y curl unzip nodejs npm

      wget -q https://releases.hashicorp.com/consul/1.17.0/consul_1.17.0_linux_amd64.zip
      unzip -o consul_1.17.0_linux_amd64.zip
      mv consul /usr/local/bin/

      mkdir -p /opt/consul
      mkdir -p /etc/consul.d
      mkdir -p /home/vagrant/app

      cat <<EOF > /home/vagrant/app/app.js
const http = require('http');
const server = http.createServer((req, res) => {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('web2\\n');
});
server.listen(3000);
EOF

      cat <<EOF > /etc/systemd/system/web.service
[Unit]
Description=Node Web Service
After=network.target

[Service]
ExecStart=/usr/bin/node /home/vagrant/app/app.js
Restart=always
User=vagrant
Environment=PATH=/usr/bin:/usr/local/bin
WorkingDirectory=/home/vagrant/app

[Install]
WantedBy=multi-user.target
EOF

      cat <<EOF > /etc/consul.d/web.json
{
  "service": {
    "name": "web",
    "port": 3000,
    "check": {
      "http": "http://localhost:3000",
      "interval": "10s"
    }
  }
}
EOF

      cat <<EOF > /etc/systemd/system/consul.service
[Unit]
Description=Consul Agent
After=network.target

[Service]
ExecStart=/usr/local/bin/consul agent -node=web2 -data-dir=/opt/consul -bind=192.168.56.12 -client=0.0.0.0 -retry-join=192.168.56.11 -config-dir=/etc/consul.d
Restart=always

[Install]
WantedBy=multi-user.target
EOF

      systemctl daemon-reload
      systemctl enable web
      systemctl enable consul
      systemctl start web
      systemctl start consul
    SHELL
  end


  # =========================
  # HAPROXY
  # =========================
  config.vm.define "haproxy" do |haproxy|
    haproxy.vm.hostname = "haproxy"
    haproxy.vm.network "private_network", ip: "192.168.56.10"
    haproxy.vm.network "forwarded_port", guest: 80, host: 8080
    haproxy.vm.network "forwarded_port", guest: 8404, host: 8404

    haproxy.vm.provision "shell", privileged: true, inline: <<-SHELL
      apt update
      apt install -y haproxy

      cat <<EOF > /etc/haproxy/haproxy.cfg
global
    daemon
    maxconn 256

defaults
    mode http
    option httpclose
    timeout connect 5s
    timeout client  50s
    timeout server  50s

frontend http_front
    bind *:80
    default_backend web_back

backend web_back
    balance roundrobin
    server web1 192.168.56.11:3000 check
    server web2 192.168.56.12:3000 check

listen stats
    bind *:8404
    stats enable
    stats uri /
EOF

      systemctl restart haproxy
    SHELL
  end

end