```java
package Vectores;

public class MaxMinMed {
	public static void main(String[] args) {
		final int NUM = 10;
		float [] notas = {2, 2, 2, 2, 2, 2, 2, 3, 5, 1};
		
		float min, max, media ,suma = 0;
		max = min = notas[0];
		
		for (int indice = 0; indice<NUM; indice++) {
			suma += notas [indice];
			if (max<notas[indice])
				max = notas [indice];
			else if (min>notas[indice])
				min = notas[indice];
		}
		
		System.out.println("Suma "+suma+" Media "+suma/NUM+ " Max " +max+ " Min "+min);
		
	}
}
