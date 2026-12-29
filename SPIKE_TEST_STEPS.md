# Protocolo del Spike Técnico (Gate 3) — pasos para el Cliente 1

**App de prueba:** la URL que se entrega al instalar (ver abajo). No contiene datos del negocio: es una prueba técnica.

**Dispositivo:** el Samsung real que usa el prestamista.

## Sesión 1 (~20 min)

1. **Abrir la URL en Chrome** del teléfono del prestamista
   - Confirmar que la app muestra "contexto seguro ✓" arriba
2. **Solicitar persistencia** — presionar "Solicitar persistencia" → debe decir `OK · otorgada`
3. **Revisar cuota** — debe mostrar la cuota en GB disponible
4. **Tomar una foto** con la app (botón "Tomar / elegir foto") — debe decir `OK` y contarla
5. **Capturar ubicación** — aceptar el permiso cuando lo pida → debe mostrar coordenadas; si se niega o falla, la app lo registra sin bloquear (eso es correcto)
6. **Reiniciar marcador** — el "marcador de supervivencia" arranca desde hoy (es la prueba de los 7 días)
7. **Instalar como app:** menú de Chrome → "Añadir a pantalla de inicio" → abrir desde el ícono
8. **Probar sin conexión:** activar **modo avión**, cerrar la app, reabrirla desde el ícono
   - ¿Abre sin señal? ¿La foto del paso 4 sigue ahí? ¿Puedes capturar otra foto y GPS con avión activo?
9. **Generar reporte** → "Generar reporte" → compartir por WhatsApp al contacto del proyecto

## Día 7-10 (revisita, 5 min)

10. **Reabrir la app** (la que se dejó sin usar estos días)
    - El marcador debe decir **"Sobrevive X días" con X ≥ 7** → IndexedDB sobrevivió
    - Si el marcador o las fotos desaparecieron → **fallo del spike** → se documenta y se evalúa el fallback Capacitor/APK
11. **Generar reporte** de nuevo y compartirlo

## Criterio del Gate 3

| Resultado | Decisión |
| --- | --- |
| Contexto seguro + persistencia otorgada + foto y GPS offline + marcador ≥7 días | **PWA viable** → Slice A arranca |
| Persistencia denegada o marcador/fotos desaparecidos tras 7+ días | **PWA frágil** → evaluar fallback Capacitor/APK |
