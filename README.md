# Optimización con Algoritmos Bioinspirados: PSO y Colonia de Abejas (ABC)

Implementación de algoritmos de optimización bioinspirados para encontrar el **máximo** de funciones matemáticas.

## 📋 Descripción

Este proyecto implementa y compara dos algoritmos metaheurísticos:

1. **PSO (Particle Swarm Optimization)**: Algoritmo inspirado en el comportamiento social de enjambres de partículas.
2. **ABC (Artificial Bee Colony)**: Algoritmo inspirado en el comportamiento de forrajeo de las abejas.

## 🎯 Funciones Optimizadas

| Función | Expresión | Dominio |
|---------|-----------|---------|
| F1 | $f(x) = \left\|\frac{x\sin(x)}{2x-5}\right\|$ | $[0, 14]$ |
| F2 | $f(x) = e^{x^3-x}$ | $[-1, 0]$ |
| F3 | $f(x,y) = \frac{-(3y)}{x^2+y^2+1}$ | $[-5,5] \times [-5,5]$ |
| F4 | Función Peaks modificada | $[-3,3] \times [-3,3]$ |

## 🔧 Parámetros de los Algoritmos

### PSO
| Parámetro | Descripción | Valor |
|-----------|-------------|-------|
| w | Factor de inercia | 0.7 |
| c1 | Coeficiente cognitivo | 1.5 |
| c2 | Coeficiente social | 1.5 |
| v_max | Velocidad máxima | 10-20% del rango |
| Población | Número de partículas | 30-50 |

### ABC
| Parámetro | Descripción | Valor |
|-----------|-------------|-------|
| n_bees | Número de abejas | 30-50 |
| limit | Límite de abandono | 50-100 |
| Max iter | Iteraciones máximas | 200-300 |

## 📊 Resultados

| Función | Máximo PSO | Máximo ABC | Ganador Tiempo |
|---------|------------|------------|----------------|
| F1 | 8.1055 | 8.1053 | PSO (7.2x) |
| F2 | 1.4695 | 1.4695 | PSO (16.7x) |
| F3 | 1.5000 | 1.5000 | PSO (12.1x) |
| F4 | 8.1062 | 8.1062 | PSO (5.9x) |

### Conclusiones Principales

- **Calidad**: Ambos algoritmos encuentran soluciones equivalentes en todas las funciones.
- **Velocidad**: PSO es consistentemente más rápido (5-17x) debido a su mecánica más simple.
- **Recomendación**: PSO para optimización rápida; ABC para exploración exhaustiva en funciones multimodales complejas.

## 🚀 Instalación y Uso

### Requisitos
```bash
pip install -r requirements.txt
```

### Ejecución
1. Abrir `optimizacion_bioinspirada.ipynb` en Jupyter Notebook/Lab o VS Code
2. Ejecutar todas las celdas secuencialmente
3. Los resultados y gráficas se generan automáticamente

## 📁 Estructura del Proyecto

```
├── optimizacion_bioinspirada.ipynb  # Notebook principal con implementación
├── requirements.txt                  # Dependencias del proyecto
├── README.md                         # Este archivo
└── situación_problema.png           # Imagen del problema original
```

## 📈 Visualizaciones Incluidas

- Gráficas de funciones 1D y 2D con óptimos marcados
- Superficies 3D y contornos para funciones bidimensionales
- Curvas de convergencia PSO vs ABC
- Tablas comparativas de tiempos y calidad

## 👤 Autor

**Ricardo B.**

## 📚 Referencias

- Kennedy, J., & Eberhart, R. (1995). *Particle Swarm Optimization*
- Karaboga, D. (2005). *An Idea Based on Honey Bee Swarm for Numerical Optimization*

---
*Proyecto desarrollado para el curso de Algoritmos Matemáticos Bioinspirados - Noviembre 2025*
