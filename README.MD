# 📚 Rincón Literario — E-commerce de Librería

**¡Bienvenido a nuestro rincón literario!** Sumérgete en el fascinante mundo de los libros con nuestra cuidada selección de títulos. Desde novelas que te harán soñar hasta ensayos que despiertan tu curiosidad, aquí encontrarás historias para cada momento y cada emoción. En nuestra librería, descubrirás autores consagrados y nuevos talentos, todos listos para acompañarte en cada página.

Este proyecto fue desarrollado como trabajo integrador grupal (**Grupo 8**) para la certificación de **Desarrollo Web Full Stack de Digital House**. La plataforma está pensada para lectores apasionados y exploradores de ideas, desde jóvenes adultos hasta quienes buscan expandir sus conocimientos o perderse en mundos imaginarios.

---

## ✨ Funcionalidades principales
* **Catálogo y detalle de productos:** Exploración de títulos, autores, novedades y sinopsis completas.
* **Gestión de usuarios:** Registro, inicio de sesión con encriptación, validaciones y perfiles personalizados.
* **Carrito de compras:** Selección y administración dinámica de libros.
* **Panel de administración (CRUD):** Alta, baja y modificación de libros y usuarios con rutas protegidas por middlewares.
* **Dashboard de métricas:** Panel visual con estadísticas clave del negocio y el catálogo.

---

## 🛠️ Tecnologías utilizadas
* **Frontend:** HTML5, CSS3, JavaScript (Vanilla), EJS / Vistas dinámicas
* **Backend:** Node.js, Express
* **Base de datos y ORM:** SQL, Sequelize (`sequelize-cli`)
* **Arquitectura:** Patrón MVC (Modelo-Vista-Controlador) + capa de servicios y validaciones

---

## 📂 Estructura del proyecto

```text
├── controllers/                      # Lógica de negocio (productos, usuarios, API, etc.)
├── dashboard/                        # Aplicación/vistas del panel de métricas
├── data/                             # Archivos JSON de respaldo y datos iniciales
├── database/                         # Configuración de Sequelize, modelos, migraciones y seeders
├── design/                           # Recursos gráficos, paletas de color y bocetos UI
├── middlewares/                      # Validaciones de rutas, autenticación y carga de archivos
├── public/                           # Archivos estáticos (CSS, JS del cliente, imágenes)
├── routes/                           # Definición de endpoints web y API
├── services/                         # Lógica auxiliar y consumo de servicios
├── validators/                       # Reglas de validación de formularios (Express Validator)
├── views/                            # Plantillas HTML / motor de vistas
├── wireframes/                       # Bocetos estructurales iniciales del sitio
├── .sequelizerc                      # Configuración de rutas para Sequelize CLI
├── app.js                            # Punto de entrada principal del servidor Express
├── package.json                      # Dependencias y scripts del proyecto
├── retro.md                          # Documentación de retrospectivas ágiles (Scrum)
└── timeline-retrospective-grupo8.pdf # Línea de tiempo y seguimiento del equipo
```

---

## 🚀 Instalación y ejecución local

1. **Clonar el repositorio:**
   ```bash
   git clone <https://github.com/Katherinajuarez/Entre-paginas>
   ```
2. **Instalar dependencias:**
   ```bash
   npm install
   ```
3. **Configurar la base de datos:**
   * Crear la base de datos en tu gestor SQL local.
   * Configurar las credenciales en `database/config/config.js` (o en tu archivo `.env`).
   * Ejecutar migraciones y seeders (si aplica):
     ```bash
     npx sequelize-cli db:migrate
     npx sequelize-cli db:seed:all
     ```
4. **Levantar el servidor:**
   ```bash
   npm start
   ```

---

## 👥 Equipo de desarrollo — Grupo 8
Proyecto desarrollado bajo metodologías ágiles (**Scrum**) con entregas por sprints y retrospectivas documentadas en `retro.md`.

*¡Déjate llevar por el poder de las palabras y encuentra tu próxima gran lectura con nosotros!*