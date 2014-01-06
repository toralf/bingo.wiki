Welcome to the bingo wiki!

At 17th of December 2013 I sent out an email (german language - sry) to few guys, part of this email were the following paragraphs (in short: the 2-tier-drawing-process of the lottery is fishy IMO) :

> Guten Tag, Herr RA [snip],

> Ihr Name ist mir aus der Rubrik des Linux Magazins ein Begriff - vielleicht können Sie mir ja bei folgender Frage unverbindlich weiterhelfen :

> Ob und wie kann eine staatliche Lottoanstalt hier in Deutschland dazu gebracht werden, das verwendete Ziehungsverfahren im Detail zu veröffentlichen ?

...

> Der Versuch, die in [2] angegebenen Gewinnwahrscheinlichkeiten für "Bingo! Die Umweltlotterie" im Rahmen einer lockeren Programmierübung nachzuvollziehen, ergab zu meiner großen Überraschung völlig andere numerische Ergebnisse als die in [2] publizierten.

> Nachdem ich keine grundsätzlichen Programmierfehler im Perl-Skript entdecken konnte und auch Herr Schilli nach einem ersten kurzen Blick keine fand, habe ich in einem nächsten Schritt um Dokumente und Details bzgl. des Ziehungsverfahrens bei Lotto nachgefragt -
> und wurde erst hingehalten und letztendlich abgespeist.

> Man verweist auf verfügbare Literatur und erklärt im gleichen Atemzug, daß man ein davon abweichendes Ziehungsverfahren verwendet, weswegen die veröffentlichten Gewinnwahrscheinlichkeiten von den Zahlen in der Literatur (stark) abweichen täten:

>   > zunächst wird in einem ersten Schritt bestimmt, wie
>   > viele der 22 Zahlen jeweils aus den fünf Bereichen 1 - 15, 16 - 30,
>   > 31 - 45, 46 - 60 und 61 - 75 gezogen werden sollen. Dies geschieht
>   > nach vorgegebenen Wahrscheinlichkeiten in einem zufallsgesteuerten
>   > Verfahren.
> ...
>   > Es sei darauf hingewiesen, dass die in der Veröffentlichung von
>   > Norbert Henze ("Die Verteilung der Anzahl von Gewinnlinien beim
>   > Bingo") genannten Wahrscheinlichkeiten nicht mit den von Lotto
>   > Niedersachsen veröffentlichten Gewinnwahrscheinlichkeiten
>   > übereinstimmen.

> So ein 2-stufiges Verfahren jedoch deuted m.E. auf einen sehr bösen Schnitzer im Design hin, der genau dann auftritt, wenn die Ziehung eben nicht in einem Rutsch erledigt wird und anschließend die Zahlen veröffentlicht werden, sondern wenn sich die Ziehung über einen relativ langen Zeitraum (knapp eine Stunde live jeden Sonntag Nachmittag im NDR Fernsehen) hinzieht. (Unud glauben Sie mri, die Sendung zieht sich hin !).

> So könnte ein Lottospieler z.B. nach vier in einer waagerechten Linie getroffenen Zahlen mehr als eine halbe Stunde lang vergeblich auf den finalen fünften Treffer zum Bingo in der noch  leeren Spalte hoffen - nämlich weil schon *vor* der Ziehung der allerersten Zahl (wenn auch per Zufall) entschieden wurde, daß es dazu nicht kommen kann, weil die Spalte nicht (mehr) gezogen wird. Ähnliches widerfährt einem Spieler, dem nach vier getroffenen Zahlen in einer Spalte fälschlich die Hoffnung vorgegaukelt wird, daß noch eine weitere Zahl in dieser Spalte gezogen werden könnte. Und um die Sache noch (etwas) gemeiner zu machen, steigt doch aus Sicht des Spielers mit jeder gezogenen Zahl jeder nächste Wert der Wahrscheinlichkeit für die Ziehung einer bestimmten Zahl an, da ja immer weniger Zahlen noch im Lostopf sind und niemand dem Spieler (bis jetzt) gesagt hat, daß "seine" Zahlen gar nicht erst im Topf gelandet sind.

> Selbst wenn die Wahrscheinlichkeiten für die "Ziehung einer Zahl in einer gegebenen Spalte" deutlich größer 0 ist, ergibt sich kaum ein anderes Bild, sollten diese "Spaltenwahrscheinlichkeiten" schon vor der Ziehung der ersten Zahl für die Dauer der Ziehung feststehen und (deutlich) kleiner 20% sein.

> Wenn ich recht haben sollte, liegt hier ein hübsches Beispiel dafür vor, wie eine theoretisch saubere Lösung in der Praxis voll für die Katz' ist, sobald ein einziger und dazu noch für die mathematische Analyse selbst eher nebensächlicher Parameter, nämlich die Ziehungsdauer, irgendwie "unübliche" Werte annimmt (kommt mir als Ingenieur im Übrigen sehr bekannt vor). Ich befürchte nur, daß "hübsch" ein eher relativer Begriff ist, da eine (Ent-)Täuschung (der Erwartungshaltung) des Verbrauchers über die Dauer der gesamten Sendung vorliegen täte.

> Anbei:
> Das Ziel der Lottogesellschaft mit diesem Verfahren war nach deren eigener Auskunft, die Gewinnwahrscheinlichkeiten so zu reduzieren, daß die Ausschüttungsbeträge auf attraktive Summen steigen. Nur hätte man dieses Ziel durch eine deutlich simplere Maßnahme erreichen können: man zieht nur 21 statt der 22 Zahlen (sic! - siehe [1]) ...

> Dies könnte somit unabhängig vom obigen gesagten auch Fragen aufwerfen, zu welchem Zweck die Entwicklung des komplizierteren Verfahres in Auftrag gegeben wurde.

> [1] https://github.com/toralf/bingo

> [2] http://www.lotto-niedersachsen.de/s/managed_html/536/index.html