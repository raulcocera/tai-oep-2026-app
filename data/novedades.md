# Dosier de Estudio: Novedades del Temario TAI 2026 (`BOE-A-2026-24839`)

Este dosier recopila los contenidos nucleares, cuadros comparativos, trampas habituales de examen y la documentación oficial gratuita de referencia para el **tema nuevo (Bloque II, Tema 6)** y los **cinco epígrafes ampliados** de la convocatoria TAI 2026.

---

## 1. Bloque II · Tema 6 (Tema nuevo): Inteligencia Artificial, Business Intelligence y OLTP/OLAP
*(Equivale al **Tema 4 del Bloque II** en Promoción Interna. Al pertenecer al Bloque II, puede evaluarse tanto en el test como en cualquiera de los dos supuestos prácticos).*

**Epígrafe oficial:** *Fundamentos de inteligencia artificial, tecnologías asociadas y áreas de aplicación. Uso responsable y riesgos. Inteligencia de negocio y cuadros de mando. OLTP y OLAP*.

### A. Fundamentos de Inteligencia Artificial y paradigmas
* **Definición y origen:** Disciplina orientada a construir sistemas capaces de realizar tareas que normalmente requieren inteligencia humana (percibir, razonar, aprender, planificar, comunicarse o decidir), cuyo nombre se acuñó en la conferencia de **Dartmouth (1956)**. En el ámbito normativo europeo (Reglamento (UE) 2024/1689), un «sistema de IA» es un sistema basado en una máquina diseñado para operar con distintos niveles de autonomía, con posible capacidad de adaptación tras el despliegue, que infiere de los datos de entrada cómo generar resultados.
* **IA débil (ANI) vs. IA fuerte (AGI):** La **IA débil o estrecha (ANI)** resuelve tareas concretas (traducir, clasificar, recomendar, generar texto) —**toda la IA actual, incluidos los LLM, es IA débil**—; la **IA fuerte o general (AGI)** tendría capacidad cognitiva humana generalizable a cualquier tarea y es hoy hipotética.
* **Agente inteligente y Test de Turing (1950):** Un agente percibe el entorno mediante *sensores* y actúa con *actuadores* para maximizar un objetivo. El **Test de Turing** evalúa si el comportamiento conversacional por texto resulta indistinguible del humano, pero mide conducta y no comprensión real (objeción de la *habitación china* de Searle).
* **Enfoque simbólico vs. conexionista:**
  * **Simbólico (IA clásica):** Reglas lógicas y conocimiento explícito codificado por expertos (ontologías, **sistemas expertos**). Alta explicabilidad, pero sufre el cuello de botella de adquisición del conocimiento. Un sistema experto consta de cinco partes: *base de conocimiento* (hechos y reglas `SI... ENTONCES...`), *motor de inferencia* (encadenamiento hacia delante o atrás), *base de hechos* (memoria de trabajo), *interfaz de usuario* y *módulo de explicación*.
  * **Conexionista (subsimbólico):** Redes neuronales que aprenden a partir de ejemplos (*deep learning*, LLM). Baja explicabilidad («caja negra») y alta demanda de datos y cómputo.

### B. Aprendizaje Automático (ML), Deep Learning y LLM

| Tipo de ML | Datos de entrada | Tareas principales | Algoritmos típicos |
| :--- | :--- | :--- | :--- |
| **Supervisado** | Etiquetados (entrada + salida correcta) | **Clasificación** (salida discreta, ej. spam) y **Regresión** (salida continua, ej. precio) | Árboles de decisión, regresión lineal/logística, SVM, k-NN, *random forest* |
| **No supervisado** | Sin etiquetar | **Clustering** (agrupamiento), reducción de dimensionalidad, reglas de asociación, detección de anomalías | *k-means*, clustering jerárquico, PCA |
| **Por refuerzo** | Interacción con entorno (estado, acción, recompensa) | Maximizar recompensa acumulada por ensayo y error | Agentes de control y toma de decisiones secuenciales |

