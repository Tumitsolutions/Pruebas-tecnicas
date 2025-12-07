# 🐶 Prueba Técnica - Plataforma de Adopción de Perritos Callejeros

## 1. Requisitos

### 1.1 Visualización de perritos disponibles
La aplicación debe mostrar una lista de perritos disponibles para adopción con:
- Foto
- Nombre
- Edad
- Tamaño
- Ciudad
- Tags importantes (vacunado, esterilizado, discapacidad)

### 1.2 Favoritos / Lista de interés
- Marcar y desmarcar como favoritos.
- Vista de “Mis favoritos”.

### 1.3 Filtro de perritos
Filtros por:
- Ciudad  
- Tamaño  
- Estado  

Debe mostrarse un contador de:
- Total de perritos
- Disponibles
- Favoritos
- Resultados filtrados

### 1.4 Detalle del perrito
Debe mostrar:
- Foto grande
- Descripción
- Vacunación, esterilización, discapacidad
- Ciudad y tamaño
- Botón de favoritos
- Botón “Quiero adoptarlo”

### 1.5 Formulario de adopción
Formulario con validación básica:
- Nombre
- Email
- Teléfono
- Ciudad
- Mensaje

Mensaje simulado:
“Gracias, nos pondremos en contacto contigo para continuar el proceso de adopción.”

### 1.6 Persistencia frontend
Favoritos deben persistir en localStorage.

### 1.7 Sincronización entre pestañas
Cambios en favoritos deben reflejarse entre pestañas usando eventos de localStorage.

### 1.8 Lectura desde base de datos
Debe leerse desde una BD creada.
Opciones:
- Backend en PHP con API REST (GET /dogs, GET /dogs/:id)
- Script de seed y backend mínimo

---

## 2. Despliegue
- Desplegar en Netlify, Vercel, Render, etc.
- Incluir URL pública.
- Backend accesible o explicar si se usa mock.

---

## 3. Test
Debe incluir al menos un test:
- Visualización inicial
- Cambio en contador de favoritos
- Filtrado correcto

README debe incluir:
- Cómo ejecutar tests
- Tipo de test (unitario, integración, e2e)

---

## 4. Consejos de código

### 4.1 Estructura
- Código modular y legible.

### 4.2 HTML semántico y accesibilidad
- Uso de main, section, article, etc.
- Alt en imágenes, labels correctos.

### 4.3 Trabajo en equipo
- Scripts en package.json
- Documentación mínima
- Comentarios útiles

### 4.4 Formato y calidad
- Prettier o similar
- Linter básico
- Sin console.log innecesarios

### 4.5 Preparado para producción
- Minimizar código
- Optimizar imágenes
- Evitar recargas completas

---

## Desafíos adicionales (opcionales)
- Búsqueda
- Filtros avanzados
- Ordenar favoritos
- Modo administrador
- Responsive avanzado

---

## Entrevista
Se evaluará:
- Explicación del código
- Adaptación a cambios en BD
- Implementación de nuevas funciones en vivo
