# Fabrique abstraite

## 1. Problème à résoudre

Illustrons le problème que résout la fabrique abstraite par l'exemple suivant :

Nous disposons d'une application cross-plateformes avec plusieurs composants (un composant commun, un composant pour une plateforme et d'autres composants pour d'autres plateformes).

Dans le composant commun, nous avons besoin de créer des objets complexes d'un type commun qui nécessitent le recours à une fabrique.

Cependant, l'implémentation de ces objets complexes varie en fonction de la plateforme.

Comment faire pour n'avoir qu'un seul type générique commun qui puisse être généré de la même manière selon les différentes plateformes ?

## 2. Définition



## 3. Implémentations

Les différents produits :
```java

class ProductA1 implements ProductA {
	@Override
	public void methodA() {
		System.out.println("ProductA1");
	}
}


class ProductA2 implements ProductA {
	@Override
	public void methodA() {
		System.out.println("ProductA1");
	}
}


class ProductB1 implements ProductB {
	@Override
	public void methodB() {
		System.out.println("ProductA1");
	}
}


class ProductB2 implements ProductB {
	@Override
	public void methodB() {
		System.out.println("ProductA1");
	}
}
```

Les deux fabriques :
```java
interface AbstractProductFactory {
	ProductA createProductA();
	ProductB createProductB();
}


class ProductFactoryImpl1 implements AbstractProductFactory {
	public ProductA createProductA(){
		return new ProductA1();
	}
	public ProductB createProductB(){
		return new ProductB1();
	}
}

class ProductFactoryImpl2 implements AbstractProductFactory {
	public ProductA createProductA(){
		return new ProductA2();
	}
	public ProductB createProductB(){
		return new ProductB2();
	}
}
```

La classe d'entrée à la fabrique abstraite :
```java
class ProductFactory {
	static AbstractProductFactory getFactory(String env) {
		if (env.equals("1")) return new ProductFactoryImpl1();
		else if (env.equals("2")) return new ProductFactoryImpl2();
		else throw new IllegalArgumentException("Invalid env: " + env);
	}
}
```

Programme d'exemple :
```java
public class Main {
	public static void main(String[] args) {
		AbstractProductFactory productFactory1 = ProductFactory.getFactory("1");
		ProductA productA1 = productFactory1.createProductA();
		productA1.methodA();

		AbstractProductFactory productFactory2 = ProductFactory.getFactory("2");
		ProductA productA2 = productFactory2.createProductA();
		productA2.methodA();
	}
}
```


## 4. Sources

Fabrique abstraite - Wikipedia - 2021 : https://fr.wikipedia.org/wiki/Fabrique_abstraite  
Fabrique abstraite - Regactoring Guru : https://refactoring.guru/fr/design-patterns/abstract-factory