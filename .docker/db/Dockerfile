FROM mysql:8.0.34-oracle
LABEL maintainer="cesar@razektheone.com"
COPY .docker/db/my.cnf /etc/my.cnf
RUN mkdir /var/log/mysql && chmod 777 /var/log/mysql
WORKDIR /