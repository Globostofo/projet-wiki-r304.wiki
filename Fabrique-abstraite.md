
## 1. Définition

Le design pattern "abstract factory", ou bien "fabrique abstraite" en français, consiste à regrouper plusieurs fabriques dont les spécifications sont similaires mais dont les implémentations peuvent différer.

Le but est que l'utilisateur final puisse utiliser les objets (via leur interface) créés par les fabriques (via leur interface également) et non via leurs implémentations concrètes.

## 2. Problème à résoudre

Illustrons le problème résolu avec l'utilisation d'une fabrique abstraite par l'exemple suivant :

Nous disposons d'une application cross-plateformes avec plusieurs composants (un composant commun, un composant pour une plateforme et d'autres composants pour d'autres plateformes).

Dans le composant commun, nous avons besoin de créer des objets complexes de types communs qui nécessitent le recours à une fabrique.
Cependant, l'implémentation de ces objets complexes varie en fonction de la plateforme.

Comment faire pour n'avoir qu'un seul type générique commun qui puisse être généré de la même manière selon les différentes plateformes ?



## 3. Implémentations

Reprenons l'exemple précédent avec un exemple d'implémentation en Java pour des produits :
Les interfaces des produits :

```java
public interface ProductA {
    public void methodA();
}

public interface ProductB {
    public void methodB();
}
```

Leurs implémentations :

```java
public class ProductA1 implements ProductA {
    @Override
    public void methodA() {
        System.out.println("ProductA1");
    }
}

public class ProductA2 implements ProductA {
    @Override
    public void methodA() {
        System.out.println("ProductA2");
    }
}

public class ProductB1 implements ProductB {
    @Override
    public void methodB() {
        System.out.println("ProductB1");
    }
}

public class ProductB2 implements ProductB {
    @Override
    public void methodB() {
        System.out.println("ProductB2");
    }
}
```

Voici la fabrique abstraite des produits :

```java
public interface AbstractProductFactory {
    public ProductA createProductA();
    public ProductB createProductB();
}
```

Et ses implémentations concrètes :

```java
public class ProductFactoryImpl1 implements AbstractProductFactory {

    @Override
    public ProductA createProductA(){
        return new ProductA1();
    }

    @Override
    public ProductB createProductB(){
        return new ProductB1();
    }
}

public class ProductFactoryImpl2 implements AbstractProductFactory {

    @Override
    public ProductA createProductA(){
        return new ProductA2();
    }

    @Override
    public ProductB createProductB(){
        return new ProductB2();
    }
}
```

La classe d'entrée de la fabrique abstraite :

```java
public class ProductFactory {

    public static AbstractProductFactory getFactory(String env) {
        if (env.equals("1")) {
            return new ProductFactoryImpl1();
        } else if (env.equals("2")) {
            return new ProductFactoryImpl2();
        } else {
            throw new IllegalArgumentException("Invalid env: " + env);
        }
    }
}
```

Testons ces classes grâce à un programme d'exemple :

```java
public class Main {

    public static void main(String[] args) {
        AbstractProductFactory productFactory1 = ProductFactory.getFactory("1");
        ProductA firstAProduct = productFactory1.createProductA();
        firstAProduct.methodA();

        AbstractProductFactory productFactory2 = ProductFactory.getFactory("2");
        ProductA secondAProduct = productFactory2.createProductA();
        secondAProduct.methodA();
    }
}
```

Ce programme affiche en sortie standard le texte suivant :

```
ProductA1
ProductA2
```

Diagramme de classes représentant ce code
```mermaid
classDiagram
    class AbstractProductFactory{
        createProductA() ProductA
        createProductB() ProductB
    }
    class ProductA{
        methodA()
    }
    class ProductA1{
        methodA()
    }
    class ProductA2{
        methodA()
    }
    class ProductB{
        methodB()
    }
    class ProductB1{
        methodA()
    }
    class ProductB2{
        methodA()
    }
    class ProductFactory{
        getFactory(String env)$ AbstractProductFactory
    }

    class ProductFactoryImpl1{
        createProductA() ProductA
        createProductB() ProductB
    }
     
    class ProductFactoryImpl2{
        createProductA() ProductA
        createProductB() ProductB
    }
    
    AbstractProductFactory <|-- ProductFactoryImpl1 
    ProductB <|-- ProductB1
    ProductB <|-- ProductB2
    ProductA <|-- ProductA1
    ProductA <|-- ProductA2
    AbstractProductFactory <|-- ProductFactoryImpl2
    ProductFactoryImpl1 ..|> ProductA1 :fabrique
    ProductFactoryImpl1 ..|> ProductB1 :fabrique
    ProductFactoryImpl2 ..|> ProductA2 :fabrique
    ProductFactoryImpl2 ..|> ProductB2 :fabrique
```

## 4. Sources

PetitGrigri (2021, 23 Décembre) _Fabrique abstraite_. Wikipedia.org. https://fr.wikipedia.org/wiki/Fabrique_abstraite

Alexander S. _Fabrique abstraite/Abstract Factory_. refactoring.guru. https://refactoring.guru/fr/design-patterns/abstract-factory