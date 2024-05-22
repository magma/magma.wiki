# Deploying the Orchestrators v1.8

_The following is mirrored from https://wiki.jaubertnet.com/books/orchestrators/page/deploying-the-orchestrators-v18?__cf_chl_tk=6Nd6LT0F3DeKsu8zPkVp3_HNhpRYLYuKBEf8Hjnm7Oc-1716392460-0.0.1.1-1727, created by Javier Aubert_

### Notes

The next guide is meant to help you deploy the Magma core orchestrators for testing, not for production, you can base your production enviroment on this guide but you have to add the configs neccesary to have fault tolerance and the rest of things that a production enviroments is meant to have. On This guide you have to read carefully and change all the parts that are own to your configs like "*YOUR-DOMAIN*", and "*user@domain.com*" those parts needs to be replaced with your own info. Also if you have started with the *[Magma quick start](https://magma.github.io/magma/docs/basics/quick_start_guide#terminal-tab-2-start-orchestrator)* you will need to start over, as I changed certain things for example, the user to login to the NMS, the domain used on the NMS, the volume for the database, and some other things, for a more convenient management process.

### Prerequisites

First you need to have the docker and docker compose plugin installed. These commands will install the latest version of Docker engine and compose plugin.

```
# Install Docker Engine (incl. Docker Compose)
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

```

Now lets create some directories that we will be using on this installation.

```
mkdir -p /magma
mkdir -p /magma/certs
mkdir -p /magma/postgres
mkdir -p /magma/magmalte
mkdir -p /magma/docker_ssl_proxy
wget https://raw.githubusercontent.com/magma/magma/v1.8/orc8r/cloud/docker/fluentd/conf/fluent.conf -P /magma/fluentd/conf/
wget https://raw.githubusercontent.com/magma/magma/v1.8/nms/docker/docker_ssl_proxy/proxy_ssl.conf -P /magma/docker_ssl_proxy
git clone https://github.com/magma/magma.git
cd magma
git checkout v1.8
cp -R orc8r/cloud/docker/controller/ /magma/
cp -R orc8r/cloud/docker/fluentd /magma/
cp -R orc8r/cloud/docker/metrics-configs/ /magma/
cp -R nms/api /magma/magmalte/
cp -R nms/app /magma/magmalte/
cp -R nms/config /magma/magmalte/
cp -R nms/generated /magma/magmalte/
cp -R nms/scripts /magma/magmalte/
cp -R nms/server /magma/magmalte/
cp -R nms/shared /magma/magmalte/
```

Next get this script, it will help to create some of the certificates needed:

```
wget https://raw.githubusercontent.com/edaspb/Magma-Orchastrator-in-a-Docker-Swarm/master/scripts/certs.sh
chmod +x certs.sh
./certs.sh
ls -lh /magma/certs/

```

You MUST edit the script to adapt it to your own needs, info of wetheaver you want to change on it.

Then you have to create the certs for the SSL on the docker nginx reverse proxy.

```
openssl req -new -x509 -nodes -out /magma/docker_ssl_proxy/cert.pem -keyout /magma/docker_ssl_proxy/key.pem -days 365
```

Then create the certificate for the fluentd service, remember to change "YOUR-DOMAIN" by your own domain.

```
cd /magma/certs/
openssl genrsa -out fluentd.key 2048
openssl req -new -key fluentd.key -out fluentd.csr -subj "/C=NI/CN=fluentd."YOUR-DOMAIN".com"
openssl x509 -req -in fluentd.csr -CA certifier.pem -CAkey certifier.key -CAcreateserial -out fluentd.pem -days 3650 -sha256

```

### Deploying the containers

Now you can start all the containers. You can use the next docker-compose files as is if you are just deploying for testing, for production you have to change the database username and password on the files at least. But this are meant to use for tests.

In this files the database username is *db\_user*, database password is *db\_password* and the database name is *db\_name*. Change that configs with your owns.

docker-compose-controller.yml

```
version: "3.7"

services:
  controller:
    image: jaubert/controller:v1.8
    environment:
      TEST_MODE: "0"
      SERVICE_HOSTNAME: localhost
      SQL_DRIVER: postgres
      DATABASE_SOURCE: "dbname=db_name user=db_user password=db_password host=postgres sslmode=disable"
      SQL_DIALECT: psql
      SERVICE_REGISTRY_MODE: yaml
      MAGMA_PRINT_GRPC_PAYLOAD: 0
    volumes:
      - /magma/certs:/var/opt/magma/certs
      - /magma/controller/supervisord.conf:/etc/supervisor/conf.d/supervisord.conf
    links:
      - fluentd
    depends_on:
      - fluentd
    command: ["/bin/sh", "-c", "/usr/local/bin/wait-for-it.sh -s -t 30 postgres:5432 && /usr/bin/supervisord"]
    deploy:
      replicas: 1
      placement:
        constraints: [node.labels.controller == true]
  nginx:
    image: jaubert/nginx:v1.8
    ports:
      - 7443:8443/tcp   # controller GRPC port
      - 7444:8444/tcp  # Bootstrapper port
      - 9443:9443/tcp  # API/controller port
    environment:
      CONTROLLER_HOSTNAME: controller.jaubertnet.com
      PROXY_BACKENDS: controller  # Uses Docker internal DNS for controller
      TEST_MODE: "0"
      RESOLVER: "127.0.0.11"
      SERVICE_REGISTRY_MODE: yaml
      SSL_CERTIFICATE: "/var/opt/magma/certs/controller.crt"
      SSL_CERTIFICATE_KEY: "/var/opt/magma/certs/controller.key"
      SSL_CLIENT_CERTIFICATE: "/var/opt/magma/certs/certifier.pem"
    volumes:
      - /magma/certs:/var/opt/magma/certs
    deploy:
      replicas: 1
      placement:
        constraints: [node.labels.controller == true]
    depends_on:
      - controller

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.3.1
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
    ports:
      - 9200:9200
      - 9300:9300
    volumes:
      - elasticsearch:/usr/share/elasticsearch/data
    deploy:
      placement:
        constraints: [node.labels.controller == true]


  kibana:
    image: docker.elastic.co/kibana/kibana:7.3.1
    ports:
      - 5601:5601
    links:
      - elasticsearch
    deploy:
      placement:
        constraints: [node.labels.controller == true]


  fluentd:
    image: jaubert/fluentd:v1.8
    ports:
      - 24224:24224
      - 24224:24224/udp
      - 24225:24225
      - 24225:24225/udp
    volumes:
      - /magma/fluentd/conf:/fluentd/etc
      - /magma/certs:/var/opt/magma/certs
    deploy:
      placement:
        constraints: [node.labels.controller == true]

  postgres:
    image: postgres
    # Default is 64mb
    # Ref: https://stackoverflow.com/questions/30210362/how-to-increase-the-size-of-the-dev-shm-in-docker-container
    shm_size: '8192mb'
    ports:
      - "5432:5432/tcp"
    volumes:
      - /magma/postgres:/var/lib/postgresql/data
      #- pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: db_user
      POSTGRES_PASSWORD: db_password
      POSTGRES_DB: db_name
    command:
      - "postgres"
      - "-c"
      - "log_duration=true"
#      - "-c"
#      - "log_statement=all"
#    restart: always
    deploy:
      placement:
        constraints: [node.labels.controller == true]

volumes:
  elasticsearch:
  #pgdata:

```

docker-compose-nms.yml

```
version: "3.7"

services:

  magmalte:
    image: jaubert/magmalte:v1.8 ## Use your repo here
    ports:
      - "8081:8081"
    environment:
      API_CERT_FILENAME: /run/secrets/api_cert
      API_PRIVATE_KEY_FILENAME: /run/secrets/api_key
      API_HOST: ${API_HOST:-nginx:9443}
      PORT: 8081
      HOST: 0.0.0.0
      MYSQL_HOST: postgres
      MYSQL_PORT: 5432
      MYSQL_DB: db_name
      MYSQL_USER: db_user
      MYSQL_PASS: db_password
      MAPBOX_ACCESS_TOKEN: ${MAPBOX_ACCESS_TOKEN:-}
      MYSQL_DIALECT: postgres
      PUPPETEER_SKIP_DOWNLOAD: "true"
    command: "/usr/local/bin/wait-for-it.sh -s -t 30 postgres:5432 -- yarn run start:dev"
    volumes:
      - /magma/magmalte/api:/usr/src/api
      - /magma/magmalte/app:/usr/src/app
      - /magma/magmalte/config:/usr/src/config
      - /magma/magmalte/generated:/usr/src/generated
      - /magma/magmalte/scripts:/usr/src/scripts
      - /magma/magmalte/server:/usr/src/server
      - /magma/magmalte/shared:/usr/src/shared
    secrets:
      - api_cert
      - api_key
    deploy:
      placement:
        constraints: [node.labels.metrics == true]

  nginx-proxy:
    image: nginx
    ports:
      - "443:443"
    volumes:
      - /magma/docker_ssl_proxy:/etc/nginx/conf.d
    depends_on:
      - magmalte
    deploy:
      placement:
        constraints: [node.labels.metrics == true]

secrets:
  api_cert:
    file: /magma/certs/admin_operator.pem
  api_key:
    file: /magma/certs/admin_operator.key.pem

```

docker-compose-metrics.yml

```
version: "3.7"

services:
  prometheus-cache:
    image: facebookincubator/prometheus-edge-hub:1.1.0
    ports:
      - 9091:9091/tcp
      - 9092:9092/tcp
    command:
      - '-limit=500000'
      - '-grpc-port=9092'
    deploy:
      placement:
        constraints: [node.labels.metrics == true]
    restart: always
    logging:
      driver: "json-file"
      options:
        max-file: "20"
        max-size: "100m"
  prometheus:
    image: prom/prometheus:v2.20.1
    ports:
      - 9090:9090/tcp
    volumes:
      - /magma/metrics-configs:/etc/prometheus:ro
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.enable-lifecycle'
    logging:    # This part is to avoid the logs to fill the disk
      driver: "json-file"
      options:
        max-file: "20"
        max-size: "100m"
    deploy:
      placement:
        constraints: [node.labels.metrics == true]

  alertmanager:
    image: prom/alertmanager
    ports:
      - 9093:9093/tcp
    volumes:
      - /magma/metrics-configs:/etc/alertmanager:ro
    deploy:
      placement:
        constraints: [node.labels.metrics == true]

  prometheus-configurer:
    image: facebookincubator/prometheus-configurer:1.0.0
    volumes:
      - /magma/metrics-configs:/etc/configs
    command:
      - '-port=9100'
      - '-rules-dir=/etc/configs/alert_rules'
      - '-prometheusURL=prometheus:9090'
      - '-multitenant-label=networkID'
      - '-restrict-queries'
    deploy:
      placement:
        constraints: [node.labels.metrics == true]

  alertmanager-configurer:
    image: facebookincubator/alertmanager-configurer:1.0.0
    volumes:
      - /magma/metrics-configs:/etc/configs
    command:
      - '-port=9101'
      - '-alertmanager-conf=/etc/configs/alertmanager.yml'
      - '-alertmanagerURL=alertmanager:9093'
      - '-multitenant-label=networkID'
    deploy:
      placement:
        constraints: [node.labels.metrics == true]

  user-grafana:
    image: grafana/grafana:6.6.2
    volumes:
      - userGrafanaData:/var/lib/grafana
    ports:
      - 3000:3000/tcp
    environment:
      - GF_USERS_ALLOW_SIGN_UP=false
      - GF_USERS_AUTO_ASSIGN_ORG=false
      - GF_AUTH_PROXY_ENABLED=true
      - GF_AUTH_PROXY_HEADER_NAME=X-WEBAUTH-USER
      - GF_AUTH_PROXY_HEADER_PROPERTY=username
      - GF_AUTH_PROXY_AUTO_SIGN_UP=false
      - GF_SERVER_ROOT_URL=/grafana
    deploy:
      placement:
        constraints: [node.labels.metrics == true]

volumes:
  userGrafanaData:

```

You can now do docker compose -f docker-compose-controller.yml up -d, docker compose -f docker-compose-metrics.yml up -d.

You must create the certs for the NMS. For that you can enter to the controller container and create the admin certificate. To do that you can use "docker ps --format '{{.Names}}'" to display the containers names. Then enter in the controller container and execute the certs commands.

```
docker ps --format '{{.Names}}' # DISPLAYS CONTAINERS NAMES
docker exec -it magma-controller-1 bash # ENTER TO THE CONTAINER THIS SHOULD BE THE NAME IF THE COMPOSE FILES ARE IN /MAGMA/
#### FROM HERE THIS COMMANDS ARE TO CREATE THE CERTS####
envdir /var/opt/magma/envdir /var/opt/magma/bin/accessc add-admin -duration 3650 -cert /var/opt/magma/bin/admin_operator admin_operator
openssl pkcs12 -export -out /var/opt/magma/bin/admin_operator.pfx -inkey /var/opt/magma/bin/admin_operator.key.pem -in /var/opt/magma/bin/admin_operator.pem
## THIS WILL REQUEST A PASSWORD, YOU CAN SET UP A PASSWORD OR JUST PRESS ENTER TWICE.
#### ENDING CREATING THE CERTS ####
#### EXIT THE CONTAINER ####
exit
#### NOW COPY THE CERTS TO THE /magma/certs/ folder ####
docker cp magma-controller-1:/var/opt/magma/bin/admin_operator.key.pem /magma/certs/admin_operator.key.pem
docker cp magma-controller-1:/var/opt/magma/bin/admin_operator.pem /magma/certs/admin_operator.pem
docker cp magma-controller-1:/var/opt/magma/bin/admin_operator.pfx /magma/certs/admin_operator.pfx

```

Now you need to modify the file config for the nginx ssl proxy, because the syntax has changed, so if you pull the latest docker container from nginx the ssl proxy will not run without [this](https://github.com/magma/magma/pull/15215/files) change, more details on [this](https://github.com/magma/magma/pull/15215) pull from Magma Github.

<img width="608" alt="image" src="https://github.com/magma/magma/assets/111581/756064d6-8437-481a-ad7f-6048e31d6696">

[![image.png](https://wiki.jaubertnet.com/uploads/images/gallery/2023-06/scaled-1680-/v2U5i0oyDzPSMR5y-image.png)](https://wiki.jaubertnet.com/uploads/images/gallery/2023-06/v2U5i0oyDzPSMR5y-image.png)

Now the certs are created you can rise the nms containers, use , docker compose -f docker-compose-nms.yml up -d. And proceed to enter the NMS container and create de master user.

```
docker ps --format '{{.Names}}' # DISPLAYS CONTAINERS NAMES
docker exec -it magma-magmalte-1 bash # ENTER TO THE CONTAINER
#### CREATE ADMIN USER ####
yarn migrate
yarn setAdminPassword host user@domain.com supersecretpassword
exit
```

Now you can log to your site, use *https://host.yourdomain.com*

**Note:** comments, suggestions or questions you can reachme at ingaubert@gmail.com