<p align="center">
  <img src="https://api.iconify.design/solar/city-bold-duotone.svg?color=%233b82f6" width="120" height="120" alt="Distrito Central RP"/>
</p>

<h1 align="center">Distrito Central RP</h1>

<p align="center">
  <b>La ciudad, la ley y la sirena. Todo en un solo lugar.</b><br/>
  Plataforma de la comunidad con <b>frontend Vite</b> y <b>backend Express + PostgreSQL</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Vite-frontend-3b82f6?style=for-the-badge&logo=vite&logoColor=white&labelColor=0f1a33" alt="Vite"/>
  <img src="https://img.shields.io/badge/Express-API-2563eb?style=for-the-badge&logo=express&logoColor=white&labelColor=0f1a33" alt="Express"/>
  <img src="https://img.shields.io/badge/PostgreSQL-schema%20distrito-1d4ed8?style=for-the-badge&logo=postgresql&logoColor=white&labelColor=0f1a33" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Railway-deploy-3b82f6?style=for-the-badge&logo=railway&logoColor=white&labelColor=0f1a33" alt="Railway"/>
  <img src="https://img.shields.io/badge/Node.js-%E2%89%A5%2018-2563eb?style=for-the-badge&logo=nodedotjs&logoColor=white&labelColor=0f1a33" alt="Node.js"/>
</p>

<p align="center">
  <a href="#-arrancar">Arrancar</a> ·
  <a href="#-qué-hay-dentro">Qué hay dentro</a> ·
  <a href="#-roles-y-accesos">Roles</a> ·
  <a href="#-verificación-con-roblox">Verificación</a> ·
  <a href="#-desplegar-en-railway">Railway</a>
</p>

---

## <img src="https://api.iconify.design/solar/rocket-2-bold-duotone.svg?color=%233b82f6" width="28" height="28" align="absmiddle" alt=""/> Arrancar

```bash
npm install
npm run db:init      # crea el schema "distrito" y el usuario admin
npm run build
npm start            # http://localhost:3001
```

### <img src="https://api.iconify.design/solar/code-bold-duotone.svg?color=%2360a5fa" width="24" height="24" align="absmiddle" alt=""/> Modo desarrollo

Para trabajar con recarga del frontend, abre dos terminales:

```bash
npm run dev:api      # API en :3001
npm run dev          # Vite en :5173 (proxy /api -> :3001)
```

Entra con **`admin` / `admin1234`**.

> [!WARNING]
> Cambia esa contraseña en `.env` antes de publicar. Para regenerar el admin, borra su fila de `distrito.users` y vuelve a correr `npm run db:init`.

<br/>

## <img src="https://api.iconify.design/solar/box-bold-duotone.svg?color=%233b82f6" width="28" height="28" align="absmiddle" alt=""/> Qué hay dentro

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <img src="https://api.iconify.design/solar/database-bold-duotone.svg?color=%2360a5fa" width="48" height="48" alt=""/>
      <h3>Base de datos</h3>
      <p><code>server/schema.sql</code> — todas las tablas viven en el schema <b>distrito</b>, sin chocar con los demás schemas de la base.</p>
    </td>
    <td width="33%" valign="top" align="center">
      <img src="https://api.iconify.design/solar/server-bold-duotone.svg?color=%2360a5fa" width="48" height="48" alt=""/>
      <h3>API REST</h3>
      <p><code>server/index.js</code> — contraseñas con <b>scrypt + salt</b> (<code>node:crypto</code>) y sesiones con token aleatorio en la tabla <code>sessions</code>.</p>
    </td>
    <td width="33%" valign="top" align="center">
      <img src="https://api.iconify.design/solar/monitor-bold-duotone.svg?color=%2360a5fa" width="48" height="48" alt=""/>
      <h3>Cliente</h3>
      <p><code>src/main.js</code> — login/registro, ciudad (anuncios, ventas, chat), sheriff/PD/médicos, staff y administración.</p>
    </td>
  </tr>
</table>

