```java
package Matrices;

import java.util.Scanner;

public class MatrizTec {
	static Scanner in =  new Scanner(System.in);
	public static void main(String[] args) {
		int [] [] matriz =  new int [3] [3];
		
		System.out.println("Matriz vacia");
		mostrar(matriz);
		System.out.println("Introduzca numeros");
		introducir(matriz);
		System.out.println("Matriz llena");
		mostrar(matriz);
		minMax(matriz);
		//System.out.println("Introduzca el numero de fila (0-2)");
		//int f1 = in.nextInt();
		//System.out.println("Introduzca el numero de fila (0-2)");
		//int f2 = in.nextInt();
		//cambiaFila(matriz, f1, f2);
		//mostrar(matriz);
		printVertice(matriz);
		verticeEmiliano(matriz);

	}
	public static void introducir (int [] [] matriz) {
		for (int i=0; i<matriz.length; i++) {
			for (int j=0; j<matriz[i].length; j++) {
				matriz[i][j]=in.nextInt();
			}
		}
	}
	public static void mostrar ( int [] [] matriz) {
		for (int i=0; i<matriz.length; i++) {
			for (int j=0; j<matriz[i].length; j++) {
				System.out.print(matriz[i][j]+" ");
			}
			System.out.println();
		}
	}
	
	public static void minMax (int [] [] matriz) {
		int maf = 0, mac = 0, mif=0, mic=0;
		for (int i=0; i<matriz.length; i++) {
			for (int j=0; j<matriz[i].length; j++) {
				if (matriz[maf][mac]<matriz [i][j]) {
					maf = i;
					mac = j;
				} else if (matriz[mif][mic]>matriz [i][j]) {
					mif = i;
					mic = j;
				}
			}
		}
		System.out.println("Max matriz ["+maf+"] ["+mac+"] = " +matriz[maf][mac]+ "\nMin matriz ["+mif+"] ["+mic+"] = " +matriz[mif][mic]);
	}
	
	public static void cambiaFila (int [] [] matriz, int f1, int f2) {
		int aux;
		for (int i=0; i<matriz.length; i++) {
			aux = matriz[f1] [i];
			matriz[f1] [i] = matriz[f2] [i];
			matriz[f2] [i] = aux; 
		}
	}
	
	public static void printVertice (int [] [] matriz) {
		int last = 0, first=0;
		for (int i=0; i<matriz.length; i++) {
			for (int j=0; j<matriz[i].length; j++) {
				last = matriz[i].length-1;
			}
			System.out.println("Primer elemento "+matriz [i][first]+ "\tUltimo elemento "+matriz [i][last]);
		}
	}
	
	public static void verticeEmiliano (int [] [] matriz) {
		for (int i=0; i<matriz.length; i++) {
			for (int j=0; j<matriz[i].length; j++) {
				if (i==0 && j==0 || i==0 && j==matriz[i].length-1 || i==matriz.length-1 && j==0 || i==matriz.length-1 && j==matriz[i].length-1) {
					System.out.print(matriz[i][j]+" ");
				} else {
					System.out.print(". ");
				}
			}
			System.out.println();
		}
	}
}
