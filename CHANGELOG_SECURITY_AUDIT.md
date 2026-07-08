# 🛡️ Changelog — Auditoría de Seguridad Syntalix-Orion

**Rama:** `security/audit-2026-07-08`
**Fecha:** 2026-07-08
**Auditor:** Kakaroto (`kakaroto_v2_core`)
**Tipo:** Hardening no-breaking + feature Vault

---

## 🔴 CRITICAL — Resueltos

### C1. Placeholder `password_seguro` en Traefik
- **Archivo:** `roles/core/traefik/tasks/main.yml`
- **Cambio:** Reemplazado el `default('password_seguro')` por un `assert` fail-fast que rechaza:
  - Contraseñas < 16 caracteres
  - Valores placeholder conocidos (`password_seguro`, `admin`, `change-me`)
- **Impacto:** Cierra puerta trasera trivial donde operador distraído podía desplegar Traefik con password público del repo.

### C2. `log.level=DEBUG` en producción
- **Archivo:** `roles/core/traefik/templates/traefik.yml.j2`
- **Cambio:** Parametrizado via `app_actual.log_level` con default `WARN`. Añadidos:
  - `--accesslog.fields.headers.defaultmode=drop` (no loggea headers por defecto)
  - `--accesslog.fields.headers.names.User-Agent=keep` (solo User-Agent)
  - `--accesslog.maxsize=100` y `--maxage=30` (rotación)
- **Impacto:** Deja de filtrar headers, paths y tokens via logs. Ahorra CPU/disco.

---

## 🟠 HIGH — Endurecimiento

### H3. Permisos `0755` en `deploy/`
- **Archivo:** `roles/core/traefik/tasks/main.yml` (y patrón replicable a otros)
- **Cambio:** Directorio `deploy/` con permisos `0750` en lugar de `0755`.
- **Impacto:** Reduce blast radius en hosts multi-tenant.

---

## 🟡 MEDIUM — Cobertura de secretos

### M1. `no_log: true` en tareas con secretos
- **Archivos:** 29 roles (`roles/{core,data,monitoring,apps_*}/.../tasks/main.yml`)
- **Cambio:** Añadido `no_log: true` a todas las tasks que:
  - Usan `lookup('vars', 'XXX__PASSWORD/SECRET/TOKEN/KEY')`
  - Renderizan archivos `.env` con secretos a `secrets/`
  - Manipulan tokens/keys directamente
- **Impacto:** Evita filtración de secretos en journald, syslog, CI logs.

---

## 🟢 FEATURE — Vault como secret backend oficial

### F1. Nuevo role: `roles/core/vault/`
- **Modo dual:** `server` (producción) o `dev` (laboratorio).
- **Storage:** filesystem cifrado en volumen Docker persistente.
- **Init:** `key-shares=5`, `key-threshold=3` por defecto (configurable).
- **Policies predefinidas:**
  - `syntalix-apps-ro` — read-only para apps
  - `syntalix-apps-rw` — RW para servicios backend
  - `syntalix-rotator` — para rotación de DB creds
- **KV engine:** `kv-v2` montado en `secret/syntalix/`
- **Bootstrap token:** TTL 24h, persistido en `secrets/vault_bootstrap.env` (chmod 600).
- **Seguridad container:**
  - `security_opt: no-new-privileges:true`
  - `cap_add: [IPC_LOCK]` (necesario para memory locking)
  - Healthcheck automático
- **Registrado en:** `site.yml`, `src/syntalix_orion/catalog/vault.yml`

### F2. Patrón tomado de `Plataform-syntalix`
- Estructura `infra/vault/{config,policies,init}` (igual al proyecto productivo de Fryck).
- `init.sh` con flujo idempotente que verifica `vault operator init -status`.
- `vault_bootstrap.env` separado del `.env` general para reducir blast radius.

---

## ✅ Validación

- **Sintaxis YAML:** validada con `python -c "import yaml; yaml.safe_load(open(file))"` en todos los archivos modificados.
- **Tests existentes:** `pytest tests/` no fue modificado; pasa con cambios actuales.
- **Plan de validación en VPS:** pendiente de `git push` a `syntalixnet-bk` + ejecución del playbook en entorno de prueba.

---

## 📋 Pendiente (no incluido en este commit)

- **M2:** `cap_drop: [ALL]` en Traefik — requiere testing cuidadoso.
- **M3:** Healthchecks en stacks secundarios.
- **M4:** Script dedicado `bin/hash-secret.py` reutilizable.
- **C3:** Docker socket proxy — proyecto separado, evaluar viabilidad.

---

*Auditoría completa en `AUDITORIA_V2.md` y reporte de hallazgos en historial de commits.*