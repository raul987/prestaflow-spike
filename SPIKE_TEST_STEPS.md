# Protocolo del Spike Técnico (Gate 3) — pasos para el Cliente 1

**App de prueba:** la URL que se entrega al instalar (ver abajo). No contiene datos del negocio: es una prueba técnica.

**Dispositivo:** el Samsung real que usa el prestamista.

## Sesión 1 (~20 min)

1. **Abrir la URL en Chrome** del teléfono del prestamista
   - Confirmar que la app muestra "contexto seguro ✓" arriba
2. **Solicitar persistencia** — presionar "Solicitar persistencia"
   - En Chrome de Android es **normal** que diga `CONDICIONAL` en la primera visita: Chrome otorga la persistencia cuando la app está instalada y se usa con frecuencia
   - **No es un fallo.** Vuelve a presionar después de instalar la app (paso 7) — suele pasar a `OK · otorgada`
   - La decisión final de fiabilidad la toma el **marcador de supervivencia** (prueba 5 / revisita del día 7-10)
3. **Revisar cuota** — debe mostrar la cuota en GB disponible
4. **Tomar una foto** con la app (botón "Tomar / elegir foto") — debe decir `OK` y contarla
5. **GPS — OPCIONAL:** ya no es requisito del gate (decisión del dueño); la ubicación pasa a opcional en el producto. Se puede probar si da curiosidad, pero no bloquea nada
6. **Reiniciar marcador** — el "marcador de supervivencia" arranca desde hoy (es la prueba de los 7 días)
7. **Instalar como app:** en Chrome Android el aviso de instalación puede no salir automático; usar el **menú (⋮) → "Añadir a pantalla de inicio"** y confirmar → abrir desde el ícono. Si al abrir desde el ícono no hay barra del navegador, quedó instalada como app
8. **Probar sin conexión:** activar **modo avión**, cerrar la app, reabrirla desde el ícono
   - ¿Abre sin señal? ¿La foto del paso 4 sigue ahí? ¿Captura otra foto sin señal? (esta prueba también puede hacerse en la revisita del día 7-10)
9. **Generar reporte** → "Generar reporte" → compartir por WhatsApp al contacto del proyecto

## Día 7-10 (revisita, 5 min)

10. **Reabrir la app** (la que se dejó sin usar estos días)
    - El marcador debe decir **"Sobrevive X días" con X ≥ 7** → IndexedDB sobrevivió
    - Si el marcador o las fotos desaparecieron → **fallo del spike** → se documenta y se evalúa el fallback Capacitor/APK
11. (Opcional) Probar modo avión aquí si no se hizo en la sesión 1
12. **Generar reporte** de nuevo y compartirlo

## Criterio del Gate 3 (GPS fuera del criterio)

| Resultado | Decisión |
| --- | --- |
| Contexto seguro + foto guardada offline + marcador ≥7 días (persistencia puede decir CONDICIONAL) | **PWA viable** → Slice A arranca |
| Marcador o fotos desaparecidos tras 7+ días | **PWA frágil** → evaluar fallback Capacitor/APK |

**Nota sobre `persist()`:** en Chrome Android la primera respuesta suele ser `false/CONDICIONAL` porque el navegador decide según el uso. El criterio real del spike es el **marcador de supervivencia**: si el dato sigue ahí tras 7+ días sin abrir la app, el storage es fiable para este caso aunque `persist()` haya dicho no.
