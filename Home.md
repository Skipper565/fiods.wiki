# Welcome to the FIODS wiki!

The acronym stands for Finding In ODS - the main purpose of this PB138 school project is to develop a web application, which will allow the user to search a file system stored in an ODS file (Open Document Spreadsheet). The application should have a form of a dialog system capable of understanding natural language.

A programming language of choice is Java with interfaces built using W3C Voice Browser Activity. 

Here is the original assignment:
> "Studenti navrhnou a implementují webový dialogový systém v jazyce Java s rozhraním popsaným pomocí standardů W3C   Voice Browser Activity, který umožní pomocí dotazů v přírozeném jazyce (hlasově nebo textově) prohledávat souborovou  kartotéku v souboru ve formátu Open Document Spreadsheet. Soubor může obsahovat více tabulek, které jsou pojmenovány, a které obsahují strukturovaná data, vždy jeden záznam na jednom řádku v tabulce. 1. řádek dané tabulky obsahuje popis jednotlivých atributů, podle kterých lze vyhledávat. Ukázková data dodá zadavatel." 

The project is being developed by 4 students:
* Juraj Uhlár: Team leader, Front-end development, Voice Browser Activity integration. Reports: [DocBook](https://Skipper565.github.io/fiods/docBooks/juroReport.xml), [html](https://Skipper565.github.io/fiods/docBooks/juroReport.html)
* Petr Zeman: Back-end (Java), application design, JVoiceXML implementation. Reports: [DocBook](https://Skipper565.github.io/fiods/docBooks/petoReport.xml), [html](https://Skipper565.github.io/fiods/docBooks/petoReport.html)
* Michal Krchňák: Back-end development, ODS search. Reports: [DocBook](https://Skipper565.github.io/fiods/docBooks/misoReport.xml), [html](https://Skipper565.github.io/fiods/docBooks/misoReport.html)
* Stanislav Černý: Back-end: ODS files extraction, code refactoring. Reports: [DocBook](https://Skipper565.github.io/fiods/docBooks/stanoReport.xml), [html](https://Skipper565.github.io/fiods/docBooks/stanoReport.html)

#### Used technologies
* Java, Java.utils.Zip 
* JavaDoc
* IntelliJ Idea + Maven
* Git + GitHub + GitHub Pages
* Apache Tomcat
* OpenShift (http://fiods-pb138dev.rhcloud.com/)

### Run instructions
You can download  a [war archive](https://drive.google.com/file/d/0B9bVUoNaAzw6MnRGTWRJRXRldVE/view) and run it using Tomcat or similar software.
But the application is also simply available online at (http://fiods-pb138dev.rhcloud.com/)
For demonstration of the VoiceXML interface, dial +420 388 880 025 and follow instructions.
 

### JavaDoc
[JavaDoc](https://Skipper565.github.io/fiods/javaDoc/index.html)

### GitHub Pages
[GH-Pages](https://Skipper565.github.io/fiods/index.html)

### Presentation
[Presentation](https://docs.google.com/presentation/d/1dsDxJqXUZ0Mv-EjzC9EcTH1ZMu-KaKx9Mw1oFhRJA90/edit?usp=sharing)

### Class Diagram
![Class Diagram](https://github.com/Skipper565/fiods/blob/gh-pages/diagram.png)