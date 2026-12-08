# Descrición

Emprega este arquivo para describir os cambios do teu proxecto.

Utiliza o formato en markdown coas marcas básicas que aparcen no seguinte exemplo:

# Título principal
## Subtítulo

Texto normal con **negriña** e *cursiva*.

- Lista 1
- Lista 2

[Ligazón](https://exemplo.com)


```csharp
using UnityEngine;

public class OlaMundo : MonoBehaviour
{
    void Start()
    {
        Debug.Log("Ola, mundo desde C#!");
    }
}

```

## Cambios na tarefa

- Definimos a nova zona (barracóns) e engadimos un novo waypoint (WP009).

- Engadimos un link entre as zonas de ruinas e rocha (elemento 11 en Links).

- Engadimos links do novo waypoint (WP009) cos waypoints 2, 6 e 7 (elementos 12, 13 e 14 respectivamente de Links).

- Engadimos un novo botón no canvas para poder executar a navegación á nova zona.

- Engadimos o método de navegación á nova zona no script "TanksWaypointsFollow": GotoBunkhouses().

- Asignamos ao novo botón o novo método.
