---
allowed-tools: Bash(echo:*)
argument-hint: [pyf_your_api_key / pyf_tu_api_key]
description: Configure your pyform API Key to connect Claude Code with your account / Configura tu API Key de pyform para conectar Claude Code con tu cuenta
---

# /pyform:setup

Configure your pyform API Key to connect Claude Code with your account. Run it once before using /pyform:generate-form.
Configura tu API Key de pyform para conectar Claude Code con tu cuenta. Ejecutalo una vez antes de usar /pyform:generate-form.

## Purpose / Propósito

**EN:** Allows the user to securely configure their pyform API Key, saving it as a persistent environment variable in their shell. It only needs to be executed once per machine. All user interactions must be in Spanish.
**ES:** Permite al usuario configurar su API Key de pyform de forma segura, guardándola como variable de entorno persistente en su shell. Solo necesita ejecutarse una vez por máquina. Todas las interacciones con el usuario deben ser en español.

## Usage / Uso

```
/pyform:setup pyf_your_key_here
/pyform:setup pyf_tu_clave_aqui
```

**EN:** To get your API Key:
1. Log in to [pyform](https://pyform.app)
2. Go to **Settings -> API Keys**
3. Click on **"New Key"** and copy the key

**ES:** Para obtener tu API Key:
1. Inicia sesión en [pyform](https://pyform.app)
2. Ve a **Ajustes -> API Keys**
3. Haz clic en **"Nueva Key"** y copia la clave

## Implementation / Implementación

**EN:** Help the user configure their pyform API Key. Always communicate with the user in Spanish.
**ES:** Ayuda al usuario a configurar su API Key de pyform. Comunícate siempre con el usuario en español.

### Step 1: Extract the key / Paso 1: Extraer la key

**EN:** 
1. If `$ARGUMENTS` contains a key (a string starting with `pyf_`), extract it directly.
2. If `$ARGUMENTS` is empty or doesn't contain a key, inform the user in Spanish and wait:
**ES:**
1. Si `$ARGUMENTS` contiene una key (un string que empieza con `pyf_`), extráela directamente.
2. Si `$ARGUMENTS` está vacío o no contiene una key, informa al usuario en español y detente:

> Para conectar Claude Code con tu cuenta de pyform necesitas una API Key:
>
> 1. Abre tu panel de pyform -> **Ajustes -> API Keys**
> 2. Haz clic en **"Nueva Key"** y copia la clave generada
> 3. Ejecuta: `/pyform:setup pyf_tu_clave_aqui`
>
> Solo tienes que hacerlo una vez.

**EN:** Then **stop and wait** for the user to execute the command with their key.
**ES:** Luego **detente y espera** a que el usuario ejecute el comando con su key.

### Step 2: Validate the key / Paso 2: Validar la key

**EN:** Validate that the key starts with `pyf_` and is at least 20 characters long. If invalid, inform the user of the correct format in Spanish and stop.
**ES:** Valida que la key empiece con `pyf_` y tenga al menos 20 caracteres. Si no es válida, informa el formato correcto en español y detente.

### Step 3: Show configuration instructions / Paso 3: Mostrar instrucciones de configuración

**EN:** Instruct the user to add this variable to their persistent environment. Show them the exact command for their system, using Spanish for the instructions:
**ES:** Indica al usuario que debe añadir esta variable a su entorno persistente. Muéstrale el comando exacto según su sistema:

> Tu API Key es válida. Para que funcione en todas tus sesiones, ejecuta **uno** de estos comandos:
>
> **macOS/Linux (zsh):**
> ```
> echo 'export PYFORM_API_KEY="LA_KEY"' >> ~/.zshrc && source ~/.zshrc
> ```
>
> **macOS/Linux (bash):**
> ```
> echo 'export PYFORM_API_KEY="LA_KEY"' >> ~/.bashrc && source ~/.bashrc
> ```
>
> Listo. Ya puedes usar `/pyform:generate-form` para crear formularios.

**EN:** Replace `LA_KEY` with the user's actual key in the shown commands. Do not run these commands automatically — only show them so the user can copy and run them.
**ES:** Reemplaza `LA_KEY` con la key real del usuario en los comandos mostrados. No ejecutes estos comandos automáticamente — solo muéstralos para que el usuario los copie y ejecute.
