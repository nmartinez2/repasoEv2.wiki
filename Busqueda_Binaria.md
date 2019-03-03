```java
package Vectores;

import java.util.Scanner;

public class BusquedaBinObj {

	public static int busquedaBinaria(Alumno[] v, int n, float notabus) {
		int izq = 0, der = n-1, alumnota = -1, centro;
		
		while (izq<=der && alumnota == -1) {
			centro = (izq+der)/2;
			if (notabus == v[centro].getNota()) {
				alumnota = centro;
			}
			else if (notabus>v[centro].getNota())
				izq = centro+1;
			else
				der = centro-1;
		}
		return alumnota;
		
	}
	
	public static void main(String[] args) {
		Scanner in = new Scanner(System.in);
		Alumno[] alumnos = new Alumno [5];
		alumnos[0] = new Alumno ("Pepe", 1.5F);
		alumnos[1] = new Alumno ("Paco", 2.5F);
		alumnos[2] = new Alumno ("Felipe", 4.5F);
		alumnos[3] = new Alumno ("Jose", 5.4F);
		alumnos[4] = new Alumno ("Paula", 6F);
		System.out.println("Introduzca un nombre");
		String cad = in.next();
		alumnos[4].setNombre(cad);
		System.out.println("Introduzca un numero real");
		float n = in.nextFloat();
		alumnos[4].setNota(n);
		System.out.println("Introduzca una nota a busca");
		float notabus = in.nextFloat();
		int alum = busquedaBinaria (alumnos, alumnos.length, notabus);
		if (alum<0) {
			System.out.println("No existe");
		} else
			System.out.println("El alumno con nota "+notabus+ " y posicion " + alum+" se llama "+alumnos[alum].getNombre());
	}
}
