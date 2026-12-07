# Fuentes primarias — registro de verificación

Este archivo existe por una razón concreta: entre el 11 de octubre y el 19 de noviembre de 2026
el directorio temporal de la sesión se borró y con él se perdieron **todas** las copias extraídas
de las fuentes. Quedaron afirmaciones en el repositorio sin manera de volver a comprobarlas.

Aquí queda, por cada fuente: de dónde se bajó, cuándo, su huella, y las citas literales de las
que depende el auditor. Si vuelve a borrarse el directorio temporal, esto se vuelve a bajar en
un minuto y se compara la huella.

Convención de estados, la misma de `REQUISITOS_AUDITADOS.md`:

| Estado | Significado |
|---|---|
| **VERIFICADO** | Leído literal del texto primario en la fecha indicada. La cita entre comillas es transcripción exacta. |
| **NO VERIFICADO** | No se pudo acceder al texto primario, o no se intentó. No citar como requisito. |
| **CONVENCIÓN** | Interpretación o criterio propio del proyecto, no un requisito de la fuente. |

---

## 1. Florida Medicaid Behavior Analysis Services Coverage Policy

| | |
|---|---|
| **Estado** | VERIFICADO |
| **Fecha de descarga** | 3 de diciembre de 2026 |
| **URL** | `https://ahca.myflorida.com/content/download/25728/file/Florida%20Medicaid%20Behavior%20Analysis%20Services%20Coverage%20Policy.pdf` |
| **Cómo se encontró** | AHCA → Medicaid → Rules → *Adopted Rules – Service-Specific Policies* → «Behavior Analysis Services» |
| **Fecha del documento** | Diciembre 2024 (pie de cada página) |
| **SHA-256 (primeros 16)** | `7d65fddaddf65049` |
| **Tamaño** | 280.063 bytes, 11 páginas |

**Lo que dice la portada, literal:**

> «Incorporated by reference in Rule 59G-4.125, F.A.C.»

Esa línea es la que convierte la política en norma exigible. Ver §4 de este archivo.

### §4.2.1 — Instrumentos obligatorios (literal)

> «The initial assessment must include the administration, scoring, and reporting of two core
> standardized behavior instruments, as follows:
> - Vineland-3 Comprehensive Parent Interview Form for all recipients, plus the Maladaptive
>   Behavior Domain for recipients ages 3 years and older
> - Behavior Assessment System for Children, Third Edition, Parenting Relationship
>   Questionnaire (BASC-3 PRQ), for all recipients ages 2 years through 18 years
>
> The complete scoring report, including outcome measure scores, must be submitted with
> service prior authorization requests.»

> «A reassessment and updated behavior plan to renew prior authorization for continued services
> must be completed at least every six months. The core instruments must be included with
> reassessments every 12 months.»

**Esto resuelve el pendiente de §10 del contexto, en parte.** La política escribe
«Comprehensive **Parent Interview** Form». El Vineland-3 publicado tiene formularios distintos
con nombres parecidos: *Interview Form* (administrada por el examinador) y *Parent/Caregiver
Form* (escala que completa el cuidador). La política nombra uno que no coincide palabra por
palabra con ninguno de los dos. La decisión de si el *Comprehensive Parent/Caregiver Form*
satisface §4.2.1 sigue siendo de Rolando — pero ahora se decide con el texto delante, no de
memoria.

### §4.2.3 — Supervisión (literal y completo)

> «Florida Medicaid requires supervision of BCaBAs and RBTs in accordance with current practice
> standards as published by the Council of Autism Service Providers, and specified in the
> supervision plan of the approved behavior plan.»

**Consecuencia para `AUDIT_REQUIREMENTS`:** la política remite a **CASP**, no al BACB. La fila
que atribuye un «10 % de supervisión» al BACB está mal atribuida. Ver §3 de este archivo: el
código de ética del BACB no contiene ningún porcentaje.

