# Arquitectura Lambda de Telemetría Logística con Spark SQL, HDFS y Kafka

Implementación de un ecosistema distribuido de Big Data contenedorizado para la ingestión, almacenamiento, curación analítica en lote (*batch*) y detección de anomalías térmicas en tiempo real (*streaming*) sobre flujos de telemetría logística.

**Autor:** Zanoni Garcia  
**Asignatura / Laboratorio:** Ingeniería de Datos / Procesamiento Distribuido (Lab 6 - 5075)  
**Informe Técnico Completo:** [Ver Informe Técnico en `docs/`]

---

## 1. Arquitectura del Sistema

El entorno se despliega mediante Docker Compose sobre una red aislada (`bigdata-net`) integrando cinco servicios principales que emulan un clúster de producción:

* **Almacenamiento Distribuido (HDFS - Apache Hadoop 3.3.6):** Conformado por un nodo maestro (`namenode`, puertos `9870` y `9000`) y un nodo de datos (`datanode`) configurados para gestionar las capas `/datos/raw`, `/datos/curated`, `/datos/alertas_termicas` y los puntos de control en `/checkpoints/alertas_termicas`.
* **Ingestión de Eventos (Apache Kafka 4.0.0 - Modo KRaft):** Bróker sin dependencia de ZooKeeper (`kafka-kraft-5075`, puerto `9094`) encargado de recibir y distribuir los eventos de sensores IoT en tiempo real.
* **Motor de Procesamiento (Apache Spark 3.5.3):** Arquitectura maestro-trabajador (`spark-master` en puertos `7077`, `8080`, `4040` y `spark-worker`) encargada tanto de las consultas ETL en Spark SQL como de las tareas de *Structured Streaming*.

---

## 2. Estructura del Repositorio

```text
5075-lab-spark-sql-Garcia-Zanoni/
├── data/
│   └── telemetria_envios.csv          # Dataset origen de telemetría logística
├── docs/
│   └── Informe_Tecnico       # Memoria técnica final (formato académico y citas IEEE)
│   
├── sql/
│   └── etl_logistica.sql              # Consultas Spark SQL para limpieza, agregación y exportación Parquet
├── src/
│   └── streaming_alertas.py           # Pipeline Spark Structured Streaming + Kafka (alertas térmicas)
├── docker-compose.yml                 # Orquestación de contenedores (HDFS, Kafka KRaft y Spark)
└── README.md                          # Documentación principal del proyecto
