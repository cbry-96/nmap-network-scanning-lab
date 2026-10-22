# Escaneo de red y análisis de vulnerabilidades con Nmap

![Categoría](https://img.shields.io/badge/Categor%C3%ADa-Network%20Scanning-blue)
![Herramienta](https://img.shields.io/badge/Herramienta-Nmap-green)
![Plataforma](https://img.shields.io/badge/Plataforma-Kali%20Linux%20%2B%20Debian-orange)
![Bootcamp](https://img.shields.io/badge/4Geeks-Cybersecurity%20Bootcamp-blue)
![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen)

Práctica de **reconocimiento de red** y **análisis de vulnerabilidades** utilizando **Nmap** contra una máquina Debian objetivo, con identificación de servicios activos, versiones y vulnerabilidades conocidas.

---

## Aviso ético

> Este ejercicio se realizó en un entorno virtualizado aislado con máquinas de mi propiedad. No se escaneó ningún sistema de terceros ni red externa. Las técnicas documentadas tienen fines **exclusivamente educativos, defensivos y de portafolio profesional**.

---

## Resumen

| Indicador | Valor |
|-----------|-------|
| Objetivo | Descubrir hosts activos, puertos abiertos, servicios y vulnerabilidades conocidas |
| Scanner | Kali Linux VM |
| Target | Debian VM |
| Herramienta principal | Nmap (con scripts NSE de detección de vulnerabilidades) |
| Entregable | `vulnerability-report.pdf` |
| Contexto | Práctica del Bootcamp de Ciberseguridad de 4Geeks Academy |

---

## Entorno del laboratorio

```
┌──────────────────┐         ┌──────────────────┐
│   Kali Linux     │         │   Debian          │
│   (Scanner)      │◄───────►│   (Target)        │
│                  │  Red    │                    │
│   Nmap           │ interna │   Servicios        │
│   NSE scripts    │         │   activos          │
└──────────────────┘         └──────────────────┘
         VirtualBox — Red interna
```

---

## Metodología

1. **Descubrimiento de host** — verificación de que la máquina objetivo está activa y accesible en la red.
2. **Escaneo de puertos** — identificación de puertos abiertos con escaneo básico de Nmap.
3. **Detección de servicios y versiones** — enumeración de servicios y sus versiones con `-sV`.
4. **Análisis de vulnerabilidades** — ejecución de scripts NSE (`--script=vuln`) para detectar vulnerabilidades conocidas.
5. **Investigación en bases de datos públicas** — búsqueda de CVEs asociados en NVD, CVE Details, Exploit Database y Vulners.
6. **Documentación** — elaboración del informe de vulnerabilidades.

---

## Comandos principales

```bash
# Escaneo básico de puertos
nmap <debian_IP>

# Detección de servicios y versiones
nmap -sV <debian_IP>

# Escaneo de vulnerabilidades con scripts NSE
nmap -sV --script=vuln <debian_IP>
```

---

## Bases de datos de vulnerabilidades consultadas

| Base de datos | URL |
|---------------|-----|
| NVD (National Vulnerability Database) | https://nvd.nist.gov/ |
| CVE Details | https://www.cvedetails.com/ |
| Exploit Database | https://www.exploit-db.com/ |
| Vulners | https://vulners.com/ |

---

## Estructura del repositorio

```
scan-with-nmap-practice/
├── README.md                     # Documentación del ejercicio (este archivo)
├── README.es.md                  # Instrucciones originales del ejercicio (español)
├── vulnerability-report.pdf      # Informe de vulnerabilidades entregado
├── assets/                       # Material de apoyo
└── learn.json                    # Metadatos del ejercicio
```

---

## Herramientas utilizadas

- **Nmap** — escaneo de red, detección de servicios y scripts NSE
- **Kali Linux** — distribución de seguridad (máquina atacante)
- **Debian** — sistema objetivo
- **VirtualBox** — virtualización del entorno
- **NVD / Exploit-DB / Vulners** — investigación de CVEs

---

## Referencias

- [Nmap — Documentación oficial](https://nmap.org/docs.html)
- [Nmap NSE Scripts](https://nmap.org/nsedoc/)
- [NIST NVD](https://nvd.nist.gov/)
- [Exploit Database](https://www.exploit-db.com/)

---

## Créditos

Práctica basada en un ejercicio del **Bootcamp de Ciberseguridad de 4Geeks Academy**. El escaneo, el análisis de vulnerabilidades y la documentación de este repositorio son de elaboración propia.

## Autor

**Bryan Calderón Herrera** · Ciberseguridad | Redes y Telecomunicaciones
[GitHub: cbry-96](https://github.com/cbry-96)
