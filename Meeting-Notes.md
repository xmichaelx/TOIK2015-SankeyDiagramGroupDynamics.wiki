# 16.04.2015

* zrobić wizję projektu
* przegląd technologii

# 07.05.2015

1. Kiedy jest ostateczne oddanie projektu z TOIK? 18.06.2015
2. Czy wykorzystanie AureliaJS wystarczy do spełnienia wymogu komponentowości? (angularJS-like), dorzucenie dependency injection będzie spełniać wymagania
3. Dwa widoki: obliczanie grafu z surowych danych z cfindera oraz wyświetlanie na wykresie przepływów na podstawie gotowego do wizualizacji formatu.
4. Wybrany format JSON:

{
	timestamps : [
		{ 
			t: 0,
			from : Date.now(), to: Date.now(), 
			active_nodes : [
				{ node: 0, participants : []}
			],
			non_active_nodes : [
				{ node: 0, participants : []}
			]
		}
	],
	timestamp_connections : [
		[
			from : <node_id>, to : <node_id>, type : <cont|merge|split>, size : <size of common set of items> 
		]
	]
}

elementów w timestamp_connections jest o jeden mniej niż w timestamps

5. Z danych w wybranym formacie do wizualizacji wybierana jest jedna strona i konwertowana do formatu rozumianego przez d3.
6. Stronicowanie odbywa się zarówno po ilości węzłów na timestamp (np. maks 10) jak i po ilości pokazywanych timestampów, (np. maks 7). Wizualizowane są tylko węzły, które uczestniczą w przepływach pomiędzy timestampami, pozostałe można zobaczyć poza wizualizacji w postaci listy.


BYć może warto na razie zrezygnować ze stronicowanie po ilości węzłów na slot czasowy.


7. Ograniczenie maks liczby węzłów na timestamp. odbywa się w następujacy sposób: najpierw dobierany jest wycinek na pierwszym timestampie i dobierane są jego kontynuacje. Następnie jeżeli na kolejnym timestampie zostanie miejsca, to dobierane są dla niego kolejne communities, które nie posiadały swoich przodków w poprzednim timestampie i dobierane są dla nich kontynuacje. Proces jest powtarzany, aż do przedostatniego timestampa. W ten sposób w jednym przedziale może być widoczne nieco więcej niż 10 elementów.
8. Stronicowanie odbywa się za pomocą dwóch suwaków.

9. Opóźnienie spowodowane koniecznością rozkopania całego sankeya i w zasadzie napisania go od nowa, ponieważ u niego sortowanie po osi X jest procesem iteracyjnym, podczas gdy w problemie przepływu w grafach czas jest narzucony z góry. Proces na ukończeniu, niestety nie zakończony.