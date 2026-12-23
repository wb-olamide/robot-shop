FROM node:22

ENV INSTANA_AUTO_PROFILE true

EXPOSE 8080

WORKDIR /opt/server

COPY package.json package-lock.json /opt/server/

RUN npm ci --omit=dev

COPY server.js tracing.js /opt/server/

CMD ["node", "server.js"]

