```java
package Matrices;

import java.util.Scanner;

public class Multiplicacion {
	static Scanner in =  new Scanner(System.in);
	public static void main(String[] args) {
		int [] [] ma = {{1, 2, 3}, {4, 5, 6}};
		int [] [] mb = {{7, 8}, {9, 10}, { 11, 12}};
		int [] [] mc = new int [ma.length][mb[0].length];
		
		if (multiplicacion(ma, mb, mc)) {
			mostrar(ma);
			System.out.print(" * ");
			mostrar(mb);
			System.out.print(" = ");
			mostrar(mc);
		} else
			System.out.println("No son compatibles");
	}
	
	public static void mostrar ( int [] [] matriz) {
		for (int i=0; i<matriz.length; i++) {
			for (int j=0; j<matriz[i].length; j++) {
				System.out.print(matriz[i][j]+" ");
			}
			//System.out.println();
		}
	}
	
	public static boolean multiplicacion (int [][] ma, int [][] mb, int [][] mc) {
		boolean res=true;
		if (ma[0].length!=mb.length) {
			res = false;
		} else {
			for (int i=0; i<ma.length; i++) {
				for (int j=0; j<mb[i].length; j++) {
					for (int k=0; k<ma[i].length; k++) {
						mc [i][j] += ma[i][k] * mb[k][j];
					}
				}
			}
		}
		return res;
	}
}
