# Búsqueda automática de vacantes — Dirección automotriz (distribuidores)

Se ejecuta 3 veces al día (hora de Ciudad de México): **7:41**, **13:41** y **17:41**.
Cada ejecución busca vacantes nuevas, las registra en `vacantes.json` y te avisa
para que decidas si postulamos o no.

## Puestos objetivo
- Gerente General (agencia / concesionaria / distribuidor automotriz)
- Director General automotriz
- Director Comercial automotriz
- Director de Operaciones / Director de Grupo automotriz (si es en distribuidor)

## Filtro obligatorio
Solo **distribuidores / agencias / concesionarias / grupos automotrices** que venden autos
(Nissan, Chevrolet, Toyota, KIA, VW, MG, BYD, etc.).
Se **descartan**: armadoras/plantas, autopartes, refaccionarias, talleres, logística,
llantas, aseguradoras, financieras y puestos de nivel menor (gerente de ventas,
gerente de piso, asesor, jefe de taller, etc.).

## Fuentes
| Fuente | Cómo se consulta |
|---|---|
| LinkedIn | búsqueda web `site:linkedin.com/jobs` |
| OCC Mundial | búsqueda web `site:occ.com.mx` |
| Computrabajo | búsqueda web `site:mx.computrabajo.com` |
| Indeed | búsqueda web `site:mx.indeed.com` |

Los portales bloquean robots, así que la búsqueda se hace con buscador web y se
verifica cada enlace cuando es posible. La postulación final requiere tu sesión
en cada portal: yo preparo el mensaje/carta y te dejo el enlace directo.

## Prioridad geográfica
1. Estado de México (Tlalnepantla, Naucalpan, Atizapán, Cuautitlán) y CDMX
2. Resto del país (se reporta aparte)

## Cómo responder a un aviso
En la sesión del aviso responde, por ejemplo:
- `Postula 1 y 3` → marco como "postular", preparo carta de presentación y pasos.
- `Descarta 2` → marco como "descartada" y no vuelve a aparecer.
- `Después 4` → queda "pendiente" y se vuelve a mostrar en el siguiente aviso.

## Registro
`vacantes.json` guarda cada vacante vista (id, puesto, empresa, ubicación, fuente,
url, fecha_detectada, estado: nueva | pendiente | postular | postulada | descartada)
para no repetir avisos.
