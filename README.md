# Comandos para automatizar acciones en wordpress usando CLI
En Wordpress CLI se denomina WP-CLI, aqui algunos comandos:
### Regenerar imagenes:
* ` wp media regenerate --yes ` con este comando regenamos todas las imagenes
* ` wp media regenerate --only-missing --yes ` Con este solo las imagenes que esten faltando por procesar
*  En ocasiones si la regeneracion de imagenes es muy demorada o consume mucha memoria, el servidor nos enviara un Killed, para evitar ello, usemos el procesamiento por lotes de esta manera:
   *  `wp post list --post_type=attachment --post_mime_type=image --field=ID --posts_per_page=-1 --offset=7845 | xargs -n 50 wp media regenerate --yes `
   *    con este comadndo excluimos la imagenes del ID 1 al 7845 y procesamos por lotes de 50 imagenes, asi liberamos memoria cada 50 imagenes procesadas e iniciara con un nuevo grupo de 50 imagenes hasta terminar
