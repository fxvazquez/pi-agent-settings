# Configuración persoal de Pi (`~/.pi/agent`)

Repositorio git coa configuración portable de [Pi](https://pi.dev): preferencias, paquetes declarados, prompts, skills, extensións e configuración de extensións.

## Estrutura de ramas (por perfil, non por SO)

As configuracións son portables entre **WSL** e **Windows nativo** (os binarios en `bin/`, `install/` e `npm/` ignóranse e `.gitattributes` normaliza os finais de liña a LF). Por iso as ramas sepáranse por **perfil**:

- **`main`**: base común para todas as máquinas (`skills/`, `prompts/`, `extensions/`, `.gitignore`, `.gitattributes` e paquetes compartidos en `settings.json`).
- **`personal`**: perfil persoal (WSL e Windows) — engade `pi-antigravity-bridge`, `antigravity-bridge/config.json` e o provedor/modelos persoais.
- **`work`**: perfil de traballo (WSL e Windows) — provedor, modelos e paquetes do traballo, sen `antigravity-bridge`.

## Que se versiona e que se ignora

Este repositorio usa un `.gitignore` con **estratexia de lista branca** (`/*` + excepcións explícitas) para evitar subir por erro credenciais, sesións ou binarios.

- **Versionado:** `settings.json`, `prompts/`, `skills/`, `extensions/`, `themes/`, `antigravity-bridge/config.json` (só en `personal`), e ficheiros estándar opcionais (`keybindings.json`, `models.json`, `mcp.json`, `AGENTS.md`, `SYSTEM.md`, `APPEND_SYSTEM.md`).
- **Ignorado automaticamente:** `auth.json` (API keys e tokens OAuth), `models-store.json`, `bin/`, `install/`, `npm/`, `git/`, `tmp/`, `sessions/`, e estado efémero das extensións (`antigravity-bridge/acp-homes/`, `models-cache.json`, `sessions.json`, `pi-subagents/`, `pi-web-access/`, etc.).

## Instalar esta configuración noutra máquina

1. **Instala Pi** normalmente na nova máquina (en Windows nativo, executa estes comandos desde Git Bash ou usa `%USERPROFILE%\.pi\agent` en PowerShell).
2. **Aplica a rama do perfil correspondente sobre `~/.pi/agent`** (non borra `bin/`, `install/` nin `auth.json`). Substitúe `work` por `personal` segundo corresponda:

```bash
cd ~/.pi/agent
git init -b work
git remote add origin git@github.com:fxvazquez/pi-agent-settings.git
git fetch origin
git checkout -f -t origin/work
```

3. **Instala todos os paquetes/extensións declarados en `settings.json`:**

```bash
pi update --extensions
```

*(Tamén se instalan automaticamente a primeira vez que arrinques `pi`.)*

4. **Configura as credenciais locais:** executa `pi` e usa `/login` (ou configura as túas API keys) para xerar `auth.json` localmente.

## Fluxo de sincronización

### 1. Cambios específicos do perfil (p. ex. modelos ou paquetes só de `work` ou `personal`)

```bash
cd ~/.pi/agent
git add -A
git commit -m "Axusta modelos do perfil"
git push
```

Na outra máquina do mesmo perfil (p. ex. WSL ↔ Windows):

```bash
cd ~/.pi/agent
git pull
pi update --extensions
```

### 2. Cambios comúns (un skill, un prompt ou un paquete para todos os perfís)

Se fixeches un cambio común na túa rama de perfil (`personal` ou `work`), pásao a `main` con `cherry-pick` (ou faino directamente en `main`):

```bash
cd ~/.pi/agent
git checkout main
git pull
git cherry-pick <HASH-DO-COMMIT>
git push origin main
git checkout -
```

Logo, na outra rama de perfil (`work` ou `personal`), trae as novidades de `main`:

```bash
cd ~/.pi/agent
git fetch origin
git merge origin/main
git push
pi update --extensions
```