* **Redes neuronales y Deep Learning:** El **perceptrón** (Rosenblatt) realiza una suma ponderada de entradas más una función de activación; las redes se entrenan mediante **retropropagación (*backpropagation*)** y descenso del gradiente. Arquitecturas clave: **MLP** (datos tabulares), **CNN** (imagen y visión artificial), **RNN/LSTM** (secuencias y series temporales; LSTM mitiga el desvanecimiento del gradiente), **Transformer (2017)** (mecanismo de atención en paralelo, base de los LLM) y **GAN** (generador + discriminador, base de *deepfakes*).
* **Vocabulario LLM clave:** **Token** (unidad mínima de texto procesada), **ventana de contexto** (máximo de tokens simultáneos), **alucinación** (información falsa con apariencia verosímil), **embeddings** (representación vectorial numérica del significado para búsqueda semántica) y **RAG (*Retrieval-Augmented Generation*)** (recupera documentos confiables y los inyecta en el *prompt* para reducir alucinaciones sin reentrenar el modelo).
* **Entrenamiento, sobreajuste y métricas:** Los datos se dividen en *entrenamiento* (ajusta parámetros), *validación* (ajusta hiperparámetros) y *test* (evaluación final independiente). El **sobreajuste (*overfitting*)** ocurre cuando el modelo memoriza el entrenamiento y falla en datos nuevos (se mitiga con más datos, regularización, validación cruzada, *dropout* y parada temprana). A partir de la matriz de confusión ($VP$, $VN$, $FP$, $FN$), domina estas cuatro métricas:
  * $\text{Exactitud (accuracy)} = \frac{VP + VN}{\text{Total}}$
  * $\text{Precisión (precision)} = \frac{VP}{VP + FP}$ (penaliza Falsos Positivos)
  * $\text{Exhaustividad (recall)} = \frac{VP}{VP + FN}$ (penaliza Falsos Negativos)
  * $\text{F1} = 2 \cdot \frac{\text{Precisión} \cdot \text{Recall}}{\text{Precisión} + \text{Recall}}$ (**media armónica**, nunca aritmética)

### C. Tecnologías asociadas, uso responsable y riesgos
* **Tecnologías asociadas:** PLN/NLP, visión artificial, reconocimiento de voz, IA generativa, Big Data (Hadoop, Spark), Cloud computing, aceleradores GPU/TPU, IoT (*Edge AI*) y **RPA** (*Robotic Process Automation*, robots software basados en reglas combinables con IA).
* **Riesgos principales:** Sesgos y discriminación en los datos, falta de explicabilidad (**XAI**), privacidad y decisiones automatizadas (**art. 22 RGPD**: derecho a no ser objeto de decisiones basadas únicamente en tratamiento automatizado con efectos jurídicos o significativos) y ataques de seguridad específicos (*data poisoning* o envenenamiento de datos, ataques adversarios e inyección de *prompts*).
* **Marcos de IA fiable:** Las **Directrices Éticas para una IA Fiable** del Grupo de Expertos de Alto Nivel de la UE (AI HLEG, 2019; evaluación ALTAI, 2020) fijan **7 requisitos**: acción y supervisión humanas, solidez técnica y seguridad, gestión de privacidad y datos, transparencia, diversidad/no discriminación/equidad, bienestar social y ambiental, y rendición de cuentas (*accountability*). En estandarización destacan **ISO/IEC 22989:2022** (terminología), **ISO/IEC 42001:2023** (sistema de gestión de IA, certificable), **ISO/IEC 23894:2023** (gestión de riesgos) y el **NIST AI RMF** (cuatro funciones: *Govern*, *Map*, *Measure*, *Manage*).

### D. Inteligencia de Negocio (BI), Cuadros de Mando y OLTP vs. OLAP
* **Arquitectura BI y Data Warehouse:** Los datos operacionales se integran mediante procesos **ETL** (Extracción, Transformación y Carga) hacia el almacén de datos. Conviene distinguir los enfoques de **Bill Inmon** frente a **Ralph Kimball**, así como la diferencia entre un **Dashboard** (cuadro de mando operativo/táctico) y un **Scorecard** (Cuadro de Mando Integral o *Balanced Scorecard*, ligado a objetivos estratégicos).
* **OLTP vs. OLAP:** **OLTP** (*Online Transaction Processing*) gestiona la operativa transaccional diaria; **OLAP** (*Online Analytical Processing*) se orienta al análisis multidimensional e histórico para la toma de decisiones.
* **Modelos dimensionales:** **Estrella** (una tabla de hechos conectada a tablas de dimensiones desnormalizadas), **Copo de nieve** (dimensiones normalizadas en subtablas; Kimball recomienda evitarlo por penalizar navegación y rendimiento) y **Constelación o galaxia** (varias tablas de hechos comparten tablas de dimensiones).
* **Operaciones OLAP (trampa clásica de test):** **Roll-up (*drill-up*)** sube de nivel agregando datos; **Drill-down (*roll-down*)** baja al detalle; **Slice** fija **una sola dimensión**; **Dice** filtra sobre **varias dimensiones** a la vez.
* **Almacenamiento OLAP:** **MOLAP** (cubos multidimensionales propios; consultas muy rápidas, menor escalabilidad y posible dispersión), **ROLAP** (base de datos relacional con traducción a SQL; alta escalabilidad, consultas más lentas) y **HOLAP** (híbrido: agregados en MOLAP y detalle en ROLAP).

