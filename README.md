# AML Risk Assessment & Customer Risk Scoring
**Evaluación del riesgo de clientes mediante una matriz de factores y un sistema de clasificación** · Excel + Markdown

> ⚠️ **Proyecto de aprendizaje.** Todos los clientes y datos son **100 % ficticios**. La metodología, los factores, las puntuaciones y los umbrales son **ilustrativos**: no constituyen una metodología regulatoria ni la de ninguna entidad. No es asesoramiento legal.

**English summary:** An Excel risk-scoring model for AML. Six risk factors are rated Low / Medium / High (1–3 points); the total gives a score-based level, and **override rules** (PEP, several High factors, sanctions alerts) can raise the result regardless of the score. A one-page report shows the classification, the recommended due diligence (standard / EDD), the review frequency and the analyst's rationale. It rates the same fictitious customers as [`kyc-customer-onboarding`](../kyc-customer-onboarding).

## Resumen del proyecto
Modelo que clasifica a un cliente como **bajo, medio o alto riesgo** desde la perspectiva de prevención del blanqueo de capitales y de la financiación del terrorismo, y recomienda las medidas de diligencia debida proporcionales (enfoque basado en el riesgo).

## Objetivo
Demostrar que sé construir una matriz de riesgo, aplicarla a casos concretos, **justificar la clasificación** y entender sus límites.

## Alcance
| Hoja | Contenido |
|---|---|
| `00_Read_Me` | Cómo usarlo y limitaciones |
| `01_Risk_Factors` | Seis factores con criterios de nivel bajo / medio / alto y reglas de anulación (*override*) |
| `02_Risk_Scoring` | 11 clientes: niveles por factor, puntos, total, clasificación final y motivo |
| `03_Risk_Classification` | Umbrales editables, medidas por nivel y distribución de la cartera con gráfico |
| `04_Risk_Report` | Informe de una página: se elige un cliente y se rellena solo |

## Qué aporta frente a una suma simple de puntos
- **Reglas de anulación.** Una suma puede ocultar un factor grave: una persona PEP con puntuación baja recibe igualmente medidas reforzadas (CUST-005).
- **Seis factores**, incluida la transparencia del origen de los fondos y del titular real.
- **Estados especiales de cribado:** una alerta sin resolver *detiene* el proceso (CUST-011) y una coincidencia confirmada obliga a escalar de inmediato.
- **Parámetros editables:** al cambiar un umbral, todo se recalcula.
- **Informe dinámico** con medidas recomendadas, frecuencia de revisión y nivel de aprobación.
- **Criterios prudentes:** la nacionalidad por sí sola **no** es un factor de riesgo y ser PEP **no** es un indicio de irregularidad.

## Metodología
Resumida en [`risk_methodology.md`](risk_methodology.md).

## Resultados de los 11 casos
| Cliente (ficticio) | Puntos | Clasificación | Motivo |
|---|---|---|---|
| CUST-001 | 6 | LOW RISK | Puntuación |
| CUST-002 | 10 | MEDIUM RISK | Puntuación |
| CUST-003 | 8 | LOW RISK | Puntuación |
| CUST-004 | 7 | LOW RISK | Falso positivo de cribado descartado |
| CUST-005 | 9 | **HIGH RISK** | Anulación: PEP |
| CUST-006 | 11 | **HIGH RISK** | Anulación: 2 factores en nivel alto |
| CUST-007 | 10 | MEDIUM RISK | Puntuación |
| CUST-008 | 16 | **HIGH RISK** | 4 factores en nivel alto |
| CUST-009 | 11 | MEDIUM RISK | Actividad intensiva en efectivo |
| CUST-010 | 14 | **HIGH RISK** | 2 factores en nivel alto |
| CUST-011 | 7 | ON HOLD | Alerta de cribado sin resolver |

![Risk report](screenshots/04_risk_report.png)
![Risk scoring](screenshots/02_risk_scoring.png)

## Cómo usarlo
1. Abre `templates/risk_assessment_matrix.xlsx` (vacío, 25 filas preparadas) o `data/sample_risk_data.xlsx`.
2. En `02_Risk_Scoring`, elige Bajo / Medio / Alto en cada factor (celdas amarillas).
3. Revisa el resultado y escribe la justificación del analista.
4. En `04_Risk_Report`, elige un cliente para obtener el informe.

## Herramientas
Excel (`IF`, `MATCH`, `INDEX`, `COUNTIF`, validación de datos, formato condicional), Markdown y GitHub. El diseño de la metodología y los casos es del autor; **las hojas de cálculo se construyeron con ayuda de una herramienta de IA** a partir de ese diseño.

## Limitaciones
- Factores, puntos y umbrales ilustrativos; una entidad real define, valida y documenta su propia metodología.
- Los niveles por factor los asigna el analista con su criterio; no se calculan a partir de datos.
- Sin cribado real de listas ni pruebas estadísticas de calibración.

## Language

This project is developed and documented in English to reflect the terminology commonly used in international KYC/AML and financial crime compliance environments, while making it accessible to a broader professional audience.

All customer data and scenarios used in this project are fictional and intended exclusively for educational and portfolio purposes.
## Autor
**Diego Hugo Ramallo Mazzella** · Economista · Máster en Finanzas · [LinkedIn](https://www.linkedin.com/in/diego-hugoramallo-mazzella-30693b124)
