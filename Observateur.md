## 1. Définition

Le design pattern observer consiste à définir des relations entre des objets de tel sorte que si un objet vient à être modifié ou de manière plus globale si l'objet change d'état, tous ceux qui observent cet objet soient notifiés de ce changement et appliquent de leur côté un traitement. On appelle l'objet dont on est intéressé par l'état le "Sujet" de l'observation, et les objets qui observent les "Observateurs".

Le Design Pattern Observer est défini pour la première fois dans le livre "Design Patterns: Elements of Reusable Object-Oriented Software", publié en 1994. Il a été inventé, avec tous les autres Design Pattern, par Erich Gamma, Richard Helm, Ralph Johnson et John Vlissides, avec l'aide de Grady Booch, l'un des développeurs du langage UML.

## 2. Problème à résoudre

Le problème typique que ce design pattern résout est la gestion d'événement : on l'utilise lorsqu'il y a besoin d'un traitement d'une nouvelle donnée par d'autres objets, lorsqu'un objet central change de valeur. Il est recommandé de l'utiliser si un objet a un nombre important d'observateurs.

En Java, les implémentations respectent très souvent ce diagramme UML :

```mermaid
classDiagram
    class Observable{    
        -boolean changed
        -List~Observer~ observers 
        +addObserver(Observer observer)
        +setChanged()
        +hasChanged() boolean
        +clearChanged()
        +countObservers() int
        +deleteObservers()
        +remove-bserver(Observer observer)
        +notifyObservers(Object arg)
    }
    class Observer{
        update(Observable observable, Object data)
    }

    class Subject{
        -int value;
        +changeValue(int newValue)
        +toString() :string
    }
    class SubjectObserver{
        -int value;
        +update(Observable observable, Object data)
        +toString() :string
    }
    Observable <|-- Subject
    Observable *-- Observer
    Observer <|-- SubjectObserver
```

## 3. Exemple d'implémentation en Java

#### A. Créer un objet observable

```java
package fr.wikiproject.Obervable;

public class Subject extends Observable {
    
    private int value; // value in the class we want to be observable
    
    public void changeValue(int newValue) { // when we edit the value, we also tell the observers that the value has changed
        this.value = newValue;  // update the value
        setChanged();           // the observers can know the value has changed
        this.notifyObservers(this.value); // notify the observers
    }

    @Override
    public String toString() {
        return value;
    }
    
}
```

Lorsque l'on change la valeur, les observateurs peuvent le savoir, puis sont notifiées afin qu'ils fassent les opérations qu'ils veulent.

---

#### B. Créer les observauteurs

```java
package fr.wikiproject.Observable;


public class SubjectObserver implements Observer {
    
    private int value = 0;  // value stored in this class, will be copied from the observable
    
    @Override
    public String toString() {
        return value;
    }

    @Override
    public void update(Observable observable, Object data) {    // when we call the observer update
        this.value = ((int) data);  // we update the value
    }
}
```

Lorsque l'on utilise la fonction `this.notifyObservers();`, on appelle implicitement la fonction `update()`, ce qui permet de récupérer sa nouvelle valeur sans devoir vérifier toutes les secondes sa valeur.

---

#### C. Mise en pratique dans un programme `Main`

```java
package fr.wikiproject.Observable;

public class Main {
    public static void main(String[] args) {

        Subject subject = new Subject();    // we create an object observable
        SubjectObserver observer = new SubjectObserver();   // we create an observer
        subject.addObserver(observer);  // we add the observer to the observable object

        System.out.println(subject); // print 0
        System.out.println(observer); // print 0 too because when added as an observer it checks the value

        subject.changeValue(7);

        System.out.println(subject); // print 7
        System.out.println(observer); // print 7

        subject.removeObserver(observer); // remove the observer

        subject.changeValue(1);

        System.out.println(subject); // print 1
        System.out.println(observer); // print 7 because when removed it from the observers
    }
}

```

On a créé un objet sujet observable et un observateur qu'on a ajouté dans la liste d'observateurs de l'objet sujet.
La valeur de l'observateur est directement mise à jour à l'initialisation et mise à jour à chaque modification de la valeur de l'objet sujet.
On peut également supprimer l'observateur, sa valeur n'est donc plus mise à jour dans ce cas.

**Note :** les classes `java.util.Observable` et `java.util.Observer` sont dépréciées depuis Java 9. Nous les avons brièvement réimplémentées dans le même package que les classes Subject et SubjectObserver, les sources sont disponibles dans la partie code/le dépôt Git en lui-même.

## 4. Sources

Olivier L. (2020, 11 Décembre) _Le design pattern Observer avec Java_. olivierlemoigne.com.
https://olivierlemoigne.com/posts/design-pattern-observer-java/

Mathieu G. (2007, 8 Mai). _Design pattern Observateur en Java : positionnement via un GPS_. design-pattern.fr.
https://design-patterns.fr/observateur-en-java

Azalius _Et le design pattern Observer ? - Design Pattern Observer_. coding-game.com.
https://www.codingame.com/playgrounds/10426/design-pattern-observer/et-le-design-pattern-observer

Lorèloi (2021, 16 Novembre). _Observateur (patron de conception)_. wikipedia.org. 
https://fr.wikipedia.org/wiki/Observateur_(patron_de_conception)

Yael (2018, 12 Octobre). _Observateur_. wiki.labaixbidouille.com.
http://wiki.labaixbidouille.com/index.php?title=Observateur&oldid=1708

Pankaj (2022, 3 Août). _Observer Design Pattern in Java_. digitalocean.com.
https://www.digitalocean.com/community/tutorials/observer-design-pattern-in-java