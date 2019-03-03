```java
package Repaso;

public class Strings {
	public static void main(String[] args) {
		char [] cadena = {'A', 'B', 'C'};
		String cad = "Hola Mundo Feliz";
		
		//subcadena
		System.out.println(printSubcadena(cad, 5, 5));
		System.out.println(cad.substring(5, 10));
		System.out.println(cad.substring(5));
		
		//borrar
		String cd = "ABCDEFG";
		System.out.println(borrado(cd, 4, 2));
		
		//remplazar
		String s = "Hola";
		System.out.println(s.replace('o', 'a'));
		System.out.println(s.replaceAll("Ho", "a"));
		
		//de String a numero y viceversa
		System.out.println(String.valueOf(55));
		String num = " 5 ";
		int nume = Integer.parseInt(num.trim());
		System.out.println(num);
		System.out.println(nume);
		
		System.out.println("\nCompareTO");
		//devuelve la diferencia de la primera letra que difiere respecto a la segunda cadena
		System.out.println("hola".compareTo("mundo"));
		System.out.println("hola".compareTo("hola"));
		System.out.println("mundo".compareTo("hola"));
		System.out.println("hola".compareTo("homa"));
		
		System.out.println("hola".concat(" mundo").concat(" triste"));
		
		/*int i=0;
		while(cad.charAt(i)!='\0') {
			System.out.println(cad.charAt(i));
			i++;
		}*/
	}
	
	public static String printSubcadena(String cad, int pos, int lg) {
		String res = "";
		if (pos<cad.length() && pos+lg<=cad.length()) {
			for (int i=pos; i<pos+lg; i++) {
				res+=cad.charAt(i);
			}
		}
		return res;
	}
	
	public static String borrado(String cad, int pos, int lg) {
		String res = "";
		if (pos<cad.length() && pos+lg<=cad.length()) {
			for (int i=0; i<cad.length(); i++) {
				if (i<pos||i>=pos+lg) {
					res+=cad.charAt(i);
				}
			}
		}
		return res;
	}
}
