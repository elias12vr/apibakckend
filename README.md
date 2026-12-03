<div align="center">

# 📖 apibakckend

**CRUD de mangas con Express, MongoDB y vistas EJS.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=flat-square&logo=ejs&logoColor=black)

</div>

Aplicación web renderizada en servidor para administrar un catálogo de mangas. Usa **Express**, **Mongoose** y **EJS**, con formularios y modales de Bootstrap para crear, editar y eliminar registros.

## ✨ Características

- Listado de mangas en una tabla responsive.
- Alta de mangas desde un formulario.
- Edición mediante un modal con `PUT`.
- Eliminación con confirmación y `DELETE`.
- Comprobación de nombres duplicados antes de insertar.
- Campos: nombre, autor, género, precio y disponibilidad.
- Badges de **En Stock** / **Agotado**.
- `method-override` para enviar `PUT` y `DELETE` desde formularios HTML.

## 🧱 Stack

- **Node.js** + **Express 4**
- **MongoDB** + **Mongoose**
- **EJS** + **Bootstrap 5**
- **method-override**

## 🔐 Rutas

| Método | Ruta | Descripción |
| :-- | :-- | :-- |
| `GET` | `/` | Redirige a `/mangas`. |
| `GET` | `/mangas` | Lista todos los mangas. |
| `POST` | `/mangas` | Crea un manga (409 si el nombre ya existe). |
| `PUT` | `/mangas/:nombre` | Actualiza un manga por nombre. |
| `DELETE` | `/mangas/:nombre` | Elimina un manga por nombre. |

## 🗄️ Modelo

**`Manga`**

| Campo | Tipo | Notas |
| :-- | :-- | :-- |
| `NomManga` | String | Obligatorio. |
| `Autor` | String | Obligatorio. |
| `Genero` | String | Obligatorio. |
| `Precio` | Number | Obligatorio. |
| `Disponibilidad` | String | Obligatorio. |

## ⚙️ Configuración

Por defecto se conecta a una instancia local:

```js
mongodb://localhost:27017/TiendadeMangas
```

Si usas MongoDB Atlas u otro servidor, cambia la cadena en `index.js`. La base de datos y la colección se crean solas al insertar el primer manga.

## 🚀 Instalación

```bash
git clone https://github.com/elias12vr/apibakckend.git
cd apibakckend
npm install
node index.js
```

Abre `http://localhost:3000`. Necesitas MongoDB en ejecución (`mongod` o el servicio del sistema).

## 📁 Estructura

```text
.
├── config/
│   └── db.js
├── controllers/
│   └── mangaController.js
├── models/
│   └── Manga.js
├── views/
│   └── mangas.ejs
├── index.js
└── package.json
```

## 📝 Notas

- No hay autenticación: cualquiera con acceso a la URL puede editar el catálogo.
- Existe una ruta `GET /mangas/:nombre/edit` que renderiza una vista `editManga` no incluida; la edición real se hace desde el modal de `mangas.ejs`.
- El repositorio incluye `node_modules`; puedes usar `npm ci` para respetar el `package-lock.json`.

---

<div align="center">
  <sub>Hecho por <a href="https://github.com/elias12vr">elias12vr</a></sub>
</div>