> **Documentación de estudio recomendada (II.6):** *Ethics Guidelines for Trustworthy AI* (AI HLEG, Comisión Europea), marco **NIST AI RMF**, resúmenes de **ISO/IEC 22989** e **ISO/IEC 42001**, y guías específicas actualizadas a la convocatoria 2026 de portales abiertos como *TemarioTAI* (`temariotai.com`), *OposicionesGratis* (`oposicionesgratis.com/temario/tai/tema-6-inteligencia-artificial-negocio-cuadros-mando-oltp-olap`) y *MimirApp* (`mimirapp.study/temario/inteligencia-artificial-business-intelligence-olap.html`).

---

## 2. Bloque I · Tema 7 (Ampliación): Reglamento Europeo de IA y su adaptación en España
*(Equivale al **Tema 2 del Bloque I** en Promoción Interna).*

**Epígrafe añadido:** *Reglamento europeo de inteligencia artificial y su adaptación al ordenamiento jurídico español*.

### A. Reglamento (UE) 2024/1689 y reforma Ómnibus Digital (UE) 2026/1744
* **Norma principal y aplicabilidad:** El **Reglamento (UE) 2024/1689**, de 13 de junio de 2024 (DOUE de 12 de julio de 2024, `DOUE-L-2024-81079`), entró en vigor el **1 de agosto de 2024**. Es directamente aplicable en toda la UE sin necesidad de transposición y no sustituye al RGPD (art. 2).
* **Reforma crítica de 2026:** El **Reglamento (UE) 2026/1744 (Ómnibus Digital sobre IA)**, de 8 de julio de 2026 (publicado el 24 de julio y en vigor desde el **27 de julio de 2026**), modificó 36 artículos del RIA: aplazó el alto riesgo, añadió dos prohibiciones al art. 5, reescribió la alfabetización del art. 4 como obligación de medios (sin exigir un nivel certificable por empleado), equiparó en ventajas a las pequeñas empresas de mediana capitalización (*small mid-caps*) y sustituyó en la versión española «ultrasuplantación» por «ultrafalsificación».
* **Exclusiones (art. 2):** Quedan fuera fines militares/defensa/seguridad nacional, I+D previo a comercialización, uso puramente personal no profesional y licencias libres/código abierto (salvo si son de alto riesgo, GPAI o prácticas prohibidas).
* **Operadores y Sector Público:** Distingue **proveedor** (desarrolla y comercializa/pone en servicio bajo su marca) y **responsable del despliegue (*deployer*)** (usa la IA en actividad profesional). Un *deployer*, importador o distribuidor pasa a ser proveedor si coloca su marca, hace una modificación sustancial o cambia la finalidad convirtiendo un sistema en alto riesgo. Los **organismos públicos** y entidades que presten servicios públicos (así como solvencia crediticia y seguros de vida/salud) deben hacer una **Evaluación de Impacto en los Derechos Fundamentales (FRIA, art. 27)** antes de desplegar sistemas de alto riesgo.

### B. Niveles de riesgo, GPAI, calendario y sanciones

