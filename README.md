# Análisis de clientes de ConnectaTel

## Objetivo

Entender cómo usan los clientes de ConnectaTel (México y Colombia) las llamadas y los mensajes, detectar comportamientos atípicos y proponer mejoras a la oferta de planes.

## Datasets

| Archivo | Contenido | Tamaño | Descarga |
|---|---|---|---|
| `plans.csv` | Planes: precio, beneficios y costo por extra | 2 filas | [Enlace](https://drive.google.com/uc?export=download&id=17Mkcs9rRWwiC_gaqVBYuFieON7s9v7Bn) |
| `users_latam.csv` | Edad, ciudad, fecha de registro, plan y baja | 4.000 usuarios | [Enlace](https://drive.google.com/uc?export=download&id=17wuqxalUsUnw9PXvCN2_UaAz6xeS9B0T) |
| `usage.csv` | Llamadas (duración) y mensajes (longitud), enero a junio de 2024 | 40.000 eventos | [Enlace](https://drive.google.com/uc?export=download&id=11T8MQf-ouxJu9tia4F8aNpY7M_fb9O4h) |

## Etapas del análisis

1. Carga y exploración.
2. Identificación de problemas de calidad (nulos, sentinels, fechas).
3. Limpieza.
4. Resumen estadístico de uso por usuario.
5. Distribuciones y outliers (método IQR).
6. Segmentación por nivel de uso y por edad.
7. Análisis extra (país, churn, límites de los planes) y conclusiones.

## Principales hallazgos

- El uso de llamadas y mensajes es muy similar entre planes, edades y países.
- El uso registrado está muy por debajo de los límites de los planes.
- Premium es el 35 % de los usuarios y el 53 % de las cuotas mensuales de lista.
- Hay problemas de calidad que se deben corregir antes de decidir precios (por ejemplo, cerca del 25 % de los eventos es anterior al registro del usuario).

## Cómo ejecutarlo

### Google Colab

1. Abre [Google Colab](https://colab.research.google.com/) y sube `ConnectaTel_analisis.ipynb` (**File → Upload notebook**).
2. Sube los tres CSV al panel de archivos (icono de carpeta).
3. Selecciona **Runtime → Run all**.

### En local

```bash
pip install pandas numpy seaborn matplotlib jupyter
jupyter notebook ConnectaTel_analisis.ipynb
```

## Guía de reproducción

1. Clona o descarga este repositorio.
2. Descarga los tres CSV y guárdalos en una carpeta `datasets/` junto al notebook.
3. Ejecuta todas las celdas en orden.

El notebook busca los datos en `/datasets`, en `datasets/` o en la carpeta actual, por ese orden.
