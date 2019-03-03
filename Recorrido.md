```java
package Matrices;

import java.util.Arrays;

public class Matriz {
	public static void main(String[] args) {
		int [] [] matriz = new int [3] [5];
		
		int [] [] m = { {1, 5, 8}, {2, 6, 1}, {7, 9, 12}};
		
		int [] [] m2 = new int [3] [];
		m2 [0] = new int [3];
		m2 [1] = new int [5];
		m2 [2] = new int [2];
		
		int [][] matriz2 = {{6,7,5,0,4}, {3, 8, 4},
				{1,0,2,7}, {9,5}};
		
		//recorrido por fila
		for (int i=0; i<m.length; i++) {
			System.out.println("Fila " +i);
			for (int j=0; j<m[i].length; j++) {
				System.out.println("Col " +j+ " : " +m[i][j]);
			}
		}
		
		//recorrido por columna
		for (int j=0; j<m.length; j++) {
			System.out.println("Col " +j);
			for (int i=0; i<m[j].length; i++) {
				System.out.println("Fila " +i+ " : " +m[i][j]);
			}
		}
		
		//array irregular
		System.out.println("Array irregular");
		for (int i = 0; i < matriz2.length; i++) {
			for (int j = 0; j < matriz2[i].length; j++) {
			System.out.print(matriz2[i][j] + " ");
			}
			System.out.println();
		}
	}
}
