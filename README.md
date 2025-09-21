# Taller Práctico #1

## Caso de Estudio: Optimización de la Atención al Cliente en una Empresa de E-commerce

El objetivo del taller es revisar un caso de estudio que se centra en "Acelerar y mejorar la calidad de las respuestas en el servicio de atención al cliente" de una empresa de comercio electrónico.

La empresa, llamada "EcoMarket", vende productos sostenibles y está experimentando un rápido crecimiento. Han notado un cuello de botella en su departamento de soporte, que recibe miles de consultas diarias a través de chat, correo electrónico y redes sociales. El 80% de estas consultas son repetitivas (estado del pedido, devoluciones, características del producto) y el 20% restante son más complejas, requiriendo un toque humano y empatía (quejas, problemas técnicos, sugerencias). Actualmente, el tiempo de respuesta promedio es de 24 horas, lo que está afectando la satisfacción del cliente.

---

## Fase 1: Selección y Justificación del Modelo de IA

Para resolver el problema de atención al cliente en EcoMarket, la propuesta es implementar un modelo de lenguaje pequeño combinado con una capa de recuperación de información (RAG) que se conecte directamente a las fuentes internas de la empresa, como la base de datos de pedidos, el catálogo de productos y las políticas de devoluciones. Esta elección se fundamenta en la necesidad de contar con una solución que sea al mismo tiempo precisa, escalable y económicamente viable, evitando depender de modelos demasiado grandes y costosos, pero garantizando un nivel de fluidez suficiente para interactuar con los clientes de forma natural y empática.

Un modelo pequeño ofrece ventajas importantes frente a un modelo de propósito general de gran tamaño. En primer lugar, reduce significativamente los costos de operación y el tiempo de respuesta, lo cual es crítico cuando se reciben miles de consultas diarias. En segundo lugar, al integrarse con el sistema interno de EcoMarket mediante RAG, se asegura que las respuestas sean fidedignas y actualizadas, evitando que el modelo invente información sobre pedidos o políticas. Por otro lado, un chatbot basado solo en reglas no tendría la flexibilidad necesaria para manejar el lenguaje natural variado de los clientes, por lo que la opción híbrida representa un mejor equilibrio.

La solución también contempla la posibilidad de un escalamiento automático hacia agentes humanos en los casos más complejos o sensibles (aproximadamente el 20% de las consultas). En estos escenarios, el sistema no intentaría resolver por completo la interacción, sino que prepararía un resumen con el historial del cliente, el estado del pedido y la información relevante para que el agente humano continúe la conversación sin pérdida de contexto. De esta forma, el modelo no reemplaza al personal de soporte, sino que lo complementa y lo empodera, reduciendo la carga de trabajo repetitiva y permitiendo que los agentes se concentren en situaciones que requieren juicio, empatía o negociación.

En cuanto a la calidad de la respuesta, la arquitectura propuesta garantiza que el 80% de las consultas repetitivas se resuelvan de manera automática, precisa y en segundos, mientras que las solicitudes más complejas se atienden con rapidez gracias a la transferencia con contexto a un agente real. Además, la modularidad de esta solución permite mejorar progresivamente el sistema: en una primera etapa se usaría el LLM pequeño con RAG, y en una segunda etapa podría realizarse un ajuste fino ligero con conversaciones históricas (sin información sensible) para adaptar el tono y estilo de las respuestas al lenguaje propio de la marca EcoMarket.

### Arquitectura Propuesta

```text
                ┌────────────────────────────┐
                │        Cliente             │
                │  (chat, email, redes)      │
                └─────────────┬──────────────┘
                              │
                              ▼
                ┌────────────────────────────┐
                │     Orquestador de Soporte │
                └─────────────┬──────────────┘
                              │
          ┌───────────────────┴────────────────────┐
          │                                        │
          ▼                                        ▼
┌─────────────────────┐                  ┌─────────────────────┐
│ Router de Intención │                  │  Conectores de Datos│
│ (clasifica consulta)│                  │ - Pedidos           │
│                     │                  │ - Productos         │
└─────────┬───────────┘                  │ - Políticas         │
          │                              └─────────┬───────────┘
          │                                        │
          ▼                                        │
┌─────────────────────┐                            │
│        Capa RAG     │ <──────────────────────────┘
│ (FAQ, políticas,    │
│ descripciones)      │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│     LLM Pequeño     │
│ (genera respuesta   │
│ clara y empática)   │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ Escalamiento Humano │
│ - Casos complejos   │
│ - Baja confianza    │
│ - Transferencia con │
│   contexto completo │
└─────────────────────┘
```