### §4.2.4 — Alta (seis criterios, literal)

> «Recipients receiving Florida Medicaid BA services who meet one or more of the following will
> be considered for discharge from services:
> - The recipient is no longer eligible for BA services as outlined in the Florida Medicaid
>   Behavior Analysis Services Coverage Policy, incorporated by reference in Rule 59G-4.125, F.A.C.
> - The recipient no longer meets medical necessity criteria as defined in Rule 59G-1.010, F.A.C.
> - The recipient no longer engages in maladaptive behaviors.
> - Data indicates the frequency and severity of maladaptive behavior(s) or level of functional
>   impairment no longer poses a barrier to the recipient's ability to function in his/her environment.
> - The level of functional impairment as expressed through behaviors no longer justifies
>   continued BA services.
> - Parent or guardian withdraws consent for treatment.»

### §6.2.2 — Elementos obligatorios del assessment y del plan (literal)

> «The behavior assessment and behavior plan **must be signed by the Lead Analyst and the
> recipient's parent or guardian**. Each behavior assessment and behavior plan must include:
> - Patient information
> - Reason for referral
> - Medical and developmental history, including medications prescribed to ameliorate behaviors
> - Relevant family history
> - Clinical interview
> - Review of recent assessments/reports (file review)
> - Assessment procedures and results
> - Behavior plan
>   - Treatment setting(s)
>   - Proposed treatment targets, goals, and/or objectives related to medically necessary
>     behavioral interventions
>   - For each target, goal, and/or objective:
>     - Definition in observable, measurable terms
>     - Direct observation and measurement procedures
>     - Current level (baseline)
>     - Behavior reduction or acquisition procedures
>     - Condition(s) under which behavior is to be demonstrated and mastery criteria
>     - Date of introduction
>     - Estimated date of mastery
>     - Plan for generalization
>     - Timely reporting of progress, including statements as to whether goal or objective is
>       met; not met; or, modified (with explanation)
> - Parent/guardian/caregiver training
> - Number of units requested
> - Supervision plan, including name(s) of authorized supervisor(s)
> - Care coordination with parents/caregivers, schools, state disability programs, and others as applicable
> - Transition (fading) plan
> - Crisis management plan
> - Discharge plan»

**Los nueve elementos por meta** del sub-apartado «For each target, goal, and/or objective»
quedan confirmados y son, en orden, los que el andamio del auditor genera.

### §6.2.3 — Reautorización (literal)

> «Each behavior under treatment must have its own data table and corresponding graph.»

> «If significant clinical progress is not made over the course of an authorization period, the
> provider must explain why clinically significant progress was not made and treatment changes
> to promote progress.»

---

## 2. Florida Statutes — texto vigente 2025

Descargados de `www.flsenate.gov` el 3 de diciembre de 2026. Los Estatutos de Florida son de
dominio público. Estado: **VERIFICADO**.

| Estatuto | URL | SHA-256 (16) |
|---|---|---|
| § 409.913 | `https://www.flsenate.gov/Laws/Statutes/2025/409.913` | `dd3f8b9c7749eb4e` |
| § 409.920 | `https://www.flsenate.gov/Laws/Statutes/2025/409.920` | `b0bc9ee38139b3df` |
| § 68.082  | `https://www.flsenate.gov/Laws/Statutes/2025/68.082`  | `620ddc228fa0fe08` |
| § 393.17  | `https://www.flsenate.gov/Laws/Statutes/2025/393.17`  | `917e8cb32980a463` |

Las citas literales de cada uno están en `RESPONSABILIDAD_LEGAL.html`, que es el documento que
las explica. Aquí solo las tres que más se usan en el auditor:

**§ 409.913(7)(f)** — la base de todo el proyecto:

> «Are documented by records made at the time the goods or services were provided, demonstrating
> the medical necessity for the goods or services rendered. Medicaid goods or services are
> excessive or not medically necessary unless both the medical basis and the specific need for
> them are fully and properly documented in the recipient's medical record. The agency shall deny
> payment or require repayment for goods or services that are not presented as required in this
> subsection.»

