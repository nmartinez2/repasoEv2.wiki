```java
package Diccionario;

import java.util.Scanner;

public class Diccionario{
	static Scanner in = new Scanner (System.in);
	public static void main(String[] args) {
		final int N = 10;
		Palabra [] palabra = new Palabra [N];
		int opt = 0, n = 0, pos;
		
		do {
			System.out.println("1. Introducir palabra");
			System.out.println("2. Diccionario de ingles");
			System.out.println("3. Diccionario de aleman");
			System.out.println("4. Diccionario de español");
			System.out.println("5. Terminar");
			System.out.println("\nEscriba opción:");
			opt = in.nextInt();
			
			switch (opt) {
			case 1: 
				System.out.println("Palabra en ingles");
				String cad1 = in.next();
				in.nextLine();
				System.out.println("Palabra en aleman");
				String cad2 = in.next();
				in.nextLine();
				System.out.println("Palabra en espaniol");
				String cad3 = in.next();
				in.nextLine();
				
				Palabra nueva = new Palabra (cad1, cad2, cad3);
				palabra [n]=nueva;
				n++;
				
			break;
			case 2: 
				boolean encontrado = false;
				System.out.println("Introduzca una palabra en ingles");
				String ing = in.next();
				/*
				for (int i=0; i<n && !encontrado; i++) 
					if (palabra[i].getPingles().equals(ing)) {
						System.out.println(palabra[i].toString());
						encontrado = true;
					} 
			   if (!buscar(palabra, n, ing, 1)) {
					System.out.println("No esta");
				}*/
				
				if ((pos=buscar2(palabra, n, ing, 1))<0) {
					System.out.println("No esta");
				} else {
					System.out.println(palabra[pos]);
				}
				
			break;
			case 3:
				System.out.println("Introduzca una palabra en aleman");
				String alm = in.next();
				/*
				if (!buscar(palabra, n, alm, 2)) {
					System.out.println("No esta");
				}*/
				if ((pos=buscar2(palabra, n, alm, 2))<0) {
					System.out.println("No esta");
				} else {
					System.out.println(palabra[pos]);
				}
			break;
			case 4:
				System.out.println("Introduzca una palabra en español");
				String esp = in.next();

				if ((pos=buscar2(palabra, n, esp, 3))<0) {
					System.out.println("No esta");
				} else {
					System.out.println(palabra[pos]);
				}
			break;
			case 5: 
			break;
			}
			
			
		} while (opt!=5);
	}
	
	public static boolean buscar (Palabra [] palabra, int n, String pal, int idioma) {
		boolean encontrado = false;
		for (int i=0; i<n && !encontrado; i++)
			switch (idioma) {
			case 1:
				if (palabra[i].getPingles().equals(pal)) {
					System.out.println(palabra[i].toString());
					encontrado = true;
				} 
			break;
			case 2:
				if (palabra[i].getPaleman().equals(pal)) {
					System.out.println(palabra[i].toString());
					encontrado = true;
				} 
			break;
			case 3:
				if (palabra[i].getPespaniol().equals(pal)) {
					System.out.println(palabra[i].toString());
					encontrado = true;
				} 
			break;
			}
			
		
		return encontrado;
	}
	
	public static int buscar2 (Palabra [] palabra, int n, String pal, int idioma) {
		int pos = -1;
		for (int i=0; i<n && pos<0; i++)
			switch (idioma) {
			case 1:
				if (palabra[i].getPingles().equals(pal)) {
					pos = i;
				} 
			break;
			case 2:
				if (palabra[i].getPaleman().equals(pal)) {

					pos = i;
				} 
			break;
			case 3:
				if (palabra[i].getPespaniol().equals(pal)) {
					pos = i;
				} 
			break;
			}
			
		
		return pos;
	}
	
}

//Palabra

package Diccionario;

public class Palabra {
	private String pingles;
	private String paleman;
	private String pespaniol;
	
	public Palabra () {
		
	}
	public Palabra(String pingles, String paleman, String pespaniol) {
		super();
		this.pingles = pingles;
		this.paleman = paleman;
		this.pespaniol = pespaniol;
	}
	
	public String getPingles() {
		return pingles;
	}
	public void setPingles(String pingles) {
		this.pingles = pingles;
	}
	public String getPaleman() {
		return paleman;
	}
	public void setPaleman(String paleman) {
		this.paleman = paleman;
	}
	public String getPespaniol() {
		return pespaniol;
	}
	public void setPespaniol(String pespaniol) {
		this.pespaniol = pespaniol;
	}
	
	public String toString() {
		return "Palabra [ingles=" + pingles + ", aleman=" + paleman + ", espaniol=" + pespaniol + "]";
	}
	
	
}
