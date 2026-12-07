Changelog
=========


1.42 (unreleased)
-----------------

- Nothing changed yet.


1.41 (2026-12-07)
-----------------

* [FIX] Dependabot: cross-spawn 7.0.6 → 7.1.2; websocket-driver 0.7.5 → 0.8.3 (alertas #80, #81, #82, #83, #84, #85, #86, #87, #88, #90, #91) [Iago López]

1.40 (2026-12-04)
-----------------

* [FIX] Accesibilidad (WCAG 2.2 AA): cercador, nav del servei, indicadores y notificaciones [Iago López]
  - Cercador: h1 oculto accesible (antes display:none), contraste del recuento de filtros (#5c636a), «Resultats» y títulos de populares y resultados como titulares con el mismo aspecto, imágenes decorativas.
  - Filtros: role="group" con nombre en el widget de checkboxes, legends visually-hidden, sin id cercadorServeistic repetido.
  - Nav del servei: los submenús se abren con teclado (:focus-within).
  - Indicadores: niveles de titular con aria-level, ids únicos, role="region", datetime ISO y traducciones de «Actualitzat el», etc.
  - Notificaciones: datetime ISO y dominio de traducción del paquete.
  - Portlets: h2 en el dominio del paquete, banners sin id fijo ni aria-labelledby roto, iconos con aria-hidden.
* [FIX] Panel de facetes: no truncar la faceta a su primera letra al guardar [Iago López]
  Desde collective.z3cform.datagridfield 3.0.1 la columna Choice del datagrid
  llega ya convertida a string y no como lista; el [0] dejaba 'F' y fallaba con
  ConstraintNotSatisfied. Solo se desempaqueta si llega como lista.

1.39 (2026-11-02)
-----------------

* Merge remote-tracking branch 'origin/plone_6_0_15' [pmarinas]
* [FIX] Actualizar dependencias npm para cerrar alertas de Dependabot [Iago López]
*  [Iago López]
* Acotar overrides a la versión mayor que esperan grunt (js-yaml 3) y [Iago López]
* postcss (nanoid 3), y subir los mínimos a las versiones parcheadas. [Iago López]
* [FIX] incluir max_length title and description [pmarinas]

1.38 (2026-06-23)
-----------------

* [ADD] Añadir funcionalidad para poder buscar notificaciones en una coleccion usando de filtro la faceta del servicio [Iago López]

1.37 (2026-04-21)
-----------------

* [UPD] Registrar iconos que se usan en los tipos de contenido creados [Iago López]
* [ADD] Forzar que el contenido serveistic salga en el sitemap [Iago López]
* [UPD] Setup servei, cambiar Normativa a Condicions d'ùs [Iago López]
* [UPD] Show benvingut in draft for users with View permission [Clàudia Andreu]
* Merge branch 'develop' of github.com:UPCnet/genweb6.serveistic into develop [Clàudia Andreu]
* [UPD] show benvingut in draft for users with View permission [Clàudia Andreu]

1.36 (2026-02-11)
-----------------

* [FIX] npm audit [Iago López]

1.35 (2026-01-26)
-----------------

* [ADD] Añadir proteccion de renombramiento a los servestic dentro de carpetas [Iago López]

1.34 (2025-07-01)
-----------------

* [UPD] Actualizada gestión de los banners globales [«Iago]
* [UPD] SEO title [«Iago]
* [UPD] load banners from current language folder in serveisTIC [Clàudia Andreu]

1.33 (2025-06-18)
-----------------

* [UPD] Añadir mt-5 al template de serveistic para que no choque con las redes sociales [«Iago]

1.32 (2025-06-03)
-----------------

* Merge remote-tracking branch 'origin/develop' [Pilar Marinas]
* [FIX] Quitar ram.cache del controlpanel serveistic_config [pilar.marinas]
* [FIX] Quitar ram.cache del controlpanel facetes [Pilar Marinas]

1.31 (2025-05-20)
-----------------



1.30 (2025-05-20)
-----------------

* [UPD] Cambiar como llamamos a las macros [«Iago]
* [FIX] macro calls when it cannot be found on the context [Alberto Durán]
* [ADD] existing content type to serveis tic [Clàudia Andreu]

1.29 (2025-04-09)
-----------------

* [FIX] Cambiar como pillamos los datos de los controlpanel [Iago López]

1.28 (2025-03-26)
-----------------

* [UPD] allow_discussion a False [Iago López]

1.27 (2025-03-25)
-----------------

* [UPD] controlpanel checkbox to disable default content [Iago López]

1.26 (2025-03-25)
-----------------

* [UPD] Traducciones [Iago López]
* [ADD] controlpanel checkbox to disable default content [Clàudia Andreu]

1.25 (2025-03-07)
-----------------

* [UPD] Mostrar hero solo si es la página principal [Iago López]

1.24 (2024-10-08)
-----------------

* [UPD] Permisos eea.facetednavigation: Configure faceted [Iago López]
* [UPD] Mejora accordion indicadores [Iago López]
* [ADD] plone.translatable [Iago López]

1.23 (2024-09-25)
-----------------

* [UPD] Carpeta buscador - que no pete si no hay texto en benvingut [Iago López]

1.22 (2024-09-25)
-----------------

* [DEL] notificacio camp tipus [Iago López]
* [UPD] Quitar enable_suscribers [Iago López]
* [UPD] Content notificaciotic - Que salga la barra de herramientas [Iago López]

1.21 (2024-07-30)
-----------------

* [UPD] Remove product_id [Iago López]

1.20 (2024-07-17)
-----------------

* [FIX] plone.htmlhead.title.serveistic - Al reinstalar se quitaba y se mostraba la web sin title [Iago López]

1.19 (2024-05-29)
-----------------

* [UPD] Cambiar permisos para ver boton de administrar portlets de serveistic [Iago López]

1.18 (2024-04-29)
-----------------

* [UPD] Estilos antiguos [Iago López]

1.17 (2024-04-24)
-----------------

* [FIX] Edit bar serveistic [Iago López]
* [FIX] Abrir caja de filtros si esta marcado en el controlpanel + [UPD] Mejora estilos de la cafa de filtros para que tenga un height máximo [Iago López]

1.16 (2024-04-18)
-----------------

* [UPD] Poder buscar por textos incompletos [Iago López]
* [UPD] Estilos + Quitar portlets derecha [Iago López]

1.15 (2024-04-08)
-----------------

* [UPD] Cards letra más pequeña de la descripción [Iago López]

1.14 (2024-04-03)
-----------------

* [UPD] Cambio cabecera [Iago López]

1.13 (2024-04-02)
-----------------

* [UPD] Hacer letra más pequeña de los cards [Iago López]
* [FIX] Actions URL [Iago López]

1.12 (2024-03-20)
-----------------

* [UPD] Hacer más pequeña la letra de la descripción de los servicios [Iago López]

1.11 (2024-03-07)
-----------------

* Add .DS_Store in gitignore [Pilar Marinas]
* [UPD] Quitar customizacion de los contenidos que se muestran en la navegacion, pillamos los de por defecto de core [Iago López]
* [UPD] Cambiar posicion contentleadimage [Iago López]
* [DEL] .zcml controlpanels repetido [Iago López]
* [DEL] uninstall viewlets.xml [Iago López]
* [FIX] viewlet plone.htmlhead.title.serveistic [Iago López]

1.10 (2024-02-20)
-----------------

* [DEL] uninstall viewlets.xml [Iago López]

1.9 (2024-02-20)
----------------

* [UPD] Cambios en los encabezados de las páginas (title + h1) [Iago López]

1.8 (2024-02-13)
----------------

* [FIX] Mostrar portlets homepage [Iago López]
* [UPD] Al crear por defecto un serveistic dejar los portlets con col-md-6 [Iago López]
* [UPD] Quitar h5 de los card en los resultados de facetas [Iago López]
* [UPD] Estilos menu serveistic [Iago López]

1.7 (2024-01-15)
----------------

* Add IDexteritySchema a nuestros contenidos para que si hay imagen haga del plone.app.caching.purge.py el purge class ScalesPurgePaths [Pilar Marinas]
* [UPD] registry purge false [Iago López]

1.6 (2023-11-24)
----------------

* [UPD] viewlets.xml [Iago López]

1.5 (2023-11-20)
----------------

* [Fix] subscribers [Iago López]

1.4 (2023-11-20)
----------------

* [ADD] Campo en controlpanel para no acceder a los subscribers durante laaaaa migracion [Iago López]
* Posición viewlet genweb.important [Iago López]

1.3 (2023-11-13)
----------------

* No controlar idioma enn el menu del serveistic [Iago López]

1.2 (2023-10-27)
----------------

* Fix menu serveistic [Iago López]
* Fix grunt issues [Ruben Padilla Mateu]

1.1 (2023-09-14)
----------------

* Fix AddForm [Iago López]
* Fix AddForm [Iago López]

1.0 (2023-09-12)
----------------

- Initial release.
  []
