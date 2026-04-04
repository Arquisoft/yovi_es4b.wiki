# ADR 001: Selección de MongoDB y Node.js como base tecnológica

## Estado
Aceptada

## Contexto
El proyecto necesita una arquitectura que permita desarrollar una aplicación web de forma ágil, mantenible y fácil de desplegar. Se valoraron distintas alternativas tanto para la persistencia de datos como para el backend.

La decisión principal fue adoptar:
- **MongoDB** como base de datos
- **Node.js** como entorno de ejecución del backend

También se consideraron otras opciones:
- Bases de datos relacionales **SQL**
- Base de datos de grafos **Neo4j**
- Framework backend **Spring**

## Decisión
Se decidió construir la solución con **MongoDB** y **Node.js**, descartando como opción principal una arquitectura basada en SQL, Neo4j o Spring.

## Tecnologías consideradas

### 1. MongoDB
**Razones para elegirla:**
- Modelo de datos flexible y orientado a documentos.
- Encaja bien con datos semiestructurados y evolución frecuente del esquema.
- Reduce fricción en fases tempranas del desarrollo.
- Facilita iterar rápido sobre el modelo de datos.
- Buena integración con aplicaciones JavaScript/TypeScript.

**Ventajas:**
- Menor rigidez de esquema que una base relacional.
- Mayor rapidez para adaptar el modelo a cambios funcionales.
- Serialización natural con JSON.
- Buena experiencia de desarrollo con Node.js.

**Inconvenientes:**
- Menor enforcement de integridad relacional.
- Las consultas complejas entre entidades pueden ser menos naturales que en SQL.
- Requiere más disciplina a nivel de aplicación para mantener consistencia.

---

### 2. SQL (bases relacionales)
**Razones para no elegirla como opción principal:**
- El dominio del proyecto no requería inicialmente una fuerte dependencia de relaciones complejas.
- Un esquema rígido habría dificultado iteraciones rápidas sobre el modelo.
- Mayor coste de adaptación cuando los requisitos cambian.

**Ventajas evaluadas:**
- Integridad referencial fuerte.
- Transacciones maduras.
- Muy adecuada para datos altamente estructurados y relaciones complejas.

**Motivos de descarte:**
- Mayor complejidad de migraciones ante cambios frecuentes.
- Menor flexibilidad para evolucionar el modelo de datos.
- No aportaba una ventaja decisiva frente a MongoDB para este caso concreto.

---

### 3. Neo4j
**Razones para no elegirla como opción principal:**
- Aunque es potente para relaciones en forma de grafo, el dominio del proyecto no justificaba su complejidad.
- La necesidad principal no era recorrer redes de relaciones muy profundas o altamente conectadas.
- Introducía una tecnología adicional especializada sin retorno claro para el problema planteado.

**Ventajas evaluadas:**
- Excelente para relaciones complejas, recomendaciones, rutas y análisis de grafos.
- Consultas de relaciones más expresivas que en modelos relacionales en ciertos casos.

**Motivos de descarte:**
- Sobredimensionada para las necesidades del proyecto.
- Curva de aprendizaje y complejidad operativa mayores.
- Menor sencillez para el equipo respecto a una solución documental.

---

### 4. Spring
**Razones para no elegirlo como opción principal:**
- Spring es una solución muy robusta, pero más pesada para un proyecto que busca agilidad.
- Implica una pila Java que no encajaba tan bien con el ecosistema elegido para frontend y desarrollo web rápido.
- El equipo priorizó simplicidad, rapidez de desarrollo e integración con JavaScript/TypeScript.

**Ventajas evaluadas:**
- Ecosistema muy maduro.
- Muy buen soporte para aplicaciones empresariales.
- Gran estructura y herramientas para proyectos grandes.

**Motivos de descarte:**
- Mayor complejidad inicial.
- Más configuración y sobrecarga que Node.js para este contexto.
- Menor alineación con la pila basada en JavaScript/TypeScript.

## Justificación de la decisión

### Por qué MongoDB
MongoDB se eligió porque ofrece:
- Flexibilidad en el esquema
- Modelado natural con documentos JSON
- Menor fricción al evolucionar requisitos
- Buena compatibilidad con el backend en JavaScript/TypeScript

En este proyecto se priorizó la velocidad de desarrollo y la adaptabilidad sobre la rigidez estructural de un modelo relacional tradicional.

### Por qué Node.js
Node.js se eligió porque:
- Permite usar JavaScript/TypeScript en backend y frontend
- Reduce la complejidad del stack
- Facilita reutilización de tipos, validaciones y estructuras
- Tiene un ecosistema amplio para APIs web

Además, su modelo asíncrono resulta adecuado para una aplicación web con operaciones I/O frecuentes.

## Consecuencias
### Positivas
- Desarrollo más rápido.
- Menor complejidad de integración entre capas.
- Modelo de datos flexible.
- Stack coherente y homogéneo.

### Negativas
- Menor soporte nativo de relaciones complejas que en SQL o Neo4j.
- Se debe gestionar cuidadosamente la consistencia de datos desde la aplicación.
- Algunas validaciones e integridad se trasladan a nivel de código.

## Conclusión
La combinación de **MongoDB + Node.js** se consideró la mejor opción para este proyecto por su equilibrio entre simplicidad, flexibilidad y rapidez de desarrollo.  
Aunque **SQL**, **Neo4j** y **Spring** ofrecen ventajas en otros contextos, no aportaban una mejora suficiente para justificar su mayor complejidad en este caso.