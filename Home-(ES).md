# Qué es PoGo-UWP?
PoGo-UWP es un cliente UWP (Universal Windows Platform)  para PokemonGo de Niantic. Esto significa que puedes jugar al mismo juego que al que juegan tus amigos desde un dispositivo Android o iOS. 

# Por qué PoGo-UWP?
* Porque aprender cosas nuevas es siempre divertido
* Porque necesitaba hacerse
* Porque Microsoft rechazó mi oferta de trabajo diciendo que no mostraba suficiente "pasión" y esto demuestra que ellos están equivocados. 

# Proyectos
Echa un vistazo a la página [milestones](https://github.com/ST-Apps/PoGo-UWP/milestones) para ver en que estamos trabajando

# Problemas Comunes
Echa un vistazo a [issues](https://github.com/ST-Apps/PoGo-UWP/issues) para ver cuales son los problemas más comunes 

# Cómo ayudar
Si quieres dar feedback o reportar un bug, por favor usa Github [Github Issues](https://github.com/ST-Apps/PoGo-UWP/issues) (necesitarás una cuenta gratuita de GitHub). Para hacer las cosas más fáciles, por favor busca reportes abiertos antes de empezar uno nuevo así evitamos algunos duplicados. 

**Todo tipo de ayuda es bienvenida, siéntete libre de subir una petición con votos si crees que puedes mejorar mi código o añadir nuevas características.**

# Instrucciones (principiante)
**[Video](https://www.youtube.com/watch?v=9SjUPlOYd_0&feature=youtu.be)** (gracias [tofylion](https://github.com/tofylion))

* Crea una cuenta en el  [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/)
* **Inicia sesión en la app de Android o iOS y elige tu pokémon inicial** (puedes usar [Bluestacks](http://www.bluestacks.com))
* Cierra sesión en la aplicación oficial
* Cambia tu lugar de almacenamiento de tarjeta SD a Almacenamiento interno (**gracias [nr23730](https://github.com/nr23730)**)
* Activa el [Portal del dispositivo](https://msdn.microsoft.com/en-us/windows/uwp/debug-test-perf/device-portal-mobile)
* Navega hasta Apps en el Portal del Dispositivo 
* Elige PokemonGo-UWP_version.appx en el botón "Install App"
* Clica en "Add Dependency" dos veces y añade los archivos que están dentro de la carpeta Dependencies 
* Clica en "Go" bajo "Deploy" y espera hasta que aparezca "Done!"
* Abre la app en tu dispositivo 
* Inicia sesión
* Pásatelo bien

# Ayúdame en mi trabajo 
El objetivo de este proyecto es aprender y experimentar, pero si quieres ayudarme en mi trabajo por
favor haz una de las siguientes cosas: 

* Descarga mi app gratis en beta [One Auth](https://www.microsoft.com/en-us/store/apps/one-auth/9nblggh4nhtl)
* Dona usando PayPal: [![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CZB2MWEN2JZAN)

# Instrucciones (experto)

Echa un vistazo a la [Dev Wiki](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev)

# FAQ
> ¿Funcionará en Windows Phone 8.1?
No. Pero todo el mundo es libre de llevar mi código a WP8.1 si él quiere.

> ¿El juego contiene AR & 3D?
No, ninguno de los dos. Soy un simple desarrollador, no soy Niantic

> ¿Puedo jugar con la misma cuenta que uso en mi dispositivo Android o iOS?
Sí.

> ¿Funcionará en dispositivos de bajo rendimiento?
Debería, pero no he podido testearlo. Funciona con el emulador de 512MB de ram, por lo que estoy un poco seguro de que debería ir bien en dispositivos reales también.

> El portal del dispositivo da error 0x80073cf6
Cambia el lugar de almacenamiento de tarjeta SD a almacenamiento interno.  Más información [aquí](https://github.com/ST-Apps/PoGo-UWP/issues/11)
Si acabas de instalar la app probablemente un reinicio es requerido (avisado por [f1516904](https://github.com/f1516904))

# Legal
Este código no está afiliado, autorizado, mantenido ni anunciado por Niantic, The Pokémon Company, Nintendo o algunos de los afiliados o subsidiario. Esta es una API independiente y no oficial para uso solo educativo. Úsala bajo tu responsabilidad.

# Créditos
Este cliente está basado en [Pokemon-Go-Rocket-API](https://github.com/DetectiveSquirrel/Pokemon-Go-Rocket-API), usando configuraciones de [Pokemon-GO-App-Assets-and-Images](https://github.com/Superviral/Pokemon-GO-App-Assets-and-Images).