```java
package Repaso;

import java.util.Scanner;

/**
 * @author Nephyr
 * Mostrar elementos mayores
 * Mostrar elementos entre a y b
 * Mostrar vector
 * Introducir ordenaramente
 */

public class Vectores {
	static Scanner in = new Scanner (System.in);
	public static void main(String[] args) {
		System.out.println("Mostrar elementos iguales o mayores");
		int [] num = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
		System.out.println("Intro n");
		int n = in.nextInt();	
		mayorIgual(num, n);
		
		System.out.println("Mostrar elementos comprendidos entre a y b");
		System.out.println("Into a");
		int a = in.nextInt();
		System.out.println("Intro b");
		int b = in.nextInt();
		entreElem(num, a , b);
		
		System.out.println("Mostrar vector");
		mostrar(num, num.length);
		
		System.out.println("Introducir elemnto ordenadamente");
		int [] v =  new int [15];
		System.out.println("Intro n<15");
		n = in.nextInt();
		llenar(v, n);
		System.out.println("Intro elem");
		int elem=in.nextInt();
		introOrd(v, n, elem);
		mostrar(v, v.length);
		
		System.out.println("Ordenación Burbuja Mejorada");
		int [] v1 = {7, 5, 1, 2};
		mostrar (v1, v1.length);
		burbujaMejorada(v1, v1.length);
		mostrar (v1, v1.length);
	}
	
	//Intercambio directo con test (switch) o Burbuja mejorada
		public static void burbujaMejorada(int []v, int n) {
			int i, j, x;
			boolean ordenado=false;
			for (i=0; i<n-1 && !ordenado; i++) {
				ordenado=true;
				for(j=n-1; j>i; j--) {
					if (v[j-1] > v[j]) {
						x = v[j-1];
						v[j-1] = v[j];
						v[j] = x;
						ordenado = false;
					}
				}
			}
		}
	
	public static void introOrd(int[] v, int n, int valor) {
		if (n == v.length)
			System.out.println("LLeno");
		else if (valor>=v[n-1] && n>=0) { //si hay elementos y el valor a incrementar es el mayor
			v[n] = valor;
			n++;
		} else { 
			int i = 0;
			while (i<n && v[i]<valor) { //buscar posición a insertar
				i++;
			}
			for (int j = n;j>i;j--) { //desplaza valor
				v[j] = v[j-1];
			}
			v[i] = valor; //inserta valor en la posicion que le toca
			n++; //tenemos un valor más
		}
	}
	
	public static void llenar(int[] v, int n) {
		for (int i=0; i<n; i++) {
			v[i] = i+1;
			System.out.println("vector["+i+"]="+v[i]);
		}
	}
	
	public static void mostrar(int[] v, int n) {
		for (int i=0;i<n;i++) {
			System.out.print(v[i]+" ");
		}
		System.out.println();
	}
	
	public static void entreElem(int[] num, int a, int b) {
		System.out.print(a+" ");
		for (int elem = 0; elem < num.length; elem++) {
			if (num[elem] > a && num[elem] < b || num[elem] > b && num[elem] < a )
				System.out.print(num[elem]+" ");
		}
		System.out.println(b);
	}
	
	public static void mayorIgual(int[] num, int n) {
		System.out.print(n+" ");
		for (int elem = 0; elem < num.length; elem++) {
			if (num[elem] > n)
				System.out.print(num[elem]+" ");
		}
		System.out.println();
	}
}
