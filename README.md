# Calculadora de Punto de Equilibrio — Prospección B2B

Herramienta standalone (un solo archivo HTML, sin dependencias) para modelar cuándo una campaña de prospección B2B recupera su inversión mensual. Compara dos escenarios de precio de suscripción y proyecta el flujo de caja mes a mes.

![Vista general](screenshots/overview.png)

![Gráfico y resumen](screenshots/chart.png)

## Uso

Descarga `index.html` y ábrelo en cualquier navegador. No requiere servidor ni instalación.

## Variables de entrada

### Prospección
| Variable | Tipo | Rango | Default |
|---|---|---|---|
| Leads contactados / mes | Slider | 10 – 200 | 55 |
| Tasa de respuesta positiva | Slider | 1 – 20% | 5% |
| Tasa de cierre sobre reuniones | Slider | 5 – 50% | 25% |
| Mes en que entra el 1er cliente | Slider | 1 – 6 | Mes 2 |

### Rango de cierre mensual
| Variable | Tipo | Default |
|---|---|---|
| Mínimo de clientes nuevos / mes | Número | 1 |
| Máximo de clientes nuevos / mes | Número | 3 |

### Financieras
| Variable | Tipo | Default |
|---|---|---|
| Precio suscripción — Escenario A | Texto (COP) | $429.000 |
| Precio suscripción — Escenario B | Texto (COP) | $249.000 |
| Costo mensual del proyecto | Texto (COP) | $3.420.000 |
| Meses a proyectar | Número | 12 |

## Outputs

- **Embudo de conversión** — diagnóstico en tiempo real de si la combinación leads/respuesta/cierre es suficiente para ≥1 cliente/mes; muestra los mínimos requeridos para cada variable.
- **Punto de equilibrio** — mes exacto (optimista y pesimista) en que el flujo de caja mensual se vuelve positivo para cada escenario de precio.
- **Modo inverso** — dado un mes objetivo, calcula cuántos clientes activos necesitas para cubrir el costo.
- **Tabla mes a mes** — proyección del caso pesimista con clientes activos, ingresos y flujo de caja para ambos escenarios. Flujo positivo en verde, negativo en rojo.
- **Gráfico de barras SVG** — visualización del flujo mensual con barras sólidas (pesimista) y contornos punteados (optimista).
- **Resumen exportable** — párrafo de texto listo para copiar con los resultados principales.

## Licencia

MIT
