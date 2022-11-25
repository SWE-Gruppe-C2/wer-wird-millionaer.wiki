# Grundlegende Sachen:
***
1. Variablen, Klassen, Models etc. in Englisch.
2. Kommentare Deutsch halten.
3. Wenn ihr fertig seit für heute und ihr nicht nur komplett herumgespielt habt, pusht bitte euren Fortschritt, damit es reviewed werden kann.<br>
3.1 Öffnet nach eurem ersten Push für euren Branch auch eine "Draft Pull-Request".<br>
3.2 Ihr könnt ein review requesten, aber das heißt nicht, dass dieser Branch fertig ist.
4. Commits könnt ihr gestalten wie ihr wollt, wenn ihr in eurer commit message aber grob beschreibt, was ihr getan habt, würde dies das review angenehmer machen.

## Route spezifisch:
1. Routes werden mit einem '.' getrennt.<br>
1.1 Beispiel für View 'reset-password' unter 'ressources/views/auth/forgot-password.blade.php': Wird über `Route::get(..)->name('password.reset)` zu 'password.reset' umbenannt und ist nun unter diesem Namen erreichbar.<br>
1.2 Der durch `...->name('password.reset')` Befehl gewählte Name dient jetzt als eine Art shortcut über den Befehl `route('password.reset')`.
