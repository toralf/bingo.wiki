In Kürze:

Der Versuch, die Gewinnwahrscheinlichkeiten für "Bingo! Die Umweltlotterie" im Rahmen einer lockeren Programmierübung nachzuvollziehen, ergab völlig andere numerische Ergebnisse als die in [2] publizierten.
Nach einem Emailverkehr mit Lotto Niedersachsen, einem damals beteiligten Mathematiker und Anderen vermute ich, daß, bildlich gesprochen, vor der Ziehung jeweils einige (wenn auch zufällig ausgewählte) Kugeln aus dem Ziehungsgerät entfernt werden.
Das ist problematisch, da man der Ziehung live beiwohnen kann und damit der Zuschauer während der Ziehung über seine jeweiligen Gewinnchancen getäuscht wird.


Details:

Nachdem ich keine grundsätzlichen Programmierfehler im verwendeten Perl-Skript entdecken konnte und auch Herr Schilli (www.perlmeister.com) nach einem ersten kurzen Blick keine fand, habe ich in einem nächsten Schritt um Dokumente und Details bzgl. des Ziehungsverfahrens bei Lotto nachgefragt -

und wurde erst hingehalten und letztendlich abgespeist.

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

So könnte ein Lottospieler z.B. nach vier in einer waagerechten Linie getroffenen Zahlen mehr als eine halbe Stunde lang chancenlos auf den finalen fünften Treffer zum Bingo in der noch leeren Spalte hoffen. "Chancenlos" nämlich deshalb, weil schon *vor* der Ziehung an sich (wenn auch per Zufall durch einen Computer) entschieden wurde, daß aus der Spalte keine Zahl (oder weniger als erwartbar) gezogen wird.
Ähnliches widerfährt einem Spieler, dem nach vier getroffenen Zahlen in einer Spalte die chancenlose Hoffnung vorgegaukelt wird, daß noch eine weitere Zahl in dieser Spalte gezogen werden könnte.
Und die Sache wird dadurch noch gemeiner, daß aus Sicht des Spielers mit jeder gezogenen Zahl die Ziehungswahrscheinlichkeit für noch im Lostopf verbleibenen (qwenigen) Zahlen ja ansteigt und niemand dem Spieler sagt, daß "seine" Zahlen gar nicht erst im Topf gelandet sind.

Selbst wenn die Wahrscheinlichkeiten für die "Ziehung einer Zahl in einer gegebenen Spalte" deutlich größer 0 ist, ergibt sich kaum ein anderes Bild, sollten diese "Spaltenwahrscheinlichkeiten" schon vor der Ziehung der ersten Zahl für die Dauer der Ziehung feststehen und (deutlich) kleiner 20% sein.

Meines Erachtens liegt hier ein Beispiel dafür vor, wie eine theoretisch saubere Lösung in der Praxis voll für die Katz' ist, sobald ein einziger und dazu noch für die mathematische Analyse selbst eher nebensächlicher Parameter, nämlich die Ziehungsdauer, "unübliche" Werte annimmt.

Es liegt m.E. eine Täuschung des Verbrauchers vor, der vergeblich auf die Ziehung (irgend-)einer Zahl in "seiner" Spalte über die Dauer der gesamten Sendung wartet.

Das Ziel der Lottogesellschaft mit diesem Verfahren war nach deren eigener Auskunft, die Gewinnwahrscheinlichkeiten so zu reduzieren, daß die Ausschüttungsbeträge auf attraktive Summen steigen. Nur hätte man dieses Ziel durch eine deutlich simplere Maßnahme erreichen können: man zieht nur 21 statt der 22 Zahlen (sic! - siehe [1]) ...

Dies könnte somit unabhängig vom obigen Gesagten auch Fragen aufwerfen, zu welchem Zweck die Entwicklung des komplizierteren Verfahres in Auftrag gegeben wurde.


[1] https://github.com/toralf/bingo

[2] http://www.lotto-niedersachsen.de/s/managed_html/536/index.html