| Nivel de riesgo | Alcance y ejemplos clave | Obligaciones / Régimen |
| :--- | :--- | :--- |
| **Inaceptable (Prohibido, art. 5)** | 8 prácticas originales (manipulación subliminal, explotación de vulnerabilidades, puntuación social, predicción delictiva por perfil, *scraping* masivo facial, reconocimiento de emociones en trabajo/educación, categorización biométrica sensible e identificación biométrica remota en tiempo real policial salvo excepciones) + **2 nuevas desde 2/12/2026** (imágenes/vídeos/audios sexuales no consentidos y material de abuso sexual infantil) | Prohibición absoluta. Multa máxima: **35 millones € o 7 %** de la facturación mundial anual |
| **Alto riesgo (arts. 6–15)** | **Anexo I** (componentes de seguridad/productos armonizados: sanitarios, maquinaria, aviación, automoción, juguetes) y **Anexo III** (8 áreas: biometría, infraestructuras críticas, educación, empleo, servicios/prestaciones públicas y privadas esenciales, cumplimiento del Derecho, migración/asilo/fronteras, justicia y procesos democráticos) | Gestión de riesgos y calidad (primera norma armonizada **EN 18286:2026**), gobernanza de datos, documentación técnica, registros, transparencia, supervisión humana (art. 14), solidez/precisión/ciberseguridad (art. 15) y evaluación de conformidad. Multa: **15 millones € o 3 %** |
| **Transparencia (art. 50)** | Interacción directa con IA (chatbots), contenido sintético, reconocimiento de emociones/categorización permitidos y ultrafalsificaciones (*deepfakes*) | Informar al usuario y marcar/etiquetar contenido generado o manipulado por IA. Multa: **15 millones € o 3 %** |
| **Riesgo mínimo** | Resto de usos (filtros de spam, asistentes generales de bajo riesgo) | Uso libre (aplican códigos voluntarios, RGPD y deber de alfabetización del art. 4) |

* **Modelos de uso general (GPAI):** Obligaciones específicas desde el 2 de agosto de 2025; presunción de **riesgo sistémico** cuando el cómputo acumulado de entrenamiento supera $10^{25}$ FLOP. Sanción por información falsa o engañosa a autoridades: **7,5 millones € o 1 %** (para pymes, *startups* y *small mid-caps* rige el tope más bajo).
* **Calendario oficial tras el Ómnibus Digital:** 1 ago 2024 (entrada en vigor) → 2 feb 2025 (prohibiciones iniciales y alfabetización art. 4) → 2 ago 2025 (GPAI, gobernanza UE y sanciones) → 27 jul 2026 (vigor Ómnibus 2026/1744) → 2 ago 2026 (aplicación general y transparencia art. 50) → 2 dic 2026 (2 nuevas prohibiciones y fin de prórroga de marcado art. 50.2 para sistemas preexistentes) → 2 ago 2027 (*sandboxes* nacionales y GPAI previos a 2025) → **2 dic 2027 (alto riesgo Anexo III)** → **2 ago 2028 (alto riesgo Anexo I)**.
* **Gobernanza europea:** **Oficina de IA**, **Comité Europeo de IA**, **Foro Consultivo** y **Grupo de expertos científicos**; a escala nacional, Autoridades de Vigilancia del Mercado (AVM), Autoridades Notificantes (AN) y Organismos Notificados (ON).

### C. Adaptación al ordenamiento jurídico español (clave y trampa de examen)
* **RD 729/2023, de 22 de agosto (`BOE-A-2023-18911`):** Aprueba el Estatuto de la **AESIA** (Agencia Española de Supervisión de Inteligencia Artificial), agencia estatal con personalidad jurídica pública, patrimonio propio y autonomía de gestión, adscrita al Ministerio competente en Transformación Digital a través de la Secretaría de Estado de Digitalización e IA. **Sede física: A Coruña** (edificio *La Terraza*). Órganos de gobierno: **Presidencia** y **Consejo Rector**; órgano ejecutivo: **Dirección**. Actúa como autoridad nacional de supervisión y punto de contacto único ante la Comisión Europea.
* **RD 817/2023, de 8 de noviembre (`BOE-A-2023-22767`):** Regula el **entorno controlado de pruebas (*sandbox*)** español de IA para AAPP y entidades privadas seleccionadas (sin contraprestación económica; su autoevaluación no surte efectos fuera del *sandbox*).
* **Las 16 Guías prácticas de la AESIA:** Sin carácter vinculante, fruto del piloto de *sandbox*: 2 introductorias (01–02), 13 técnicas (03 Evaluación de conformidad, 04 Gestión de calidad, 05 Gestión de riesgos, 06 Vigilancia humana, 07 Datos y gobernanza, 08 Transparencia, 09 Precisión, 10 Solidez, 11 Ciberseguridad, 12 Registros, 13 Vigilancia poscomercialización, 14 Gestión de incidentes, 15 Documentación técnica) y el manual de checklist (16).
* **Trampa crítica de examen:** El *Proyecto de Ley para el buen uso y la gobernanza de la inteligencia artificial* aprobado por el Consejo de Ministros en mayo de 2026 **caducó en octubre de 2026** por la disolución de las Cortes (BOCG de 4 de noviembre de 2026), de modo que a diciembre de 2026 **no hay ley ordinaria española de gobernanza de IA en vigor**. En el ámbito judicial rige la Instrucción del CGPJ (`BOE-A-2026-2205`, uso estrictamente asistencial y validación humana).

