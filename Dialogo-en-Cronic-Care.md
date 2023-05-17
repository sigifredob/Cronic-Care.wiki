Ejemplo de documentación con un diagrama de secuencia
 

```mermaid
sequenceDiagram
    par Hernan Carlos
        Hernan->>Carlos: Favor ayudar a Cristian
    and Hernan a Wilfredo
        Hernan->>Wilfredo: Quiero esto para hoy
        par Cristian a Benjamin
            Cristian->>Benjamin: ¿Podemos hacer esto para hoy?
        and Cristian a Sigifredo
            Cristian->>Sigifredo: ¿Puedes ayudarnos hoy?
        end
    end
```