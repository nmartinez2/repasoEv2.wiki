```java
package Matrices;

import java.util.Scanner;

public class Triangular {
	static Scanner in =  new Scanner(System.in);
	public static void main(String[] args) {
		System.out.println("Introduzca el numero de filas");
		int f = in.nextInt();
		int [] [] m = new int [f][];
		crearMatrizTriangular(m);
		mostrar(m);
	}
	
	public static void mostrar ( int [] [] matriz) {
		for (int i=0; i<matriz.length; i++) {
			for (int j=0; j<matriz[i].length; j++) {
				System.out.print(matriz[i][j]+" ");
			}
			System.out.println();
		}
	}
	
	public static void crearMatrizTriangular(int [][] m) {
		for (int i=0; i<m.length; i++) {
			m [i] = new int [i+1];
			for (int j=0; j<m [i].length; j++) {
				m[i][j]=i;
			}
		}
	}
}