> **Documentación oficial descargable (I.7):** Texto consolidado en EUR-Lex del **Reglamento (UE) 2024/1689** (`CELEX:02024R1689-20260727`) y del **Reglamento (UE) 2026/1744** (`CELEX:32026R1744`); en el BOE, **RD 729/2023** (`BOE-A-2023-18911`) y **RD 817/2023** (`BOE-A-2023-22767`); las **16 guías prácticas** en `aesia.digital.gob.es/es/guias`; y la guía de la **AEPD** *Adecuación al RGPD de tratamientos que incorporan Inteligencia Artificial*.

---

## 3. Bloque I · Tema 8 (Ampliación): Guías CCN-STIC 800
*(Equivale al **Tema 3 del Bloque I** en Promoción Interna).*

**Epígrafe añadido:** *Guías CCN-STIC 800* (dentro del tema de acceso electrónico, ENS RD 311/2022, ENI y NTI).

### A. Estructura funcional y catálogo de guías nucleares
Las guías de la **Serie CCN-STIC 800** del Centro Criptológico Nacional (CCN) constituyen el cuerpo doctrinal para implantar, verificar y auditar el **Esquema Nacional de Seguridad (RD 311/2022)**. La guía marco **CCN-STIC 8001 (ENS 360)** las agrupa en seis categorías funcionales: adecuación y cumplimiento; auditoría y certificación; análisis y gestión de riesgos; gobernanza, roles y organización; medidas de protección, cloud y contratación; y **Perfiles de Cumplimiento Específico (PCE)**.

| Guía CCN-STIC | Título y objeto esencial para el examen |
| :--- | :--- |
| **800** | *Glosario de términos y abreviaturas del ENS*. |
| **801** | *Responsabilidades y Funciones en el ENS* (actualizada en nov. 2026): desarrolla los **4 roles del art. 11 ENS** (Información, Servicio, Seguridad y Sistema). |
| **802** | *Auditoría de cumplimiento del ENS* (actualizada en abr. 2026; auditoría obligatoria cada **2 años** en sistemas de categoría Media y Alta; incluye anexo para PCE 890). |
| **803** | *Valoración de los sistemas en el ENS*: categorización (**Básica, Media, Alta**) según las 5 dimensiones (Confidencialidad, Integridad, Disponibilidad, Autenticidad y Trazabilidad). |
| **804** | *Medidas de implantación del ENS*: guía práctica del Anexo II (Marco Organizativo, Operacional y Medidas de Protección). |
| **805 / 806** | **805**: *Política de Seguridad de la Información* (act. nov. 2026); **806**: *Plan de Adecuación al ENS*. |
| **807** | *Criptología de empleo en el ENS* (act. nov. 2026): algoritmos, protocolos y longitudes de clave aprobados. |
| **808 / 809** | **808**: *Verificación del cumplimiento del ENS* (act. abr. 2026, tablas de comprobación); **809**: *Declaración de Conformidad* (autoevaluación en Básica, certificación externa acreditada en Media/Alta). |
| **812 / 817** | **812**: *Seguridad en entornos y aplicaciones web*; **817**: *Gestión de ciberincidentes* (**5 niveles de peligrosidad**: Crítico, Muy Alto, Alto, Medio, Bajo; notificación al CCN-CERT mediante **LUCIA**). |
| **821 / 822** | **821**: *Normas de seguridad en el ENS*; **822**: *Procedimientos de seguridad*. |
| **823** | *Seguridad en entornos Cloud / Adopción de servicios en la nube* (ed. 2026 + Anexo de clausulado y SLA; conexión directa con Tema IV.3). |
| **824 / 825** | **824**: *Información del estado de seguridad* (asociada a **INES**); **825**: *ENS e ISO/IEC 27001*. |
| **827 / 830 / 831** | **827**: *Dispositivos móviles*; **830**: *Ámbito de aplicación del ENS*; **831**: *Registro de actividad de los usuarios*. |
| **881–897 (PCE)** | Guías sectoriales y Perfiles de Cumplimiento Específico: **881/881A** (Universidades), **882/883** (Entidades Locales), **887/888** (AWS y Google Cloud/Contenedores), **890** (PCE Requisitos Fundamentales), **891** (Salud), **896** (Servicios de Seguridad Gestionados) y **897** (Justicia). |

