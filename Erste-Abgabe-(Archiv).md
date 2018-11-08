Welcome to the wiki of the Friday group 32!

Members are Marco Eberle, Tan Cetinkaya and Luka Juric.

# Solutions of Sheet 1

Solution to Exercise 1

image::https://github.com/sweIhm-ws2018-19/skillproject-fr-32/blob/master/Artemis%20Aufgaben/Artemis%20Aufgabe%201.png [Exercise 1]

Solution to Exercise 2

image::https://github.com/sweIhm-ws2018-19/skillproject-fr-32/blob/master/Artemis%20Aufgaben/Artemis%20Aufgabe%202.png[Exercise 2]

Solution to Exercise 3

image::https://github.com/sweIhm-ws2018-19/skillproject-fr-32/blob/master/Artemis%20Aufgaben/Artemis%20Aufgabe%203.png[Exercise 3]

Solution to Exercise 4

https://github.com/sweIhm-ws2018-19/skillproject-fr-32/tree/master/UML/Aufgabe%204[GitHub Code Directory]

Adresse.java
```java
public class Adresse {
	private String strasse;
	private int hausnummer;
	private String plz;
	private String ort;
}
```

Geschäftskunde.java
```java
public class Geschäftskunde {
	private String firmenname;
	private Adresse domizilAdresse;
}
```

Konto.java
```java
public class Konto {

	private String bezeichnung;
	private Kunde[] zeichnungsberechtigter;
	
	public GeldBetrag saldo(){
		return GeldBetrag;
	}

	public Konto(Kunde Hauptzeichnungsberechtigter)
	{
		zeichnungsberechtigter[0] = Hauptzeichnungsberechtigter; //Hauptbesitzer vom Konto da gelten muss 1..*

	}
	
	public void einzahlen(GeldBetrag betrag){
	
	}
	
}
```

Kunde.java
```java
public abstract class Kunde {
	
	private Konto[] konto;

	public Kunde(Konto Hauptkonto)
	{
		konto[0] = Hauptkonto; //Hauptkonto da gelten muss 1..*
	}
	
}
```

Privatkunde.java
```java
public class Privatkunde extends Kunde {
	private String vorname;
	private String nachname;
	private Adresse postAdresse;
}
```

Solution to Exercise 5 

image::https://github.com/sweIhm-ws2018-19/skillproject-fr-32/blob/master/UML/%C3%9Cbungsblatt%201/Aufgabe%205.png[A]

# Solutions of Sheet 2


Solution of Exercise 1

image::https://github.com/sweIhm-ws2018-19/skillproject-fr-32/blob/master/UML/%C3%9Cbungsblatt%202/Aufgabe%201/Aufgabe%201.png[Exercise 1]


Solution of Exercise 3

image::https://github.com/sweIhm-ws2018-19/skillproject-fr-32/blob/master/UML/%C3%9Cbungsblatt%202/Aufgabe%203/loesung.PNG[Exercise 3]

Solution of Exercise 4

image::https://github.com/sweIhm-ws2018-19/skillproject-fr-32/blob/master/UML/%C3%9Cbungsblatt%202/Aufgabe%204/Aufgabe%204.png[Exercise 4]

Solution of Exercise 6

image::https://github.com/sweIhm-ws2018-19/skillproject-fr-32/blob/master/UML/%C3%9Cbungsblatt%202/Aufgabe%206/Aufgabe%206.png[Exercise 6]

Solution of Exercise 7

image::https://github.com/sweIhm-ws2018-19/skillproject-fr-32/blob/master/UML/Aufgabe%207/Aufgabe%207.png[Exercise 7]

Solution of Exercise 8

image::https://github.com/sweIhm-ws2018-19/skillproject-fr-32/blob/master/UML/%C3%9Cbungsblatt%202/Aufgabe%208/Aufagbe%208.png[Exercise 8]


Solution of Exercise 9

image::https://github.com/sweIhm-ws2018-19/skillproject-fr-32/blob/master/UML/Aufgabe%209/Aufgabe%209.png[Exercise 9]