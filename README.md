# 🚗 Sistema de Parqueaderos - Simulación M/M/1

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Colab](https://img.shields.io/badge/Google-Colab-orange.svg)](https://colab.research.google.com/)

Simulación de un sistema de 3 cajeros de pago para parqueadero utilizando el modelo de colas **M/M/1**. Proyecto desarrollado como Laboratorio Final para análisis de tiempos de espera y optimización de recursos.

## 📋 Descripción

El Centro Comercial Supercentro cuenta con 3 cajeros de pago por salida. Este proyecto simula el comportamiento del sistema considerando **4 tipos de usuarios** con diferentes tiempos de servicio y llegada, siguiendo distribuciones exponenciales.

### Tipos de Usuario

| Tipo | Tiempo Servicio | Tiempo Llegada | Porcentaje |
|------|----------------|----------------|------------|
| 🟢 Rápido | 1 min | 3 min | 25% |
| 🔵 Normal | 3 min | 3 min | 20% |
| 🟠 Lento | 4 min | 5 min | 27.5% |
| 🔴 Muy Lento | 6 min | 7 min | 27.5% |

## 🎯 Objetivos del Proyecto

| Punto | Descripción |
|-------|-------------|
| **Punto 1** | Análisis estadístico de cajeros (media, IC 95%) |
| **Punto 2** | Distribución de usuarios por tipo |
| **Punto 3** | Estrategia de mejora y simulación de escenarios |
| **Punto 4** | Verificación, calibración y validación del modelo |
| **Punto 5** | Eliminación del estado transitorio (warm-up) |

Autores : Jorge Jaramillo - Johan Orrego

