# Guía de Exportación a GitHub Wiki

Objetivo: Publicar la documentación en GitHub Wiki sin romper enlaces.

1) Preparar Wiki local
- En tu repo local, clona el wiki (reemplaza OWNER/REPO):
  ```bash
  git clone https://github.com/OWNER/REPO.wiki.git wiki
  ```

2) Copiar páginas
- Usa la carpeta `doc/wiki/` como origen del Wiki:
  - Copia `doc/wiki/Home.md` a `wiki/Home.md`
  - Copia `doc/wiki/_Sidebar.md` a `wiki/_Sidebar.md`
  - Copia `doc/wiki/Uso-Avanzado.md` y `doc/wiki/Referencia-de-la-API.md`
- Además, copia estas páginas desde `doc/` al wiki (mismo nombre):
  - INSTALLATION.md, CONFIGURATION.md, ARCHITECTURE.md, ROADMAP.md
  - MODIFIER_MODE.md, NVIM_LAYER.md, LEADER_MODE.md, WINDOWS_LAYER.md, PROGRAM_LAYER.md, TIMESTAMP_LAYER.md, INFORMATION_LAYER.md, EXCEL_LAYER.md, NVIM_COLON_MODE.md, MANUAL_TESTS.md
- Ajusta en `Home.md` el enlace del repositorio: `https://github.com/OWNER/REPO`

3) Sidebar (opcional)
- Crea `_Sidebar.md` en el root del wiki con el contenido de `doc/_SIDEBAR_TEMPLATE.md` (ajusta el orden si lo deseas).

4) Verificación de enlaces
- Dentro del wiki, verifica que enlaces entre páginas funcionen (son relativos por nombre `[[PAGE]]` si usas el sidebar, y `PAGE.md` dentro del contenido).
- Enlaces externos al repo deben tener URLs completas (`https://github.com/OWNER/REPO...`).

5) Publicar
```bash
cd wiki
git add .
git commit -m "docs(wiki): initial import"
git push origin master
```

Sugerencias
- Mantén la documentación fuente en `doc/` y sincroniza al wiki cuando haya cambios significativos.
- Evita rutas relativas al padre (`../`) dentro del wiki; usa URLs completas para apuntar al repo.
