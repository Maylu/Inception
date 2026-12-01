FROM debian:trixie

RUN apt-get update && apt-get install -y nginx
RUN apt-get update && apt-get install -y openssl
RUN rm -rf var/lib/apt/lists/*

COPY ./conf/nginx.conf /etc/nginx/nginx.conf
COPY ./tools/ssl_config.sh /usr/local/bin/

RUN mkdir -p /etc/nginx/ssl

EXPOSE 443

CMD [ "nginx", "-g", "daemon off;" ]

RUN chmod +x /usr/local/bin/*.sh

ENTRYPOINT [ "/usr/local/bin/ssl_config.sh" ]