---

## Fase 2: Evaluación de Fortalezas, Limitaciones y Riesgos Éticos

La principal fortaleza de la solución propuesta es su capacidad para reducir de manera drástica los tiempos de respuesta al atender de forma automática el 80% de las consultas repetitivas que hoy saturan el canal de soporte. Al estar disponible las 24 horas, los 7 días de la semana, el modelo garantiza una atención continua sin depender de horarios laborales, lo cual mejora la experiencia del cliente en un contexto de comercio electrónico que opera sin interrupciones. Otra fortaleza clave es la integración con las bases de datos internas de EcoMarket, lo que permite que las respuestas se fundamenten en información confiable y actualizada, asegurando precisión en temas sensibles como estados de pedidos, devoluciones y características de productos. Además, al incluir un mecanismo de escalamiento hacia agentes humanos con todo el contexto, la solución empodera al personal de soporte, liberándolo de tareas repetitivas y permitiendo que concentre sus esfuerzos en casos complejos donde el trato humano marca la diferencia.

No obstante, la propuesta también tiene limitaciones que deben reconocerse. Un modelo de lenguaje pequeño, incluso combinado con RAG, no siempre será capaz de manejar situaciones que impliquen una alta carga emocional o conflictos delicados con clientes. En estos escenarios, la empatía genuina de un agente humano sigue siendo insustituible. Además, la calidad de las respuestas automáticas dependerá de la integridad y consistencia de las bases de datos internas: si la información de pedidos o políticas está incompleta o desactualizada, el modelo puede transmitir errores al cliente. Otra limitación es que, aunque el sistema aprenda a reconocer la mayoría de intenciones, habrá consultas ambiguas o poco claras que requieran intervención manual.

En cuanto a los riesgos éticos, uno de los más relevantes es el riesgo de alucinaciones del modelo, es decir, que genere respuestas inventadas cuando la información no esté disponible en sus fuentes. Esto podría causar confusión y afectar la confianza en EcoMarket. Otro riesgo es el sesgo: si el modelo fue entrenado con datos que reflejan prejuicios, podría dar respuestas que favorezcan o discriminen de manera involuntaria a ciertos clientes. También está el riesgo asociado a la privacidad de los datos, ya que el sistema utilizará información sensible como nombres, direcciones o historiales de compra; por lo tanto, se deben aplicar mecanismos de anonimización, encriptación y cumplimiento de normativas como la protección de datos personales. Finalmente, no puede ignorarse el impacto laboral: la automatización podría generar preocupación entre los agentes de servicio al cliente. Es importante aclarar que el objetivo no es reemplazarlos, sino complementar su trabajo: el modelo se ocupa de las tareas repetitivas y los agentes humanos se enfocan en los casos complejos, mejorando tanto la productividad como la calidad del empleo.

---

## Fase 3: Aplicación de la Ingeniería de Prompts

En esta fase del taller se trabajó la **ingeniería de prompts** para un caso práctico de atención al cliente en **EcoMarket**.  El objetivo es demostrar cómo un modelo de lenguaje puede responder de forma clara, cálida y profesional en dos escenarios clave:

1. **Consulta de estado de pedido**  
   El cliente proporciona un número de seguimiento y el asistente devuelve el estado, la fecha estimada de entrega, el enlace de rastreo y, en caso de retrasos, explica la causa con empatía.  

2. **Solicitud de devolución de producto**  
   El cliente solicita la devolución de un producto identificado por SKU. El asistente valida si cumple con la política de devoluciones (categoría, días desde la entrega, estado abierto/cerrado) y responde de manera clara, ofreciendo pasos concretos si es elegible o alternativas si no lo es.  

---

### 📂 Estructura del proyecto

```

├── app.py                # Script principal con CLI
├── settings.toml         # Configuración del modelo y prompts
├── orders.json           # Pedidos ficticios para pruebas
├── products.json         # Productos ficticios para pruebas
├── returns_policy.md     # Políticas de devolución ampliadas
└── README.md             # Documentación de la fase 3
```

---

### ⚙️ Requisitos e instalación

1. **Python 3.10+**  
   Se recomienda crear un entorno virtual:  
   ```bash
   python -m venv venv
   venv\Scripts\activate      
   ```