**§ 409.913(22)** — por qué el auditor sirve *antes* de enviar y no después:

> «A provider may not present records to contest an overpayment or sanction unless such records
> are contemporaneous and, if requested during the audit process, were furnished to the agency or
> its agent upon request.»

**§ 409.913(1)(d)** — quién puede determinar necesidad médica en análisis de conducta:

> «Determinations of medical necessity must be made by a licensed physician employed by or under
> contract with the agency, except for behavior analysis services, which may be determined by
> either a licensed physician or a doctoral-level board-certified behavior analyst.»

---

## 3. BACB — Ethics Code for Behavior Analysts

| | |
|---|---|
| **Estado** | VERIFICADO |
| **Fecha de descarga** | 3 de diciembre de 2026 |
| **URL** | `https://www.bacb.com/wp-content/uploads/2022/01/Ethics-Code-for-Behavior-Analysts-240830-a.pdf` |
| **Edición** | «Updated 08/2024, Copyright © 2020, BACB» — vigente desde el 1 de enero de 2022 |
| **SHA-256 (16)** | `13c2fb9b9678e9c5` |
| **Tamaño** | 746.490 bytes |

El PDF **no se guarda en el repositorio**: el documento lleva «All rights reserved». Se guardan
la URL, la huella y las citas de los estándares concretos que el auditor usa.

> **La numeración importa.** Esta es la edición de 2020 actualizada en 08/2024. Los números de
> sección no son los mismos que los del código de 2014 («Professional and Ethical Compliance
> Code»), que esta edición sustituye. Al citar, decir siempre la edición.

**Negativo verificado, y es útil:** se buscó `[0-9]{1,3}\s?(percent|%)` en el documento completo.
**Cero resultados.** El código de ética del BACB no fija ningún porcentaje de supervisión. El
«10 %» que aparece en `AUDIT_REQUIREMENTS` no sale de aquí. La política de Florida §4.2.3 remite
a CASP; ahí habrá que buscarlo.

### 3 bis. BACB — RBT Handbook (el que SÍ tiene el número)

| | |
|---|---|
| **Estado** | VERIFICADO |
| **Fecha de descarga** | 3 de diciembre de 2026 |
| **URL** | `https://www.bacb.com/rbt-handbook/` — ojo: esa URL **devuelve el PDF directamente**, no una página |
| **Edición** | «Updated 10/2026, © 2026 BACB» · 48 páginas |
| **SHA-256 (16)** | `23f7bbed73bf3a68` |

Tampoco se guarda en el repositorio: «all rights reserved».

**El texto completo del requisito, literal:**

> «**Amount of supervision.** You must obtain ongoing supervision for a minimum of **5%** of the hours
> you spend providing behavior-analytic services each calendar month.»

Y la estructura, que el auditor hoy no comprueba:

> «**Structure of supervision.** Supervision must include at least **two face-to-face, real-time
> contacts per month** (i.e., supervision may not occur over the phone or via email). Your supervisor
> must **observe you providing services in at least one** of the monthly meetings… At least **one of
> the two supervision sessions must be individual** (i.e., no other RBTs or trainees present), but the
> other may occur in a small-group meeting… The number of RBTs may not exceed 10.»

**Negativo verificado:** se buscó `10 ?(%|percent)|ten percent` en el handbook completo. **Cero
resultados.** El 10 % no está en ningún documento del BACB que se haya podido leer.

---

Los estándares citados literalmente en `RESPONSABILIDAD_LEGAL.html` son: 1.01, 1.02, 1.03, 1.04,
2.01, 2.06, 2.08, 2.11, 2.13, 2.14, 2.15, 2.16, 3.09, 3.11, 3.15, 4.04 y 4.05.

El que sostiene la regla nueva de procedimiento restrictivo (§1.17 del contexto) es **2.15**:

