# Wie legt man JUnit-Tests in der Tests-Klasse an?

Das Prinzip der Tests funktioniert so, dass alle in dieser Datei hinterlegten JUnit-Tests überprüft werden. 

Die Lehrkraft muss dazu für möglichst jede von Schülern zu implementierende Methode einige Testfälle für verschiedene Eingabewerte erstellen. Dies kann durchaus einiges an Tipparbeit sein, die sich aber lohnt! Java überprüft dann, ob das Ergebnis der vom Schüler implementierten Methode mit dem erwarteten Ergebnis übereinstimmt. Daher bauen die meisten JUnit-Methoden auf dem Namen `assertEquals(a, b)` auf (also in etwa: "Erwarte, dass die Methode des Schülers (a) dasselbe Ergebnis zurückgibt wie ich es erwarte (b).").

JUnit bietet einige Methoden, die genutzt werden können. Die Wichtigsten sind meiner Meinung nach die Folgenden:
```Java
assertTrue(zuUeberpruefendeMethode(...))
assertEquals(String erwartet, String bekommen) // hier kann praktisch jeder Datentyp stehen
assertArrayEquals(int[] erwartet, int[] bekommen) // hier kann praktisch jeder Array-Datentyp stehen
```
Man sieht bereits, dass auch die erste Methode weggelassen werden könnte und dafür die zweite (`assertEquals`) mit jeweils zwei `boolean`-Typen genutzt werden könnte.

Verweisen möchte ich auf die [offizielle Seite von JUnit](https://junit.org/junit4/javadoc/4.8/org/junit/Assert.html)

## Beispiel

Gegeben sei folgende Aufgabe: Die Schüler sollen eine Methode implementieren, die die größte Zahl in einem `int`-Array findet. Bei einem leeren Array soll `-1` zurückgegeben werden.

Die Test-Fälle sollten nun unbedingt alle besonderen/einzigartigen Fälle abdecken: 
1. Die Eingabe ist ein **leeres** Array
2. Die größte Zahl ist ganz **vorne** im Array
3. Die größte Zahl ist ganz **hinten** im Array
4. Die größte Zahl ist irgendwo **mitten** im Array
5. Es gibt **negative** Zahlen
6. Die größte Zahl ist **selbst negativ**

Die Testfälle könnten nun wie folgt aussehen:
```Java
@Test
public void aufg_01_Test1() {
    ArrayUebung uebung = new ArrayUebung();
    assertEquals(-1, uebung.groesteZahl(new int[]{}));
}

@Test
public void aufg_01_Test2() {
    ArrayUebung uebung = new ArrayUebung();
    assertEquals(3, uebung.groesteZahl(new int[]{3,2,1}));
}

@Test
public void aufg_01_Test3() {
    ArrayUebung uebung = new ArrayUebung();
    assertEquals(3, uebung.groesteZahl(new int[]{1,2,3}));
}

@Test
public void aufg_01_Test4() {
    ArrayUebung uebung = new ArrayUebung();
    assertEquals(3, uebung.groesteZahl(new int[]{1,3,2}));
}

@Test
public void aufg_01_Test5() {
    ArrayUebung uebung = new ArrayUebung();
    assertEquals(84, uebung.groesteZahl(new int[]{-44,-279,84,13}));
}

@Test
public void aufg_01_Test6() {
    ArrayUebung uebung = new ArrayUebung();
    assertEquals(-10, uebung.groesteZahl(new int[]{-10,-24,-199}));
}
```

Es empfiehlt sich, für jeden kleinen Test eine neue Test-Methode zu eröffnen und diese Tests sinnvoll zu benennen und durchzunummerieren. Dadurch sehen die Schüler, wenn Fehler beim Testen auftreten, der wievielte Test von welcher Aufgabe fehlschlug. Zwar sehen die Schüler nicht die genaue Implementation der Tests, können aber trotzdem besser abschätzen, ob ihnen z. B. nur ein einzelner Randfall fehlt oder ob sie noch auf der ganz falschen Fährte sind. Die Tests werden der Reihe nach von oben nach unten ausgeführt. Wenn den Schülern also als erster Fehler aufg_01_Test6 angezeigt wird, so wissen sie, dass erst der sechste Test zu Aufgabe 1 fehlschlug.