```java
package Repaso;

import java.util.Scanner;

/**
 * @author Nephyr
 * Sumar num nat hasta n recursivamente
 * Factorial de num
 * Recorrer vector
 * Buscar en vector
 * Recorrer matriz
 * Fibonacci
 * Invertir numero
 * Invertir String
 * Potencia
 * Suma digitos
 * Máximo elemento vector
 * Mínimo elemento vector
 * MCD
 * Numero del Tarot = 1+9+7+4=21 = 2+1=3
 * Capital, año, interes
 */

public class Recursividad {
	static Scanner in = new Scanner(System.in);
	public static void main(String[] args) {
		System.out.println("Suma de numeros de N");
		System.out.println(sumaRecu(9));
		
		System.out.println("Factorial");
		System.out.println(factorial(5));
		
		System.out.println("Mostrar vector");
		int [] v = {1, 2, 3, 4, 5};
		mostrarRecu(v, 0);
		
		System.out.println("\nBuscar en vector");
		//System.out.println("Introduzca elemento a buscar");
		int element = 5;//in.nextInt();
		System.out.println("El elemento "+element+" esta en la posición " +buscarRecu(v, element, 0));
		
		System.out.println("Recorrer matriz");
		int [][] m = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
		matrizRecu(m, 0, 0);
		
		int x=8;
		System.out.println("\nFibonacci de "+x);
		System.out.println(fibonacci(x));
		
		System.out.println("Invertir numero");
		x=254;
		System.out.println(invertirN(x, 2));
		
		System.out.println("Invertir palabra");
		String str = "hola";
		System.out.println(invertirStr(str, str.length()-1));
		
		System.out.println("Potencia");
		int base = 10;
		int exponente = -3;
		System.out.println(potencia(base, exponente));
		
		System.out.println("Suma digitos");
		x=123;
		System.out.println(sumaD(x));
		
		System.out.println("Máximo elemento");
		int [] num = {6, 5, 9, 10, 33, 1, 5};
		System.out.println(maxV(num, 0, num[0]));
		System.out.println("Mínimo elemento");
		System.out.println(minV(num, 0, num[0]));
		
		System.out.println("Comparar vectores");
		int [] v1 = {1, 2, 3, 4, 0};
		int [] v2 = {1, 2, 3, 4, 5};
		if(v1.length==v2.length) {			
			System.out.println(compararV(v1, v2, 0));
		} else {
			System.out.println("Son diferentes");
		}
		
		System.out.println("Invertir vector");
		invertirV(v2, 0, v2.length-1);
		for (int i=0; i<v2.length; i++) {
			System.out.print(v2[i]+" ");
		}
		System.out.println();
		
		System.out.println("MCD");
		System.out.println("Introduzca valor de a");
		int a = in.nextInt();
		System.out.println("Introduzca valor de b");
		int b = in.nextInt();
		System.out.println("El MCD de " +a+ " y " +b+ " es igual a: " +mcd(a, b));
		
		System.out.println("Numero del Tarot");
		System.out.println("Introduzca una fecha valida"); //1974
		x = in.nextInt();
		System.out.println("Numero del tarot "+sumaD(x));
		System.out.println("Numero del tarot "+raizDigital(x));
		
		System.out.println("Capital, año, interes");
		double i, c;
		System.out.println("Introduzca el capital");
		c = in.nextDouble();
		System.out.println("Introduzca el numero de anyos");
		x = in.nextInt();
		System.out.println("Introduzca el interes");
		i = in.nextDouble();
		System.out.println("Capital acumulado "+capital(c, i, n));
	}
	
	public static int sumaRecu(int n) {
		int res;
		
		if (n==1) {
			res=1;
		} else {
			res= n + sumaRecu(n-1);
		}
		
		return res;
	}
	
	public static int factorial(int n) {
		int res;
		
		if (n==1)
			res=1;
		else
			res= n*factorial(n-1);
		return res;
	}
	
	public static void mostrarRecu(int [] v, int i) {
		if (i!=v.length) {
			System.out.print(v[i]+" ");
			mostrarRecu(v, i+1);
		}
	}
	
	public static int buscarRecu(int [] v, int element, int i) {
		int res;
		if (v[i]==element)
			res=i;
		else
			res=buscarRecu(v, element, i+1);
		return res;
	}
	
	public static void matrizRecu(int [][] m, int fil, int col) {
		System.out.print(m[fil][col]+" ");
		if(fil!=m.length-1 || col!=m[fil].length-1) {
			if (col==m[fil].length-1) {
				fil++;
				col=0;
				System.out.println("");
			} else {
				col++;
			}
			matrizRecu(m, fil, col);
		}
	}
	
	public static int fibonacci(int n) {
		int res;
		
		if(n==0 || n==1) {
			res=n;
		}else
			res=fibonacci(n-1)+fibonacci(n-2);
		
		return res;
	}
	
	public static int invertirN(int n, int pos) {
		int res;
		if (n<10) {
			res=n;
		}else {
			res=n%10 * (int) Math.pow(10, pos) + invertirN(n/10, pos-1);
		}
		
		return res;
	}
	
	public static String invertirStr(String str, int lg) {
		String res="";
		
		if (lg==0) {
			res=str.charAt(lg)+"";
		}else {
			res= str.charAt(lg) + invertirStr(str, lg-1);
		}
		
		return res;
	}
	
	public static double potencia(int base, int exponente) {
		double res;
		
		if (exponente==0) {
			res=1;
		}else if(exponente==1){
			res=base;
		}else if(exponente<0) {
			res = potencia(base, exponente+1) / base;
		}else {
			res=base*potencia(base, exponente-1);
		}
		
		return res;
	}
	
	public static int sumaD(int n) {
		int res;
		
		if (n<10) {
			res=n;
		} else {
			res=n%10+sumaD(n/10);
		}
		
		return res;
	}
	
	public static int maxV(int[] v, int n, int max) {
		if(n!=v.length-1) {
			if(v[n]>max) {
				max=maxV(v, n+1, v[n]);
			}else {
				max=maxV(v, n+1, max);
			}	
		}
		return max;
	}
	
	public static int minV(int[] v, int n, int min) {
		if(n!=v.length-1) {
			if(v[n]<min) {
				min=minV(v, n+1, v[n]);
			}else {
				min=minV(v, n+1, min);
			}	
		}
		return min;
	}
	
	public static boolean compararV(int [] v1, int [] v2, int i) {
		boolean res=false;
		if (i==v1.length) {
			res=true;
		}else if(v1[i] != v2[i]) {
			res=false;
		} else {
			res=compararV(v1, v2, i+1);
		}
		return res;
	}
	
	public static void invertirV(int [] v, int start, int end) {
		if(start<end) {
			int aux = v[start];
			v[start] = v[end];
			v[end] = aux;
			
			invertirV(v, start+1, end-1);
		}
	}
	
	static int mcd (int a, int b) {
		int res;
		if (b==0)
			res = a;
		else 
			res = mcd(b, a%b);
		return res;
	}
	
	public static int sumaDig(int a) {
		int r = 0;
		if (a<10) 
			r = a;
		else 
			r = a%10 + sumaDig(a/10);
		return r;
	}
	
	static int raizDigital(int b) {
		int aux;
		if (b<10)
			aux = b;
		else
			aux = raizDigital(sumaDig(b));
		return aux;
	}
	
	static double capital(double c, double i, int n) {
		double cap;
		if (n==1)
			cap = c + c*i/100;
		else {
			cap = capital(c, i, n-1);
			cap += cap*i/100;
		}
		return cap;
	}
}
