```java
package Matrices;

import java.util.Scanner;

public class SumaM {
	static Scanner in =  new Scanner(System.in);
	public static void main(String[] args) {
		int [] [] ma = {{1, 2, 3}, {4, 5, 6}};
		int [] [] mb = {{7, 8, 9}, {10, 11, 12}};
		int [] [] mc = new int [ma.length][ma[0].length];
		
		if (suma(ma, mb, mc)) {
			mostrar(ma);
			System.out.print(" + ");
			mostrar(mb);
			System.out.print(" = ");
			mostrar(mc);
			System.out.println("\n");
			
			for (int i=0; i<ma.length; i++) {
				mostrarV(ma[i]);
				System.out.print(" + ");
				mostrarV(mb[i]);
				System.out.print(" = ");
				mostrarV(mc[i]);
				System.out.println();
	
			}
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
	
	public static void mostrarV(int[] v) {
		int i = 0;
		for (i=0;i<v.length-1;i++) {
			System.out.print(v[i]+", ");
		}

			System.out.print(v[i]+"\t\t");
			
		
	}
	
	public static boolean suma (int [][] ma, int [][] mb, int [][] mc) {
		boolean res=true;
		if (ma.length!=mb.length || ma[0].length != mb[0].length || mc.length!=ma.length || mc[0].length!=ma[0].length) {
			res = false;
		} else {
			for (int i=0; i<ma.length; i++) {
				for (int j=0; j<ma[i].length; j++) {
					mc[i][j]=ma[i][j]+mb[i][j];
				}
			}
		}
		return res;
	}
}
