FROM node:24-alpine
COPY . /opt/
WORKDIR /opt
ARG VITE_API_URL=/api
ENV VITE_API_URL=${VITE_API_URL}
RUN npm install && npm run build
RUN apk add --no-cache apache2 apache2-proxy
COPY api-proxy.conf /etc/apache2/conf.d/api-proxy.conf
RUN rm -rf /var/www/localhost/htdocs/*
RUN cp -rf dist/* /var/www/localhost/htdocs
EXPOSE 80
ENTRYPOINT ["httpd","-D","FOREGROUND"]
