# 📊 ConnectaTel | Análisis Exploratorio y Segmentación de Clientes

## 📖 Descripción
Este proyecto realiza un **Análisis Exploratorio de Datos (EDA)** sobre la información de clientes y consumo de la empresa ficticia **ConnectaTel**, con el objetivo de identificar patrones de uso, segmentar a los clientes y generar recomendaciones que ayuden a optimizar la oferta de planes y mejorar la toma de decisiones comerciales.

---

## 🎯 Objetivo
Analizar el comportamiento de los usuarios mediante la limpieza, exploración y visualización de datos para:
- Detectar problemas de calidad en los datos.
- Identificar segmentos de clientes por edad y nivel de uso.
- Analizar patrones de llamadas y mensajes.
- Encontrar oportunidades para mejorar los planes comerciales.

---

## 📂 Datasets utilizados
El proyecto utiliza dos conjuntos de datos:
| Dataset | Descripción |
| **users.csv** | Información demográfica y de suscripción de los clientes (edad, ciudad, plan, fecha de registro, etc.). |
| **usage.csv** | Historial de uso de los clientes (llamadas, mensajes, duración y fechas de consumo). |

---

## 🛠️ Etapas del análisis
1. **Carga y exploración de datos**
   - Revisión de estructura y tipos de datos.
   - Estadísticas descriptivas iniciales.
2. **Limpieza de datos**
   - Tratamiento de valores nulos.
   - Corrección de valores inválidos (*sentinels*).
   - Validación de fechas.
   - Reemplazo de valores atípicos cuando fue necesario.
3. **Transformación de datos**
   - Agregación del consumo por usuario.
   - Integración de datasets mediante `user_id`.
   - Creación de variables derivadas (segmentos de edad y nivel de uso).
4. **Análisis Exploratorio (EDA)**
   - Distribuciones de variables numéricas y categóricas.
   - Histogramas y boxplots.
   - Identificación de valores atípicos.
   - Segmentación de clientes.
5. **Conclusiones de negocio**
   - Identificación de segmentos prioritarios.
   - Detección de oportunidades comerciales.
   - Recomendaciones para nuevos planes y estrategias de fidelización.

---

## 🚀 Cómo ejecutar el proyecto
### Requisitos
Instalar las siguientes librerías:
```bash
pip install pandas numpy matplotlib seaborn jupyter
```
### Ejecución
1. Clonar el repositorio:
```bash
git clone https://github.com/usuario/connectatel-eda.git
```
2. Entrar al proyecto:
```bash
cd connectatel-eda
```
3. Abrir Jupyter Notebook:
```bash
jupyter notebook
```
4. Ejecutar el notebook **de principio a fin**, respetando el orden de las celdas.

---

## ▶️ Guía rápida de reproducción
1. Colocar los archivos **users.csv** y **usage.csv** en la carpeta del proyecto.
2. Ejecutar el notebook completo.
3. Revisar las visualizaciones generadas.
4. Consultar el análisis ejecutivo para conocer los principales hallazgos y recomendaciones de negocio.

---

## 📈 Principales resultados
- Se identificaron problemas de calidad de datos como valores nulos, sentinels y fechas inconsistentes.
- La mayoría de los clientes pertenece al segmento de **uso medio** y al grupo de **adultos**.
- Los usuarios de alto consumo representan una oportunidad para planes Premium, mientras que los de bajo uso pueden beneficiarse de estrategias de activación y fidelización.
