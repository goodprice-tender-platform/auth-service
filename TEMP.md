curl -X PUT http://localhost:9180/apisix/admin/routes/users \
 -H "X-API-KEY: supersecret" \
 -d '{
"uri": "/users/_",
"name": "users route",
"plugins": {
"openid-connect": {
"client_id": "web",
"client_secret": "web-secret",
"discovery": "http://hydra:4444/.well-known/openid-configuration",
"bearer_only": true,
"introspection_endpoint": "http://hydra:4445/admin/oauth2/introspect",
"required_scopes": []
},
"proxy-rewrite": {
"regex_uri": ["^/users/?(._)", "/$1"]
}
},
"upstream": {
"type": "roundrobin",
"nodes": {
"users:8080": 1
}
}
}'
