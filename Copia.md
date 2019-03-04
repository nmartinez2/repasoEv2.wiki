```java
package Vectores;

import java.util.Scanner;

public class CopiaVec {
	public static void main(String[] args) {
		Scanner in = new Scanner(System.in);
		int nf, n1 = 5, n2 = 5;
		float [] notas1 = {2.5F, 3.5F, 4.5F, 7.9F, 8.5F};
		float [] notas2 = {1.6F, 2.3F, 6.6F, 7.9F, 9F};
		float [] notas3 = {2F, 2.3F, 5.6F, 7.4F, 8F};
		float [] fusion = new float [notas1.length + notas2.length] ;
		
		mostrar(notas1, notas1.length);
		mostrar(notas2, notas2.length);
		mostrar(fusion, fusion.length);
		
		nf = copiaVectores(notas1, n1, notas2, n2, fusion);

		mostrar(fusion, fusion.length);
		
		System.arraycopy(notas3,  0,  fusion,  0, n1);	
		mostrar(fusion, fusion.length);
	}
	
	public static int copiaVectores (float[] notas1, int n1, float[] notas2, int n2, float[] fusion) {
		int i = 0;
		int nf = 0;  
		for (i = 0; i< n1; i++) {
			fusion[i] = notas1[i];
		}
		nf = i;
		for (int j = 0; j< n2; j++) {		
			fusion[nf] = notas2[j];
			nf++;
		}
		return nf;
		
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