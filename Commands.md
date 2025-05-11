
---

## 📜 **Página 5: Comandos y Permisos**
```markdown
# Comandos y Permisos 🛠  

## 📌 Lista de comandos  
✅ `/autocrafting stats` → Muestra los objetos más crafteados.  
✅ `/autocrafting optimize` → Recomendaciones de crafting.  
✅ `/autocrafting language <idioma>` → Cambia el idioma (`es`, `en`, `fr`, `de`).  
✅ `/autocrafting reload` → Recarga `config.yml` y `messages.yml`.  

## 🔐 Lista de permisos  
```yaml
permissions:
  autocrafting.use:
    description: Permite a los jugadores usar comandos de AutoCraftingAI.
    default: true
  autocrafting.admin:
    description: Permite modificar configuraciones avanzadas.
    default: op
  autocrafting.reload:
    description: Permite recargar la configuración sin reiniciar el servidor.
    default: op
