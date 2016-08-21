Here comes the German version. You will have to add the PayPal button, it got lost on the way. I used this handy tool to convert the word document to markdown: https://word-to-markdown.herokuapp.com/ I can recommend it for anyone who translates the wiki.

# Was ist PoGo-UWP?

PoGo-UWP ist ein UWP-Client (_Universal Windows Platform_) für [Niantics Pokemon™ Go](http://pokemongo.nianticlabs.com/) Android/iOS Spiel. Dieser Client ermöglicht es dir zusammen mit deinen Freunden die Android- oder iOS-Geräte nutzen in der gleichen Welt zusammen zu spielen.

# Warum PoGo-UWP?

- Weil es toll ist, neue Dinge auszuprobieren.
- Weil wir es können.
- Weil Microsoft meine Bewerbung abgelehnt hat, mit der Begründung, dass ich nicht genug „Leidenschaft&quot; zeige. Dieses Projekt zeigt, dass sie falsch liegen :)

# Todo

Im Bereich [milestones](https://github.com/ST-Apps/PoGo-UWP/milestones) kannst du sehen, was ansteht!

# Bekannte Probleme

Im Bereich [issues](https://github.com/ST-Apps/PoGo-UWP/issues) sind die bekannten Probleme gelistet!

# How to help

Unter [Github Issues](https://github.com/ST-Apps/PoGo-UWP/issues) kannst du Feedback geben und Probleme melden (du benötigst dazu ein kostenfreies GitHub-Konto). Bitte nutze die Suchfunktion bevor du neue Fehler meldest. So können wir unnötige Duplikate von Fehlerberichten vermeiden.

Jede Art der Hilfe ist willkommen! Gerne kannst du eine Pull-Anfrage senden und meinen Code verbessern oder durch neue Features ergänzen.

# Anleitung (Anfänger)

[Video-Anleitung](https://www.youtube.com/watch?v=9SjUPlOYd_0&amp;feature=youtu.be) (englischsprachig, dank [tofylion](https://github.com/tofylion))

- Eröffne ein neues [Pokemon™ Trainer Club](https://www.pokemon.com/de/pokemon-trainer-club/)-Konto
- **Nutze die Android-/iOS-App, um deinen Trainer einzurichten** (hierzu kannst du auch [Bluestacks](http://www.bluestacks.com/) verwenden)
- Melde dich von der offiziellen App ab
- Ändere deine Speichereinstellungen von SD-Karte auf den internen Speicher ( **danke an** [**nr23730**](https://github.com/nr23730))
- Aktiviere das [Device Portal](https://msdn.microsoft.com/en-us/windows/uwp/debug-test-perf/device-portal-mobile)
- Öffne die APPS-Seite im Device Portal
- Wähle _PokemonGo-UWP\_version.appx_ unter &quot;App installieren&quot;
- Klicke zweimal auf &quot;Abhängigkeit hinzufügen&quot; und füge die Dateien aus dem Dependencies-Ordner hinzu
- Klicke auf &quot;Start&quot; unter &quot;Bereitstellen&quot; und warte bis &quot;Fertig!&quot; erscheint
- Starte die App auf deinem Gerät
- Anmelden
- Viel Spaß

# Meine Arbeit unterstützen

Ziel dieses Projektes ist es, auszuprobieren und dazuzulernen. Aber wenn du willst, kannst du mich gerne unterstützen:

- Lade meine kostenlose App [One Auth](https://www.microsoft.com/en-us/store/apps/one-auth/9nblggh4nhtl) herunter (Beta)
- Spende über PayPal: **_$PayPal button goes here$_**

# Anleitung (Experten)

Siehe [Dev Wiki](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev) (englischsprachig)

# FAQ

Ist die App mit Windows Phone 8.1 kompatibel?

Nein. Aber wer will, kann meinen Code auf WP8.1 portieren.

Unterstützt die App AR &amp; 3D?

Nein, weder noch. Ich bin nur ein einzelner Entwickler und nicht Niantic.

Kann ich das selbe Konto nutzen, das ich auch auf Android/iOS benutze?

Ja.

Ist die App mit leistungsschwachen Geräten kompatibel?

Sollte sie sein, habe ich aber noch nicht ausprobiert. Die App funktioniert im 512MB-Ram-Emulator, also gehe ich davon aus, dass sie auch auf leistungsschwachen Geräten stabil läuft.

Ich bekomme Fehler 0x80073cf6 im Device Portal

Ändere deine Speichereinstellungen von SD-Karte auf den internen Speicher. Weitere Infos findest du [hier](https://github.com/ST-Apps/PoGo-UWP/issues/11).

Wenn du die App bereits installiert hattest, wirst du dein Gerät wahrscheinlich neu starten müssen. (Von [f1516904](https://github.com/f1516904) gemeldet)

# Rechtliches

Dieser Code ist in keine Form verbunden mit, genehmigt, unterstützt, gefördert oder als gut befunden von Niantic, The Pokémon Company, Nintendo oder anderen Partner- und Tochterunternehmen. Es handelt sich um eine unabhängige, inoffizielle API, welche ausschließlich zu Lehrzwecken gedacht ist. Benutzung auf eigene Gefahr.

# Danksagung

Dieser Client basiert auf [Pokemon-Go-Rocket-API](https://github.com/DetectiveSquirrel/Pokemon-Go-Rocket-API) und nutzt Bildern von [Pokemon-GO-App-Assets-and-Images](https://github.com/Superviral/Pokemon-GO-App-Assets-and-Images).