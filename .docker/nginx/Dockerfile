FROM nginx:1.22-alpine
LABEL maintainer="cesar@razektheone.com"
ENV TZ=America/Mexico_City
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone
RUN rm -f /etc/nginx/conf.d/default.conf
COPY .docker/nginx/nginx.conf /etc/nginx/conf.d/default.conf
RUN ["mkdir", "-p", "/var/www/app"]
RUN chown -R root:nginx /var/www/app
WORKDIR /var/www/app
ENTRYPOINT ["nginx", "-g", "daemon off;"]