```java
package Repaso;

import java.util.Scanner;

/**
 * @author Nephyr
 * Tarea 2.- Escriba un programa con las siguientes tres funciones (no implementar clases):
 *	Pedirvalores: Esta función le pedirá al usuario los dos valores y se los devolverá al programa principal.
 *	mcdmcm: Recibirá los valores que hemos pedido en la función anterior y calculará el máximo común divisor y el mínimo común múltiplo.
 *	Mostrarvalores: Como su nombre indica mostrara el m.c.d y el m.c.m.
 *	NOTA: Para hallar el m.c.d.(a, b) utilice el algoritmo de Euclides:
 *	Precondición: Sean a, b los números ( a > b )
 *	Procedimiento Procedimiento ProcedimientoProcedimientoProcedimientoProcedimientoProcedimiento
 *	1. Calcular el resto de dividir a por b y poner ese valor en r
 *	2. Si r es igual a 0, el MCD es b, y FIN
 *	3. Poner en a el valor contenido en b, y poner en b el valor contenido en r
 *	4. Volver a 2.
 *	Postcondición: el último divisor empleado es el m.c.d.
 *	Para hallar el m.c.m.(a, b) podemos utilizar, la siguiente fórmula:
 */

public class Referencia {
	static Scanner in = new Scanner(System.in);
	public static void main(String[] args) {
		int a;
		int [] b = {0};
		int [] mcm = {0};
		int mcd;
		
		a = pedirValor(b); //entrada
		mcd = mcdmcm(a,b[0],mcm); //proceso
		mostrarValor(a, b[0], mcd, mcm[0]); //salida
		
	}
	
	public static int pedirValor (int [] m) {
		int n;
		System.out.println("Dame dos numeros ");
		n = in.nextInt();
		m[0] = in.nextInt();
		return n;
	}
	
	private static int mcdmcm(int n, int m, int [] mcm){
		int res, mcd, n1, m1;
		n1=n;
		m1=m;
		res = n%m;
		while (res!=0) {
			n = m;
			m = res;
			res = n%m;
		}
			mcd = m;
			mcm[0] = n1*m1/mcd;
		return mcd;
    }
	
	public static void mostrarValor(int a, int b, int mcd, int mcm) {
		System.out.println("El MCD entre "+a+" y "+b+" es: " +mcd);
		System.out.println("El MCM entre "+a+" y "+b+" es: " +mcm);
	}
}
