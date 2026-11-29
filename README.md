# Configuración persoal de Pi (`~/.pi/agent`)

Repositorio git coa configuración portable de [Pi](https://pi.dev): preferencias, paquetes declarados, prompts, skills, extensións e configuración de extensións.

## Estrutura de ramas (por perfil, non por SO)

As configuracións son portables entre **WSL** e **Windows nativo** (os binarios en `bin/`, `install/` e `npm/` ignóranse e `.gitattributes` normaliza os finais de liña a LF). Por iso as ramas sepáranse por **perfil**:

- **`main`**: base común para todas as máquinas (`skills/`, `prompts/`, `extensions/`, `.gitignore`, `.gitattributes` e paquetes/preferencias compartidas en `settings.json`).
- **`personal`**: perfil persoal (WSL e Windows) — engade `pi-antigravity-bridge`, `antigravity-bridge/config.json` e o provedor/modelos persoais.
- **`work`**: perfil de traballo (WSL e Windows) — conecta GitHub Copilot e modelos/paquetes do traballo, sen `antigravity-bridge`.

> **Nota sobre credenciais:** o inicio de sesión (incluído o OAuth de GitHub Copilot no traballo) gárdase en `auth.json`, que está ignorado polo `.gitignore`. Só a configuración de provedor/modelos en `settings.json` queda versionada na rama `work`.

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

4. **Configura as credenciais locais:** executa `pi` e usa `/login` (por exemplo, GitHub Copilot no traballo) para xerar `auth.json` localmente. Se fixeches axustes propios do perfil (provedor/modelos), fainos commit e `git push` na rama `work` (ou `personal`).

## Fluxo de sincronización

> **Por que `merge` e non `rebase`:** cada rama de perfil (`personal` e `work`) pode usarse en dúas máquinas (WSL e Windows). Usar sempre `git merge origin/main` evita reescribir o historial e fai que `git pull` funcione sen `force-push` en todas as máquinas.

### 1. Cambios específicos dun perfil (só `personal` ou só `work`)

Exemplos: configurar GitHub Copilot ou modelos do traballo en `work`, axustar `antigravity-bridge/config.json` en `personal`.

```bash
cd ~/.pi/agent
git add -A
git commit -m "Configura GitHub Copilot no perfil work"
git push
```

Na outra máquina do mesmo perfil (p. ex. WSL ↔ Windows):

```bash
cd ~/.pi/agent
git pull
pi update --extensions
```

---

### 2. Como pasar cambios e `settings.json` dunha rama a outra vía `main`

**Regras de ouro:**
1. **Nunca mestures** cambios comúns con cambios específicos de perfil no mesmo commit.
2. **Nunca subas a `main`** campos específicos de perfil en `settings.json`:
   - `defaultProvider`, `defaultModel`, `enabledModels`
   - Paquetes só dun perfil (p. ex. `npm:@estebanforge/pi-antigravity-bridge`)
   - Metadatos automáticos de Pi (`lastChangelogVersion`, `extensionChangelogVersions`)
3. **Pecha Pi** (ou evita facer `/reload`) mentres cambias brevemente á rama `main`, xa que ao cambiar de rama desaparecen temporalmente os ficheiros exclusivos do teu perfil (como `antigravity-bridge/config.json`) ata que volves á túa rama.

#### Caso A — Ficheiros compartidos (`skills/`, `prompts/`, `extensions/`, `themes/`, `keybindings.json`, `AGENTS.md`)

Estes ficheiros non diverxen entre ramas, así que pasan limpos sen conflitos.

**Se aínda non fixeches o cambio (o máis limpo):**

```bash
cd ~/.pi/agent
git checkout main
git pull
# engade ou edita o skill / prompt / extensión
git add -A
git commit -m "Engade skill/prompt X"
git push origin main

git checkout -          # volve a personal ou work
git merge main
git push
```

**Se xa fixeches o commit na túa rama de perfil (`personal` ou `work`):**

```bash
cd ~/.pi/agent
git log --oneline -5    # copia o <HASH> do commit común
git checkout main
git pull
git cherry-pick <HASH>
git push origin main

git checkout -          # volve á túa rama de perfil
git merge main
git push
```

#### Caso B — Axustes ou paquetes compartidos en `settings.json`

Exemplos: engadir un paquete novo a `packages` para todas as máquinas, ou cambiar unha preferencia global como `defaultThinkingLevel`, `compaction` ou `steeringMode`.

**Forma recomendada (editar directamente en `main`):**

```bash
cd ~/.pi/agent
git checkout main
git pull
# edita settings.json engadindo SÓ o paquete ou preferencia común
git add settings.json
git commit -m "Engade axuste/paquete común en settings.json"
git push origin main

git checkout -          # volve a personal ou work
git merge main
# se hai conflito en settings.json, resólveo seguindo o Caso C
git push
pi update --extensions
```

**Se xa probaches o cambio primeiro na túa rama de perfil (p. ex. tras executar `pi install ...`):**

Non fagas un `cherry-pick` automático se o commit tocou campos do perfil; usa `-n` para revisar e limpar antes do commit en `main`:

```bash
cd ~/.pi/agent
git checkout main
git pull
git cherry-pick -n <HASH>
# edita settings.json deixando SÓ o cambio común (quita provedor/modelos/changelog versions)
git diff settings.json
git add settings.json
git commit -m "Engade axuste/paquete común en settings.json"
git push origin main

git checkout -
git merge main
git push
```

#### Caso C — Recibir cambios de `main` na outra máquina/perfil (e resolver conflitos en `settings.json`)

Na outra máquina (p. ex. na rama `work` despois de actualizar `main` desde `personal`, ou viceversa):

```bash
cd ~/.pi/agent
git fetch origin
git merge origin/main
```

- **Se non hai conflitos:** fai `git push` e `pi update --extensions`.
- **Se hai conflito en `settings.json`** (habitual ao modificar `packages` porque `personal` ten `pi-antigravity-bridge` e `work` non):
  1. Abre `settings.json` e conserva **ambas cousas**: o paquete/preferencia nova que vén de `main` **e** os campos específicos do teu perfil (`defaultProvider`, `defaultModel`, `enabledModels`, `pi-antigravity-bridge` en `personal` ou a configuración de Copilot en `work`).
  2. Comproba que o JSON é válido (sen comas finais nin marcadores `<<<<<<<`):
     ```bash
     node -e "JSON.parse(require('fs').readFileSync('settings.json','utf8')); console.log('JSON OK')"
     ```
  3. Remata o merge e sincroniza:
     ```bash
     git add settings.json
     git commit
     git push
     pi update --extensions
     ```
