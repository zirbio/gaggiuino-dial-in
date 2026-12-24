# Proxy de GLP para Grok

Publica el MCP oficial de [GLP](https://github.com/mxkissnr/gaggiuino-local-profiler) (3.12.0 o
posterior) para un asistente remoto como Grok. Es solo configuración de nginx: expone una única ruta
con clave, `/<clave>/mcp`, añade el token de GLP y responde 404 a todo lo demás.

Las instrucciones para el asistente están en [`grok/`](../../grok/).

## Despliegue

El proxy va en la red Docker de GLP (`glp-net`):

```bash
source ~/.config/shell/secrets.env   # GLP_TOKEN y GLP_GROK_MCP_KEY
export GLP_TOKEN GLP_GROK_MCP_KEY
DIR="<ruta del repo>/tools/glp-grok-proxy"

docker run -d --name glp-grok-proxy --restart unless-stopped --network glp-net \
  -p 127.0.0.1:8100:8100 -e NGINX_ENVSUBST_FILTER='^GLP_' -e GLP_TOKEN -e GLP_GROK_MCP_KEY \
  -v "$DIR/nginx.conf.template:/etc/nginx/templates/default.conf.template:ro" nginx:1.29-alpine
```

Un nodo propio de Tailscale (contenedor `glp-grok-ts`, en la misma red) lo publica con Funnel en el
puerto 443 hacia `http://glp-grok-proxy:8100`. No actives Funnel en el nodo del propio ordenador:
publica su nombre en el DNS público.

Conector en grok.com: `https://<host>.ts.net/<clave>/mcp`. Para cortar el acceso:
`docker stop glp-grok-ts`.
