# Angular Number Guesser

Ein kleines Zahlenrate-Spiel mit Angular. Die App denkt sich eine Zahl aus. Du rätst, und die App sagt dir, ob deine Zahl zu klein oder zu groß ist.

Das Projekt ist eine Übung aus meiner Frontend-Ausbildung.
Mehr über mich und meine anderen Projekte: [Mein GitHub-Profil](https://github.com/richard-fullstack-dev)

## Live-Demo

https://richardnumberguesser.netlify.app

## Screenshot

![Spieloberfläche](Number_guesser_app.jpg)

## Wie es funktioniert

- Die App wählt eine zufällige Zahl zwischen 0 und 50.
- Du gibst einen Tipp ein und drückst Enter oder den Button.
- Nach jedem Tipp bekommst du einen Hinweis: Die gesuchte Zahl ist größer oder kleiner.
- Alle Tipps stehen in einer Liste, in verschiedenen Farben.
- Bei einem richtigen Tipp zeigt die App, nach wie vielen Versuchen du es geschafft hast.

## Technologien

- Angular 21 mit NgModule
- TypeScript
- HTML und CSS
- Bootstrap 5

## Technische Details

- Jeder Tipp ist ein Objekt der Klasse `GameItem` mit dem Tipp und dem Hinweis.
- Die Tipp-Liste wird in einem Array gespeichert und mit `*ngFor` angezeigt.
- Mit `*ngIf` wechselt die Ansicht zwischen Eingabe und Ergebnis.
- Die Eingabe ist mit `[(ngModel)]` verbunden.

## Entstehung

Erstellt im Mai 2026 als Übung. Im Dezember 2026 habe ich die Texte auf Deutsch geändert und das README neu geschrieben.

## Starten

```bash
npm install
ng serve
```

Danach ist die App unter http://localhost:4200 erreichbar.
