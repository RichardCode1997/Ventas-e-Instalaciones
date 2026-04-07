# 📊 Dashboard de Gestión: Ciclo de Vida del cliente

Este ecosistema de datos en Power BI ha sido diseñado para eliminar la "brecha de información" entre el equipo de Ventas y Post-Venta. Su valor principal radica en la centralización de estados para ofrecer respuestas claras sobre el progreso de cada pedido y asegurar la transparencia en las comisiones. No es solo una herramienta de consulta de estados, sino un motor de retroalimentación para la fuerza de ventas.

---

## 🚀 Demo Interactiva
### Accede al reporte en vivo haciendo click aqui abajo: ⬇️

<a href="https://app.powerbi.com/view?r=eyJrIjoiZDk3ODBhNzEtNjg2NS00ZTczLWI2YmUtNWQ0N2NhYWZiMjk5IiwidCI6Ijc1MDRlMzE4LThlMWUtNGQ1NS1iZmZkLTg3NWI0ZGVlODI2MCIsImMiOjR9" target="_blank">
<img src="https://img.shields.io/badge/Power_BI-Abrir_Dashboard-yellow?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI Report">
</a>

---

## 🎯 Pilares del Proyecto

| Pilar                              | Beneficio Directo
|:-----------------------------------| :--- |
| **💰 Transparencia de Comisiones** | 🔄 **El ejecutivo visualiza en tiempo real sus pedidos con estado INSTALADO, asegurando la trazabilidad de sus ingresos.**
| **🔄 Feedback Operativo**          | 🧹 **Identificación inmediata de los motivos de RESTRICCIÓN TÉCNICA o ANULACIÓN, permitiendo al vendedor dar una respuesta clara al cliente.** | 
| **🤝 Alineación de Áreas**         | 🚫 **Una sola fuente de verdad para Validaciones, Instalaciones y Anulaciones, evitando duplicidad de gestiones.** | 

---

## 🧩 Desafíos Técnicos y Soluciones

### 1. Arquitectura de Trazabilidad End-to-End por ID
Al construir el modelo desde cero, el reto principal fue asegurar que un pedido pudiera rastrearse en todas sus etapas sin perder información.
* **Solución:** Diseñé un modelo relacional centrado en el ID Pedido como llave primaria de trazabilidad. Esto permitió Hilar la historia de cada cliente desde la validación inicial hasta su instalación final, garantizando que el 100% de los datos sean auditables y eliminando la aparición de registros huérfanos o valores nulos (Blank) que suelen ocurrir en datos mal estructurados.
### 2. Normalización de Nomenclatura Heterogénea
Al tratarse de un caso real, los datos provenientes de la Intranet presentaban campos mal organizados y formatos inconsistentes en los nombres de los vendedores.
* **Solución:** Se implementó una lógica de Nombres en Clave basada en iniciales (Ejemplo: Jorge Rodriguez → JR). Esta estandarización permitió unificar el catálogo maestro de VENDEDORES con las tablas de VALIDACIONES e INSTALACIONES, garantizando que no se pierda información en el cruce

---

## 📂 Estructura del Repositorio
* `📁 Data`: Origen de datos (Excel) y muestras para pruebas.
* `📁 Screenshots`: Capturas del dashboard en diferentes estados de validación.
* `📁 Scripts`: Fórmulas DAX documentadas.
* `📄 Ventas e Instalaciones.pbix`: Archivo fuente de Power BI.

---
## 🛡️ Ética Corporativa y Confidencialidad (Disclaimer)

### Este proyecto es una demo técnica desarrollada con datos anonimizados para proteger la privacidad corporativa.

* Anonimización: Todos los nombres de clientes y números de pedido han sido alterados automáticamente a tráves de CLAUDE AI.

* Propósito: Demostrar competencia en la gestión de procesos de negocio, limpieza de datos y diseño de soluciones de Business Intelligence que impactan en la productividad comercial.

Propósito: Caso de estudio educativo para demostrar competencia en el ciclo ETL y diseño de Dashboards Estratégicos.
---
## ⚙️ Instalación y Configuración
1. Descarga el archivo `.pbix` de la raíz del repositorio.
2. Si el reporte solicita la fuente de datos, vincula el archivo Excel ubicado en la carpeta `/Data`.
3. ¡Listo! Ya puedes navegar el ciclo de vida del cliente.
