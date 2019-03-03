```java
package VecClase;

import java.util.Scanner;

public class E6 {
	static Scanner in =  new Scanner (System.in);
	public static void main(String[] args) {
		final int G = 20;
		Alumno [] alumno = new Alumno [G];
		String nombre, apellidos, dni, pal;
		float media;
		int opt=0, n=0, pos;
		
		do {
			System.out.println("1. Introducir alumno");
			System.out.println("2. Modificar alumno");
			System.out.println("3. Listar alumnos ordenados");
			System.out.println("4. Buscar y mostrar alumno (por apellido)");
			System.out.println("0. Salir");
			System.out.println("\nIntroduzca una opción");
			opt = in.nextInt();
			
			switch (opt) {
			case 1:
				System.out.println("Introduzca un nombre (max 20 char)");
				nombre = in.next();
				System.out.println("Introduzca un apellido (max 80 char)");
				apellidos = in.next();
				System.out.println("Introduzca un DNI (max 15 char)");
				dni = in.next();
				System.out.println("Introduzca la calificación media");
				media = in.nextFloat();
				
				if (n<G) {
					Alumno nuevo = new Alumno (nombre, apellidos, dni, media);
					alumno [n] = nuevo;
					n++;
				}
				
			break;
			case 2:
				System.out.println("¿Qué alumno desea modificar? (apellido)");
				pal = in.next();
				if ((pos=buscar(alumno, n, pal))<0) {
					System.out.println("No esta");
				} else {
					System.out.println(alumno[pos]);
				}
				System.out.println("¿Qué campo desea modificar?");
				System.out.println("1. Nombre 2. Apellido 3. DNI 4. Media");
				int x = in.nextInt();
				modificar(x, alumno, n, pos);
				mostrar(alumno, n);
			break;
			case 3:
				seleccionDirecta(alumno, n);
				mostrar(alumno, n);
			break;
			case 4:
				System.out.println("Introduzca un apellido");
				pal = in.next();
				if ((pos=buscar(alumno, n, pal))<0) {
					System.out.println("No esta");
				} else {
					System.out.println(alumno[pos]);
				}
			break;

			}
		} while (opt!=0);
	}
	
	public static void modificar (int x, Alumno [] alumno, int n, int pos) {
			switch(x) {
			case 1:
				System.out.println("Modificar nombre (max 20 char)");
				String nombre=in.next();
				alumno[pos].setNombre(nombre);
			break;
			case 2:
				System.out.println("Modificar apellido (max 80 char)");
				String apellidos=in.next();
				alumno[pos].setApellidos(apellidos);
			break;
			case 3:
				System.out.println("Modificar DNI (max 15 char)");
				String dni=in.next();
				alumno[pos].setDni(dni);
			break;
			case 4:
				System.out.println("Modificar calificación media");
				float media=in.nextFloat();
				alumno[pos].setMedia(media);
			break;
			}
	}
	
	public static void seleccionDirecta(Alumno [] alumno, int n){
        int i, j, k;
        for(i = 0; i < n-1; i++){ 
        	Alumno aux = alumno[i];
        	k = i;
            for (j = i+1; j < n; j++) 
            if (alumno[j].getApellidos().toLowerCase().compareTo(aux.getApellidos().toLowerCase())<0){
                aux = alumno[j];
                k = j; 
            }
            alumno[k] = alumno[i];    
            alumno[i] = aux;
        }
    }
	
	public static void mostrar(Alumno[] v,int n){
	    for(int i=0;i<n;i++){
	    	System.out.println(v[i]);
	    }
	 } 
	
	public static int buscar(Alumno [] alumno, int n, String pal) {
		int pos = -1;
		for (int i=0; i<n && pos<0; i++)
			if (alumno[i].getApellidos().toLowerCase().equals(pal.toLowerCase())) { //.contains -> Contiene parte de la cadena
					pos = i;
			} 
		return pos;
	}
}

//Alumno
package VecClase;

public class Alumno {
	private String nombre;
	private String apellidos;
	private String dni;
	private float media;
	
	
	
	public Alumno(String nombre, String apellidos, String dni, float media) {
		super();
		this.nombre = nombre;
		this.apellidos = apellidos;
		this.dni = dni;
		this.media = media;
	}
	public float getMedia() {
		return media;
	}
	public void setMedia(float media) {
		this.media = media;
	}
	public String getNombre() {
		return nombre;
	}
	public void setNombre(String nombre) {
		this.nombre = nombre;
	}
	public String getApellidos() {
		return apellidos;
	}
	public void setApellidos(String apellidos) {
		this.apellidos = apellidos;
	}
	public String getDni() {
		return dni;
	}
	public void setDni(String dni) {
		this.dni = dni;
	}
	@Override
	public String toString() {
		return "Alumno [Nombre= " + nombre + ", Apellidos= " + apellidos + ", DNI= " + dni + ", Media= " + media + "]";
	}
	
	
}

