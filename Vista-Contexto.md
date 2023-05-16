# Vista de Contexto

La vista de contexto busca dar contexto a las generalidades del proyecto. Generalmente busca identificar actores y/o sistemas externos con los que el sistema en general debe interactuar

![Modelos Arquitectura-Contexto 1 0 0](https://github.com/elkinming/VU-Wiki/assets/48721616/b36274c9-c405-4756-ab54-8ca045483aa1)

* El sistema de VU (VM para Urbanizaciones) interactúa con cuatro actores: 
1. **Automatic**: Que tendrá acceso total para gestionar todas las urbanizaciones
2. **Residentes**: Que podrán gestionar invitaciones a una urbanización
3. **Administrativos**: Que se encargaran de gestionar los residentes y la configuración de una urbanización
4. **Visitante**: Que presentará las invitaciones al controlador de las entradas de las diferentes areas de la urbanización

* El sistema no interactúa con sistemas externos de terceros