2. **Dependencias**  
   ```bash
   python -m pip install openai
   python -m pip install -r requirements.txt
   ```

3. **Modelo**  
   - **OpenAI API**: requiere exportar la variable de entorno `OPENAI_API_KEY`.  
   - **Ollama** (gratis, local):  
     - Instalar desde [https://ollama.com](https://ollama.com).  
     - Descargar un modelo ligero, por ejemplo:  
       ```bash
       ollama pull phi3:mini
       ```
     - El archivo `settings.toml` ya está configurado para usar `phi3:mini` por defecto.  

---

### Uso del programa

El script `app.py` funciona desde la línea de comandos con dos subcomandos:  

#### 1. Consultar estado de pedido
```bash
python app.py order --tracking {NUMERO_DE_SEGUIMIENTO}
```

#### 2. Solicitar devolución de producto
```bash
python app.py return --sku {IDENTIFICADOR_DEL_PREFUCTO} --days_since_delivery {DIAS} --opened
```

Parámetros:  
- `--tracking`: número de seguimiento del pedido.  
- `--sku`: identificador del producto.  
- `--days_since_delivery`: días transcurridos desde la entrega.  
- `--opened`: indicar si el producto fue abierto (opcional, por defecto es cerrado).  

---

### 📌 Ejemplos

#### Ejemplo 1: Estado de pedido con retraso
```bash
python app.py order --tracking TRK-0003
```

Salida esperada:
```
Hola, antes que nada quiero agradecerte profundamente por haberte puesto en contacto con nosotros y por confiar en EcoMarket para tu compra. 

Revisé el estado de tu pedido con número de seguimiento TRK-0003 y encontré la siguiente información:  
Estado actual: Retrasado  
Fecha estimada de entrega: 2025-09-26  
Enlace de rastreo: https://track.eco/0003  

He notado que existe un retraso debido a una operación en la empresa de paquetería. Entiendo lo frustrante que puede ser y te pido disculpas sinceras por este inconveniente. Estamos trabajando de cerca con el transportador para garantizar que recibas tu pedido lo antes posible. 

Si necesitas más ayuda, recuerda que puedes escribirnos en el chat 24/7, al correo contacto@ecomarket.com o llamarnos al +1-800-ECOMARKET.
```

---

#### Ejemplo 2: Producto no elegible para devolución
```bash
python app.py return --sku SKU-001 --days_since_delivery 5 --opened
```

Salida esperada:
```
Hola, agradezco mucho que nos hayas contactado y que confíes en EcoMarket para tus compras. 
Revisé la información del producto con SKU SKU-001 y debo informarte con toda transparencia que este artículo no puede devolverse porque pertenece a la categoría de higiene o perecederos, o bien porque ya ha sido abierto. Estas restricciones están establecidas por razones sanitarias y de seguridad.

Entiendo que esta no es la respuesta que esperabas y lamento sinceramente la situación. Como alternativa, podemos ofrecerte un cupón del 10% de descuento en tu próxima compra como muestra de nuestro compromiso contigo. 

Si tienes alguna pregunta o deseas hablar sobre otras opciones, por favor no dudes en comunicarte directamente con nosotros mediante el chat de soporte 24/7, el correo electrónico contacto@ecomarket.com o llamando al +1-800-ECOMARKET. Estoy aquí para apoyarte en todo lo que necesites.
```

---

#### Ejemplo 3: Producto elegible para devolución
```bash
python app.py return --sku SKU-004 --days_since_delivery 10
```

Salida esperada:
```
Hola, muchas gracias por contactarnos y por confiar en EcoMarket con tu compra del producto con SKU SKU-004. 
He revisado tu caso y confirmo que el producto es elegible para devolución.

Para proceder, por favor sigue estos pasos:  
1. Ingresa a tu cuenta en EcoMarket y dirígete a la sección "Mis pedidos".  
2. Solicita la devolución y descarga la etiqueta de envío.  
3. Empaca el producto en su empaque original.  
4. Entrégalo al transportador asignado o en el punto autorizado más cercano.  

En cuanto recibamos el producto, procesaremos tu reembolso en un plazo de 5 a 7 días hábiles. 

Si tienes alguna pregunta o necesitas ayuda durante el proceso, puedes comunicarte con nosotros en cualquier momento mediante el chat de soporte 24/7, escribirnos al correo contacto@ecomarket.com o llamarnos al +1-800-ECOMARKET.
```

---