TL;DR
--------------
Ein Lotterieteilnehmer erwartet eine "faire" Gewinnwahrscheinlichkeit für alle Lottozahlen. Wer diese "Fairness" aushebelt und den Lotterieteilnehmer darüber nicht informiert, der betrügt.


Summary
--------------
Der Versuch, Ende 2013 die publizierten Gewinnwahrscheinlichkeiten für "Bingo! Die Umweltlotterie" [2] im Rahmen einer kleinen Programmierübung nachzuvollziehen, schlug unverhofft fehl.
Nach einem Emailverkehr mit Lotto Niedersachsen, den damals Beteiligten sowie Dritten ist m.E: zu vermuten, daß der Lotterieteilnehmer über seine jeweiligen Gewinnchancen getäuscht wird.

Details
--------------
Nachdem ich keine grundsätzlichen Programmierfehler im verwendeten Perl-Skript entdecken konnte und auch Herr Schilli (www.perlmeister.com) nach einem ersten kurzen Blick keine fand, habe ich in einem nächsten Schritt um Dokumente und Details bzgl. des Ziehungsverfahrens bei Lotto nachgefragt. Zuerst wurde ich hingehalten und letztendlich abgespeist.

Man verweist auf verfügbare Literatur und erklärt im gleichen Atemzug, daß man ein davon abweichendes Ziehungsverfahren verwendet, weswegen die veröffentlichten Gewinnwahrscheinlichkeiten von den Zahlen in der Literatur (stark) abweichen täten:

> zunächst wird in einem ersten Schritt bestimmt, wie
> viele der 22 Zahlen jeweils aus den fünf Bereichen 1 - 15, 16 - 30,
> 31 - 45, 46 - 60 und 61 - 75 gezogen werden sollen. Dies geschieht
> nach vorgegebenen Wahrscheinlichkeiten in einem zufallsgesteuerten
> Verfahren.
...
> Es sei darauf hingewiesen, dass die in der Veröffentlichung von
> Norbert Henze ("Die Verteilung der Anzahl von Gewinnlinien beim
> Bingo") genannten Wahrscheinlichkeiten nicht mit den von Lotto
> Niedersachsen veröffentlichten Gewinnwahrscheinlichkeiten
> übereinstimmen.

So ein 2-stufiges Verfahren jedoch deuted m.E. auf einen sehr bösen Schnitzer im Design hin, da die Ziehung nicht "in einem Rutsch" geschieht, sondern ssich über einen relativ langen Zeitraum (knapp eine Stunde live jeden Sonntag Nachmittag im NDR Fernsehen) hinzieht.

So wird u.U. ein Lottospieler z.B. nach vier getroffenen Zahlen vergeblich auf den finalen fünften Treffer zum 1xBingo in der noch leeren ZeileSpalte hoffen. Nämlich deshalb, weil schon *vor* der Ziehung (wahrscheinlich per Zufallsentscheidung durch einen Computer) entschieden wurde, daß aus der betreffenden Zeile/Spalte keine weitere Zahl gezogen wird.

Selbst wenn die Wahrscheinlichkeiten für die "Ziehung einer Zahl in einer gegebenen Zeile/Spalte" deutlich größer 0 ist, ergibt sich kaum ein anderes Bild, sollten diese "Spaltenwahrscheinlichkeiten" schon vor der Ziehung der ersten Zahl für die Dauer der Ziehung feststehen und (deutlich) kleiner 20% sein.

Meines Erachtens liegt hier ein Beispiel dafür vor, wie eine theoretisch saubere Lösung in der Praxis voll für die Katz' ist, sobald ein einziger und dazu noch für die mathematische Analyse selbst eher nebensächlicher Parameter, nämlich die Ziehungsdauer, "unübliche" Werte annimmt.

Es liegt m.E. eine Täuschung des Verbrauchers vor.

Das Ziel der Lottogesellschaft mit diesem Verfahren war nach deren eigener Auskunft, die Gewinnwahrscheinlichkeiten so zu reduzieren, daß die Ausschüttungsbeträge auf attraktive Summen steigen. Nur hätte man dieses Ziel durch eine deutlich simplere Maßnahme erreichen können: man zieht nur 21 statt der 22 Zahlen (sic! - siehe [1]) ...

Dies könnte somit unabhängig vom obigen Gesagten auch Fragen aufwerfen, zu welchem Zweck die Entwicklung des komplizierteren Verfahres in Auftrag gegeben wurde.


[1] https://github.com/toralf/bingo

[2] http://www.lotto-niedersachsen.de/s/managed_html/536/index.html