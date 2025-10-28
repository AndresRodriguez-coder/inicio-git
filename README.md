# Guía de Git y GitHub 🚀


## Los Comandos Más Usados

### `git init`
Convertir tu carpeta en un repositorio de Git. Solo usarlo una vez al inicio.

```bash
git init
```

---

### `git status`
Ver el estado de tus archivos. Usar cada rato para saber qué ha cambiado.

```bash
git status
```

---

### `git add`
Preparar tus archivos para guardarlos. Es como decir "estos cambios guardarlos".

```bash
git add .
```

El punto (.) significa "todos los archivos". Poner el nombre de un archivo específico si quieres.

---

### `git commit`
Guardar los cambios con un mensaje. Este es tu punto de guardado oficial.

```bash
git commit -m "aquí explicar qué hiciste"
```

**Ejemplos de buenos mensajes:**
- "Agregar página de inicio"
- "Corregir error en el login"
- "Actualizar estilos del menú"

---

### `git push`
Mandar tus cambios a GitHub. Básicamente subir tu código a la nube.

```bash
git push
```

La primera vez hacer:
```bash
git push -u origin main
```

---

### `git pull`
Descargar los cambios que están en GitHub. Útil si trabajas desde varias computadoras o con otras personas.

```bash
git pull
```

---

### `git clone`
Descargar un repositorio completo de GitHub a tu compu.

```bash
git clone https://github.com/usuario/repositorio.git
```

---

## Cómo Subir tu Proyecto a GitHub (Paso a Paso)

### Primera vez: Crear repositorio nuevo

**1. Crear el repositorio en GitHub**
- Entrar a [github.com](https://github.com)
- Darle al botón verde que dice "New" o al "+"
- Ponerle nombre a tu repositorio
- Darle "Create repository"

![Captura de pantalla github](serv1.png)
![Captura de pantalla github](serv2.png)


---

**2. En tu proyecto local, abrir la terminal y escribir:**

```bash
git init
```

![Captura de pantalla init](cap-init.png)

---

**3. Agregar tus archivos:**

```bash
git add .
```

![Captura de pantalla add](cap-add.png)

---

**4. Hacer tu primer commit:**

```bash
git commit -m "Primer commit"
```

![Captura de pantalla add](cap-commit.png)

---

**5. Conectar tu proyecto con GitHub:**

Copiar la URL de tu repo (está en GitHub) y pegar:

```bash
git remote add origin https://github.com/TU-USUARIO/TU-REPO.git
git branch -M main
```

![Captura de pantalla conexion a la nube](Cap-remo.png)
---

**6. Subir todo a GitHub:**

```bash
git push -u origin main
```

![Captura de pantalla conexion a la nube](cap-push.png)

---

**7. Revisar en GitHub que todo esté ahí**

![Captura de pantalla subido a la nube](subido.png)

---

## El Ciclo que Repetir Siempre

Una vez que ya tienes todo conectado, cada vez que hagas cambios:

```bash
# 1. Revisar qué cambió
git status

# 2. Agregar los cambios
git add .

# 3. Guardar con un mensaje
git commit -m "describir qué hiciste"

# 4. Subirlo a GitHub
git push
---

## Comandos Extra

### `git log`
Ver el historial de commits (tus "guardados").

```bash
git log --oneline
```

---

### `.gitignore`
Archivo donde poner las cosas que NO quieres subir a GitHub.

Crear un archivo que se llame `.gitignore` y poner algo como:

```
node_modules/
.env
.DS_Store
```

---

## Problemas Comunes y Cómo Arreglarlos

### "Ya existe un origin"
```bash
git remote remove origin
git remote add origin TU-URL
```

### "No tengo permisos para hacer push"
Asegurarse de estar logueado en GitHub desde tu terminal. Puede que pida un token de acceso personal.

### "Conflicto al hacer pull"
Git va a decir qué archivos tienen problemas. Abrirlos, arreglar lo que esté raro (verás unas flechitas raras), guardar y hacer:
```bash
git add .
git commit -m "Arreglar conflictos"
```

---

## Checklist Rápido

- [ ] Git instalado - Poner `git --version` en la terminal
- [ ] Configurar tu nombre - `git config --global user.name "Tu Nombre"`
- [ ] Configurar tu email - `git config --global user.email "tu@email.com"`
- [ ] Repositorio creado en GitHub
- [ ] Hacer `git init` en tu proyecto
- [ ] Conectar con `git remote add origin`
- [ ] Subir con `git push`

---

## Resumen Ultra Rápido

```bash
# Setup inicial (solo una vez)
git init
git remote add origin URL-DE-TU-REPO
git branch -M main

# Tu rutina diaria
git add .
git commit -m "mensaje"
git push

# Si alguien más hizo cambios
git pull
```