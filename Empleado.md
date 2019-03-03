```java
package Matrices;

public class Empleado {
	public static void main(String[] args) {
		float [][] sueldos = {{540, 540, 760}, {200, 220, 250}, {760, 760, 760}, {605, 799, 810}};
		String [] emple = {"Marcos", "Ana", "Luis", "Maria"};
		float [] sueldoT = sumaSueldos(sueldos);
		mostrar(sueldos, emple, sueldoT);
	}
	
	public static void mostrar (float [] [] m, String [] vn, float [] v) {
		System.out.println("Empleado\tSueldos\t\t\tSueldo Total");
		for (int i=0; i<m.length; i++) {
			System.out.print(vn[i]+" \t\t");
			for (int j=0; j<m[i].length; j++) {
				System.out.print(m[i][j]+" ");
			}
			System.out.println("\t"+v[i]);
		}
	}
	
	public static float[] sumaSueldos (float [][] m) {
		float [] sum = new float [m.length];
		for (int i=0; i<m.length; i++) {
			for (int j=0; j<m[i].length; j++) {
				sum[i]+=m [i][j];
			}
		}
		return sum;
	}
}
