FROM node:12.14-alpine AS build

RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app

COPY *.json /usr/src/app/
RUN npm install

COPY . /usr/src/app
ARG BUILD_TYPE
COPY .env /usr/src/app/.env
RUN npm run build

FROM node:20-alpine3.21

ENV HOST=0.0.0.0
ENV DOCKERIZE_VERSION=v0.6.0

RUN apk update \
  && apk add --no-cache supervisor curl ca-certificates \
  && wget -O /etc/apk/keys/nginx_signing.rsa.pub https://nginx.org/keys/nginx_signing.rsa.pub \
  && echo "https://nginx.org/packages/mainline/alpine/v3.21/main" >> /etc/apk/repositories \
  && apk add --no-cache nginx \
  && wget https://github.com/jwilder/dockerize/releases/download/$DOCKERIZE_VERSION/dockerize-alpine-linux-amd64-$DOCKERIZE_VERSION.tar.gz \
  && tar -C /usr/local/bin -xzvf dockerize-alpine-linux-amd64-$DOCKERIZE_VERSION.tar.gz \
  && rm dockerize-alpine-linux-amd64-$DOCKERIZE_VERSION.tar.gz

RUN mkdir -p /usr/src/app /var/www /var/log/supervisor /etc/nginx/sites-available /etc/nginx/sites-enabled \
  && chown -R nginx:nginx /var/www

COPY --from=build /usr/src/app /usr/src/app
COPY rootfs/etc/nginx/sites-enabled/default.conf /etc/nginx/conf.d/default.conf
COPY rootfs/etc/supervisord.conf /etc/supervisord.conf

RUN sed -i '/^user=root/d' /etc/supervisord.conf \
    && sed -i 's#^pid .*#pid /run/nginx/nginx.pid;#' /etc/nginx/nginx.conf

RUN mkdir -p /run/nginx \
    && mkdir -p /var/cache/nginx/client_temp /var/cache/nginx/proxy_temp /var/cache/nginx/fastcgi_temp /var/cache/nginx/uwsgi_temp /var/cache/nginx/scgi_temp \
    && chown -R nginx:nginx /var/cache/nginx /run/nginx /var/log/nginx \
    && touch /var/log/nginx/error.log \
    && chown nginx:nginx /var/log/nginx/error.log

USER nginx

EXPOSE 80 443

ENTRYPOINT ["dockerize", "-stdout", "/var/log/nginx/error.log", "-stdout", "/dev/stderr", "-poll"]
CMD ["/usr/bin/supervisord", "-n", "-c", "/etc/supervisord.conf"]
