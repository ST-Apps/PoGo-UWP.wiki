# Что такое PoGo-UWP?

PoGo-UWP это UWP (_Универсальная Windows Платформа_) клиент для [Ниантикс Покемон™ Го](http://pokemongo.nianticlabs.com/) Андроид/iOS игра. Пользуясь клиентом вы можете играть в ту же игру, что и остальные игроки по всему миру на Android и iOS.

# Почему PoGo-UWP?

* Потому что изучать новое это круто
* Потому что мы сделаем это
*Потому что Microsoft оклонили мое резюме, сказав что я показывал недостаточно энтузиазма, и им это не понравилось:)

# В разработке

Проверте [Ветку](https://github.com/ST-Apps/PoGo-UWP/milestones) чтобы уведеть над чем мы работаем!

# Известные проблемы

Проверте [issues](https://github.com/ST-Apps/PoGo-UWP/issues) чтобы увидеть, какие есть известные проблемы!

# Как помоч

Если вы хотите оставить отзыв или нашли баг используйте [Github Issues](https://github.com/ST-Apps/PoGo-UWP/issues) (вам необходимо иметь GitHub). Чтобы нам работалось легче, перед созданием нового вопроса, проверьте нет ли вопроса с таким же содержанием. 
**Любой вид помощи поддерживается, вы можете создать pull request если вы сомниваетесь в моем коде, и добавить новых фишек!**

# Инструкция (пользователь)

**[Видео инструкиця](https://www.youtube.com/watch?v=9SjUPlOYd_0&feature=youtu.be)** (спасибо [tofylion](https://github.com/tofylion))

* Создайте [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/) аккаунт
* **Авторизируйтесь через Android/iOS чтобы выбрать стартового покемона** (можно использовать [Bluestacks](http://www.bluestacks.com))
* Выйдите из официального приложения
* Измените ваши настройки хранилища с SD карты на память телефона (**спасибо [nr23730](https://github.com/nr23730)**)
* Включите [Портал порстал устройств](https://msdn.microsoft.com/en-us/windows/uwp/debug-test-perf/device-portal-mobile)
* Перейдите на (APPS page) на странице портала устройства
* Выберите *PokemonGo-UWP_version.appx* под "Install App"
* Нажмите на "Add Dependency" и добавте файлы которые находятся в папке (Dependencies)
* Нажмите "Go" под "Deploy" и ждите, до того момента пока "Done!" не появиться
* Запустите приложение на вашем устройстве
* Авторизируйтесь
* Развлекайтесь

# Поддержите мои старания

Цель создания данного проекта - это обучение и эксперементы. Если хотите поддержать мою работу, то:

* Скачайте данное приложение [One Auth](https://www.microsoft.com/en-us/store/apps/one-auth/9nblggh4nhtl)
* Пожертвуйте через PayPal: [![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CZB2MWEN2JZAN)

# Инструкция (Профи)

Посмотрите [Вики разработчика](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev)

# FAQ

> Работае ли PoGo на Windows Phone 8.1?

Нет. Но любой может портировать код на WP 8.1 если захочет.

> Поддерживает ли игра AR и 3D?

Ничего из этого. Я лишь разрабочтик, а не Niantic 

> Могу ли я поиграть с тем же аккаунтом, что я использую на Aindroid/iOS девайсе?

Да.

> Запустится ли игра на слабом устройстве?

Думаю да, но мы не проверяли. Она рабоатала на эиуляторе с 512 Мб ОЗУ, так что я думаю что она заработает и на настоящем устройстве.

> Портал устройств показывает ошибку 0x80073cf6

Смените настройки хранилища с SD карты на память телефона. Больше информации  [здесь](https://github.com/ST-Apps/PoGo-UWP/issues/11)

Если вы уже установили приложение, возможно потребуется перезагрузка (reported by [f1516904](https://github.com/f1516904))


# Юридическая информация

Данный код никоем образом не связан с Niantic, Pokemon Company, Nintendo или другими их компаниями. Данный код не официальный и используется лишь в образовательных целях. Используйте на свой страх и риск.

# Заключение

Клиент базируется на [Pokemon-Go-Rocket-API](https://github.com/DetectiveSquirrel/Pokemon-Go-Rocket-API), using assets from [Pokemon-GO-App-Assets-and-Images](https://github.com/Superviral/Pokemon-GO-App-Assets-and-Images).