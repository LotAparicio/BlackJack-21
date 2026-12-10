# Consultoría BlackJack-21 · Gestión de Avisos Institucionales (TecNM Campus Matehuala)

Prototipo web en **HTML5 + CSS3 + JavaScript** publicado en **GitHub Pages**. GitHub Pages solo sirve archivos estáticos (no ejecuta Python), por eso la versión publicada **no tiene servidor ni base de datos**. `app.py` es un servidor Flask local opcional que solo sirve esos mismos archivos.

## Alcance real de esta versión
- **Sin Flask + SQLite en producción:** no existen `auth.py`, `db.py`, contraseñas con hash ni tokens CSRF. Cualquier mención a ellos en documentos anteriores describe una arquitectura planeada, no construida.
- **Inicio de sesión simulado:** los NIP están en el código de `login.html` y la sesión es una clave en `localStorage`. Es una simulación de interfaz para demostrar roles, **no seguridad real**.
- **Roles en la interfaz:** solo el rol *Difusión* ve la Bandeja Difusión y puede aprobar/rechazar avisos (RN-01). Como el control corre en el navegador, no es una barrera de seguridad real.
- **Almacenamiento por navegador (`localStorage`):** los avisos no se comparten entre equipos y se pierden si se borran los datos del sitio.
- **Datos simulados (RNF-06 / RN-04):** solo datos ficticios, sin datos personales reales.

## Cuentas de prueba (simuladas)
Ver `login.html` (botones de acceso rápido): Solicitante, Difusión y Dirección.

## Uso rápido
1. **En la nube:** `https://lotaparicio.github.io/BlackJack-21/`
2. **En local (opcional):**
   ```bash
   pip install -r requirements.txt
   python app.py
   ```
   Abre `http://127.0.0.1:5000`.

## Pendientes conocidos
CP-14 (CSRF) no aplica a esta versión estática; falta la prueba SUS con ≥ 5 usuarios. Las métricas de alcance e interacciones (RF-09) son simuladas.
