# Tarifa eléctrica

Web estática de GitHub Pages para consultar el precio horario PVPC 2.0TD (Península) y recomendar cuándo iniciar los electrodomésticos. Diseñada para consultar desde el móvil sin instalar servicios locales.

## Funcionamiento

- `fetch_prices.py` consulta la API pública de Red Eléctrica de España (REE), con reintentos, y publica hoy y mañana en `docs/prices.json`. Conserva los últimos datos válidos de la misma fecha si falla la descarga.
- `docs/index.html` muestra el precio actual, gráficos, horas gratuitas/negativas y tres fichas con la mejor opción de inicio y una segunda alternativa cuando hay precios suficientes.
- `notify_negative.py` envía avisos por Telegram cuando detecta horas a cero o negativas; conserva su estado en `docs/last_notified.json`.
- El workflow `.github/workflows/update-prices.yml` descarga, avisa y publica el JSON. Tiene horarios UTC propios y admite `workflow_dispatch`.
- Se utiliza también cron-job.org como disparador externo del workflow porque GitHub Actions puede retrasar o no ejecutar puntualmente algunas tareas programadas. Se mantiene la configuración existente: no hace falta ningún equipo local encendido. Los secretos de Telegram se gestionan en GitHub Actions, nunca en el repositorio.

## Recomendaciones de inicio (desde el 26/12/2026)

Se conservan las tres fichas y la estética de la aplicación. La hora grande indica **cuándo empezar**, no la hora de finalización. Para evitar dudas al programar el electrodoméstico, se muestra una sola hora de inicio (sin franjas), tanto en la primera opción como en la segunda. AHORA indica que iniciar el ciclo de inmediato es la mejor opción (o está empatado con ella). La primera opción siempre muestra el inicio de menor coste estimado, sin decidir por el usuario si compensa esperar.

| Ficha | Duración | Modelo aproximado |
| --- | --- | --- |
| Lavaplatos ECO + media carga | 3 h 18 min | Dos fases de calentamiento y fases de circulación/secado de menor consumo. |
| Lavadora + secadora delicados | 1 h 50 min típica | 30 min de lavado, 5 min de transferencia y 75 min de secadora; el secado se evalúa también a 60 y 90 min (duración máxima del modelo combinada: 2 h 5 min). |
| Secadora normal independiente | Hasta 2 h 30 min | Se evalúan 120, 135 y 150 min, ya que el sensor puede acortar el ciclo. |

### Cálculo y comodidad

- Se usan los precios horarios publicados por REE, sin interpolar ni inventar precios nuevos. Cada minuto del ciclo se valora al precio de su hora, ponderado por el consumo estimado de cada fase.
- La ventana abarca las próximas 12 horas: todo el ciclo y sus duraciones contempladas deben caber dentro de ella y disponer de precios.
- El algoritmo evalúa inicios con resolución de un minuto; las horas recomendadas se eligen en múltiplos de 30 minutos, además de la opción AHORA. Se puede ajustar el temporizador al inicio aproximado, sin necesidad de acertar el minuto.
- Entre los inicios posibles (AHORA y las horas en punto o y media), se selecciona el de menor coste estimado, sin agrupar horarios por cercanía de precio. En caso de empate, se prefiere el inicio anterior.
- Se recupera el criterio original del **recuadro amarillo**: se marca cuando esperar hasta el inicio más barato supone un ahorro porcentual redondeado superior al 5 % respecto a empezar ahora. El recuadro gris indica un ahorro menor o igual al 5 %, que AHORA ya es la mejor opción, o que no se puede calcular un porcentaje válido (por ejemplo, coste actual cero o negativo). El umbral visual `WAIT_HIGHLIGHT_PCT` no altera la elección del inicio. Se elimina el antiguo umbral de 0,05 € que priorizaba AHORA.
- Como segunda opción se mantiene la preferencia por una alternativa anterior separada al menos dos horas del inicio principal (AHORA puede ser alternativa aunque esté más cerca); si no existe, se busca una posterior.
- Se muestran el precio medio ponderado (€/kWh), el coste estimado del ciclo y, cuando procede, el ahorro estimado al esperar. Cada opción muestra las estimaciones correspondientes a su hora de inicio concreta. La segunda incluye también el porcentaje de ahorro (o sobrecoste) respecto a empezar AHORA, cuando el coste actual es conocido y positivo; si no, se omite el porcentaje.
- No se calculan ciclos que atraviesen horas sin precios. Se mantiene el aviso provisional cuando faltan los precios de mañana y la protección frente a datos de fechas antiguas.
- Para las recomendaciones se reconstruyen los instantes reales del día a partir de las horas del JSON, incluidas las jornadas de 23 y 25 horas, y se distinguen las horas repetidas. El dispositivo debe estar configurado con la zona horaria peninsular (Europe/Madrid). Los gráficos y el esquema de precios/avisos existentes no se han rediseñado.

### Perfiles de consumo y límites

Los perfiles de potencia son **estimaciones**, no mediciones verificadas ni especificaciones exactas de los aparatos. Se configuran en `APPLIANCES` como fases `[minutos, kW]` y escenarios ponderados. Los pesos iniciales son hipótesis ajustables: lavado frío/30 °C 75/25 %, secado delicado 60/75/90 min 25/50/25 %, secado normal 120/135/150 min 20/30/50 %. Los perfiles se combinan en una energía esperada por minuto; no se garantiza la duración de un ciclo real. Se exige cobertura hasta el final del escenario más largo.

Los euros mostrados son orientativos, calculados sobre PVPC y el consumo estimado; no incluyen impuestos, descuentos del bono social, pérdidas de almacenamiento, autoconsumo ni carga/descarga de batería. No representan el importe exacto de la factura. En el futuro se pueden sustituir los perfiles por mediciones o incorporar EcoFlow sin que la app actual dependa de esa integración. No se publican datos privados de consumo.

## Recuperar la versión anterior

Antes de actualizar las recomendaciones se guardó una rama de respaldo:
[`backup-antes-optimizacion-2026-12-26`](https://github.com/isiarj20/Tarifa_Electrica/tree/backup-antes-optimizacion-2026-12-26),
commit `a0a8e23ce568f8b9025489803c9646827659e6a9`.

Para recuperar el comportamiento anterior sin perder precios nuevos ni el historial, restaurar **solo** `docs/index.html` desde esa rama y hacer un nuevo commit:

```bash
git switch main
git pull --ff-only
git restore --source backup-antes-optimizacion-2026-12-26 -- docs/index.html
git add docs/index.html
git commit -m "Restaura recomendaciones anteriores"
git push
```

Si la rama no se ha descargado localmente, usar `git fetch origin backup-antes-optimizacion-2026-12-26` y `--source origin/backup-antes-optimizacion-2026-12-26`. No es necesario revertir las actualizaciones automáticas de precios ni modificar cron-job.org.

## Verificación

El cambio de interfaz y cálculo se comprobó con datos simulados: valle de precios, precios planos, ahorro pequeño, franjas de inicio, precios incompletos, medianoche, duraciones variables, días de cambio de hora y precios negativos; también se comprobó la generación de las tres fichas. La revisión del criterio de prioridad y del recuadro se verificó también con los precios reales guardados del 26/12/2026 a las 17:18, además de casos de ahorro bajo, alto, empate y coste no positivo. La revisión para mostrar un único inicio se comprobó también con los precios publicados y casos simulados de empate, ahorro y ausencia de precios. No se ejecutó manualmente el workflow ni se enviaron notificaciones de prueba.
