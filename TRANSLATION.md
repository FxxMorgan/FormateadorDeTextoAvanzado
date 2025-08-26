# 🌍 Guía de Traducción e Internacionalización

¡Ayúdanos a hacer el Formateador de Texto Avanzado accesible para usuarios de todo el mundo!

## 🎯 Idiomas Actuales

### ✅ Completados
- 🇪🇸 **Español** - Idioma base (100%)
- 🇺🇸 **English** - Inglés (100%)

### 🚧 En Progreso
- 🇫🇷 **Français** - Francés (0%)
- 🇩🇪 **Deutsch** - Alemán (0%)
- 🇮🇹 **Italiano** - Italiano (0%)
- 🇵🇹 **Português** - Portugués (0%)

### 🌟 Idiomas Solicitados por la Comunidad
- 🇯🇵 **日本語** - Japonés
- 🇰🇷 **한국어** - Coreano
- 🇨🇳 **中文** - Chino Simplificado
- 🇷🇺 **Русский** - Ruso
- 🇦🇷 **العربية** - Árabe
- 🇮🇳 **हिन्दी** - Hindi

## 🚀 Cómo Contribuir con Traducciones

### 1. Elegir un Idioma
- Revisa la lista de idiomas pendientes
- Verifica que no esté siendo traducido por alguien más
- Abre un issue indicando que vas a trabajar en ese idioma

### 2. Crear el Archivo de Traducción
```bash
# Copia el archivo base
cp translations/es.json translations/[codigo-idioma].json

# Ejemplo para francés
cp translations/es.json translations/fr.json
```

### 3. Traducir el Contenido
Edita el archivo JSON con las traducciones correspondientes:

```json
{
  "language": {
    "code": "fr",
    "name": "Français",
    "flag": "🇫🇷"
  },
  "ui": {
    "title": "Formateur de Texte Avancé",
    "subtitle": "Outil professionnel pour formater et améliorer vos textes",
    // ... resto de traducciones
  }
}
```

### 4. Probar la Traducción
- Abre `index.html` en tu navegador
- Selecciona tu idioma desde el selector
- Verifica que todos los textos se muestren correctamente
- Asegúrate de que no hay desbordamientos de texto

### 5. Enviar Pull Request
- Commitea tu archivo de traducción
- Envía un PR con el título: `feat: add [idioma] translation`
- Incluye capturas de pantalla mostrando la traducción

## 📋 Estructura del Archivo de Traducción

### Secciones Obligatorias
```json
{
  "language": {
    "code": "xx",      // Código ISO 639-1
    "name": "Idioma",  // Nombre nativo del idioma
    "flag": "🇽🇽"     // Emoji de bandera
  },
  "ui": {
    // Elementos de la interfaz
  },
  "messages": {
    // Mensajes toast y notificaciones
  },
  "options": {
    // Etiquetas de opciones de formateo
  },
  "keyboard": {
    // Atajos de teclado
  },
  "placeholders": {
    // Textos de placeholder
  }
}
```

### Ejemplo Completo
Ver `translations/es.json` como referencia completa.

## 🎨 Consideraciones de Diseño

### Longitud de Texto
- **Alemán**: Tiende a ser más largo, verificar que no se desborde
- **Chino/Japonés**: Más compacto, pero puede necesitar fuentes específicas
- **Árabe**: Texto RTL, considerar alineación
- **Nórdicos**: Caracteres especiales (å, ä, ö, ø)

### Elementos Sensibles
- **Botones**: Mantener texto conciso
- **Tooltips**: Traducir pero mantener claridad
- **Mensajes de error**: Ser específico y útil
- **Atajos de teclado**: Adaptar si es necesario

## 🔧 Agregar Nuevo Idioma (Para Desarrolladores)

### 1. Crear Archivo JSON
```bash
touch translations/[codigo].json
```

### 2. Agregar al Selector
En `index.html`, agregar al array de idiomas:

```javascript
const idiomas = [
  { code: 'es', name: 'Español', flag: '🇪🇸' },
  { code: 'en', name: 'English', flag: '🇺🇸' },
  { code: 'fr', name: 'Français', flag: '🇫🇷' }, // ← Nuevo idioma
  // ...
];
```

### 3. Probar Integración
- Verificar carga correcta del archivo
- Probar cambio dinámico de idioma
- Validar persistencia en localStorage

## 🌟 Reconocimientos

### 👑 Traductores Destacados
- **Español**: FxxMorgan (Autor original)
- **English**: FxxMorgan
- **Français**: [Nombre del traductor]
- **Deutsch**: [Nombre del traductor]

### 🏆 Cómo Ser Reconocido
- Tu nombre aparecerá en esta lista
- Mention en el README principal
- Badge especial de "Traductor" en GitHub
- Reconocimiento en releases notes

## 📖 Glosario de Términos

| Español | English | Français | Deutsch | Notas |
|---------|---------|----------|---------|-------|
| Formatear | Format | Formater | Formatieren | Acción principal |
| Párrafo | Paragraph | Paragraphe | Absatz | |
| Diálogo | Dialogue | Dialogue | Dialog | Texto entre comillas |
| Capitalizar | Capitalize | Capitaliser | Großschreibung | Mayúscula inicial |
| Puntuación | Punctuation | Ponctuation | Zeichensetzung | |
| Espacios | Spaces | Espaces | Leerzeichen | |

## 📱 Testing Checklist

### ✅ Funcionalidad Básica
- [ ] Selector de idioma funciona
- [ ] Todos los textos cambian correctamente
- [ ] Mensajes toast se traducen
- [ ] Placeholders se actualizan

### ✅ Diseño Responsive
- [ ] Textos no se desbordan en móvil
- [ ] Botones mantienen tamaño apropiado
- [ ] Selector de idioma es accesible

### ✅ Experiencia de Usuario
- [ ] Persistencia del idioma seleccionado
- [ ] Transición suave entre idiomas
- [ ] Funcionalidades mantienen comportamiento

## 💡 Ideas para Mejoras

### 🔄 Detección Automática
- Detectar idioma del navegador
- Sugerir idioma según ubicación
- Fallback inteligente a idiomas similares

### 🎯 Localización Avanzada
- Formatos de fecha/hora por región
- Separadores numéricos locales
- Direccionalidad de texto (RTL)

### 🤝 Colaboración
- Sistema de revisión entre traductores
- Comentarios y sugerencias en traducciones
- Versionado de traducciones

## 📞 Contacto para Traductores

- **Issues de GitHub**: Para reportar problemas de traducción
- **Discussions**: Para coordinar traducciones en progreso
- **Email**: [email] para consultas específicas

---

## 🚀 ¡Únete a la Comunidad de Traductores!

Tu contribución hace que esta herramienta sea accesible para millones de usuarios alrededor del mundo. ¡Cada traducción cuenta!

### Próximos Pasos:
1. 🍴 Fork del repositorio
2. 🌍 Elige tu idioma
3. ✍️ Traduce el contenido
4. 🔍 Prueba tu traducción
5. 📤 Envía tu Pull Request

¡Gracias por hacer el internet más inclusivo! 🌟
