
1. Generate your API server stubs. The example below generates server stubs written in Python with Flask. The server stubs are written to `server-stubs.zip`. 

    ```bash
    curl -X \
      POST -H "content-type:application/json" \
      -o server-stubs.zip \
      -d '{"swaggerUrl":"https://github.com/crunch-time/api/blob/main/specs/external-api.json"}' \
      https://generator.swagger.io/api/gen/servers/python-flask
    ```

    You can create server stubs in other languages by replacing `python-flask` with one of the supported languages: 

    ada-server, aspnetcore, erlang-server, finch, go-server, haskell, inflector, java-pkmst, java-play-framework, java-vertx, jaxrs, jaxrs-cxf, jaxrs-cxf-cdi, jaxrs-resteasy, jaxrs-resteasy-eap, jaxrs-spec, kotlin-server, lumen, msf4j, nancyfx, nodejs-server, php-silex, php-symfony, pistache-server, python-flask, rails5, restbed, rust-server, scala-lagom-server, scalatra, sinatra, slim, spring, undertow, ze-ph.

1. Implement your server stubs. The [Swagger UI docs](https://crunch-time.github.io/api/index.html) show the API paths you will need to implement, and the relevant data models with descriptions. 
1. TODO: Host the server stubs. 
1. TODO: Host the CrunchTime app (General guidance for Azure, AWS, and VM's)
1. TODO: Configure the CrunchTime app (table with config name and description)
