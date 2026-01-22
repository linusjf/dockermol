FROM diamol/node:2e

CMD ["node", "/web-ping/app.js"]

ENV TARGET="linusfernandes.com" \
    METHOD="HEAD" \
    INTERVAL="3000"

WORKDIR /web-ping
COPY app.js .
