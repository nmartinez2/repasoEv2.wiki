```java
package Vectores;

import java.util.Arrays;
import java.util.Scanner;

public class Fusion {
	public static void main(String[] args) {
		Scanner in = new Scanner(System.in);
		float [] notas1 = {2.5F, 3.5F, 4.5F, 7.9F, 8.5F};
		float [] notas2 = {1.6F, 2.3F, 6.6F, 7.9F};
		float [] fusion = new float [notas1.length + notas2.length] ;
		
		mostrar(notas1, notas1.length);
		mostrar(notas2, notas2.length);
		mostrar(fusion, fusion.length);
		
		fusion(notas1, notas2, fusion);

		mostrar(fusion, fusion.length);
		
	}
	
	public static void fusion (float [] notas1, float [] notas2, float [] fusion) {
		final int N1 = notas1.length, N2 = notas2.length;
		int pos_n1 = 0;
		int pos_n2 = 0;
		int nf = 0;
		
		while (pos_n1<N1 && pos_n2<N2) {
			if (notas1[pos_n1]<notas2[pos_n2]) {
				fusion[nf]=notas1[pos_n1];
				pos_n1++;
			} else {
				fusion[nf]=notas2[pos_n2];
				pos_n2++;
			} 
			nf ++;
		}
		while (pos_n1<N1) {
			fusion[nf]=notas1[pos_n1];
			pos_n1++;
			nf++;
		}
		while (pos_n2<N2) {
			fusion[nf] = notas2[pos_n2];
			pos_n2++;
			nf++;
		}
	}
	
	public static void mostrar(float[] v, int n) {
		int i = 0;
		System.out.print("(");
		for (i=0;i<n-1;i++) {
			System.out.print(v[i]+", ");
		}
		if (i>0) {
			System.out.print(v[i]);
			System.out.println(")");
		}
	}
}
