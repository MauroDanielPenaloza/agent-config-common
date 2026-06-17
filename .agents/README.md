# Configuraciones comunes para agentes de codigo. Better Consultants
Este proyecto contiene las configuraciones comunes para agentes de codigo. 

Dentro del proyecto vamos a encontrar:

1. Skills
1. Rules
1. Sub Agents.

## Rules

Reglas comunes de seguridad para proyectos bancarios, en formato Cursor (`.mdc`):

| Rule | Descripcion |
|------|-------------|
| `010-banking-no-pii-in-logs.mdc` | Prohibe registrar datos personales de clientes en logs (nombres, DNI, IBAN, tarjetas, email, etc.) |
| `020-banking-no-secrets-in-code.mdc` | Prohibe contraseñas, API keys y secretos en texto plano en codigo o config versionada |

Ambas rules tienen `alwaysApply: true` para que se carguen en cada sesion del Agent una vez importadas.

### Importar rules en un proyecto (equipo)

1. Abrir **Cursor Settings → Rules, Commands**
2. Clic en **+ Add Rule** junto a **Project Rules**
3. Seleccionar **Remote Rule (GitHub)**
4. Pegar la URL de este repositorio
5. Cursor escanea todos los archivos `.mdc` y los sincroniza automaticamente

Las rules importadas se copian en:

```
.cursor/rules/imported/.agents/rules/
```

Cursor mantiene la ruta relativa del repo, por lo que las rules aparecen bajo `.agents/rules/` dentro de `imported/`. Se resincronizan cuando el repositorio remoto se actualiza.