### B. Claves y trampas de examen (Roles 801 y Herramientas CCN)
* **Separación de roles (CCN-STIC 801 / art. 11 ENS):** El *Responsable de la Información* determina los requisitos y valoración de la información; el *Responsable del Servicio* fija los requisitos de los servicios prestados; el *Responsable de la Seguridad* supervisa medidas, elabora la Declaración de Aplicabilidad y gestiona incidentes; y el *Responsable del Sistema* implementa y opera la seguridad en el día a día. **Trampa clásica:** la función de seguridad debe estar **diferenciada** de la prestación del servicio y de la operación del sistema; un **SOC** es capacidad técnica de la función de seguridad, no una extensión del Responsable del Sistema.
* **Herramientas del CCN:** Memoriza la tríada **LUCIA** (gestión y notificación de incidentes, guía 817), **INES** (Informe Nacional del Estado de Seguridad, guía 824) y **AMPARO** (soporte a la implantación y adecuación al ENS).

> **Documentación oficial descargable (I.8):** Catálogo íntegro gratuito en el portal del **CCN-CERT** (`ccn-cert.cni.es/es/series-ccn-stic/800-guia-esquema-nacional-de-seguridad`), priorizando la lectura panorámica de **CCN-STIC 8001 (ENS 360)** y los índices y cuadros de **801, 802, 803, 804, 807, 808, 817 y 823**.

---

## 4. Bloque II · Tema 2 (Ampliación): Elementos de videoconferencia
*(Equivale al **Tema 1 del Bloque II** en Promoción Interna. Al estar en el Bloque II, es susceptible de aparecer en el supuesto práctico).*

**Epígrafe añadido:** *Elementos de videoconferencia* (junto a periféricos de impresión, almacenamiento, visualización y digitalización).

### A. Equipamiento, códecs, protocolos y arquitecturas multipunto
* **Hardware y procesamiento audiovisual:** Cámaras (webcams USB y cámaras PTZ de sala), micrófonos, altavoces y técnicas DSP esenciales para inteligibilidad: cancelación de eco acústico (**AEC**), control automático de ganancia (**AGC**) y supresión de ruido.
* **Códecs de audio y vídeo:** En **WebRTC** son **obligatorios** en vídeo **VP8** y **H.264**, y en audio **Opus** y **G.711**. En VoIP/videoconferencia corporativa también destaca **G.729** (audio de bajo ancho de banda).
* **Protocolos y puertos clave de examen:**

| Protocolo / Estándar | Función principal | Puerto / Cifrado típico |
| :--- | :--- | :--- |
| **H.323 (ITU-T)** | Suite binaria clásica de señalización y control de salas (usa *Gatekeeper*, *Gateway*, MCU) | **TCP 1720** (señalización de llamada) |
| **SIP (IETF)** | Protocolo textual de señalización de sesiones multimedia (usa Registrador SIP, Proxy, SBC) | **5060** (UDP/TCP) y **5061** (SIP sobre TLS / SIPS) |
| **RTP / RTCP / SRTP** | **RTP**: transporte de audio/vídeo en tiempo real; **RTCP**: control de calidad (pérdida, *jitter*); **SRTP**: cifrado de medios | Sobre UDP; WebRTC exige siempre **DTLS-SRTP** |
| **WebRTC + ICE/STUN/TURN** | Videoconferencia nativa en navegador sin *plugins*; **STUN** descubre IP/puerto tras NAT y **TURN** actúa de relé cuando no cabe conexión directa | **STUN/TURN: puerto 3478** |

* **Arquitecturas multipunto y elementos de borde:**
  * **MCU (*Multipoint Control Unit*):** Mezcla, decodifica y recodifica todos los flujos en un servidor central; tradicional en salas SIP/H.323, pero exige muy alta CPU e introduce latencia.
  * **SFU (*Selective Forwarding Unit*):** Reenvía selectivamente los flujos sin mezclar ni transcodificar; menor CPU y latencia, arquitectura dominante en soluciones WebRTC modernas (ej. Jitsi Meet).
  * **Elementos de infraestructura:** *Gatekeeper* (H.323), Registrador SIP, Pasarela (*Gateway*) de interconexión y **SBC (*Session Border Controller*)** en perímetro.

