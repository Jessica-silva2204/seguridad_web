# 🔐 Seguridad Web – Inyección SQL (SQLi) & Control de Versiones

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-blue)
![Tecnologías](https://img.shields.io/badge/PHP-MySQL-ff9800)
![Licencia](https://img.shields.io/badge/licencia-MIT-green)

Proyecto académico para **demostrar y mitigar** vulnerabilidades de **inyección SQL**,
versionado con **Git/GitHub** y flujos de trabajo para **despliegue seguro**.

---

## 🚀 Demo local (rápido)
1. Inicia **XAMPP** (Apache + MySQL).
2. Abre **phpMyAdmin** → importa `db/schema.sql`.
3. Coloca el proyecto en `htdocs/` (o la carpeta pública que uses).
4. Abre en el navegador: `http://localhost/seguridad_web/index.html`.

> ⚠️ No subas contraseñas reales ni archivos `.env` al repositorio.

---

## 📦 Requisitos
- PHP 8.x / Apache (XAMPP)
- MySQL / phpMyAdmin
- Git y cuenta en GitHub
- (Opcional) Composer si usas JWT en PHP

---

## 🗂️ Estructura del proyecto

---

## 🛡️ Seguridad: lo que se demuestra y cómo se mitiga
- **Prueba de SQLi**: demuestra el riesgo de concatenar entradas en consultas.
- **Mitigación**:
  - ✅ Validación/normalización de entrada.
  - ✅ **Consultas preparadas/parametrizadas** (PDO/Mysqli u ORM).
  - ✅ Principio de **mínimos privilegios** en el usuario de BD.
  - ✅ Manejo seguro de errores (sin filtrar stacktraces).
  - ✅ Registro y monitoreo de intentos.

*(Opcional)* **JWT** para sesiones: cookies `HttpOnly`, `Secure`, `SameSite=Strict`.

---

## 🧭 Guía de instalación
1. **Clonar**
   ```bash
   git clone https://github.com/Jessica-silva2204/seguridad_web.git
   cd seguridad_web

> Tip: Si quieres **badges** diferentes, cambia los de `shields.io` (son imágenes).  

---

# 4) Añade imágenes al README (para que “se vea lindo”)

1. Crea la carpeta `assets/` en tu proyecto.  
2. Guarda tus capturas:  
   - `assets/phpmyadmin-export.png`  
   - `assets/git-push.png`  
   - `assets/diagrama-flujo.png`
3. Inserta en el README:
   ```markdown
   ### 📸 Evidencias
   ![Exportar BD](assets/phpmyadmin-export.png)
   ![Push a GitHub](assets/git-push.png)
   ![Diagrama de flujo](assets/diagrama-flujo.png)
