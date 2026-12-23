
# Conecta Company | AWS Cloud Contact Center

![AWS](https://img.shields.io/badge/AWS-232F3E)
![Amazon Connect](https://img.shields.io/badge/Amazon_Connect-FF9900)
![Amazon Lex V2](https://img.shields.io/badge/Amazon_Lex_V2-0073BB)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31)

**Implementación técnica: Yurany Amortegui**

## Descripción del proyecto

Implementación de un Contact Center en la nube para
Conecta Company, orientado a automatizar la atención
al cliente mediante un chatbot integrado con agentes
humanos.

Proyecto práctico desarrollado en el marco del
AWS Connect Challenge LATAM.

## Arquitectura de la solución

```mermaid
flowchart TD
    A[Cliente] --> B[Sitio web - Amazon S3]
    B --> C[Chat Widget]
    C --> D[Amazon Connect]
    D --> E[Contact Flow]
    E <--> F[Amazon Lex V2]
    E --> G[Colas de atención]
    G --> H[Agente - CCP]
    D --> I[Metrics y Contact Search]
```

## Tecnologías utilizadas

- Amazon Connect
- Amazon Lex V2
- Amazon S3
- Contact Control Panel (CCP)
- HTML, CSS y JavaScript
- JSON

## Implementación técnica

| Fase | Implementación |
|---|---|
| Módulo 1 | Frontend y alojamiento web en Amazon S3. |
| Módulo 2 | Instancia de Amazon Connect e integración del Chat Widget. |
| Módulo 3 | Contact Flows, Amazon Lex V2 y enrutamiento de contactos. |
| Módulo 4 | Pruebas funcionales, atención por agentes y análisis de métricas. |

## Resolución de problemas técnicos

Durante la implementación se identificaron
inconvenientes relacionados con la configuración
del idioma y la integración de Amazon Lex V2
con los Contact Flows.

Se realizaron ajustes de configuración y validaciones
funcionales para garantizar el reconocimiento de
intenciones y el correcto enrutamiento de contactos.

## Resultados obtenidos

- Sitio web con canal de atención por chat.
- Automatización de conversaciones mediante chatbot.
- Enrutamiento de solicitudes comerciales y de soporte.
- Transferencia de conversaciones a agentes humanos.
- Validación de contactos atendidos y métricas operativas.

## Código y evidencias

- [Frontend del proyecto](frontend/)
- [Contact Flow en formato JSON](contact-flow/)
- [Documentación y evidencias técnicas](evidencias/)

## Competencias desarrolladas

- AWS Cloud Computing
- Cloud Contact Centers
- Conversational AI
- Contact Flow Development
- Cloud Services Integration
- Technical Troubleshooting
- Functional Testing
- Technical Documentation

## Autoría y referencia

Implementación individual realizada por
**Yurany Amortegui**, basada en el laboratorio
[AWS Connect Challenge LATAM](https://github.com/In2clouds-Brazil/aws-connect-challenge-latam)
de In2clouds-Brazil.

