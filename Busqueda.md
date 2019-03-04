```java
package Repaso;

import java.util.Scanner;

public class Busqueda {
	static Scanner in = new Scanner(System.in);
	public static void main(String[] args) {
		float [] v = {1.5F, 3F, 3.5F, 4.5F, 5.2F, 6F, 7.9F, 8.3F, 8.5F, 9.5F};
		String [] nombre = {"Pepe", "Jose", "Paco", "Felipe", "Juan", "Sofia", "Rocio", "Juani", "Paula", "Ana"};
		int n = 10;
		
		System.out.println("Busqueda Dicotomica");
		System.out.println("Introduzca una nota");
		float notabus = in.nextFloat();
		int alum = Dicotomica(v, n, notabus);
		if (alum<0) {
			System.out.println("No existe");
		} else
			System.out.println("El alumno con nota "+notabus+ " y posicion " + alum+" se llama "+nombre[alum]);
		
		System.out.println("Busqueda Boolean");
		Scanner in = new Scanner(System.in);
		float [] notas = {4.5F, 3.5F, 7.9F, 8.5F, 2.5F};
		float notabus2 = 0;
		
		System.out.println("Introduzca una nota");
		notabus2 = in.nextFloat();
		
		float encontrado = buscarOrdenado(notas, notabus2);
	}
	
	public static int buscarOrdenado(float [] notas, float notabus) {
		final int ALUMNOS=5;
		int alum = 0;
		int alumnota = 0;
		boolean encontrado = false;
		while (alum<ALUMNOS && encontrado==false) {
			if (notabus==notas[alum]) {
				encontrado = true;
				alumnota = alum;
			}
			else 
				alum++;
		}
			if (encontrado==true)
				System.out.println("El alumno con nota "+notabus+" es "+alumnota);
			else
				System.out.println("No existe alumno con la nota "+notabus);
		return alumnota;
	}
	
	public static int Dicotomica(float[] v, int n, float notabus) {
		int izq = 0, der = n-1, alumnota = -1, centro;
		
		while (izq<=der && alumnota == -1) {
			centro = (izq+der)/2;
			if (notabus == v[centro]) {
				alumnota = centro;
			}
			else if (notabus>v[centro])
				izq = centro+1;
			else
				der = centro-1;
		}
		return alumnota;
		
	}
}
