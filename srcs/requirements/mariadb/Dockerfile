FROM debian:bookworm

RUN apt-get update && apt-get upgrade -y 
RUN apt-get install mariadb-server -y
RUN rm -rf var/lib/apt/lists/*

COPY ./conf/50-server.cnf etc/mysql/mariadb.conf.d/50-server.cnf
COPY ./tools/init_mariadb.sh /usr/local/bin/

EXPOSE 3306

CMD [ "mysqld" ]

RUN chmod +x /usr/local/bin/*.sh

ENTRYPOINT [ "/usr/local/bin/init_mariadb.sh" ]