# SOC Analyst L1 Lab

Laboratorio práctico de ciberseguridad orientado a mi formación como Analista SOC, documentando ejercicios de monitoreo, triaje de alertas, análisis de logs y respuesta a incidentes, aplicando metodologías y formatos de reporte propios de la industria.

## Sobre este repositorio

Soy estudiante de segundo año de la carrera de Ciberseguridad. Cuento con una base teórica sólida (tipos de malware, fundamentos de redes, conceptos de seguridad defensiva y ofensiva), pero aún me falta desarrollar experiencia práctica real.

Este repositorio documenta ese proceso: cada laboratorio que realizo —ya sea un ejercicio de ataque en entorno controlado, un análisis de logs o una investigación de alertas— queda registrado con el mismo nivel de rigurosidad y formato que se espera de un reporte profesional, aunque mi nivel actual sea el de un analista junior en formación.

El objetivo final es construir un portafolio de evidencia práctica verificable, de cara a postulaciones a puestos de Analista SOC (Nivel 1).

## Entorno de laboratorio

Todos los ejercicios se realizan en un entorno virtualizado y controlado, sin afectar sistemas de terceros: un SIEM (Wazuh), un endpoint Windows 11 con Sysmon y un equipo atacante (Kali Linux), conectados en una red NAT de VirtualBox. Las maquinas se comunican entre si y tienen salida a internet, pero no aceptan conexiones entrantes desde el exterior, salvo el dashboard del SIEM, accesible unicamente desde el equipo anfitrion.
El detalle completo de la infraestructura (máquinas virtuales, topología de red, herramientas instaladas) está documentado en [`lab-setup.md`](./lab-setup.md).

## Metodología

Cada laboratorio documentado en este repositorio sigue una estructura fija, pensada para reflejar cómo se reporta un hallazgo en un entorno profesional real:

1. **Objetivo** — qué se buscaba investigar o simular
2. **Entorno del laboratorio** — máquinas y herramientas involucradas
3. **Herramientas utilizadas**
4. **Proceso de investigación / ejecución**
5. **Hallazgos**
6. **Indicadores de Compromiso (IOCs)** — cuando aplique
7. **Mapeo a MITRE ATT&CK** — cuando aplique
8. **Conclusión y recomendaciones**

Cuando una sección no aplica a un ejercicio puntual (por ejemplo, un ejercicio de triaje sin IOCs claros), se deja explícitamente aclarado en vez de omitirse sin explicación.

## Estructura del repositorio

```
soc-analyst-labs/
│
├── README.md
├── lab-setup.md
├── templates/
│   └── report-template.md    ← formato base de cada informe
│
├── 01-nombre-del-laboratorio/
│   ├── README.md
│   └── evidencia/
│
├── 02-nombre-del-laboratorio/
│   ├── README.md
│   └── evidencia/
│
└── ...
```

## Progreso

| Estado | Significado |
|---|---|
| ✅ | Completado y documentado |
| 🔄 | En progreso |
| 📋 | Planeado |

| Laboratorio | Estado |
|---|---|
| Configuración del entorno ([lab-setup.md](./lab-setup.md)) | ✅ |
| 01 — Reconocimiento con Nmap y detección | 📋 |
| 02 — Fuerza bruta de inicio de sesión (eventos 4625) | 📋 |

*Este repositorio se actualiza de forma progresiva a medida que avanzo en mi formación práctica. El trabajo planeado se etiqueta como tal y no se presenta como experiencia ya completada.*

## Contacto

- LinkedIn: [Agustín Palavecino](https://www.linkedin.com/in/agustin--palavecino/)