- 🎨 `src/style.css`, `index.html` — diseño con componentes de [Uiverse](https://uiverse.io) (créditos en el propio código).
- 🗂️ `users.profile` (`jsonb`) — datos del expediente que no son registros: nacimiento, ocupación, teléfono, domicilio, vehículos, licencias y notas internas.

<br/>

## <img src="https://api.iconify.design/solar/shield-user-bold-duotone.svg?color=%233b82f6" width="28" height="28" align="absmiddle" alt=""/> Roles y accesos

| | Quién | Puede |
|:-:|---|---|
| 🧍 | **Civil** | Ciudad (anuncios, ventas, chat general), su perfil y expediente, pagar sus multas |
| 🚓 | **Cuenta de servicio** | Panel de su departamento: registros, arrestos y multas (sheriff y PD), casos e historial (médicos), y ascender/degradar a su personal si tiene el rango más alto |
| 🛡️ | **Moderador** | Todo lo civil + publicar anuncios, gestionar roles (civil/moderador), chat de staff y cuentas de servicio |
| 👑 | **Administrador** | Todo: usuarios, baneos, borrar cuentas, rangos, publicaciones, dashboard y registro de acciones |

> [!NOTE]
> Los departamentos se abren con una **cuenta de servicio** creada desde *Staff → Ingresar datos* o *Administración → Departamentos*. El admin entra sin cuenta de servicio.

<br/>

## <img src="https://api.iconify.design/solar/verified-check-bold-duotone.svg?color=%233b82f6" width="28" height="28" align="absmiddle" alt=""/> Verificación con Roblox

Al registrarse, la API busca el perfil real en `users.roblox.com` y muestra un código (`RP-XXXX-XXXX`) que el usuario debe pegar en la descripción de su perfil. El servidor vuelve a leer la descripción al crear la cuenta y **rechaza el registro si el código no está**.

```mermaid
flowchart LR
    A([Ingresas tu usuario de Roblox]) --> B([La API busca tu perfil real])
    B --> C([Recibes el código RP-XXXX-XXXX])
    C --> D([Lo pegas en tu descripción])
    D --> E([El servidor la vuelve a leer])
    E --> F([Cuenta creada])
    style A fill:#1e3a8a,stroke:#3b82f6,color:#fff
    style B fill:#1d4ed8,stroke:#3b82f6,color:#fff
    style C fill:#2563eb,stroke:#60a5fa,color:#fff
    style D fill:#3b82f6,stroke:#93c5fd,color:#fff
    style E fill:#60a5fa,stroke:#bfdbfe,color:#0f1a33
    style F fill:#93c5fd,stroke:#dbeafe,color:#0f1a33
```

> [!CAUTION]
> Si Roblox no está disponible, puedes poner `ALLOW_UNVERIFIED=1` en `.env` **solo en desarrollo**.

<br/>

## <img src="https://api.iconify.design/solar/cloud-upload-bold-duotone.svg?color=%233b82f6" width="28" height="28" align="absmiddle" alt=""/> Desplegar en Railway

<table>
  <tr>
    <td align="center" width="25%"><h1>1</h1><b>Crea</b><br/>el proyecto y añade el plugin <b>PostgreSQL</b></td>
    <td align="center" width="25%"><h1>2</h1><b>Conecta</b><br/>este repositorio; Railway detecta Node</td>
    <td align="center" width="25%"><h1>3</h1><b>Configura</b><br/>las variables de entorno</td>
    <td align="center" width="25%"><h1>4</h1><b>Deploy</b><br/>y revisa <code>/api/health</code></td>
  </tr>
</table>

Railway usa `npm run build` y `npm start` de `package.json`. En **Variables** define:

| Variable | Valor |
|---|---|
| `DATABASE_URL` | la inyecta el plugin de Postgres |
| `SESSION_SECRET` | cadena larga aleatoria |
| `ADMIN_PASSWORD` | contraseña del admin inicial (**obligatoria en producción**) |
| `ALLOW_UNVERIFIED` | `0` |
| `PGSSL` | `1` solo si usas el proxy público de Postgres |

`npm start` ejecuta `db:init` (crea el schema y el admin si no existen) y luego arranca el servidor. El frontend se compila con `npm run build` y Express sirve `dist/`.

> [!TIP]
> Healthcheck: `/api/health`

<br/>

## <img src="https://api.iconify.design/solar/notes-bold-duotone.svg?color=%233b82f6" width="28" height="28" align="absmiddle" alt=""/> Notas

- 🔐 `.env` contiene la cadena de conexión y el secreto de sesión; **no lo subas a git** (ya está en `.gitignore`).
- 🔄 La base de datos compartida en el chat debería rotar su contraseña cuando termine la prueba.
- 🚫 No hay recuperación de contraseña. La edición de perfil cubre solo los datos del expediente.
- ♻️ `npm run db:init` es idempotente: en producción no crea el admin si falta `ADMIN_PASSWORD`.

---

<p align="center">
  <img src="https://api.iconify.design/solar/city-bold-duotone.svg?color=%233b82f6" width="32" height="32" alt=""/><br/>
  <b>Hecho con 💙 para la comunidad de Distrito Central RP</b><br/>
  <sub>© Distrito Central RP — Todos los derechos reservados.</sub>
</p>