> **Documentación de estudio recomendada (II.2):** Estándares IETF (**SIP**, **RTP/RTCP**, **STUN/TURN/ICE**, **WebRTC**), familia **ITU-T H.323** y guías resumidas de VoIP y periféricos orientadas a TAI/GSI (`oposicionesgratis.com/temario/tai/tema-2-perifericos-conectividad-impresion-almacenamiento-visualizacion`, `mareosdeungeek.es/tai-b2-t02-perifericos-almacenamiento/` y `preparagsi.com/voip-sip-h323-rtp-codecs-gsi/`).

---

## 5. Bloque III · Tema 9 (Ampliación): Metodologías Clásicas y Ágiles e Integración Continua (CI/CD)
*(Idéntico en Promoción Interna. Es históricamente el **2.º tema más preguntado** del test TAI).*

**Epígrafe concretado/ampliado:** *Metodologías de desarrollo de aplicaciones: enfoques clásicos y ágiles. Modelos de integración continua: herramientas y aplicaciones*.

### A. Enfoques clásicos (Métrica v3 / Cascada) vs. Ágiles (Scrum / XP)
* **Modelo en cascada vs. ágil:** El enfoque clásico sigue fases secuenciales con planificación cerrada inicial, mientras que los enfoques ágiles (**Scrum**, **Extreme Programming — XP**) trabajan en iteraciones cortas con entregas incrementales, adaptación al cambio y pruebas continuas.
* **Métrica Versión 3 (CSI/MAP, 2001):** Aunque pierde protagonismo frente a Scrum, la CPS sigue preguntando su arquitectura y definiciones de pruebas:
  * **7 Procesos principales:** *Planificación* (**PSI**); *Desarrollo* (**EVS** Estudio de Viabilidad, **ASI** Análisis, **DSI** Diseño, **CSI** Construcción, **IAS** Implantación y Aceptación); y *Mantenimiento* (**MSI**).
  * **4 Interfaces transversales:** Aseguramiento de la Calidad, Seguridad, Gestión de Configuración y Gestión de Proyectos.
  * **6 Tipos de pruebas** (consideradas *práctica*, no técnica): Unitarias, **Integración** (ensamblaje/interfaces entre componentes), **Sistema** (sistema completo y sus relaciones externas), Implantación, Aceptación y Regresión.

### B. Integración Continua (CI), Entrega Continua (CD), Despliegue Continuo y GitOps
* **Distinción obligatoria de examen (`CI` vs. `CD`):**
  * **Integración Continua (CI):** Cada cambio enviado al repositorio se compila (*build*) y se valida con pruebas automatizadas (*lint*, unitarias, análisis de seguridad) para detectar errores en minutos (*fail fast*).
  * **Entrega Continua (*Continuous Delivery*):** Mantiene siempre el código verificado en estado desplegable, pero el paso a producción exige una **aprobación o activación manual** (puerta manual).
  * **Despliegue Continuo (*Continuous Deployment*):** Elimina la aprobación manual; todo cambio que supere todas las fases del *pipeline* pasa **automáticamente a producción**.
  * **DevOps vs. CI/CD:** DevOps es la cultura organizativa de colaboración entre desarrollo y operaciones; CI/CD es su herramienta principal de automatización.
* **Herramientas de *Pipeline-as-Code* y GitOps:**

| Herramienta / Modelo | Fichero o mecanismo clave | Rasgos distintivos de examen |
| :--- | :--- | :--- |
| **Jenkins** | **`Jenkinsfile`** (DSL en Groovy; declarativo o *scripted*) | Servidor *open-source* autoalojado en Java (controlador + agentes), extensible con >1.800 plugins |
| **GitLab CI/CD** | **`.gitlab-ci.yml`** | Integrado en GitLab; *stages* explícitos ejecutados por *GitLab Runners* |
| **GitHub Actions** | Archivos YAML en **`.github/workflows/`** | Nativo de GitHub (cloud o *self-hosted runners*); *jobs* en paralelo salvo cláusula `needs` |
| **GitOps (ej. Argo CD)** | Estado deseado declarativo en Git | Principios de **OpenGitOps** para sincronización y reconciliación continua de despliegues |

* **Trampa vinculada del mismo Tema III.9:** No confundas herramientas de **control de versiones** (**Git**, **Apache Subversion/SVN**, **CVS**) con herramientas de **pruebas** (**Selenium**, **Cucumber**); repasa los comandos críticos de Git (`diff`, `branch`, `switch`/`checkout`, `merge`, `reset`, `cherry-pick`, `stash`) y las diferencias entre **Git Flow** y **GitHub Flow**.

