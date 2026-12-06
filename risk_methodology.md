# Metodología de evaluación del riesgo (didáctica)

> Modelo ilustrativo. Los factores, puntos y umbrales no son una metodología regulatoria ni la de ninguna entidad. Verifica la normativa vigente (en España, Ley 10/2010 y RD 304/2014) y la política de la entidad.

## 1. Enfoque basado en el riesgo
No todos los clientes presentan el mismo riesgo. Se identifica el riesgo, se clasifica y se aplican medidas **proporcionales**: más controles donde el riesgo es mayor, menos fricción donde es menor.

## 2. Factores (1 a 3 puntos cada uno)
| Factor | Bajo (1) | Medio (2) | Alto (3) |
|---|---|---|---|
| Tipo de cliente y estructura | Simple y transparente | Autónomo o sociedad simple | Estructura compleja u opaca |
| Riesgo geográfico | España / UE-EEE | Terceros países sin listas de riesgo | Vínculo con jurisdicciones de alto riesgo |
| Actividad | Empleo por cuenta ajena | Comercio, profesionales | Efectivo, metales preciosos, inmobiliario, juego, activos virtuales |
| Producto | Básico | Tarjetas, pagos recurrentes, efectivo | Transferencias internacionales, productos complejos |
| Canal | Presencial | Remoto con videoidentificación | Remoto o intermediado sin identificación reforzada |
| Origen de fondos y titular real | Documentado y verificado | Parcialmente documentado | No documentado o titular real sin identificar |

## 3. Puntuación y niveles
`Total = suma de los seis factores` (de 6 a 18).

| Total | Nivel según puntuación |
|---|---|
| 6 – 9 | LOW |
| 10 – 13 | MEDIUM |
| 14 – 18 | HIGH |

Los umbrales son parámetros editables (`03_Risk_Classification`).

## 4. Reglas de anulación (se aplican sobre la puntuación)
| Condición | Resultado |
|---|---|
| Coincidencia de sanciones confirmada | ESCALATE - STOP |
| Coincidencia de sanciones sin resolver | ON HOLD - RESOLVE MATCH |
| Cliente PEP | HIGH RISK |
| Dos o más factores en nivel alto | HIGH RISK |

**Por qué existen:** una media o una suma pueden diluir un factor grave. La anulación refleja que ciertos elementos exigen medidas reforzadas con independencia del total.

## 5. Medidas por clasificación
| Clasificación | Medidas | Revisión (orientativa) | Aprobación |
|---|---|---|---|
| LOW | Diligencia normal; simplificada solo si la política y la normativa lo permiten | 5 años | Analista |
| MEDIUM | Diligencia normal + información adicional; seguimiento continuo | 3 años | Responsable de equipo |
| HIGH | Diligencia reforzada (EDD): origen de fondos y patrimonio, titular real con fuentes independientes, seguimiento intensivo | 12 meses | Alta dirección + Compliance |
| ON HOLD | Detener y resolver la alerta con dos identificadores | Antes de continuar | Analista + Compliance |
| ESCALATE - STOP | No establecer la relación; escalado inmediato; confidencialidad | — | Compliance |

## 6. Criterios de prudencia
- La **nacionalidad por sí sola** no es un factor de riesgo.
- **Ser PEP no implica irregularidad:** exige medidas reforzadas.
- Una **carencia documental** no es una señal de riesgo (ver el proyecto `kyc-customer-onboarding`).
- La clasificación es un punto de partida: se **justifica por escrito** y se **revisa** periódicamente y ante eventos.

## 7. Límites y evolución
- Los niveles de cada factor los asigna el analista; no hay calibración estadística.
- Siguiente paso (proyecto `kyc-tbml-lab`): ponderaciones por factor, reglas de escalado por operativa y análisis de operaciones de comercio exterior.
