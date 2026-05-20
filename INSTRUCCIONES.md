# 📋 INSTRUCCIONES DE INSTALACIÓN
## Control Vehicular — Papeles Nacionales S.A.S. v2.1

---

## ARCHIVOS INCLUIDOS

```
index.html                    ← Aplicación principal (PWA)
sw.js                         ← Service Worker (modo offline)
manifest.json                 ← Configuración PWA
codigo-google-apps-script.gs  ← Backend Google Sheets
INSTRUCCIONES.md              ← Este archivo
```

> **Nota:** Los iconos `icon-192.png` y `icon-512.png` deben generarse
> o proporcionarse por el equipo de diseño usando los colores corporativos
> de Papeles Nacionales (#1a6b1e). Puede generarlos en https://realfavicongenerator.net

---

## PASO 1 — Configurar Google Sheets (backend)

1. Abra **Google Drive** con una cuenta corporativa de Papeles Nacionales S.A.S.
2. Cree una hoja de cálculo nueva: **Nuevo → Google Sheets**
   - Nombre: `Control Vehicular PN`
3. Menú: **Extensiones → Apps Script**
4. Borre todo el contenido del editor y pegue el contenido de `codigo-google-apps-script.gs`
5. Guarde con **Ctrl+S**
6. Ejecute la función **`inicializar()`**:
   - En el desplegable de funciones, seleccione `inicializar`
   - Haga clic en ▶ Ejecutar
   - Autorice los permisos cuando se solicite
   - Debería ver un mensaje de confirmación

---

## PASO 2 — Desplegar el Web App

1. En el editor de Apps Script: **Implementar → Nueva implementación**
2. Haga clic en ⚙️ junto a "Tipo" y seleccione **Aplicación web**
3. Configure:
   - **Descripción:** `Control Vehicular PN v2.1`
   - **Ejecutar como:** `Yo (su correo)`
   - **Quién puede acceder:** `Cualquier persona` *(Anyone)*
4. Haga clic en **Implementar**
5. **Copie la URL** que aparece (empieza con `https://script.google.com/macros/s/...`)

> ⚠️ Cada vez que modifique el script, debe crear una **nueva implementación**
> (no actualizar la existente) o hacer clic en "Gestionar implementaciones → Editar → Nueva versión".

---

## PASO 3 — Publicar la aplicación web

### Opción A: GitHub Pages (gratuito)
1. Cree un repositorio en GitHub
2. Suba los archivos: `index.html`, `sw.js`, `manifest.json`, iconos
3. Vaya a Settings → Pages → Source: rama `main`, carpeta `/root`
4. La URL será: `https://usuario.github.io/nombre-repo/`

### Opción B: Servidor propio / hosting
1. Copie los archivos al servidor web (Apache, Nginx, etc.)
2. Asegúrese de servir sobre **HTTPS** (requerido para PWA y Service Worker)
3. Configure los headers de seguridad recomendados:
   ```
   X-Content-Type-Options: nosniff
   X-Frame-Options: DENY
   X-XSS-Protection: 1; mode=block
   Referrer-Policy: strict-origin-when-cross-origin
   ```

### Opción C: Firebase Hosting (gratuito, recomendado para empresas)
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

---

## PASO 4 — Configuración inicial de la app

1. Abra la URL de la aplicación en el navegador
2. Aparecerá la pantalla de **Configuración Inicial** (solo la primera vez)
3. Complete:
   - **URL del Google Apps Script** (la que copió en el Paso 2)
   - **Usuario administrador** (ej: `admin`)
   - **Contraseña** (mínimo 8 caracteres — cámbiela del valor por defecto)
4. Haga clic en **✓ GUARDAR Y CONTINUAR**

---

## INSTALAR COMO APP (PWA)

### En Android:
- Chrome → ⋮ → "Agregar a pantalla de inicio"

### En iOS (iPhone/iPad):
- Safari → Compartir → "Agregar a pantalla de inicio"

### En PC (Chrome/Edge):
- Aparece ícono de instalación (⊕) en la barra de direcciones

---

## SEGURIDAD — NOTAS IMPORTANTES

| Aspecto | Implementación actual | Recomendación producción |
|---------|----------------------|--------------------------|
| Contraseña admin | Hash PBKDF2-SHA256 en localStorage | Autenticación Google OAuth2 |
| Datos locales | localStorage (cifrado no activo) | IndexedDB + cifrado AES |
| Comunicación | HTTPS a GAS | ✅ Ya seguro |
| Sesión | Sin expiración automática | Implementar timeout de sesión |
| Acceso GAS | URL pública (autenticación por placa) | Agregar token secreto en headers |

### Recomendación adicional de seguridad para GAS:
Puede agregar un token secreto en el script para que solo la app pueda escribir:

```javascript
// En el .gs, al inicio de doPost():
const TOKEN_SECRETO = 'su-token-aleatorio-aqui-32chars';
if (body.token !== TOKEN_SECRETO) return respError('No autorizado', 403);

// En index.html, agregar token al gsPost():
body: JSON.stringify({...data, token: 'su-token-aleatorio-aqui-32chars'})
```

---

## BACKUP DE DATOS

### Desde la app (Admin → Registros):
- Botón **⬇ Exportar CSV** descarga todos los registros filtrados

### Desde Google Apps Script (backup completo en Drive):
1. Abra el editor de Apps Script
2. Seleccione la función `exportarBackupCSV`
3. Haga clic en ▶ Ejecutar
4. El archivo CSV se guardará automáticamente en Google Drive

### Backup automático (trigger programado):
1. En Apps Script: Triggers (reloj ⏰) → + Agregar trigger
2. Función: `exportarBackupCSV`
3. Evento: Controlado por tiempo → Semanal → Lunes a las 6am

---

## SOLUCIÓN DE PROBLEMAS

| Problema | Causa probable | Solución |
|----------|---------------|----------|
| "Sin conexión" en barra sync | URL del script incorrecta o no desplegada | Verificar URL en Config admin |
| No guarda en Sheets pero sí local | El script no tiene permisos | Re-autorizar en Apps Script |
| Página en blanco | Error JS en consola | Abrir DevTools (F12) y revisar consola |
| No instala como PWA | Sin HTTPS o manifest incorrecto | Verificar que el sitio use HTTPS |
| "Cuenta bloqueada" al login | 5 intentos fallidos | Esperar 30 segundos |

---

## SOPORTE

Para modificaciones o soporte técnico, contacte al área de sistemas de
**Papeles Nacionales S.A.S.**

---
*Control Vehicular v2.1 · Papeles Nacionales S.A.S. · © 2024*