> **Documentación oficial descargable (III.9):** Portal de Administración Electrónica (PAe) para todos los PDF oficiales de **Métrica v3** (`administracionelectronica.gob.es/documentacion/metodologias-guias/pae-metrica-v3`), la *Guía Scrum* oficial, la documentación de **OpenGitOps** y las guías de referencia de *Jenkinsfile*, *GitLab CI* y *GitHub Actions*.

---

## 6. Bloque IV · Tema 3 (Ampliación): Cloud Computing
*(Idéntico en Promoción Interna. Comparte tema con servidores de correo, contenedores y microservicios).*

**Epígrafe añadido:** *Cloud Computing. IaaS, PaaS, SaaS. Nubes privadas, públicas e híbridas*.

### A. Estándar NIST SP 800-145: 5 características, 3 servicios y 4 despliegues
El documento **NIST SP 800-145** (*The NIST Definition of Cloud Computing*) es la referencia obligatoria para el test y se memoriza mediante la regla **5 – 3 – 4**:
1. **5 Características esenciales:** *Autoservicio bajo demanda* (*on-demand self-service*), *acceso amplio a la red* (*broad network access*), *agrupación de recursos* (*resource pooling* / *multi-tenancy*), *elasticidad rápida* (*rapid elasticity*) y *servicio medido* (*measured service*).
2. **3 Modelos de servicio (+ 2 especializaciones en CCN-STIC 823):**
   * **IaaS** (*Infraestructura como Servicio*): el proveedor (CSP) suministra cómputo, red y almacenamiento virtual/físico; el cliente (CSC) gestiona sistema operativo, arquitectura de sistemas, aplicaciones y datos.
   * **PaaS** (*Plataforma como Servicio*): el proveedor gestiona infraestructura y plataforma de ejecución; el cliente gestiona sus aplicaciones y datos (arquitectura compartida).
   * **SaaS** (*Software como Servicio*): el proveedor gestiona y protege la pila completa incluida la aplicación; el cliente configura políticas de uso y gestiona sus datos.
   * **Especializaciones:** **CaaS** (*Containers as a Service*, especialización de IaaS ligada a Docker/Kubernetes) y **FaaS** (*Functions as a Service* / *serverless*, especialización de PaaS).
3. **4 Modelos de despliegue:** **Pública** (infraestructura compartida abierta a múltiples clientes), **Privada** (uso exclusivo de una organización), **Híbrida** (combinación enlazada de dos o más nubes independientes) y **Comunitaria** (compartida por organizaciones con requisitos o fines comunes).

### B. Modelo de responsabilidad compartida, ENS (CCN-STIC 823) y Nube SARA

| Dimensión en el sector público | Regla clave de examen |
| :--- | :--- |
| **Responsabilidad última (CCN-STIC 823)** | El cliente público (**CSC**) conserva **siempre** la responsabilidad última de seguridad y cumplimiento; migrar a la nube no exime del ENS (RD 311/2022, art. 2.3 obliga también a los proveedores contratados). |
| **Matriz de responsabilidad (Anexo B 823)** | Distingue controles **CSC** (cliente: política `org.1`, normativa `org.2`, arquitectura IaaS `op.pl.2`), **CSP** (proveedor: arquitectura/protección SaaS `op.pl.2`) y **COMP** (compartida y fijada en contrato, SLA y Declaración de Aplicabilidad: procedimientos `org.3`, autorización `org.4`, análisis de riesgos `op.pl.1`, arquitectura PaaS `op.pl.2`). |
| **Soberanía y ubicación del dato** | El **art. 46 bis de la Ley 40/2015** (introducido por RDL 14/2019) obliga a ubicar dentro de la **Unión Europea** los sistemas que traten determinadas categorías de datos públicos para garantizar soberanía y evitar leyes extraterritoriales. |
| **Nube SARA (AGE)** | Servicio declarado compartido de **nube híbrida** (nodos privados y públicos) sobre la Red SARA que provee principalmente **IaaS** y servicios transversales como el alojamiento de infraestructuras o el Portafirmas en la nube. |

> **Documentación oficial descargable (IV.3):** **NIST SP 800-145** (`csrc.nist.gov/pubs/sp/800/145/final`), **Guía CCN-STIC 823** (*Seguridad en la Adopción de Servicios en la Nube*, edición 2026 + Anexo SLA en `ccn-cert.cni.es`), **art. 46 bis de la Ley 40/2015** (BOE) y ficha oficial de **Nube SARA** en el CTT del PAe (`administracionelectronica.gob.es/ctt/nubesara`).