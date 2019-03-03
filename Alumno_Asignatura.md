```java
package Matrices;

public class AlumnoAsig {
	public static void main(String[] args) {
		int [] [] m = { {1, 1, 1}, {2, 2, 2}, {3, 3, 3}};
		int [] sumac = alumnoAsignaturaCol(m);
		int [] sumaf = alumnoAsignaturaFil(m);
		mostrar (sumac, sumac.length);
		mostrar (sumaf, sumaf.length);
		int [] max = alumnosGrupo(m);
		mostrar (max, max.length);
	}

	public static void mostrar(int[] suma, int n) {
		int i = 0;
		System.out.print("(");
		for (i=0;i<n-1;i++) {
			System.out.print(suma[i]+", ");
		}
		if (i>0) {
			System.out.print(suma[i]);
			System.out.println(")");
		}
	}
	
	public static int [] alumnoAsignaturaCol (int [] [] m) {
		int sum [] = new int [m[0].length];
		for (int i=0; i<m.length; i++) {
			int suma =0;
			for (int j=0; j<m[i].length; j++) {
				suma+=m [j][i];
			}
			sum [i] = suma;
		}
		return sum;
	}
	
	public static int [] alumnoAsignaturaFil (int [] [] m) {
		int sum [] = new int [m[0].length];
		for (int i=0; i<m.length; i++) {
			int suma =0;
			for (int j=0; j<m[i].length; j++) {
				suma+=m [i][j];
			}
			sum [i] = suma;
		}
		return sum;
	}
	
	public static int [] alumnosGrupo (int [] [] m) {
		int maf;
		int max [] = new int [m[0].length];
		for (int i=0; i<m.length; i++) {
			maf = m[i][0];
			for (int j=0; j<m[i].length; j++) {
				if (maf<m [i][j]) {
					maf = m[i][j];
				}
			}
			max[i] = maf;
		}
		return max;
	}
}