> «They recommend and implement restrictive or punishment-based procedures only after
> demonstrating that desired results have not been obtained using less intrusive means, or when it
> is determined by an existing intervention team that the risk of harm to the client outweighs the
> risk associated with the behavior-change intervention. When recommending and implementing
> restrictive or punishment-based procedures, behavior analysts comply with any required review
> processes (e.g., a human rights review committee). Behavior analysts must continually evaluate
> and document the effectiveness of restrictive or punishment-based procedures and modify or
> discontinue the behavior-change intervention in a timely manner if it is ineffective.»

Y el que sostiene el criterio de alta es **2.08**: «Before providing services, they clearly
describe the scope of services and specify the conditions under which services will end.»


---

## 3 ter. CASP, ABA Practice Guidelines 3.ª ed. (2024) — aportado por Rolando

| | |
|---|---|
| **Estado** | **APORTADO POR ROLANDO** — estado intermedio, ver abajo |
| **Fecha** | 3 de diciembre de 2026 |
| **Procedencia** | Documentos del *Proyecto Analistas* de Rolando, en claude.ai |
| **Referencia que da** | CASP (2024), **p. 60** |

**Por qué no dice VERIFICADO.** El documento no se abrió en esta sesión y no se pudo:
`casproviders.org` responde «This request has been blocked by the Web Application Firewall policy»
tanto a `curl` como a un **Chromium real** —bloquean el rango de IP, no el agente—, `WebFetch` no
resuelve el host, y la guía está bajo acuerdo de licencia. Lo que hay es la **redacción de Rolando
citando a CASP**, no el texto de CASP. Es más fuerte que una búsqueda web y más débil que un PDF
leído aquí, y merece su propio estado en vez de blanquearse como verificado.

**Lo que establece, según esa fuente:**

- **Ratio de supervisión de caso: una a dos horas por cada diez de tratamiento directo** (10–20 %).
- Es **estándar general, no techo**. La cantidad responde a la necesidad individual del recipient.
- Sube cuando hay **barreras de adquisición** que obligan a adaptar la programación, **conducta
  severa** que pide más vigilancia por seguridad, o **adquisición rápida** que pide ajustes de
  protocolo más frecuentes.
- Acercarse al extremo bajo es apropiado **solo** si se anticipan pocos ajustes, hay un **step down**
  planificado, o la meta principal es **mantenimiento** del funcionamiento actual.
- **Suelo absoluto:** con diez horas semanales de directo o menos, siguen indicadas de una a dos horas
  semanales de supervisión, **salvo que se documente como parte de un fade o step down**.
- Carga de referencia: un analista a tiempo completo de 40 h puede dar 100–150 h mensuales de
  supervisión de caso, sosteniendo 500–1500 h mensuales de tratamiento directo.
- **Proporción BCBA/BCaBA:** si el analista aporta consistentemente **menos del 25 %** de la
  supervisión de caso a lo largo de su caseload, debe existir justificación de peso. *(No
  implementado; ver §10 del contexto.)*

**Y lo que Florida añade sobre facturación**, de la misma consulta: el supervisor puede ser
reembolsado por observar al supervisado implementando el behavior plan, y **el supervisado no será
reembolsado cuando el supervisor lo sea por el mismo periodo**. *(No implementado.)*

**Para que suba a VERIFICADO** hace falta el texto literal de la p. 60 con sus comillas, o abrir el
PDF. Lo primero es trivial si Rolando lo tiene delante.

---

## 4. La cadena normativa, en un párrafo

La política de cobertura no es una guía de buenas prácticas. Su portada dice que está
*incorporada por referencia* en la Regla 59G-4.125 del Código Administrativo de Florida. Y
§ 409.913(15)(e) hace sancionable que el proveedor no cumpla

> «provisions of Medicaid provider publications that have been adopted by reference as rules in
> the Florida Administrative Code».

Es decir: **incumplir §6.2.2 de la política es incumplir una norma, no una recomendación.** Esa
es la diferencia que el resto del repositorio da por supuesta y que aquí queda con cita.

---

## 5. Lo que NO se pudo verificar

Honestidad sobre los huecos, que es la mitad del valor de este archivo.

| Fuente | Por qué no | Qué depende de ella |
|---|---|---|
| **CASP, practice standards vigentes** (*ABA Practice Guidelines* 3.ª ed., 2024) | **PARCIALMENTE RESUELTO el 3 dic. 2026** — ver sección 3 ter. El documento sigue sin abrirse aquí: **inalcanzable por las dos rutas de red.** El sitio responde «This request has been blocked by the Web Application Firewall policy» a `curl` *y* a un Chromium real, así que bloquean el rango de IP, no el agente. Y `WebFetch`, que usa otra ruta, no resuelve el host. Además CASP exige **acuerdo de licencia** antes de dar acceso (gratuito para uso educativo: se pide el formulario y lo mandan por correo). | Si el 10 % existe, está aquí: es el único de los tres documentos que no se pudo leer. **Lo puede traer Rolando en minutos** con el formulario educativo, o con su copia si ya la tiene. |
| **Regla 59G-9.070, F.A.C.** (sanciones administrativas) | `flrules.org` devuelve HTTP 403 a descargas automáticas. El host permitido `www.flrules.org` redirige al que rechaza. | La escala concreta de sanciones por tipo de infracción. Las sanciones del *estatuto* sí están verificadas (§ 409.913(16)); lo que falta es el detalle de la regla. |
| **Regla 59G-1.010, F.A.C.** (necesidad médica) | No descargada. La política §4.2.4 la cita como la definición aplicable. | El criterio de alta por pérdida de necesidad médica. |
| **Molina Healthcare of Florida** — QRG y Clinical Policy 482 | No disponibles en esta sesión. | Todo requisito específico de Molina. **No afirmar ninguno** sin el documento delante. |
| **Licencia estatal de Florida para analistas de conducta** | Se verificó § 393.17 (certificación de la APD, que *reconoce* la del BACB). **No** se verificó la ausencia de una licencia de práctica del Department of Health. | Cualquier afirmación sobre «licencia estatal». Decir solo lo que § 393.17 dice. |
| **False Claims Act federal** (31 U.S.C. § 3729) y la regla federal de reporte de sobrepagos en 60 días (42 U.S.C. § 1320a-7k(d)) | No descargados. | La vía federal. La vía *estatal* sí está verificada (§ 68.082). |
| **Unidades CPT y modificador HN** | Sin verificar desde el principio del proyecto. | Las cuatro filas marcadas en `AUDIT_REQUIREMENTS`. |

---

## 6. Cómo volver a bajar todo

```bash
mkdir -p fuentes/{ahca,florida,bacb}

curl -sSL -o fuentes/ahca/politica_ba.pdf \
  "https://ahca.myflorida.com/content/download/25728/file/Florida%20Medicaid%20Behavior%20Analysis%20Services%20Coverage%20Policy.pdf"

for s in 409.913 409.920 68.082 393.17; do
  curl -sSL -o "fuentes/florida/${s}.html" "https://www.flsenate.gov/Laws/Statutes/2025/${s}"
done

curl -sSL -o fuentes/bacb/etica.pdf \
  "https://www.bacb.com/wp-content/uploads/2022/01/Ethics-Code-for-Behavior-Analysts-240830-a.pdf"

sha256sum fuentes/*/*          # comparar con las huellas de arriba
pdftotext -layout fuentes/ahca/politica_ba.pdf fuentes/ahca/politica_ba.txt
```

Si una huella no coincide, el documento cambió: **releer antes de seguir citándolo.**

> `flrules.org` rechaza `curl` con 403. Las reglas del F.A.C. hay que abrirlas a mano en el
> navegador.
